<!-- Trace the planner shortcut, per-host connection pools and Todo query changes. The paired results separate one busy board from six independent viewers. -->

# Planning and serving two applications

A plan answers a question about a particular checkout. A browser request asks for the current state of an application. The useful work to share is different in each case.

## What changed

**Planning.** On an ordinary checkout, Earvin reads the branch name from `.git/HEAD` and the commit ID from a loose branch file. This saves one Git process per plan, including the first plan in a fresh CLI. The shortcut requires regular files, an exact branch match and a complete lowercase SHA-1 or SHA-256 ID. Packed refs, nested branch names, subdirectory projects and linked worktrees go through Git.

Every plan still checks the index for staged changes and untracked files, compares working bytes and executable bits with the commit, and asks Git to resolve the final prefix, branch and commit. If that identity changes during the scan, planning stops. A resident engine may reuse one committed tree listing. It never reuses a clean verdict.

**HTTPS.** Each public hostname has its own NGINX upstream for its private listener. A worker can retain 16 idle connections per host for one second, with a maximum of 256 requests per connection in the original trial. The current limit is 1,000 at both proxies. Each proxy can read a short response into its first 16 KiB buffer. Active requests can use additional connections. The outer proxy sends the normalized route and original query string, replaces forwarding headers and keeps upstream retries off. An ambiguous checkout or task edit still requires the caller to check the result. After upgrading, refresh each host to install the new configuration. The first refresh can reload NGINX even when the certificate is current.

**Todo.** Two tabs can ask for the same board together. An application groups list requests for a verified viewer until the next event-loop turn, then removes that group before it starts SQL. A request arriving after a completed edit always starts or joins a later group. A failed query leaves no entry to poison later reads. Each caller receives independent objects. Distinct viewers and application instances never join the same group.

Wardell selects the task ID, title, completion flag and revision in descending creation time and task ID order. It can reuse up to 16 prepared statements per PostgreSQL connection. After an add or edit, the app can use the Wardell model it just saved for the next edit of that task. The application keeps at most 64 models and clears the set every 30 seconds while in use. A matching hint saves a SELECT. Two tabs can now submit edits from the same snapshot. If one wins, the other receives a conflict without evicting the newer snapshot. PostgreSQL still checks the internal ID, revision, owner, public task ID, previous title and completion flag in the UPDATE. A stale hint yields a conflict. The ordinary path still fetches the model if the hint is absent or the viewer or revision differs. A delete uses the ID of the row it just claimed inside the transaction. There is no change to the Goat Cafe application or to its database.

## Reproduce the comparison

Use the [isolated rehearsal prerequisites](phase-09.md) and a trusted, built checkout of Earvin from before this change. The comparison runs code from that checkout and builds its Todo app. Install dependencies and build both copies first. Give `EARVIN_REFERENCE` only to the commands that need it. Run each command after the previous one finishes.

```sh
npm run coverage
npm run test:install
npm run acceptance
npm run acceptance:todos
npm run acceptance:shared

reference=/path/to/trusted/previous/earvin
MAMBA_TYPECHECK=error node -r mambascript/register benchmarks/compare-plans.mamba "$reference"
EARVIN_REFERENCE="$reference" npm run bench:todos
EARVIN_REFERENCE="$reference" npm run bench:https
npm run bench:shared
npm run bench
```

Each planner uses the same disposable commit for a given app. The comparison alternates the order and rejects any fingerprint difference. Each version contributes 40 resident measurements and 16 fresh CLI measurements per app.

For HTTPS, the harness keeps the certificate, hostname, database and viewer credentials constant. It restarts and probes the public listener on both sides of the comparison. The cafe uses one signed application process. Todo uses two independently signed releases against the same disposable database. Each side gets a warm-up group, then four measured groups of five rounds. The starting version alternates by pair. Each read round has six workers with 100 requests each. A single worker issues 100 consecutive edits and checks every returned revision.

The busy-board workload uses one viewer with 20 tasks. The independent workload gives each of six workers a separate signed viewer with 20 tasks and checks the returned IDs against that viewer's board. Compare each workload to its own reference. The database holds more rows during the independent test.

Raw paired plans live under `artifacts/phase-12-optimized/plans.json`. The files `menu-paired-phase-12.json`, `todos-paired-phase-12.json` and `viewers-paired-phase-12.json` live in `artifacts/https/`. Use the [original Phase 12 measurements](phase-12.md) for historical context. Local timings include contention on the test machine.

## Results on Node 24.13.0

All 101 tests passed with zero skipped. The compiled Earvin CLI and engine reached 100% line, branch and function coverage. The example applications have separate acceptance checks. All 31 cafe deployment checks and seven installed-package checks passed. The shared rehearsal exercised separate domains, certificate renewal with one missing TXT proof, open carts, rollback and a Todo database outage.

