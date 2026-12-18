<!-- Use this guide to read a private edge snapshot, especially when one hostname fails. It lists the paths a quick check skips and when Earvin withholds the serving digest. -->

# Which site needs attention?

Someone can order lunch at Goat Cafe, but their task list won’t load. Both sites use the same server. Before you restart anything, check whether the problem follows the hostname, the certificate or the application.

For a record of symptoms and recoveries between visits, see [incident history](phase-14.md). Status itself is read-only.

## Take a private snapshot

Run these commands as the owner of the [HTTPS listener](phase-12.md). Set `EDGE` to the private directory you supplied to `domain init` or `domain init-many`.

```sh
earvin domain status "$EDGE"
earvin domain status "$EDGE" todos.earvin.test
```

The first command returns JSON for the whole inventory. The second selects one hostname on a shared edge. A single-site directory takes no hostname. Results stay in inventory order, with up to four sites checked at once. Exit code 0 means every selected site passed. Exit code 1 means a site needs attention or the command itself failed. Check stdout for a complete report and stderr for invocation errors.

### Choose the right check

If someone says the task list won’t load, use the default full check. It opens each listed page and follows the versioned links to JavaScript and CSS. It checks that a signed-out customer cannot read protected data and that private paths stay hidden.

For a quick answer to “Is the homepage still pointing at the release I just deployed?” run either command below.

```sh
earvin domain status "$EDGE" --quick
earvin domain status "$EDGE" todos.earvin.test --quick
```

The shorter check still looks up DNS records, checks the live certificate, compares the saved configuration and reads the private proxy’s release and generation before and after visiting `/`. It verifies that the homepage links to both assets for the expected release. It skips downloading them, opening other pages and testing access rules. A broken orders page can coexist with a passing quick check. Always run full status after a switch or rollback and whenever a user reports a problem.

JSON includes a top-level `mode` of `full` or `quick`. The site’s `routes` field says `verified` after a complete walk and `homepage` after a successful sample. Both modes can return `failed` or `unchecked`. When automating a release decision, require `mode` to be `full` as well as `ok` to be true.

### Save a private copy

To read the results in a browser, save a snapshot in a private directory.

```sh
umask 077
folder=$(mktemp -d)
earvin domain status "$EDGE" --html > "$folder/health.html"
earvin domain status "$EDGE" --quick --html > "$folder/quick.html"
```

Open `health.html` even when the command exits with 1 if it produced a report. Expand a release to see the full archive digest and generation. The snapshot contains hostnames and deployment identifiers. Keep it outside your web root. Opening it makes no network requests. Take a new snapshot to see changes.

## Read a card

| Check | What it establishes | If it needs attention |
| --- | --- | --- |
| DNS | The ownership TXT value and both address sets match the inventory. | Check the names and values from `domain records` with your DNS provider. A missing proof can block renewal while the site still serves customers. |
| TLS | A fresh connection to the local listener presents a trusted certificate for this hostname. | Inspect the listener, chain and expiry. “Due” means the certificate is within the last third of its lifetime or 30 days of expiry, whichever window is shorter. Check the renewal timer. |
| App | The private proxy returns readiness, the expected origin, a valid route contract, a digest and a generation. | Use the [release report](phase-10.md) to check the service and database. An unstable result means the observations did not agree or the second check failed. |
| Config | The saved host section matches the observed certificate, private port and complete route list. | Check for a changed route or a pending refresh. Review the release before running `domain renew`. Hand edits can also cause a mismatch. |
| Routes (full) | Local HTTPS serves the expected pages and versioned assets, rejects signed-out requests to guarded routes and hides private paths. | Run `domain probe` after checking DNS. Verify that the served HTML points to the intended archive. |

During a promotion, one request might reach the old worker and another the new one. Earvin reads the digest and generation before and after the HTTPS checks. If they disagree, the dashboard withholds the release. It also withholds it for a route failure or configuration mismatch. A failed DNS check or upcoming renewal can coexist with a confirmed local release.

### Boundaries

The HTTPS walk connects to loopback with the enrolled hostname for TLS and HTTP. It can still diagnose a local site when DNS is broken. It cannot prove that an external client can get through a firewall or that every DNS resolver has updated. Compare it with an external check from a network you control.

Each host gets its own short-lived HTTPS connection pool with a single active socket. Earvin checks the leaf fingerprint on each new connection against the independent certificate observation. It checks every page’s asset links, then reuses the result for identical paths within the same scan. No connection or response is shared across hosts or snapshots. The public `domain probe` command still uses fresh connections.

The walk has a ten-second budget for each site's HTTPS responses. The saved configuration check includes write routes, but the dashboard never performs checkout, edits a task, changes DNS, reloads NGINX or requests a certificate. It checks asset paths and media types. Signature verification belongs to release installation. This snapshot does not reauthenticate the running process or hash asset bodies.

## Rehearse the failure

Run `npm run acceptance:shared` after installing the [isolated test tools](phase-09.md). The test serves both complete apps on one IP, opens three carts and changes the board’s routes. Before the edge refresh, Todo shows a configuration mismatch. After the refresh, the cafe loses its TXT proof and still shows the active release. During a later Todo database outage only the cafe has a confirmed release. After rollback, compare both digests and generations with the first snapshot.

Look in `artifacts/https/status/` for the healthy, quick, DNS and outage snapshots and screenshots at 1440, 834 and 390 pixels. The test opens the files offline, expands the archive details and checks that no external resources load.

