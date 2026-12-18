<!-- Compare full and quick status under repeated two-site checks. The handshake counts explain how a full scan reuses connections while still checking each page’s asset links. -->

# Dashboard cost under load

## What customers experienced

In a repeated two-site check, the full dashboard reduced the throughput penalty from **27.1% to 7.5%**. The homepage sample cost **2.7%**. These are ratios of medians measured on the same pair of running applications on December 17, 2026.

| Concurrent workload | Verified menu and board pairs/s | Loss against idle |
| --- | ---: | ---: |
| No dashboard | 2,002.06 | — |
| Original full check | 1,458.87 | 27.1% |
| Optimized full check | 1,852.45 | 7.5% |
| Quick check | 1,947.48 | 2.7% |

Full verification delivered 27.0% more customer throughput than the original in this stress test and outperformed it in 18 of 20 cycles. Quick checks outperformed the original in all 20 cycles. The quick check covers less ground. Keep the full check for release verification.

| Time to inspect both sites | Original | Full today | Quick |
| --- | ---: | ---: | ---: |
| Resident median | 72.02 ms | 13.91 ms | 8.35 ms |
| Resident p95 | 83.49 ms | 20.72 ms | 13.84 ms |
| Fresh CLI median | 138.41 ms | 81.46 ms | 72.39 ms |
| Fresh CLI p95 | 149.14 ms | 94.35 ms | 77.57 ms |

The full check took 80.7% less time in an existing process and 41.1% less through the CLI. Rendering the completed full report took a median of 2.06 microseconds. With ten samples per mode, each reported p95 is the largest sample.

## What changed

A customer ordering lunch and a customer editing a task share one HTTPS listener. The [original dashboard](phase-13.md) made the listener negotiate TLS for every page, stylesheet, script and access check. Both apps have three pages, each of which links to the same two versioned assets. Drawing the HTML report takes only microseconds. The expensive part happens before the report exists.

| Work across both sites | Original | Full today | Quick |
| --- | ---: | ---: | ---: |
| Independent TLS certificate observations | 2 | 2 | 2 |
| Private proxy readiness and generation observations | 4 | 4 | 4 |
| HTTPS page requests | 6 | 6 | 2 |
| HTTPS asset downloads | 12 | 4 | 0 |
| Protected and private path checks | 22 | 22 | 0 |
| Expected TLS handshakes including the two observations | 42 | 4 | 4 |

The handshake counts assume the listener keeps each connection open. A replacement connection must pass hostname and chain verification and present the observed certificate. Earvin destroys the per-site agent on success and on failure. No user traffic passes through it. A new snapshot starts with no cached results.

Full status still visits every listed page. When it reads the orders page after the homepage, it checks that both asset links point at the same release. A mismatch fails the scan even though Earvin already fetched those files. The signed route contract requires `/` to be first.

Use `earvin domain status "$EDGE" --quick` when checking the homepage between deployments. For a concrete limitation, imagine the menu opens but the orders page returns 503. Quick can pass. Full must fail. The test suite forces that exact split. Only a full walk can return `routes: "verified"`. See [the operator guide](phase-13.md) for both formats and exit codes.

## How to repeat the comparison

Run the correctness checks first. The [private HTTPS rehearsal](phase-09.md) requires a local issuer and network namespace. Keep a trusted, built checkout of the original Phase 13 code at `REFERENCE`. Both comparison commands execute code from that checkout.

```sh
npm run coverage
npm run test:install
npm run acceptance:all

MAMBA_TYPECHECK=error node -r mambascript/register benchmarks/compare-plans.mamba "$REFERENCE"
EARVIN_REFERENCE="$REFERENCE" npm run bench:shared
npm run bench:todos
npm run bench:https
npm run bench
```

Use a shell variable for `REFERENCE` and scope `EARVIN_REFERENCE` to the shared command. Without that optional argument the shared test compares idle traffic, full status and quick status. The other HTTPS benchmarks have their own reference protocols for changes to listeners and app builds.

The shared benchmark uses one pair of running apps. Three clients each complete 100 pairs of authenticated reads per round. Every pair must return the expected 22 dishes and 20 tasks. One operator starts a two-site inspection at the beginning of each non-idle round. The customer timer stops independently, then the harness verifies both release identities before continuing. Every mode runs once per cycle across 20 measured cycles, with the four conditions rotating through all positions equally. Each condition covers 6,000 pairs.

The operator and customers share the load generator process and test machine. This measures combined contention during repeated checks. It cannot isolate CPU time on the server or predict the effect of an occasional manual refresh. No polling was added. All traffic stayed on the local machine.

The latency test runs without the customer workload. It alternates modes and records ten observations per mode after warm-up. CLI times include starting Node and reading JSON. Rendering measures 100 HTML conversions of an existing full report, excluding disk and browser work.

