<!-- Review which Git data a repeated plan can reuse and how cafe reads share work. The separate preflight experiment revisits a timing spike in the paired trials. -->

# Planning, preflight and menu performance

A fast deployment still needs current answers. Someone may have edited a file without committing it. An operator might have revoked a credential or another process could have taken the port. A customer opening the cafe should see a price change that was just committed. These changes keep the checks that answer each question.

## What a repeated plan can reuse

Git identifies a commit by the hash of its contents, including the tree it points to. In a resident process Earvin keeps the most recent successful tree listing. Earvin can use that listing again when the checkout, repository prefix, commit, branch and Git reader all match. A different identity requires a fresh listing.

| Observation | First plan | Repeat on same revision |
| --- | --- | --- |
| Resolve project prefix, full branch and HEAD | Read | Read |
| List index and untracked files | Read | Read |
| List the committed tree | Read | Reuse |
| Validate modes, reject links, hash working bytes | Check | Check |
| Confirm HEAD and branch again | Read | Read |

A repeat plan saves one Git process. The CLI starts cold on every invocation. A caller can change its copy of the snapshot without affecting the next plan. The tests also cover staged-only changes, files marked assume-unchanged, a new commit on the same branch, and a branch switch during planning.

## What happens on the remote path

The agent still checks current credentials before accepting a request and again after reading an upload. A zero-length request carries no data to assemble. A response delivered as a single chunk can be read directly. For a split upload the agent joins the chunks after the stream ends. A stream error rejects the request. JSON replies carry an explicit byte length. These changes avoid converting short HTTP bodies through a Blob.

The receiver samples available memory once per preflight, then checks available space on both the store and temporary filesystems. It still tries the actual port for an idle session. An active session must confirm its generation. A successful preflight grants no authorization to skip a check during staging or approval.

## Which requests can share work?

A menu request authenticates the customer first. Readers of the same cafe arriving before a batch starts share that batch. Admission closes before SQL starts. The cafe reads the dishes and the small category list concurrently through two Wardell projections. It matches the records by category ID in memory and sorts by the category rank while preserving name order within each rank. A missing category fails the read. The next batch gets another chance to read current data.

This approach suits a complete menu with a small number of categories. For a paginated catalog with thousands of unrelated categories, prefer a query restricted to the visible items. Each PostgreSQL client may prepare a bounded set of parameterized statements. It executes those statements with fresh values on each request.

The inner NGINX worker can hold up to 24 idle connections to its own candidate. An idle connection expires after two seconds and a connection serves at most 500 requests. Each generation has its own pool. A new generation opens its own connections while the old worker finishes accepted work. The proxy never replays a failed request on a different release.

## Reproduce a comparison

Follow the [application guide](phase-11.md) for the database, NGINX, signing, browser and isolated HTTPS prerequisites. Before editing code, preserve a separate trusted checkout with its installed dependencies and compiled engine. From that reference checkout, prepare the original cafe.

```sh
npm run build
before="$PWD"
fixture=$(mktemp -d)
MAMBA_TYPECHECK=error node -r mambascript/register tests/vm/build.mamba "$fixture" https://cafe.earvin.test
```

In the same shell, change to the updated Earvin checkout. Run the checks before measuring. Keep the host idle and run the commands sequentially. The HTTPS benchmark commands include the full browser rehearsals.

```sh
npm run coverage
npm run test:install
npm run acceptance
npm run bench:todos
npm run bench:https
npm run bench
MAMBA_TYPECHECK=error node -r mambascript/register benchmarks/compare.mamba "$fixture" "$before"
MAMBA_TYPECHECK=error node -r mambascript/register benchmarks/preflight.mamba "$before"
```

Only use a reference checkout and archives you trust. The comparison command loads the reference engine and starts signed applications. Without the second argument it compares only the applications. The output in `artifacts/phase-11-optimized/paired.json` lists the original first and the update second.

The focused preflight command runs independently of the cafe workload and stores each observation in `artifacts/phase-11-optimized/preflight.json`.

The paired run alternates which version goes first. It compares plan fingerprints, pairs a new operator for each remote trial and verifies that the full menus match before timing. For the NGINX comparison each engine runs its own signed application on the same database. The direct shared-worker comparison uses two signed releases of each application. The remote trials use loopback, so the timings exclude internet latency. The original historical reports remain in place.

## What passed

All 96 Earvin tests ran with zero skips. The compiled engine and CLI measured 100% for lines, branches and functions. Separate checks exercised the packaged CLI, the application tests and all 31 Goat Cafe deployment checks. The browser runs used 1440, 834 and 390 pixel viewports.

- In Todo, two users kept separate task lists. An open tab survived a release change, a new route disappeared on rollback and tasks survived a PostgreSQL restart. A separate checkout also ran Todo without the cafe project.
- In Goat Cafe, both workers saw the changed burger price. A checkout in progress during a switch finished once. The original $13.85 receipt survived rollback, restart and sign-in. The isolated certificate renewal ran with three open carts.

