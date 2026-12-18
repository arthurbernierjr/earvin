<!-- This benchmark times the incident journal writer inside and outside the customer process. Use the idle comparison to interpret contention during frequent healthy checks. -->

# Measuring the cost of incident history

The [monitor](phase-14.md) does two things beyond an ordinary dashboard check. It decides whether a full verification is due and commits the observation to private SQLite storage. The optional timer runs the CLI in a separate process. To measure the difference, the benchmark keeps the same Goat Cafe and Todo releases running throughout the comparison.

## Keep the writer in its own process

The separate monitor CLI completed **2,104.17 customer pairs/s** against **2,186.47** with no operator traffic, a **3.8% decrease** under repeated checks. Running the monitor directly in the load generator cost **27.3%** and finished below idle in all 24 cycles. The service uses the separate process. Keep synchronous journal writes out of web request handlers.

| Operator activity | Customer pairs/s | Change from idle |
| --- | ---: | ---: |
| Idle | 2,186.47 | — |
| Previous full | 2,002.28 | −8.4% |
| Current full | 2,046.84 | −6.4% |
| Quick | 2,241.83 | +2.5% |
| Monitor in the customer process | 1,589.51 | −27.3% |
| Monitor in a separate process | 2,104.17 | −3.8% |

The quick median exceeded idle, but quick beat idle in only 10 of 24 rounds. Treat that small difference as variation. The full check also traded places with the previous version, winning 11 of 24 rounds. The comparison supports process isolation for the writer. It gives no reason to expect monitoring to speed up either application.

### Two-site observation latency without customer traffic

| Mode | Median | p95 |
| --- | ---: | ---: |
| Previous full, resident | 11.37 ms | 17.45 ms |
| Current full, resident | 11.95 ms | 20.45 ms |
| Current quick, resident | 7.79 ms | 12.57 ms |
| Previous full CLI | 75.31 ms | 81.06 ms |
| Current full CLI | 73.04 ms | 82.52 ms |
| Current quick CLI | 66.76 ms | 74.45 ms |
| Monitor, resident | 42.90 ms | 47.55 ms |
| Monitor, separate CLI | 100.68 ms | 122.27 ms |

The full resident check rose 0.58 ms while its CLI fell 2.27 ms. The separate monitor CLI cost 33.92 ms more than quick status. A monitor run includes opening SQLite, acquiring a lock, updating the journal and committing. The measurements do not break those steps out individually. The full report took 2.27 microseconds to render at the median. With ten samples per mode, p95 for each check is its largest sample.

## Verification on December 17, 2026

All 110 tests passed without skips. Earvin’s compiled engine and CLI reached 100% line, branch and function coverage. The separate checks covered 31 Goat Cafe deployment scenarios, seven cafe HTTPS scenarios, eight Todo HTTPS scenarios, 12 shared-host scenarios and nine checks of a freshly installed npm package. Both monitor units passed static systemd verification. The units were not installed or enabled. The timer comparison launches the CLI directly.

Incident history preserved the two Todo incidents and one cafe incident across separate processes. The test also read one hostname while its sibling was unhealthy. Chromium opened the outage and recovery histories offline at 390, 834 and 1440 pixels. Local copies live in `artifacts/https/status/history-outage.html` and `artifacts/https/status/history.html`.

### Planning on identical commits

| Median | Optimized Phase 13 | Phase 14 |
| --- | ---: | ---: |
| Goat Cafe engine | 6.29 ms | 6.00 ms |
| Goat Cafe CLI | 51.00 ms | 53.30 ms |
| Todo engine | 5.57 ms | 5.69 ms |
| Todo CLI | 51.17 ms | 51.49 ms |

The fresh cafe CLI took 2.30 ms longer. The other three medians changed by at most 0.32 ms. All fingerprints matched across alternating runs, 40 resident calls and 16 CLI launches per version and app.

## Reproduce locally

Use Node 24 on Linux and the [isolated HTTPS tools](phase-09.md). All DNS, certificate and remote deployment tests run locally. No public records, production services or external alerts are needed. Run the commands individually. The shared benchmark needs a separate trusted, built copy of optimized Phase 13 for its previous-version column. Both comparison commands execute code from `REFERENCE`.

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

The local `artifacts/phase-14/` directory holds test summaries, the planning comparison, a reverse patch for the original control modules and the compiled control hashes. Use a disposable copy to apply the patch. The Phase 13 CLI and engine entry points never import the new monitor.

## Read the comparison