## Original Phase 13 measurements

See the [dashboard performance report](phase-13-performance.md) for the revised tests, current benchmark commands and comparison against these results.

### Verification on December 17, 2026

All 104 tests passed with zero skips. Line, branch and function coverage each reached 100% for the compiled Earvin engine and CLI. The apps are verified separately. The full cafe passed 31 deployment checks. The standalone Todo and cafe HTTPS runs passed eight and seven checks respectively. All ten shared-host checks and eight independent installation checks passed. Summaries are under `artifacts/phase-13/`.

The standalone Todo rehearsal exposed a stale socket when a synchronous renewal blocked the test client's event loop. The test now lets the client process socket closure while it awaits the renewal command. The edit is sent once. The test still requires HTTP 409 for a stale revision after rollback.

### Benchmark protocol

The original run used a trusted, built Phase 12 checkout for the paired plan benchmark. That command imports code from the checkout. Run each command separately on the same machine.

```sh
MAMBA_TYPECHECK=error node -r mambascript/register benchmarks/compare-plans.mamba "$REFERENCE"
npm run bench:shared
npm run bench:todos
npm run bench:https
npm run bench
```

| Same-commit plan | Phase 12 optimized | Phase 13 | Change in median time |
| --- | ---: | ---: | ---: |
| Goat Cafe, resident | 6.81 ms | 6.46 ms | −5.1% |
| Todo, resident | 7.17 ms | 7.06 ms | −1.5% |
| Goat Cafe, fresh CLI | 55.19 ms | 57.37 ms | +4.0% |
| Todo, fresh CLI | 56.71 ms | 58.73 ms | +3.6% |

The paired test alternated versions on each commit. All fingerprints matched. Each resident median covers 40 calls and each fresh process median covers 16 calls. The fresh commands both took about two milliseconds longer. The planner itself was unchanged. These samples do not establish a cause.

The shared benchmark times the two-site status check separately from the requests that load the menu and the task list. A final comparison alternates four groups per condition, with five rounds per group. Three clients make 100 paired reads each per round. In the observed condition a fourth client starts a two-site check alongside the three customers. Only customer completion time enters the throughput calculation. The operator's check must succeed before the next round starts. This measures a deliberate burst of checks, well above a typical manual refresh rate.

The first experiment made a customer wait for the check. It measured 1,742.97 pairs/s without a check and 1,174.02 with that wait. This design conflated customer work with operator latency. Its raw results are saved separately in `artifacts/phase-13/status-inline.json` and excluded from the independent comparison.

### Standalone runs

These results compare runs taken at different times on Node 24.13.0. The direct cafe control bypasses Earvin. It also improved considerably, so the absolute changes do not establish a dashboard speedup. For planning, the interleaved comparison above offers stronger evidence.

| Median | Phase 12 optimized | Phase 13 |
| --- | ---: | ---: |
| Resident plan | 19.27 ms | 7.45 ms |
| New CLI plan | 126.29 ms | 60.02 ms |
| Build twice and sign | 11,196.29 ms | 5,729.49 ms |
| Verify | 157.26 ms | 113.54 ms |
| Unpack | 228.01 ms | 140.03 ms |
| Local approval through drain | 309.64 ms | 250.47 ms |
| Local rollback through drain | 1,571.19 ms | 1,177.88 ms |
| Committed recovery | 112.16 ms | 76.82 ms |
| Warm remote preflight | 2.85 ms | 1.65 ms |
| Fresh remote preflight | 5.68 ms | 3.52 ms |
| Remote approval through drain | 390.43 ms | 254.19 ms |
| Remote rollback through drain | 1,694.22 ms | 1,190.97 ms |
| Direct cafe reads/s | 1,840.75 | 4,617.17 |
| Private NGINX menu reads/s | 1,682.62 | 3,954.36 |
| HTTPS menu reads/s | 1,934.61 | 3,729.79 |
| HTTPS Todo reads/s | 1,648.49 | 3,693.64 |
| HTTPS Todo edits/s | 134.13 | 206.41 |

These local rehearsals use disposable PostgreSQL databases, private DNS and a test certificate authority. All remote deployment measurements use loopback. They exclude internet latency.

### Cost of checking both sites

A two-site check took **73.61 ms** at the median in an existing process and **141.60 ms** through a fresh CLI. The corresponding p95 values were 91.43 and 157.12 ms. Each timing covers ten measured runs after warm-up. Turning a completed report into HTML took 1.79 microseconds at the median over 100 calls, excluding disk and browser time.

The shared-host run without dashboard traffic completed 1,691.12 verified pairs/s with a 3.65 ms p95. The saved Phase 12 run completed 675.01 pairs/s. In the separate interleaved test, throughput fell from **1,884.64 to 1,344.47 pairs/s** during frequent two-site inspections, a **28.7% decrease**. Each pair checks a 22-item menu and a 20-task board. The observer runs independently but shares the benchmark client process and test machine with the request generators. This measures the combined cost on that machine. It cannot isolate the server's share of the slowdown.

Use the dashboard on demand. It has no automatic polling. Before introducing a continuously updating view, separate inexpensive health checks from the full page and asset walk and measure the impact at realistic refresh intervals.

Raw results are in `artifacts/phase-13.json`, `artifacts/phase-13/plans.json` and the `*-phase-13.json` files under `artifacts/https/`.