The local test summaries are in `artifacts/phase-11-optimized/`. The coverage percentage applies to Earvin's engine and CLI. The browser checks exercise the applications separately.

## Historical comparison

These medians come from separate runs on Node 24.13.0. Use the alternating comparison below to judge the impact of the changes. A smaller time or a larger request rate is better.

| Workload | Original Phase 11 | Update | Change |
| --- | ---: | ---: | ---: |
| Warm engine plan | 28.10 ms | 8.04 ms | −71.4% |
| New CLI process | 60.21 ms | 54.20 ms | −10.0% |
| Warm remote preflight | 2.30 ms | 1.75 ms | −23.9% |
| Fresh remote preflight | 3.71 ms | 3.68 ms | −0.8% |
| Menu directly from the cafe | 4,633.71/s | 4,436.53/s | −4.3% |
| Menu from a relocated build | 4,634.01/s | 4,575.33/s | −1.3% |
| Menu from a private candidate | 4,508.86/s | 4,645.04/s | +3.0% |
| Menu across two workers | 3,924.86/s | 6,103.13/s | +55.5% |
| Menu through inner NGINX | 2,620.92/s | 4,515.10/s | +72.3% |
| Inner NGINX menu p95 | 4.41 ms | 2.72 ms | −38.3% |
| Restored cafe over HTTPS | 3,790.35/s | 4,719.56/s | +24.5% |
| Todo reads over HTTPS | 2,974.14/s | 4,728.14/s | +59.0% |
| Todo edits over HTTPS | 186.73/s | 242.57/s | +29.9% |

The warm planning p95 fell to 9.92 ms. Preflight varied considerably across the five deployment trials. Warm requests ranged from 0.98 to 6.34 ms and fresh requests from 2.35 to 7.91 ms. The original Phase 10 medians were 1.58 and 2.96 ms respectively.

Some other measurements went backwards. Enrollment rose from 30.72 to 40.16 ms, committed recovery from 70.95 to 77.85 ms and unpacking from 121.92 to 129.70 ms. Cart edits fell 9.4% on the relocated build and 9.0% on the private candidate. Through NGINX, edits held close to the earlier rate at 216.43/s. These comparisons span different runs and workloads. Raw results are in `artifacts/phase-11-optimized.json`, `artifacts/https/menu-phase-11-optimized.json` and `artifacts/https/todos-phase-11-optimized.json`.

## Original and updated versions on the same host

The paired comparison used 40 plans and 20 rounds for each throughput workload per version. The two NGINX runs served the same 22 dishes from one database. Both the engine and the cafe changed together, so the proxy measurement covers their combined effect.

| Workload | Original | Update | Change |
| --- | ---: | ---: | ---: |
| Warm plan | 16.83 ms | 12.67 ms | −24.7% |
| Menu through NGINX | 3,673.05/s | 5,766.79/s | +57.0% |
| Menu directly across two workers | 5,136.88/s | 4,919.00/s | −4.2% |
| Cart edits alternating workers | 185.76/s | 222.12/s | +19.6% |
| Cart edits on one worker | 213.70/s | 215.17/s | +0.7% |

For planning, both versions were faster than the original 28.10 ms baseline. Use the paired 24.7% reduction to describe the observed speedup. The update served more requests through NGINX in each of the four paired groups. Direct two-worker reads were mixed. The update won three of four group medians but lost on the pooled median of all 20 rounds. There is no reliable evidence of a direct read speedup.

### Why preflight needed a separate check

The first paired run gave each version 20 fresh operator pairings. Warm preflight rose from 1.25 to 2.52 ms and fresh preflight from 2.66 to 6.09 ms. That conflicted with the deployment run. The original observations for this comparison are summarized in `paired.json`. The benchmark now saves individual times and reverses the starting version on alternate blocks.

The follow-up held the engine code fixed and ran just the remote workload. Each of 64 blocks gave each version two new operator pairings. Every pairing checked a reused TLS connection and a fresh one. Enrollment had its own timer. All timings below are in milliseconds.

| Operation | Original median | Update median | Original p95 | Update p95 | Original p99 | Update p99 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Enrollment | 30.28 | 30.17 | 41.57 | 41.36 | 55.87 | 53.38 |
| Warm preflight | 1.06 | 0.93 | 2.96 | 2.13 | 4.10 | 6.78 |
| Fresh preflight | 2.48 | 2.41 | 7.77 | 5.73 | 10.37 | 9.73 |

Comparing the total elapsed time for each version within a block, warm preflight improved in 45 of 64 blocks and fresh preflight in 42. The larger test did not reproduce the doubling. The warm median fell 12.3%. The fresh median fell only 0.07 ms, and warm p99 got worse. Treat fresh connection performance and the slowest warm requests as open questions. The local trials do not establish the cause of the earlier spike or predict latency on a remote network.
