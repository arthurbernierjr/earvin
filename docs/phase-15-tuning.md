<!-- Read the paired application and monitoring trials alongside the certificate handoff investigation. The worker descriptor race explains why an inconclusive observation needs another check. -->

# Before Phase 16 · Can customers tell when Earvin is checking their sites?

A customer might open Todo while someone else checks the cafe menu. Both should see the latest committed changes, even if the operator is renewing certificates or recording an incident. We tested those guarantees first and measured three different costs separately. The application prepares the response. The reverse proxy handles HTTPS. The monitor runs its own checks and commits a record to disk.

## What changed in the applications

**Todo.** A viewer who refreshes a board asks for the same fields with the same owner filter. One application can now keep 64 Wardell query plans, evicting the oldest at capacity. Every new batch still asks PostgreSQL for the latest tasks. Readers arriving after a query starts cannot join that query. The tests exercise multiple viewers, plan eviction, concurrent edits, stale revisions and reads immediately after a write.

**Goat Cafe.** The menu still reads dishes and categories on each batch. It can send the last JSON encoding again only when the ordered public fields of every dish and category match. This catches even a price change made outside the application that leaves the revision alone. The cafe retains at most one public menu of up to 256 dishes and 256 KiB of encoded data. The response headers and customer session are separate. A larger menu can still share an encoding within a single batch.

## How the comparison works

The reference is the saved Phase 15 build from before these edits. For each app we signed both versions independently and kept the same PostgreSQL database, login, hostname and certificate. Each listener change included a restart and public probe before timing. We warmed both versions, then alternated the order in four pairs. Each version contributed 20 timed rounds per workload. The figures below are nearest-rank medians of complete rounds. Repeated rounds on one workstation are correlated. Small differences need confirmation on the target server.

Six readers repeatedly request one 20-task board. A second test gives each reader a different board and checks ownership of every ID. A single writer toggles one task and checks each new revision. The six cafe clients verify the 22-dish response and the current burger price. The direct test bypasses the proxy and sends the same authenticated requests to two private workers.


| Operations per second | Phase 15 | Updated | Change |
| --- | ---: | ---: | ---: |
| Todo, one busy board | 5,049.56 | 5,678.10 | +12.4% |
| Todo, six independent viewers | 5,298.59 | 5,297.93 | −0.01% |
| Todo, serialized edits | 257.00 | 265.31 | +3.2% |
| Goat Cafe, HTTPS menu | 4,557.42 | 4,814.57 | +5.6% |
| Goat Cafe, direct menu | 6,289.26 | 6,920.40 | +10.0% |

The direct cafe worker improved in four of four adjacent pairs when comparing the five-round medians. HTTPS menu reads improved in three of four. Todo won two of four on the shared board, so the aggregate improvement there is less consistent. The six-viewer result is effectively unchanged. We did not change the write path.

## What happens when the second certificate arrives?

The first [Phase 15 rehearsal](phase-15-performance.md) lost the diagnostic after the issuer produced both certificates. We cannot identify that original cause from the retained result. We can reproduce a handoff problem in tests by making the listener disappear from an observation during a reload.

Earvin now waits up to 1.5 seconds to match the existing HTTPS socket with the master's descriptor table and find a worker before changing the configuration. After reload, a transient process lookup failure prompts another observation within the five-second handoff window. A failed lookup cannot confirm retirement. Earvin still requires a trusted TLS connection for the requested hostname with the exact expected fingerprint. A permanent observation error or failed handshake restores the old configuration. The tests check both paths. The poll never requests an extra certificate.

When a multi-host sweep fails, read the host and step in the result. An error at DNS proof calls for a record check. A listener discovery failure calls for a check of the local NGINX master and workers. A raw subprocess error can contain private details, so the sweep reports fixed stage names. See the [shared edge guide](phase-12.md) before retrying one host.

The full shared rehearsal performs three consecutive renewal sweeps across two hosts. Only the renewal decision uses a future clock. Each of the six new fingerprints must differ from the previous leaves and match a real handshake. We also exercise loss of one site's DNS proof while the other renews. All of this runs with an isolated issuer, test hostnames and a private network namespace. Public DNS and public certificate providers were outside the drill.


During this work a deployment benchmark actually stopped with `EACCES` on the retiring worker's descriptor during ordinary promotion. That is direct evidence of a race in the shared listener check. It does not establish the cause of the earlier certificate incident. The final fix lives in the shared NGINX check, so both promotion and renewal wait on ambiguous descriptor reads. We simulate transient refusal, permanent refusal through the deadline and an unrelated I/O error. Promotion must also observe the expected release and generation.

## Monitoring without changing the checks

The CLI defers loading the manifest parser until it needs source code. Monitoring checks membership with a host set and prepares one upsert for the inventory. An existing host keeps its primary key. A repeated incident still updates the observation and consecutive count. SQLite still uses a transaction covering the inventory and full synchronization. The first observation, a stale sample, a pending incident, and the periodic full scan still require detailed verification.

