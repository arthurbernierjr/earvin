<!-- For a coordinator crash on a running host, match the SQLite journal to the live proxy generation. The timing study explains why archive bytes moved out of checkpoint rows. -->

# Phase 7 · Did my order go through?

A customer orders three cupcakes. Just as the kitchen closes the order, the deployment console disappears. When you reconnect, the menu is already coming from the new version. Should you send the checkout again?

Look up the original order first. The deployment journal can tell you which release took traffic. Only the cafe can tell you whether it marked that order paid. Earvin never submits the checkout a second time.

## What stays alive

```text
          Coordinator exits unexpectedly
                        ×
Browser ────────────► NGINX ─────► r044 handles new requests ───┐
                        └────────► r042 finishes checkout ──────┤
                                                               ▼
Restarted Earvin                                      One PostgreSQL store
   ├── reads the private SQLite journal                One paid cart ID
   ├── checks process identities and the live response
   └── waits for old connections before retiring r042
```

This requires a private, persistent `--store`. Use one directory and one port per environment. The first console holds an exclusive SQLite lock, so a second console cannot make another promotion against that store. In-memory sessions have no recovery record. Treat each private store as trusted operator data. Keep it on a local filesystem under the account that created it.

## Upgrade an existing store

For a planned upgrade, stop the old console cleanly. Back up the private store directory as a unit while it is closed. Leave enough free disk space for the archive copies and SQLite journal during migration. The first open moves the old inline archives into a table keyed by digest. Earvin preserves the activation order, outstanding reload evidence and request journal in one schema transaction. If that transaction fails, the original tables stay intact.

After an unexpected interruption, leave the entire directory in place. SQLite may have committed data in a `-wal` file alongside `releases.sqlite`. Copying only the main file can lose the last decisions. Use the same host and operator account to reconnect. Keep using the upgraded CLI once the catalog changes. An application rollback selects earlier cafe code and leaves Earvin's catalog format alone.

## Make a deployment safe to repeat

