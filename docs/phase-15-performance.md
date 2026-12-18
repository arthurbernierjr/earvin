<!-- Check what the recovery timer includes and which records survived the two restore drills. The separate traffic controls ran with backups idle. -->

# Phase 15 · How long does it take to recover?

## The recovery drill

Each app started with a signed release, a disposable PostgreSQL cluster and real user operations. After capturing three snapshots we removed the source database, release file and unpacked tree. Each restore created a fresh database on a replacement cluster and passed three readiness checks plus the application smoke test. After the last restore we restarted PostgreSQL and used the original sessions again.

| Median of three local runs | Encrypted bytes | Backup | Offline verification | Verified restore |
| --- | ---: | ---: | ---: | ---: |
| Goat Cafe | 7,278,245 | 162.97 ms | 73.17 ms | 1,393.88 ms |
| Todo | 7,215,166 | 166.61 ms | 73.04 ms | 1,256.43 ms |

Restore timing runs from reading and authenticating the backup through database creation, import, private startup, checks, shutdown and archive publication. It excludes provisioning, transfer, subsequent restart, business checks and traffic approval. These are small, synthetic databases. Most of each file is application code. The observed rates cannot predict recovery times for a large production database.

The cafe customer recovered a paid $29.75 order, then checked out an existing $2.85 cart. Todo recovered the completed task, kept the second viewer’s list empty, accepted a rename and rejected a stale edit. A task added after the last snapshot was absent, as expected.

## Customer traffic

The first Phase 15 run had lower throughput than the stored Phase 14 results. We ran the saved Phase 14 build with the same harness, then repeated Phase 15 in reverse application order. All three new measurements are included below. Each standalone result is a median of complete rounds. No backup was running during these tests.

| HTTPS operations per second | Phase 14 saved | Phase 15 first | Phase 14 control | Phase 15 repeat | Repeat vs control |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cafe menu | 4,178.74 | 3,242.27 | 4,180.05 | 4,736.09 | +13.3% |
| Todo reads | 3,918.02 | 2,676.42 | 4,416.15 | 3,722.75 | −15.7% |
| Todo edits | 220.94 | 213.92 | 229.96 | 246.10 | +7.0% |

**Todo reads warrant further measurement.** The repeat’s five rounds ranged from 2,397 to 5,669 reads/s. These runs were sequential on a shared workstation. They do not isolate a cause. The two releases have identical NGINX and edge modules. The recovery commands load on demand. For a closer comparison alternate versions on the same resources over a longer interval.

## Two applications on one listener

Shared throughput was 1,748.58 authenticated request pairs/s compared with 1,758.56 in the saved Phase 14 run (−0.6%). Each pair reads the menu and a 20-task board.

We also ran the previous and current status readers against the same two live sites. Median full status took 12.18 ms previously and 11.23 ms now. A fresh CLI took 75.03 ms and 74.05 ms respectively. Quick status took 7.74 ms in process and 66.87 ms from the CLI.

| Operator activity during 24 rounds | Median customer pairs/s |
| --- | ---: |
| No operator requests | 2,167.01 |
| Phase 14 full status | 2,010.81 |
| Phase 15 full status | 2,028.69 |
| Quick status | 2,056.31 |
| Monitor from a separate process | 1,896.54 |
| Monitor in the load generator | 1,515.01 |

The separate monitor cost 12.5% against idle in this run, up from 3.8% in the saved Phase 14 run. The full status measurements were within 1% of each other. Keep synchronous maintenance work outside customer request handlers.

## Planning on the same Git commits

The paired comparison alternates versions. Resident planning moved from 7.97 to 8.17 ms for Goat Cafe and from 7.52 to 7.57 ms for Todo. Fresh CLI planning moved from 65.40 to 64.18 ms for Goat Cafe and from 60.82 to 65.39 ms for Todo.

## Deployment operations

The first deployment run showed a large drop on the private listener. After the control and shared tests we repeated the deployment suite to check whether it persisted. These comparisons use the saved Phase 14 run. Recovery of a committed switch uses the existing release store and database. Disaster recovery creates a new database from the encrypted file.

| Median | Phase 14 saved | Phase 15 first | Phase 15 repeat |
| --- | ---: | ---: | ---: |
| Build twice and sign, ms | 5,401.64 | 6,335.31 | 5,434.14 |
| Verify release, ms | 102.66 | 127.41 | 102.48 |
| Unpack, ms | 132.64 | 162.18 | 127.12 |
| Local approval through drain, ms | 261.20 | 303.47 | 240.85 |
| Local rollback through drain, ms | 1,155.23 | 1,575.58 | 1,125.82 |
| Committed switch recovery, ms | 78.01 | 95.35 | 75.34 |
| Warm remote preflight, ms | 1.32 | 1.03 | 1.24 |
| Fresh remote preflight, ms | 2.65 | 2.66 | 2.71 |
| Remote approval through drain, ms | 258.19 | 233.68 | 235.21 |
| Remote rollback through drain, ms | 1,164.06 | 1,114.21 | 1,131.87 |
| Direct cafe reads/s | 5,445.04 | 4,005.66 | 4,750.80 |
| Private NGINX menu reads/s | 4,465.62 | 1,650.42 | 4,334.53 |

## Verification record

Node 24.13.0 on Linux, disposable PostgreSQL 16 clusters and isolated HTTPS hosts. No live traffic or operator database was involved. All 114 tests passed, with 100% lines, branches and functions across the compiled CLI and engine. The installed package passed ten checks. The application suites logged 31 local and 27 HTTPS passes.

The first shared rehearsal reported a Todo activation failure after the issuer produced both certificates. The shared rerun and subsequent benchmark completed without an activation change. The original cause remains unresolved. A direct coverage attempt and an early dashboard measurement were interrupted. The completed runs use the repository scripts.

For the [recovery drill](phase-15.md), run `npm run acceptance:recovery` and `npm run bench:recovery`. Run `npm run coverage` for the full coverage report. The [README](../README.md) lists the remaining acceptance and benchmark commands. Set `EARVIN_REFERENCE` to a trusted prior build for the shared dashboard comparison. From the repository root, run `node -r mambascript/register benchmarks/compare-plans.mamba "$EARVIN_REFERENCE"` for paired planning.

Local evidence lives under `artifacts/phase-15/`. Deployment results are in `artifacts/phase-15.json` and completed HTTPS reports in `artifacts/https/*-phase-15.json`. These files stay outside the package.