We discarded an experiment that kept a persistent rollback journal. It took 44.89 ms for a median in-process monitor check against 35.45 ms for its paired reference. That version reduced fresh-process latency but added enough time to the resident path to warrant a second comparison with the normal journal lifecycle. Its measurements are preserved separately in `artifacts/phase-15-tuned/status-persist-experiment.json`.

For the final comparison we used the same two live applications for both monitors and gave each version its own copy of the incident database. Each of 32 cycles rotates or reverses the order of eight conditions. Three customers each complete 100 verified pairs per condition. Every pair includes the 22-item menu and a 20-task list. We validate both sites after each monitor check and require zero new transitions. The timing excludes waiting for a slower operator command after the customers finish. This stress test runs the checks much more often than the service timer.


| Median per check | Reference | Updated |
| --- | ---: | ---: |
| Monitor command in a fresh process | 101.43 ms | 95.82 ms |
| In-process monitor | 36.89 ms | 37.22 ms |
| Full dashboard CLI | 72.68 ms | 66.69 ms |
| Full dashboard in process | 11.07 ms | 14.34 ms |

| Customer workload | Reference pairs/s | Updated pairs/s |
| --- | ---: | ---: |
| Idle | 2,149.40 | 2,149.40 |
| Separate monitor command | 1,980.63 | 1,930.12 |
| In-process monitor | 1,692.91 | 1,619.56 |
| Full dashboard | 2,099.86 | 2,124.14 |

**The command finishes sooner, but customer throughput remains an open issue.** The new command took 5.5% less time without load. Under load it served 10.2% fewer customer pairs than idle. The reference cost 7.9%. The new command beat the reference in 14 of 32 cycles and trailed it by 2.6% overall. In-process monitoring trailed by 4.3% and won only nine cycles. The full dashboard in process also took longer, even though its command got faster. The live applications, scheduler and storage share this machine. These comparisons do not identify the contribution of any single resource.

Run the monitor in its own process as the provided service does. A synchronous database commit pauses the caller's event loop. Before changing journal policy again, isolate the time spent waiting for storage from CPU contention and record customer latency at the actual timer interval. Do not infer a production overhead percentage from this stress run.


## Deployment and recovery controls

Planning used identical Git commits in both versions. Goat Cafe resident planning moved from 5.87 to 5.91 ms and the CLI from 52.08 to 51.28 ms. Todo moved from 5.43 to 5.51 ms and from 51.91 to 53.00 ms respectively.

The remaining comparisons use the [saved Phase 15 run](phase-15-performance.md) recorded at a different time. They flag changes worth watching without isolating a code change as the cause. The second deployment run completed after the shared worker fix.

| Median in milliseconds | Saved | Updated |
| --- | ---: | ---: |
| Build twice and sign | 5,434.14 | 5,423.51 |
| Local approval through drain | 240.85 | 275.78 |
| Local rollback through drain | 1,125.82 | 1,180.83 |
| Recovery after committed switch | 75.34 | 68.74 |
| Remote loopback preflight, warm | 1.24 | 1.25 |
| Remote loopback preflight, fresh | 2.71 | 2.86 |
| Remote loopback approval through drain | 235.21 | 233.63 |
| Remote loopback rollback through drain | 1,131.87 | 1,185.72 |
| Goat Cafe verified restore | 1,393.88 | 1,262.49 |
| Todo verified restore | 1,256.43 | 1,156.86 |

Local approval was 14.5% slower. Both rollback medians increased by about 5%. A follow-up comparison should interleave the builds and time worker retirement separately from the rest of promotion. These results concern a local test environment. The restore drill uses small synthetic databases and excludes provisioning and traffic approval.

## Reproduce the checks

The [repository guide](../README.md) lists the prerequisites. Use Node 24 on Linux and a trusted, built copy of the original Phase 15 tree including its application fixtures, dependencies and test helpers. The benchmark executes the referenced code. Set `EARVIN_REFERENCE` to that checkout's absolute path.

```sh
npm run coverage
npm run test:install
npm run acceptance
npm run bench:todos
npm run bench:https
npm run bench:shared
node -r mambascript/register benchmarks/compare-plans.mamba "$EARVIN_REFERENCE"
npm run bench
npm run bench:recovery
```

The final suite passed 116 tests without skips and measured 100% line, branch and function coverage across the compiled Earvin CLI and engine. The application fixtures and test harness are outside that denominator. Ten clean installation checks, 31 local acceptance checks and 28 HTTPS checks passed. One earlier standalone HTTPS process exited with status 143 after its final assertion. The subsequent cafe benchmark completed the same seven checks and exited successfully. Across three shared rehearsals we verified 18 forced rotations, six on the final shared worker implementation.

Local evidence lives in `artifacts/phase-15-tuned/`, `artifacts/phase-15-tuned.json` and `artifacts/https/*-phase-15-tuned.json`. The four application comparisons have `paired` in the filename. The other reports describe single-version workloads or the shared dashboard comparison. Keep the original Phase 15 measurements for historical context.