### Same-commit plans

| App and process | Original median | Updated median | Change | Original p95 | Updated p95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cafe, resident | 15.48 ms | 12.82 ms | −17.2% | 20.66 ms | 16.09 ms |
| Todo, resident | 19.88 ms | 14.14 ms | −28.9% | 32.95 ms | 20.76 ms |
| Cafe, new CLI | 137.50 ms | 125.21 ms | −8.9% | 166.33 ms | 183.82 ms |
| Todo, new CLI | 110.13 ms | 105.69 ms | −4.0% | 171.32 ms | 153.51 ms |

All four medians improved. The slowest cafe CLI invocation took longer. With 16 observations the nearest-rank CLI p95 is the maximum, so one delayed process can move it. The resident planner still has to read and hash every tracked file on every call.

### HTTPS menu

The original listener served 1,434.28 verified menu reads/s in the paired comparison. The new listener served 1,837.65/s, up 28.1%. It won three of four paired groups. The single-site run measured 1,934.61/s over HTTPS and 1,897.64/s on loopback. Both were slower than the saved Phase 12 results of 2,182.53/s and 2,569.26/s. The loopback measurement bypasses the changed listener.

### Todo experiment

With the listener and list changes alone, throughput rose from 1,939.23 to 2,156.34 reads/s for one busy board and from 2,026.14 to 2,324.37 reads/s for six viewers. The edit median fell from 126.34 to 123.10/s. Two paired groups favored each version. This prompted a second comparison after removing the redundant lookup on follow-up edits. The first Todo reports are preserved under `artifacts/phase-12-optimized/`.

### Final paired Todo results

| Workload | Original per second | Updated per second | Change |
| --- | ---: | ---: | ---: |
| One board, six readers | 1,744.31 | 2,103.15 | +20.6% |
| Six independent viewers | 1,668.75 | 2,064.47 | +23.7% |
| Successive edits of one task | 113.80 | 133.11 | +17.0% |

Each workload improved in all four pairs of groups. The write benchmark repeatedly toggles a single task, which favors reuse. Different workers, longer pauses and a wider mix of tasks can require the ordinary lookup. The paired comparison measures the combined changes to the app and HTTPS path. It cannot isolate the effect of each change.

The final HTTPS rehearsal checked simultaneous reads for separate owners before and immediately after an edit. Two edits to one revision produced one success and one conflict. After promotion, the new release saved another edit. Rolling back kept that edit and returned a conflict to the older client. All three browser sizes completed the full task workflow through a database restart. The local test summaries are in `artifacts/phase-12-optimized/`.

### Historical comparison

These are standalone runs at different times. All latencies are medians. Throughput is higher when faster. The direct cafe bypasses Earvin, and its code did not change. The large shift in that control makes it hard to isolate a cause from these figures alone. Use the interleaved results above to judge the specific code changes.

| Workload | Original Phase 12 | Updated |
| --- | ---: | ---: |
| Resident cafe plan | 26.25 ms | 19.27 ms |
| Fresh cafe CLI plan | 102.54 ms | 126.29 ms |
| Build twice and sign | 7,864.89 ms | 11,196.29 ms |
| Verify | 102.89 ms | 157.26 ms |
| Unpack | 134.78 ms | 228.01 ms |
| Local approval through drain | 283.25 ms | 309.64 ms |
| Local rollback through drain | 1,284.42 ms | 1,571.19 ms |
| Committed recovery | 83.27 ms | 112.16 ms |
| Warm remote preflight | 1.78 ms | 2.85 ms |
| Fresh remote preflight | 3.86 ms | 5.68 ms |
| Remote approval through drain | 285.72 ms | 390.43 ms |
| Remote rollback through drain | 1,248.59 ms | 1,694.22 ms |
| Direct cafe reads/s | 4,895.93 | 1,840.75 |
| Private candidate reads/s | 2,070.24 | 1,928.10 |
| Two-worker cafe reads/s | 2,980.88 | 2,018.41 |
| Private NGINX cafe reads/s | 1,488.15 | 1,682.62 |
| Private NGINX cart edits/s | 121.20 | 125.63 |
| Public HTTPS menu reads/s | 2,182.53 | 1,934.61 |
| Todo HTTPS reads/s | 2,634.71 | 1,648.49 |
| Todo HTTPS edits/s | 202.45 | 134.13 |
| Shared edge, cafe only, reads/s | 767.71 | 1,169.81 |
| Shared edge, Todo only, reads/s | 880.77 | 1,258.21 |
| Shared edge, completed pairs/s | 782.33 | 675.01 |

The shared test uses three clients. Each waits for both verified responses before starting the next pair. Its p95 rose from 8.62 to 10.79 ms. A controlled repeat of the mixed workload on a quieter host would help establish whether the change is repeatable. Neither this test nor the paired tests estimate public internet capacity.
