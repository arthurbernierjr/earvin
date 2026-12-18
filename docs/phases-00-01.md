<!-- The direct Goat Cafe run establishes what a release must preserve. Start here for the original planner inputs and the limits of a fingerprint. -->

# First release contract

At lunch Ann adds two burgers at $5.95 and one taco at $1.95. She expects her cart, account and receipt to survive a release. The direct service is the control for every later test.

## Phase 0 · Run the reference application

The fixture combines the Wardell Goat Cafe domain, the Kofu pages and the original cafe utilities and styling. It has an independent package and lockfile. Every application dependency resolves from the npm registry. There are no symlinks to a compiler or sibling project. Use the commands in the root README.

The PostgreSQL helper creates a new private directory and a Unix-socket-only cluster. Explicit seeding happens once before starting the production Wardell CLI. A restart keeps the database, origin and two independent keys. No production URI is read from the operator's environment.

- Exercise the seven in-memory domain scenarios, then use the actual browser build and PostgreSQL for the ten-route black-box contract. Check all 22 dishes, rejected edits, login, ownership, open-cart uniqueness, concurrent additions and competing checkouts. Competing checkouts must return one 200, one 409 and one saved order.
- In Chromium, use independent signups at 1440, 834 and 390 pixels. Change the quantity, browse categories with the keyboard, refresh the cart and pay $13.85. Keep all three sessions open for a server restart. The original full ID and total must be visible again in the owner's history before and after signing back in.
- A smoke check validates the ready response, rendered shell, JS, CSS and signed-out 401 before and after restart. The direct control deliberately has no proxy or deployment switch.

## Phase 1 · Review before execution

1. Init reads package metadata and creates one manifest with exclusive creation. It never rewrites a preexisting file. The default server and origin are placeholders.
2. Doctor parses the configuration as MambaScript syntax. It accepts one assignment of a literal object and the corresponding default share. No compiler output, package scripts or application modules run. The fixed schema describes the first Wardell and Kofu preset. Other runtime and database combinations are out of scope.
3. Bindings are operator-supplied positive version numbers. A missing name stops planning. This only checks the inventory and cannot prove secret availability. If a secret rotates, change its version. Keep the real value elsewhere.
4. Plan also requires a clean checked-out production branch. It compares tracked bytes and executable bits to the subdirectory at HEAD. It rejects links, untracked unignored files, staged changes, tracked private file patterns and an absent required input. Ignored files outside the commit cannot be build inputs. Future packaging must use the exact commit.
5. The SHA-256 fingerprint covers the plan format, source revision and folder, lockfile and manifest digests, package pins, runtime preset, server, origin, rollout, declared versions and ordered operations. Recompute before comparing with --expect. This detects drift. It is not a signature or evidence of authorization.

Limits include 64 KiB per configuration or inventory, 8 MiB per other directly inspected input and 32 MiB per tracked file. These are first-preset limits. Doctor checks declared scripts and metadata. Only a real installation and build can prove dependency resolution.

## Release lifecycle

The engine defines legal transitions as a pure function. Phase 1 stopped at planned. [Phase 2](phase-02.md) brings the CLI through building and verified.

    planned → building → verified → staging → ready → approved
        → switching → checking → draining → active → retained

A pre-switch failure may reject the candidate. If the switch has begun, enter reconciling before deciding which target can serve traffic. Future approvals must bind the actual artifact digest as well as the plan. Every transition in the current model requires the same plan fingerprint.

## Next tests, still pending

- Phases 4–5 must keep an open cart and the correct browser bundle across a real switch. Coordinate Wardell's HTTP grace, database cleanup and proxy drain. A manifest's drain setting has no runtime effect yet.
- Phase 6 must preserve the paid $13.85 receipt after restoring the previous build, while a newly priced burger still costs $8. Never seed on deploy or rollback.
- Phase 7 must interrupt a switch, resume from durable evidence and confirm no order was lost or duplicated.

## Measurement protocol

Run npm run bench at the end of the turn. Time 30 plans in one process and 15 fresh CLI invocations, checking that every digest agrees. CLI timing includes spawning Node and parsing its JSON. Run five measured batches after warmup against a fresh direct Wardell listener backed by PostgreSQL. Each batch reads 600 menus with six workers, followed in a separate series by 100 sequential quantity edits. Verify the full response and total for each edit. Record median batch throughput and pooled nearest-rank latency percentiles. A single restart includes shutdown, launch and polling. Verify the same paid order by ID after restart. Preserve the raw summary under ignored artifacts.

There is no previous Earvin baseline. A later comparison should hold application, database, host, traffic and proxy configuration constant. A direct service restart does not measure live traffic cutover.

## Evidence · December 15, 2026

Both lockfiles installed cleanly using registry tarballs. MambaScript, Kofu and Wardell are pinned to 2.0.4, with pg 8.23.1 in the cafe. The earlier design named 2.0.2, which was unavailable on npm for the two scoped frameworks. npm audit reported no known vulnerabilities in either final dependency tree at the time of this run.

- 45 planner and lifecycle tests passed with zero skips. Native Node coverage reported 100% of lines, branches and functions for the compiled CLI and four engine files. This excludes the application, build helper and test code.
- The private npm package contained 13 files. Installing the tarball in an independent directory produced a matching plan. Init and doctor worked from the installed binary.
- Seven cafe domain tests passed. All ten API routes passed on the isolated PostgreSQL store. Chromium verified the same paid receipt across restart and fresh login at all three widths. Six synthetic screenshots are saved locally under artifacts/cafe.

First local baseline on Node 24.13.0 with PostgreSQL 16. Latencies are milliseconds. Throughput is median requests per second across five rounds.

| Workload | Samples | Median | p95 | p99 | Throughput |
| --- | ---: | ---: | ---: | ---: | ---: |
| Plan in a loaded engine | 30 | 14.70 | 52.09 | 55.02 | — |
| Fresh CLI process | 15 | 56.74 | 71.26 | 71.26 | — |
| Authenticated menu reads | 3,000 | 1.82 | 3.72 | 6.58 | 2,975.45 |
| Sequential cart edits | 500 | 4.56 | 8.27 | 9.99 | 185.39 |

One direct restart took 230.32 ms, including the readiness polling interval. The receipt matched after restart. There is no prior Earvin result to compare and no deployed proxy in this measurement. Keep this dated table as the reference when the local runner is ready.