Open the [traffic console](../README.md#switch-the-cafe-while-customers-are-ordering). Choose a new request ID before sending a release. Keep that ID if the reply disappears. Replace the two digest placeholders below with the reviewed values from your build.

```json
{"requestId":"cafe-lunch-044","archive":"./r044.earvin","fingerprint":"PLAN_SHA256","digest":"ARCHIVE_SHA256"}
```

Check the `ready` reply and compare both digests. Then type the approval with the same ID.

```text
approve ARCHIVE_SHA256 cafe-lunch-044
status
releases
```

An ID accepts 1–80 letters, digits, underscores or hyphens. If omitted, Earvin assigns a UUID. An identical ID and archive digest return the recorded phase. A different digest with that ID is a conflict. An old success can still say `active` after a later rollback. Read `status` to find out what serves **now**. Start a fresh attempt with a new ID after an interruption or rejection. Rollback and resume each require a fresh review and one-use confirmation token.

## Restart after a hard stop

**First find out who still owns the store.** A lost management connection can leave the cafe serving normally. Check the tunnel, agent and receiver before restarting anything. Never open a second traffic console against a running receiver's store.

On a managed host, if the receiver is down, have the host operator verify the original store is mounted and start the configured receiver. Check that the agent is running, then run `earvin remote "$PROFILE" status` with your paired profile. Use the same prefix for the other remote commands below.

If you lost a **foreground console**, reopen it on the same host and account with the same port, private store, trusted public key, current version inventory and application environment. Keep the temporary directory and its contents available. Do not initialize or seed the database again.

```sh
dist/cli/earvin.js traffic --public-key "$PUBLIC" --port 18080 --store "$HOME/.earvin/goat-cafe" --bindings "$VERSIONS"
```

Earvin attempts recovery before it prints the first status. It checks the detached processes against the Linux boot ID, session leader, owner and start time. A fresh request to the proxy must return a healthy response and the expected digest **and generation**. A generation identifies a specific switch, even when a rollback uses the same archive as an earlier launch.

| Last durable evidence | What happens on reconnect |
| --- | --- |
| Transfer, extraction, readiness or approval before reload intent | Verify the prior cafe if present. Discard the incomplete attempt and record `interrupted`. No prior cafe means `idle`. |
| Reload intent or signal and a matching new generation | Recheck signed bytes and binding versions. Wait for the previously recorded NGINX workers to leave, check again, then commit the activation. |
| Committed activation with a matching new generation | Recheck the signed release and finish retiring the old process. The event and checkpoint share a transaction, so recovery cannot append a second activation. |
| Conflicting generation, missing required process or failed readiness check | Remain `reconciling`. Earvin blocks deployment changes and preserves the saved slot identities. |
| Intentional shutdown | The console ends service and clears live handles. Use `resume` and review the proposed release to start again. |

### Which recovery path applies?

Read `status`, `report` and `releases`. Keep the console open while you investigate. **EOF, Ctrl+C, SIGTERM and the local `stop` command end service.** If you know the deployment ID, use `trace REQUEST_ID` to see how far that attempt got.

1. **Is the state `active`?** Check that `report` says `healthy` and that `serving` matches the expected full digest. Verify a read through the customer address and look up the original order. If a probe fails, check PostgreSQL and the listener, then read `status` again.
2. **Is the state `idle`?** Go to [Start from idle](#start-from-idle). A clean receiver shutdown can leave this state after a reboot even when every service unit has started.
3. **Is the state `reconciling`?** Compare `status.observed` and `status.generation` with the journal. A missing observation can mean a failed readiness check. Restore any unavailable dependencies, then run `reconcile` and read the returned state. A successful management request can still say `reconciling`. During reconciliation `report` skips its probes, so an empty `serving` field alone tells you nothing about live traffic.
   - **The old generation still answers after reload intent, or ownership is unclear.** Pause changes. Check the listener owner, worker identities, logs and outstanding orders with the host operator. The signal may have gone out. Never force a second approval or kill a process based on its PID alone. If the discrepancy persists, arrange a controlled outage before continuing below.
   - **The host rebooted unexpectedly or the proxy and application processes are gone.** The saved identities cannot bring those processes back. A reboot changes the Linux boot ID. Repeating `reconcile` against a stale active snapshot cannot start a replacement. Follow the controlled shutdown steps below.

### Clear stale process records during a controlled outage

1. Keep new traffic off the affected host. Confirm that no unknown process owns the port. Save the report, journal, relevant logs and order IDs privately. If you need the pending bytes for investigation, preserve a consistent snapshot of the entire store including its WAL before proceeding. A clean stop clears the coordinator snapshot and deletes archives outside the retained list. A candidate may have served requests before its activation was recorded.
2. For a reopened local console, enter `stop` and wait for it to exit. For the supplied systemd units, have the host operator run `sudo systemctl stop earvin-receiver.service` and check the service log for a clean exit. There is no remote `stop`. Restarting only the agent leaves the receiver's snapshot in place.
3. Reopen the same console or run `sudo systemctl start earvin-receiver.service` and check `status`. Expect `idle`. If the store will not open, shutdown failed or reconciliation remains stuck, preserve the store and investigate with the host operator. Do not edit SQLite, remove the WAL or switch to an empty store to bypass the check.

### Start from idle

Read `releases` and verify the application and site. If a release is retained, run `resume`. Compare the proposed digest with the last committed activation. An interrupted switch can leave a newer digest in the journal. Check that the proposed code can use the current database and bindings before entering `confirm TOKEN` with the fresh `approval` value. Confirmation starts a private candidate and checks readiness. It leaves application data in place.

If you expected retained releases and the list is empty, investigate the store path and backups first. If the first deployment never committed, there is nothing to resume. A reboot that removed the saved NGINX temporary directory can still leave this first attempt `idle`. In that case, cleanly stop and reopen the coordinator as above to allocate a new directory. Verify the original signed archive, stage it with a new request ID and approve the exact digest.

Before reopening traffic, require `active`, a healthy `report` with the reviewed digest and a successful read through the intended route. Check any uncertain checkout against its original order ID.

## How to verify the behavior

Run `npm run coverage` for the process interruption trials. The harness builds two complete signed cafes and uses a disposable database. The harness kills real coordinators during a local transfer, just before extraction, at the switch and reload checkpoints, after a rollback commits and while an old connection drains. A separate crash after replacing the NGINX configuration but before sending the signal leaves the old generation serving and the candidate reserved. Read `artifacts/interruption/timeline.json` for the successful recovery sequence. Earlier cancelled attempts are visible in the journal. The timeline records four successful changes before the final checkpoint and process-loss exercises.

The drain trial holds one real HTTP checkout for 6.8 seconds. The response must come from r042 with the original cart ID and $2.85 total. The same customer's history on r044 must contain that order and the earlier $29.75 order exactly once each. The cafe simulates payment. A real payment provider would need its own transaction reconciliation.

Run `npm run test:install` for an independent packaged CLI restart and `npm run acceptance` for the browser, API, shared state and rollback checks. Run `npm run bench` last. Its recovery measurement starts when the new controller opens the store and ends at confirmed service after a committed resume. The application is already running during that measurement.

For the full-process-loss exercise the test stops the workers and proxy but deliberately keeps the saved active record. It checks that the first reopening blocks changes. A controlled stop clears the stale record. The next session opens idle, proposes the last committed digest and leaves the port silent until confirmation. The original token then retrieves two orders. This simulates what the next coordinator can see after a loss of processes.

The tests run on a single Linux boot. They do not exercise a full host reboot. Automatic reconciliation cannot recreate missing processes, resume a network download or guarantee that an arbitrarily long request will finish. A crash between first proxy spawn and recording its process identity can require manual inspection. Never assume an unknown PID belongs to Earvin.

## Local verification · December 16, 2026

On Linux with Node 24.13.0, all 71 Earvin tests passed without skips. Node measured 100% lines, branches and functions across the 20 compiled engine and CLI modules. The measurement excludes dependencies, fixtures and test harnesses. A separate 43-file tarball installed outside the checkout, resumed service, survived SIGKILL and recognized a repeated request after deletion of the incoming archive.

The full cafe passed its seven application tests and all ten API routes. Chromium exercised the desktop, tablet and phone layouts at 1440, 834 and 390 pixels. The rejected r043 never took traffic. After promotion to r044 and rollback to r042, the original $13.85 receipt and the new $8 burger price survived a service and database restart. Simultaneous checkouts on separate workers returned one success and one conflict.

The ignored directory `artifacts/interruption/` holds the source checksums, coverage and installation results, cafe acceptance log, signed build identities in `switch.json` and interruption journal in `timeline.json`. Compare `artifacts/nginx/390-rollback.png` and `artifacts/nginx/390-history.png` to see the same phone receipt before and after the restart.

### Original Phase 7 timings

Each run used six concurrent readers for 3,000 menu requests and one writer for 500 cart edits. The comparison uses the saved Phase 6 result and one Phase 7 run on the local host.

| Measurement | Phase 6 | Phase 7 |
| --- | ---: | ---: |
| Direct menu reads per second | 2,956 | 2,732 |
| Direct cart edits per second | 201 | 187 |
| Proxied menu reads per second | 2,572 | 2,336 |
| Proxied menu p95 | 5.36 ms | 4.34 ms |
| Proxied cart edits per second | 211 | 196 |
| Proxied edit p95 | 8.66 ms | 8.80 ms |
| Staged approval through drain | 225 ms | 1,102 ms |
| Rollback preview | 90 ms | 106 ms |
| Rollback confirmation through drain | 1,242 ms | 2,271 ms |
| Recovery after a committed resume | Unmeasured | 446 ms median |

Proxied throughput fell 9.2% for reads and 7.3% for edits. The direct control also fell 7.6% and 6.8%, respectively. This comparison alone cannot attribute that change to Earvin. Staged approval through drain was 4.9 times as long. Rollback confirmation through drain took 83% longer. The new path writes durable checkpoints and saves the incoming archive. The storage change below addresses the cost of updating a small checkpoint alongside a large binary.

Each switch and rollback time represents a single operation. The three recovery samples include checking the archived release and live generation. They exclude starting the CLI and the time before an operator restarts it. None of these elapsed times measures downtime. See `artifacts/phase-07.json` for the other workloads.

### Why a small checkpoint wrote megabytes

A status change from `switching` to `reload-intent` adds a generation and worker IDs. In the original catalog, that text shared a row with the signed archive. Resizing the text could force SQLite to rewrite the archive and journal its previous contents. A trace with Goat Cafe's 7,265,056-byte release showed about 22 MB of writes for a single such update.

The catalog now stores each archive once by SHA-256. During private startup the `booting` checkpoint commits the verified bytes while the worker loads its dependencies. Earvin writes the approval and switching decisions separately, before it signals NGINX. At that point the archive is available for recovery but invisible to the rollback menu. The subsequent activation transaction updates the menu, writes the event and retires expired archives. Discarding a candidate, rejecting it or recovering an interrupted attempt removes its unlisted copy without affecting earlier releases.

Rollback and resume reuse the retained archive. Earvin still checks the signature, digest, plan, binding versions and application readiness. Each durable checkpoint uses a full synchronous commit to SQLite's write-ahead log. SQLite checkpoints the log into the main file automatically at 4,096 pages and on clean close. A checkpoint can add latency, particularly for large archives.

The storage regression test uses a 4 MiB archive and counts process writes through Linux's `/proc/self/io` during a switch. It allows one archive plus 1 MiB for the promotion and less than 1 MiB for a resume. The count includes journal writes during those decisions. It excludes the later close and measures bytes submitted by the process, which can differ from physical disk writes.

### After separating archives and checkpoints

The optimized Phase 7 run saved `artifacts/phase-07-optimized.json` alongside the original results. The current `npm run bench` writes `artifacts/phase-16.json`. The first switch follows the same HTTP workload as the original benchmark. Four additional trials use fresh release stores and the same two signed builds without repeating that workload. Each trial checks the live target and activation history. The first three timing columns below are individual runs.

| Operation | Phase 6 | Original Phase 7 | Updated first run | Updated median of five |
| --- | ---: | ---: | ---: | ---: |
| Stage the incoming release | Unmeasured | Unmeasured | 939 ms | 944 ms |
| Approve through drain | 225 ms | 1,102 ms | 257 ms | 257 ms |
| Preview rollback | 90 ms | 106 ms | 102 ms | 86 ms |
| Confirm rollback through drain | 1,242 ms | 2,271 ms | 1,080 ms | 1,150 ms |

Compared with the original Phase 7 run, the first approval took 77% less time and rollback confirmation took 52% less. Approval ranged from 206 to 294 ms. Its median was 32 ms longer than the one Phase 6 measurement. Rollback confirmation ranged from 1,080 to 1,206 ms, including fresh qualification. Reconnecting after a committed resume took 103 ms at the median of three trials, down from 446 ms. These measurements include control work while the cafe can still serve customers.

NGINX handled 2,397 menu reads and 199 cart edits per second, up from 2,336 and 196 in the previous run. Both still trail the Phase 6 measurements. The direct control changed as well, so these runs cannot establish a persistent throughput change. The new proxied p95 latencies were 3.98 ms for reads and 7.82 ms for edits.

In an isolated trace, promotion and resume submitted 7.55 MB of writes across the measured decisions, down from 336.85 MB. This trace excludes database creation and closing the store. The corresponding write counts, checksums and test logs are under `artifacts/interruption/optimized/`. All 74 tests passed with zero skips and 100% line, branch and function coverage across the compiled CLI and engine. The separate packaged installation and full browser suite passed, including the delayed checkout, rollback and restart.
