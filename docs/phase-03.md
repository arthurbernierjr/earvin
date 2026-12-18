<!-- Follow one private candidate from extraction to shutdown. Use the probe sequence to diagnose a listener that answers HTTP but never qualifies for traffic. -->

# Phase 3 · Private candidate execution

Imagine Ann has a burger in her cart. A new cafe version can accept a connection, but its database has stopped answering. The listener is alive. It cannot safely take her order. Earvin needs two different answers before anyone considers sending Ann to it.

**Liveness** asks whether the current process answers an HTTP request. **Readiness** asks whether Wardell can also use the store right now. A successful database check still leaves a third question. Can a customer open the page, load the right files and see the sign-in screen without gaining access to a private menu?

## From archive to private URL

    Trusted key + plan fingerprint + signed file digest
                           │
               Verify and unpack once
                           │
             Start a private Wardell child
                           │
               Receive its bound port
                           │
              ┌── Live and ready? ◀───────┐
              │            │              │
             no           yes             │
              │            │              │
          Reset count    Add one          │
              │            │              │
              └─────── Below three? ──────┘
                           │
              Check HTML, JS, CSS, 401
                           │
              Run signed smoke + recheck
                           │
                    Ready on loopback

    Timeout, cancellation, child exit or failed functional check
                       ↓
    Reject → stop process groups → discard temporary files

For the cafe, three consecutive successes spaced 250 ms apart are required. The 45-second startup clock starts when the worker launches. Verification and extraction happen first. The listener, retries, smoke script and final readiness check share that single budget. No failed sample resets the clock. A single HTTP request has a 2.5-second cap and a bounded body. Redirects fail the check.

Earvin validates the Kofu root and asset references. Each served script and stylesheet must have the correct HTTP status, content type and exact signed bytes. The menu must answer an anonymous request with HTTP 401 and JSON. A second process runs the signed application smoke script with only the private URL supplied by Earvin. The supervisor checks readiness once more before publishing the private address to the operator.

## Run it

Follow the [CLI walkthrough](../README.md) to build and sign the archive. The builder now signs the configured public origin, consecutive pass count and deadline. Earlier archives still verify and unpack. Rebuild them before starting a candidate because they lack that signed policy.

- Use **candidate --check** with the archive, key and both pins to check once and stop. Success means all checks passed and the process has stopped.
- Use **candidate** with the same pins to keep the private cafe available. The printed address belongs to the loopback interface on the current machine. Ctrl+C and SIGTERM stop the session. An unexpected exit fails the foreground command.
- Use **npm run acceptance** with no credentials for the full synthetic order journey. The test harness creates a private database and seeds once. As of [Phase 4](phase-04.md), the private candidate requires a separately initialized and seeded store.

The supervisor creates an owner-only scratch directory for each attempt. The current worker loads the verified archive’s Wardell application factory and checks the store before opening a listener. The child preload limits the Node listener to the assigned IPv4 loopback port, with zero requesting an OS-selected port. The worker announces the actual port over IPC. Earvin never discovers a target by searching application text or by probing an existing service.

Only POSTGRES_URI, SECRET and KOFU_SESSION_KEY are taken from the operator's environment for this preset. Keep those values separate from the plan's version inventory. Kofu uses the configured application origin. The private probe URL never replaces that public origin. Avoid using a production database for a test.

## What stays private

Every worker has a separate process group. Normal shutdown allows Wardell 6.5 seconds to finish before forced termination. Failed startup permits 300 ms of cleanup, and an interrupted smoke check permits 200 ms. The supervisor removes the private extraction after the worker exits. It keeps up to 64 output events in memory, retaining the role, stream, byte count and recognized safe messages. Arbitrary application text is withheld. JSON failure reports identify the failed stage without handing out a target URL.

This is a local tool for reviewed, signed code. A loopback listener is reachable by other local processes. It provides no tenant isolation. The child preload guards ordinary Node listeners and exits on loss of IPC. This is not an OS sandbox or a persistent host supervisor. Abrupt loss of the parent can leave temporary files. Ongoing health monitoring, crash recovery, routing, approval and rollback belong to later phases.

## How to read the performance numbers

The direct control starts the application from its checkout. The relocated control starts an already unpacked release. The private candidate checks the signed archive and creates a new extraction on every launch. All three run the same PostgreSQL-backed menu, cart and receipt requests. The candidate's restart includes cleanup, verification, extraction, the readiness sequence, the smoke process and the final probe. It measures time to qualify a new worker. It does not measure customer downtime or traffic switching.

## Local results

All 58 tests passed with zero skips. Native Node coverage reported 100% of lines, branches and functions for the compiled CLI and eleven engine modules. Coverage excludes the application, build helpers and tests. The 27-file npm package installed independently and completed a private candidate check.

The seven cafe domain cases passed. The checkout, relocated release and supervised candidate each passed all ten routes, concurrent checkout and receipt recovery at 1440, 834 and 390 pixels. A real PostgreSQL outage kept liveness up and prevented readiness. Separate signed failures exercised missing CSS, incorrect script bytes, broken HTML, a public menu, redirects, unresponsive processes, a failed probe and loss of readiness after smoke. The rejected workers exited and the healthy control continued serving.

| Workload | Checkout | Relocated | Supervised |
| --- | ---: | ---: | ---: |
| Menu reads per second | 2,359 | 2,462 | 2,586 |
| Menu p95 | 5.30 ms | 5.12 ms | 4.34 ms |
| Cart edits per second | 175 | 213 | 196 |
| Cart p95 | 7.89 ms | 6.77 ms | 6.90 ms |
| Single restart | 380 ms | 283 ms | 1,025 ms |

One supervised startup took 957 ms. Against the relocated control the candidate handled 5.0% more menu reads and 7.8% fewer cart edits per second. Both controls were slower than the earlier Phase 2 run. These sequential measurements on one shared machine cannot isolate a persistent throughput change. The median double build took 6.03 seconds, verification 139 ms and unpacking with verification 172 ms. The three signed builds agreed. See artifacts/phase-03.json for the complete local summary.