Three clients each request the authenticated cafe menu and Todo board together 100 times. Each pair must contain the expected 22 dishes and 20 tasks. An independent operator starts one check at the beginning of each non-idle round. Customer timing stops when the final customer finishes. The operator must finish successfully before the next round.

| Condition | What runs beside the customers |
| --- | --- |
| Idle | No operator check |
| Previous | Optimized Phase 13 full status |
| Full | Phase 14 full status |
| Quick | Phase 14 homepage sample without a journal write |
| Monitor | Routine sample and durable commit inside the load generator process |
| Timer | Same monitor command in a separate Node process, as launched by the service |

The benchmark rotates and reverses the order. With the previous version supplied, it runs 24 measured rounds per condition, or 7,200 verified pairs per condition. Reported rates are nearest-rank medians of whole rounds. Each dashboard result must identify both expected releases. A monitoring run must report two passing quick observations and no new transitions. The final journal must still contain exactly two cafe transitions and four Todo transitions from the preceding failure rehearsal.

The benchmark deliberately runs checks much more frequently than the optional timer. In-process monitoring shares the customer's JavaScript event loop, including synchronous SQLite work. The separate CLI has its own event loop and includes process startup. Both compete for the same machine. This experiment does not measure systemd scheduling, an external network or a production server. It measures routine monitoring after a healthy baseline. An open incident or a periodic verification requires a full check plus persistence.

The unloaded latency test takes ten samples per mode after warm-up. CLI times include launching Node and reading JSON. HTML rendering measures 100 conversions of an existing full status report. Deployment and standalone HTTPS results come from separate runs. Changes between those runs can reflect machine load as well as software differences.

## Evidence

The shared comparison writes `artifacts/https/status-phase-14.json` and `artifacts/https/shared-phase-14.json`. Separate HTTPS results are in `menu-phase-14.json` and `todos-phase-14.json` in the same directory. Deployment measurements are in `artifacts/phase-14.json`. The corresponding saved Phase 13 files end in `phase-13-optimized.json`.

## Separate application runs

These figures compare archived results from different times on the same machine. They describe the observed application rates with no dashboard traffic. Use the interleaved controls above to estimate monitor overhead.

| Median per second | Optimized Phase 13 | Phase 14 | Difference |
| --- | ---: | ---: | ---: |
| Cafe HTTP loopback | 4,278.35 | 4,768.19 | +11.4% |
| Cafe HTTPS menu | 4,069.65 | 4,178.74 | +2.7% |
| Todo HTTPS reads | 3,643.60 | 3,918.02 | +7.5% |
| Todo HTTPS edits | 205.80 | 220.94 | +7.4% |
| Cafe alone on the shared listener | 2,572.86 | 2,893.41 | +12.5% |
| Todo alone on the shared listener | 3,157.34 | 3,490.71 | +10.6% |
| Both apps together, pairs | 1,584.76 | 1,758.56 | +11.0% |

The five-round shared application run measured a 2.56 ms p95 for a pair. Its median is separate from the 24-round idle control used for the interleaved comparison.

## Deployment controls

Node 24.13.0 ran both suites. The largest relative increase here was remote enrollment, up 5.78 ms. Local approval took 11.55 ms longer and committed recovery took 3.21 ms longer. The preflight slowdown seen in the previous run did not repeat. The monitor was idle during these independent deployment measurements.

| Median | Optimized Phase 13 | Phase 14 |
| --- | ---: | ---: |
| Resident plan | 7.96 ms | 6.56 ms |
| Fresh CLI plan | 62.18 ms | 60.04 ms |
| Build twice and sign | 5,663.50 ms | 5,401.64 ms |
| Verify | 107.40 ms | 102.66 ms |
| Unpack | 140.39 ms | 132.64 ms |
| Local approval through drain | 249.65 ms | 261.20 ms |
| Local rollback through drain | 1,162.85 ms | 1,155.23 ms |
| Committed recovery | 74.80 ms | 78.01 ms |
| Remote enrollment | 34.80 ms | 40.58 ms |
| Warm remote preflight | 3.73 ms | 1.32 ms |
| Fresh remote preflight | 5.94 ms | 2.65 ms |
| Remote approval through drain | 257.29 ms | 258.19 ms |
| Remote rollback through drain | 1,167.52 ms | 1,164.06 ms |
| Direct cafe reads/s | 4,237.84 | 5,445.04 |
| Private NGINX menu reads/s | 4,315.23 | 4,465.62 |
