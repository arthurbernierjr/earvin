<!-- Read a live report alongside a request trace to distinguish current service from an earlier activation. The offline cafe receipt illustrates how generations change across rollback. -->

# What is serving right now?

At lunch a customer pays $13.85. You change the price of a burger and then roll back the website. Another customer opens the menu. Which price should they see?

To answer that question, separate three facts. The **archive digest** identifies a signed build. The **generation** identifies one run of that build behind the proxy. The **database** holds the menu and the receipt. You can run the same archive three times, get three different generation IDs and still read the same order.

## Follow one request

Use the paired profile from [server enrollment](phase-08.md). Substitute the request ID you used during staging for `cafe-042`.

```sh
earvin remote "$PROFILE" report
earvin remote "$PROFILE" trace cafe-042
```

In the local traffic console type `report` or `trace cafe-042`. Both return JSON. The commands use the private control channel. Neither needs a customer login. They never start a worker, approve a release, edit the database or initiate reconciliation. An in-progress operation can make a report busy. Wait for that operation to finish.

Read the report in this order.

1. **health and serving** tell you whether Earvin could confirm one healthy generation at the time in `measuredAt`. Only `healthy` returns a serving digest. This is one observation from inside the host. Check the external HTTPS path separately with the [edge probe](phase-09.md).
2. **expected and generation** identify the coordinator's current slot and its run. Compare the full digest with your signed archive. A build awaiting approval appears in `staged`. While reconciling, neither slot is authoritative.
3. **live and ready** show independent probe results and elapsed milliseconds. Each uses a fresh connection to the private proxy with an 800 ms deadline and a 4 KiB response limit. Both must return HTTP 200 and a literal true for the requested field. Earvin checks the worker identity, digest and generation. A failed observation withholds the verdict. The supervisor stays in its original state.
4. **history** shows the last ten activations and 25 journal entries, newest first. A pruned archive can still appear in history with a null revision. Copy a transition's `request` into `trace`. Its `steps` run from oldest to newest within the most recent 32 entries for that request. If `truncated` is true, the first entry shown is partway through the operation. Use `releases` for the full journal.

| Health | What to check next |
| --- | --- |
| `idle` | No active slot. Read the retained list before deciding whether to resume. |
| `healthy` | Both observations matched. A rejected candidate can coexist with a healthy live release. |
| `unready` | Liveness passed. Check database and dependency availability, then repeat the report. |
| `unverified` | Liveness or identity could not be confirmed. Check the worker and proxy before authorizing changes. |
| `reconciling` | Review both slot identities and [interruption recovery](phase-07.md). Inspect any ambiguous order before retrying it. |

A trace ending in `active` confirms the historical decision for that request. A later rollback may have changed the listener. Look up the current release with a new report. Use opaque request IDs. They appear in operator history. Keep customer details and secrets out of those names. Treat reports as private operational records.

## Run the lunch experiment

Run `npm run acceptance` after the [local prerequisites](../README.md#run-the-independent-checks). Open `artifacts/nginx/receipt.html` or its PNG preview. Expand the IDs to compare the actual signed archives, Git commits and generations. The fixture exports only selected identifiers and the assertions verified by the rehearsal. The HTML records the completed test and does not contact the running app.

```text
Code         r042 ──────► r044 ──────► r042 ──────► r042
                     update       rollback      restart
                    ╱
Private        r043 fails readiness and never receives customer traffic

Menu         $5.95 ───────────► $8.00 ──────────────────►
Paid order   $13.85 ────────────────────────────────────►
```

Try to disprove the result. Check that the first, third and fourth digests match. Compare their generation IDs. Verify that r043 has no activation. The app checks each paid receipt by its original ID and reads the saved line items from PostgreSQL. The new customer sees $8. The paid order still has two burgers at $5.95 and a taco at $1.95. This exercise shows why reverting application bytes cannot serve as a database recovery plan.

## Where another application fits

Phase 10 exposed three assumptions about Goat Cafe. [Phase 11](phase-11.md) moved the menu check and public paths into each application's signed routes, and the seed guard now follows Wardell's verified table registry. The release history and trace format stayed the same.

Wardell health endpoints, Kofu asset layout and PostgreSQL still belong to the first preset. A new runtime needs an adapter and an independent acceptance application. Keep platform release IDs separate from the application's own record versions. Any live external reading needs its own observation time and evidence.

## Rehearsal results · December 16, 2026

The engine and CLI suite passed 92 tests with zero skips and 100% line, branch and function coverage of the compiled engine and CLI. Goat Cafe passed seven application tests and 31 acceptance checks. These include three browser sizes, the ten-route API, failed candidate isolation, a checkout crossing a switch, rollback, restart and the offline receipt. The independent install used a 60-file package and exercised both new commands. The isolated HTTPS exercise confirmed renewal and the same restored target. The fixture emitted the existing NGINX startup warning about the absent default system error log. It runs with private configuration and logs on stderr.

Run `npm run bench:https` followed by `npm run bench` after the correctness checks. The first uses a separate network namespace. The second times reports and traces after each rollback, outside the switch timers. The local medians were **1.64 ms** per report and **0.12 ms** per trace. Over the paired HTTPS agent on loopback they were **2.52 ms** and **0.95 ms**. These five-trial samples exclude CLI startup and internet latency.

| Median | Phase 9 optimized | Phase 10 | Change |
| --- | ---: | ---: | ---: |
| Warm remote preflight | 1.85 ms | 1.58 ms | −14.6% |
| Fresh remote preflight | 3.03 ms | 2.96 ms | −2.3% |
| Local approval through drain | 230.70 ms | 264.17 ms | +14.5% |
| Remote approval through drain | 268.29 ms | 254.09 ms | −5.3% |
| Local rollback through drain | 1,152.68 ms | 1,145.50 ms | −0.6% |
| Remote rollback through drain | 1,135.55 ms | 1,135.52 ms | flat |
| Recovery after commit | 68.83 ms | 73.11 ms | +6.2% |
| Direct menu reads/s | 4,405 | 4,307 | −2.2% |
| Candidate menu reads/s | 4,171 | 4,821 | +15.6% |
| Two-worker menu reads/s | 3,497 | 4,226 | +20.8% |
| Two-worker cart edits/s | 208 | 189 | −9.2% |
| NGINX menu reads/s | 3,038 | 3,248 | +6.9% |
| NGINX cart edits/s | 188 | 196 | +4.6% |
| Isolated HTTPS menu reads/s | 3,302 | 3,713 | +12.4% |

Local approval ranged from 227.65–279.71 ms previously and 224.18–289.03 ms here. Recovery ranged from 68.75–73.22 ms previously and 72.52–81.79 ms here across three trials. These separate runs show changes worth tracking. They cannot isolate a cause. The application handlers did not change. Keep the raw files for a paired comparison before attributing gains or losses to the new commands.

The ignored evidence files are `artifacts/phase-10.json`, `artifacts/https/menu-phase-10.json` and the summaries in `artifacts/phase-10/`. The earlier measurements remain intact.
