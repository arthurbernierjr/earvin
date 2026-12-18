<!--
Trace approval across the planner, signing process, receiver and live
proxy. Use the plan fingerprint, archive digest and serving generation
to connect an operator's request to a specific activation, even when
rollback reuses an archive. The function table identifies where to look
if traffic moved before the coordinator finished recording the switch.
The recovery cases and linked tests show how to investigate that gap.
-->

# What happens when you approve a release?

Imagine you shipped a menu with yesterday's prices. You know the correct commit. How do you get that version in front of customers without losing a cart? Follow a deployment in two directions. First trace the code from the workstation to the server. Then trace the customer's browser request back to the process that answered.

## 1. Three identifiers answer three questions

| Identifier | Question | Find it here |
| --- | --- | --- |
| Plan fingerprint | What did I review? | `plan --json` → `fingerprint` |
| Signed archive SHA-256 | What file did I deliver? | `build --json` → `digest` |
| Generation | Which activation just answered? | `remote PROFILE report` → `generation` |

Your first and third deployments can have the same digest if you roll back. They still have different generations. An operator request ID connects each stage and approval to its own history. Reusing one for a different digest is an error.

## 2. Turn the commit into a file

Start at [the CLI](../packages/cli/earvin.mamba). Find the branch for `plan`. The [planner](../packages/engine/plan.mamba) asks [manifest](../packages/engine/manifest.mamba) to parse the application definition as data. A project cannot run a script just because you wanted to inspect its settings. [Source verification](../packages/engine/source.mamba) compares the branch, committed tree, index, file bytes and executable modes. If a file differs, decide which version you meant to ship, commit the change and review the plan again.

[The builder](../packages/engine/builder.mamba) runs twice in fresh Linux namespaces. The only dependency inputs come from the lockfile and matching local cache entries. It builds the application and runs its tests. [Payload selection](../packages/engine/payload.mamba) picks the runtime files and production dependencies. The [layout reader](../packages/engine/layout.mamba) asks that production copy for its models. The fingerprint travels with the release so Earvin can catch an incompatible change even when the schema label stays the same. Only when the compressed results agree does [the archive code](../packages/engine/archive.mamba) sign the release. A signature proves possession of a trusted key. Review the code and its dependencies before signing.

## 3. Cross the management boundary

```text
Operator CLI ── pinned TLS ──► agent account
                                  │
                            private Unix socket
                                  │
                                  ▼
                              receiver ───► private release store
                                  │
                           start a candidate
                                  │
                                  ▼
                       app on localhost + PostgreSQL
```

[The agent](../packages/engine/remote.mamba) validates a short-lived invitation, then checks the issued credential for each request. [The receiver](../packages/engine/receiver.mamba) limits operations to a fixed command set and checks space, identity, scope and bindings. The private signing key stays on the workstation. The receiver and application run under the same Linux application account. Anyone able to sign releases for it must be trusted with its data.

[Candidate startup](../packages/engine/candidate.mamba) verifies and extracts the file. While the worker boots the real app and verifies its database marker, the coordinator saves the signed bytes in a private SQLite row. Only a committed activation can add that digest to the rollback list. A new process must pass readiness checks and smoke tests before it can be staged. The browser still reaches the old one. An operator can discard the new candidate without changing traffic.

## 4. Read the switch in code

Open [traffic.mamba](../packages/engine/traffic.mamba) beside [nginx.mamba](../packages/engine/nginx.mamba) and [retention.mamba](../packages/engine/retention.mamba). Search for these functions in order.

| Function | What must be true before the next step |
| --- | --- |
| `stage` / `qualify` | The signed release belongs to this application. Its private process is ready. |
| `promote` / `activate` | The approved digest matches. The candidate is still ready and required binding versions still exist. |
| `route` | The replacement config passes NGINX validation. The coordinator records intent before signaling. Old workers stop accepting connections and a fresh response identifies the new generation. |
| `drain` | The original workers finish in-flight requests. A second observation confirms the intended generation. |
| `finish` | SQLite records the activation and links it to the saved bytes. The previous process stops. The final checkpoint publishes the new active slot. |

If the last write fails, the activation can already be committed. Reconciliation checks the actual generation and completes cleanup without creating another activation. Never assume a timed-out command means the action did not happen. Inspect `status`, `report` and `trace REQUEST_ID` first.

## 5. Follow one customer

The public [edge configuration](../packages/engine/edge.mamba) checks the hostname and permitted routes. The private proxy also enforces the signed route contract on forwarded traffic. It directs requests to the serving worker. A page uses asset URLs containing its release digest, so a browser loading an earlier page can still fetch that version's scripts during a switch.

A cafe order lives in PostgreSQL. Rolling back the code preserves that order. If a response disappears during checkout, query the customer's history before asking them to pay again. The deployment journal can identify the serving process. Only the application knows whether an order committed.

## 6. Decide which recovery you need

- **A regression in a live app** calls for a reviewed rollback to a retained digest. Both versions must support today's schema and keys.
- **A coordinator interruption** calls for reconciliation on the same host with the original store. A live worker must match the expected PID identity and generation. Never delete the journal to unstick a release.
- **A clean stop** leaves retained bytes. Preview `resume`, check the proposed digest, then confirm the short-lived decision for that session.
- **A lost database or server** calls for the [backup and restoration procedure](phase-15.md). Restoring into a fresh database is a separate decision from switching customers to it. Run a rehearsal and verify real records.

## 7. Find the tests

[The test guide](../tests/README.md) maps the engine tests to their boundary cases. Read [interrupt.mamba](../tests/interrupt.mamba) for a checkout across a crash and the final-checkpoint failure. [The installed server drill](../tests/acceptance/server.mamba) exercises TLS enrollment, remote deployment, rollback and revocation. [The shared HTTPS drill](../tests/https/shared.mamba) tests two hostnames on one listener. The [measurement guide](../benchmarks/README.md) separates the cost of the customer path from the cost of checking it.

From a source checkout, run `npm run example` and note the fingerprint. Open [the example](../tests/example.mamba) to see how it creates its throwaway repository. Change one version number in a disposable copy of the inventory. Predict which identifier changes before you run the planner. No server is needed for that exercise.