## Verification on December 17, 2026

The complete Earvin suite passed 105 tests with no skips. The compiled engine and CLI reached 100% line, branch and function coverage. A real loopback TLS server counted two connections for one full scan of the cafe and two new connections for the following quick scan. Its 17 full requests dropped to one in quick mode. Other cases covered a missing certificate, a changed fingerprint, a failed secondary page, a stale digest, connection cleanup after failure and changing generations.

Both complete applications ran against disposable PostgreSQL databases. The shared rehearsal passed 11 checks, including a lost TXT record, a new route, an unavailable Todo database, open carts and independent rollbacks. The standalone HTTPS runs passed eight Todo checks and seven cafe checks. Offline reports fit 390, 834 and 1440 pixel widths. The installed npm tarball passed eight checks. The cafe deployment suite passed 31 checks. The traffic-switch portion of one run received SIGTERM, so we reran that entire portion separately and confirmed the in-flight checkout completed once.

Local evidence lives under `artifacts/phase-13-optimized/`. The original built files are identified by `original.sha256`. The reverse patch `original-dashboard.patch` reconstructs the four older source files for a disposable copy of this version. The original benchmark JSON remains intact.

### Planning control

| Median on identical commits | Previous | Current |
| --- | ---: | ---: |
| Goat Cafe engine | 9.28 ms | 9.69 ms |
| Todo engine | 8.59 ms | 8.70 ms |
| Goat Cafe CLI | 55.76 ms | 54.96 ms |
| Todo CLI | 55.03 ms | 54.41 ms |

Both resident medians rose by less than half a millisecond. Both fresh CLI medians fell by less than one millisecond. The planner is unchanged and all fingerprints matched. Each engine median covers 40 calls and each CLI median covers 16 starts.

### Standalone traffic controls

These are separate runs with no concurrent status checks. Compare them with the saved Phase 13 measurements taken at a different time. The fall in shared throughput deserves tracking. These runs cannot tell us whether the dashboard caused any of the changes.

| Median per second | Saved Phase 13 | This run | Change |
| --- | ---: | ---: | ---: |
| Menu, private HTTP in the HTTPS rehearsal | 4,681.36 | 4,278.35 | −8.6% |
| Menu, HTTPS | 3,729.79 | 4,069.65 | +9.1% |
| Todo reads, HTTPS | 3,693.64 | 3,643.60 | −1.4% |
| Todo edits, HTTPS | 206.41 | 205.80 | −0.3% |
| Cafe alone on the shared listener | 2,283.53 | 2,572.86 | +12.7% |
| Todo alone on the shared listener | 2,720.20 | 3,157.34 | +16.1% |
| Simultaneous menu and board pairs | 1,691.12 | 1,584.76 | −6.3% |

The standalone shared run uses five rounds and measured a p95 of 3.67 ms per pair. The 2,002.06 pairs/s idle control at the top comes from a different set of 20 rounds interleaved with the three dashboard modes. Use that control to estimate dashboard overhead.

Raw observations are under `artifacts/https/` in `status-phase-13-optimized.json`, `shared-phase-13-optimized.json`, `menu-phase-13-optimized.json` and `todos-phase-13-optimized.json`. See `artifacts/phase-13-optimized/plans.json` for the alternating planning trials and `artifacts/phase-13-optimized.json` for the deployment benchmark.

### Deployment controls

Both runs used Node 24.13.0 and loopback networking. The biggest relative slowdown in this set was remote preflight. It added 2.08 ms warm and 2.42 ms fresh. The dashboard does not run during preflight. A paired run of that path would be needed to distinguish a lasting regression from machine or scheduling effects.

| Median | Saved Phase 13 | This run |
| --- | ---: | ---: |
| Resident plan | 7.45 ms | 7.96 ms |
| Fresh CLI plan | 60.02 ms | 62.18 ms |
| Build twice and sign | 5,729.49 ms | 5,663.50 ms |
| Verify | 113.54 ms | 107.40 ms |
| Unpack | 140.03 ms | 140.39 ms |
| Local approval through drain | 250.47 ms | 249.65 ms |
| Local rollback through drain | 1,177.88 ms | 1,162.85 ms |
| Committed recovery | 76.82 ms | 74.80 ms |
| Warm remote preflight | 1.65 ms | 3.73 ms |
| Fresh remote preflight | 3.52 ms | 5.94 ms |
| Remote approval through drain | 254.19 ms | 257.29 ms |
| Remote rollback through drain | 1,190.97 ms | 1,167.52 ms |
| Direct cafe reads/s | 4,617.17 | 4,237.84 |
| Private NGINX menu reads/s | 3,954.36 | 4,315.23 |
