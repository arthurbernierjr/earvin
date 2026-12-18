<!-- Use the Todo examples to choose signed page, guarded API and action paths. Check the upgrade steps when older archives lack routes or a new path still returns 404. -->

# How Earvin learns what to serve

Imagine you refresh a task board on the Done tab and land on a restaurant menu. Even a perfectly healthy server would be serving the wrong application. The deployment needs to know which pages visitors can open, which requests require a login and how to recognize a successful response. Each app declares those rules in `earvin.mamba`.

## Follow two different requests

| | Goat Cafe | Todo |
| --- | --- | --- |
| Open a page directly | `/orders/new` | `/tasks/done` |
| Check access | Signed-out menu and order history return 401 | An action without a valid session returns 403 |
| Store a change | Check out the cart once | Reject an edit with an outdated revision |
| Roll back | The paid receipt keeps its original total | A completed task stays completed |

The same CLI, signer format, candidate supervisor, traffic coordinator and HTTPS edge handle both. The supported preset still requires Linux, Node 24, MambaScript, Wardell, Kofu and PostgreSQL. The Todo fixture ports the original Kofu board and its server actions to Wardell with PostgreSQL. Its original Express and MongoDB backend remains separate.

## Declare the smallest public surface

Start with `earvin init` as described in the [planning guide](../README.md#inspect-your-own-application). It gives you a home page. Suppose you want to publish a notes application. Replace the generated routes block inside the project object with the following.

```mamba
  routes:
    pages: ['/', '/notes']
    guarded: ['/api/notes']
    endpoints: ['/api/notes/:id', '/_kofu/session', '/_kofu/actions/notes.save']
```

* **pages** begins with `/`. List every direct, signed-out HTML entry point. The candidate must serve a rendered Kofu shell at the root and match the signed JavaScript and CSS byte for byte. Each additional page must return HTML with HTTP 200. The HTTPS probe also follows both versioned asset links on each page.
* **guarded** lists literal API paths where a signed-out GET must return HTTP 401 and JSON. A redirect to sign-in fails this test. The app must implement authentication and authorization for every method.
* **endpoints** admits other API paths and individual Kofu transports. A segment written as `:id` after a literal API resource matches one or more letters, numbers, underscores or hyphens. The example admits `/api/notes/n_7`. It excludes `/api/notes/n_7/history`. Treat each path as reachable with any HTTP method. Check method, session, ownership and input in the application.

Paths are case-sensitive. Use at most 32 distinct entries, 160 characters per path and 2,048 characters for the compact JSON route object. Leave unused lists empty. Supply literal paths without query strings, trailing slashes, expressions or regular expressions. Keep health checks, secrets, source files and deployment commands private. Earvin adds versioned browser assets automatically.

Look at the complete [Todo manifest](../spec/todos/earvin.mamba) alongside its [smoke check](../spec/todos/deploy/smoke.mamba). A smoke check receives the private candidate URL in `EARVIN_CANDIDATE`. Test something that would expose a broken application without creating customer data. Todo checks the task board title and tries to submit a task without authorization. Every listed endpoint also needs an acceptance test. A passing probe alone cannot establish that a write works.

## Move a release into service

```mermaid
flowchart LR
  M["App manifest"] --> P["Review plan"] --> S["Sign archive"]
  S --> C["Check private candidate"]
  C --> A["Approve traffic"]
  A --> I["Inner proxy enforces active routes"]
  I -->|Private readiness| E["Owner refreshes HTTPS routes"]
  V["Visitor"] --> E -->|Allowed path| I
  I --> W["Wardell and Kofu"]
  W --> D[("App database")]
```

1. Review the route change with the code. Commit it, plan again, build and sign. A new route changes the plan. Keep a separate store, database and origin for each application.
2. For a fresh, empty database, approve initialization and seeding separately against the same digest. Earvin checks the tables that Wardell registered. A row in any registered table blocks first seeding. Todo starts empty, so its seed function deliberately inserts nothing.
3. Stage the candidate and check its private probes. Approval switches the inner proxy to the new generation. The outer edge learns the route lists from the private listener during an owner refresh. Both proxies must allow each visitor path.
4. After changing routes, refresh the edge and test the exact public page or action. Repeat after rollback. An added route can return 404 until the refresh. A retired route closes at the inner proxy as soon as the new generation is serving, even if an older edge still permits it.

```sh
earvin domain renew "$SITE"
earvin domain probe "$SITE"
```

The renewal command can refresh the proxy with the existing certificate. Seeing that certificate alone cannot tell you which route list answered. Before reporting success on a reload, Earvin checks the previous NGINX workers’ inherited IPv4 listening socket through Linux `/proc` and waits until they stop accepting new connections. Requests already being served can finish. The edge account needs access to its own NGINX process descriptors. The domain check still verifies ownership, addresses, readiness and the signed origin. See the [edge guide](phase-09.md) for the account and prerequisites.

## Upgrade an existing alpha deployment

Older builds have no signed route list. Keep the previous tooling, archives and database backup available. Add routes to each source revision needed for forward deployment and recovery, then rebuild and sign each one. Rehearse with a separate release store and disposable database. Verify both generations and a rollback before cutover. Preserve the application name, origin, model layout, schema identifier and binding versions when reusing a compatible database. Never run initialization or seeding again on that database. Stop the old session cleanly before replacing its coordinator. There is no automatic conversion of retained archives.

## Verify it yourself

Use the [Linux test prerequisites](../README.md#run-the-independent-checks) and [isolated certificate tools](phase-09.md). Run these commands in the Earvin checkout. All browser sessions use disposable data.

```sh
npm ci --ignore-scripts
npm run setup:cafe
npm run setup:todos
npm run coverage
npm run test:install
npm run acceptance:all
```

Run `npm run acceptance:todos` to focus on the task board. Two builds of each revision must agree. The browser opens each viewport in a separate session. One tab holds a stale task while another renames it, and the stale deletion must fail. After a rollback and database restart, every viewer should still have one completed task. Deleting it and refreshing must leave the board empty.

The test also adds a temporary board endpoint to both scratch checkouts. Only the second release allows it through the proxy. Twelve separate TLS connections must reach the handler immediately after the refresh, without a retry. A private 200 alongside a public 404 after rollback proves that the route policy blocked the request. The temporary handler never enters the example sources.

At the end, run `npm run bench:todos`, `npm run bench:https` and `npm run bench` sequentially on an idle host. The first uses a 20-task list, six concurrent readers and one sequential writer. Every write must advance the revision exactly once. Compare these numbers with future Todo runs using the same workload. The cafe uses a different response and access pattern.

See [planning, preflight and menu performance](phase-11-performance.md) for the follow-up changes and paired benchmark instructions. The figures below are the original Phase 11 baseline.

## Rehearsal results · December 16, 2026

All 93 tests passed with zero skips. Node measured 100% line, branch and function coverage across the compiled Earvin engine and CLI. That percentage excludes the applications, test harnesses and benchmark programs. The installed CLI passed a separate 62-file package check. Both applications passed their own tests and Chromium checks at 390, 834 and 1440 pixels. The Todo-only rehearsal also passed in a clean installation without a Goat Cafe checkout. The HTTPS tests ran inside isolated networks. NGINX reported its existing missing default log file warning before taking the test configuration and writing diagnostics to stderr.

### Todo baseline

| Verified HTTPS operation | Samples | Median operations/s | p95 latency |
| --- | ---: | ---: | ---: |
| Read 20 tasks, six readers | 3,000 | 2,974.14 | 3.63 ms |
| Toggle one task, one writer | 500 | 186.73 | 7.88 ms |

### Goat Cafe comparison

Each column gives the median for that workload. Lower times and higher rates are better. Both runs used Node 24.13.0. The remote measurements use a paired agent on loopback. They exclude internet latency.

| Operation | Phase 10 | Phase 11 | Change |
| --- | ---: | ---: | ---: |
| Plan in warm engine | 9.65 ms | 28.10 ms | +191.2% |
| Plan from CLI | 53.30 ms | 60.21 ms | +13.0% |
| Signed build | 5,435.49 ms | 5,440.01 ms | +0.1% |
| Verify | 103.12 ms | 101.01 ms | −2.0% |
| Unpack | 125.24 ms | 121.92 ms | −2.7% |
| Warm remote preflight | 1.58 ms | 2.30 ms | +45.6% |
| Fresh remote preflight | 2.96 ms | 3.71 ms | +25.3% |
| Local approval through drain | 264.17 ms | 274.54 ms | +3.9% |
| Remote approval through drain | 254.09 ms | 260.40 ms | +2.5% |
| Local rollback through drain | 1,145.50 ms | 1,160.72 ms | +1.3% |
| Remote rollback through drain | 1,135.52 ms | 1,130.00 ms | −0.5% |
| Committed recovery | 73.11 ms | 70.95 ms | −3.0% |
| Direct menu reads/s | 4,307.24 | 4,633.71 | +7.6% |
| Direct cart edits/s | 179.92 | 169.27 | −5.9% |
| Candidate menu reads/s | 4,821.03 | 4,508.86 | −6.5% |
| Candidate cart edits/s | 249.27 | 203.73 | −18.3% |
| Shared menu reads/s | 4,226.14 | 3,924.86 | −7.1% |
| Shared cart edits/s | 188.69 | 166.42 | −11.8% |
| Inner NGINX menu reads/s | 3,248.39 | 2,620.92 | −19.3% |
| Inner NGINX cart edits/s | 196.16 | 215.65 | +9.9% |
| Paired loopback menu reads/s | 3,517.94 | 3,539.02 | +0.6% |
| Paired HTTPS menu reads/s | 3,712.52 | 3,790.35 | +2.1% |

The largest slowdown was warm planning. Across 30 plans the Phase 11 median exceeded the prior p99 of 14.31 ms. Profile Git inspection, manifest parsing and route validation separately before choosing a fix. The five warm preflight samples ranged from 1.22 to 3.77 ms, so the size of that change is less certain.

The deployment benchmark recorded slower reads through inner NGINX. Its p95 latency grew from 3.66 to 4.41 ms. The independent TLS rehearsal alternates the same menu between loopback and HTTPS on a restored release. Both rates in that rehearsal rose slightly. Keep the two comparisons separate. These runs cannot establish a cause for the differences.

Local evidence lives under `artifacts/phase-11/`, with measurements in `artifacts/phase-11.json`, `artifacts/https/menu-phase-11.json` and `artifacts/https/todos-phase-11.json`. Earlier measurements remain available.
