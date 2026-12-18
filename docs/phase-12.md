<!-- Plan a shared edge with distinct names, certificates and private ports. See the single-host refresh procedure when one site fails in a renewal sweep. -->

# Two applications, one HTTPS listener

A customer has two burgers and a taco in their cart. In another tab, a coworker checks off “Order lunch” on the team board. You need to deploy a new task board. What happens to the cart?

The cafe and the board share one public IP. Each hostname has its own certificate and forwards to a different private port. The task board can change releases while the cafe keeps taking orders. Both depend on the same outer NGINX process, so an outage of that process affects both sites.

```mermaid
flowchart TD
    C["cafe.earvin.test"] --> E
    T["todos.earvin.test"] --> E
    E["Owner's NGINX<br/>80 for challenges and redirects<br/>443 for HTTPS"] --> H{"TLS name and HTTP host agree?"}
    H -->|No| X["Reject the request"]
    H -->|Cafe| A["Cafe certificate and approved routes<br/>Loopback 18080"]
    H -->|Todo| B["Todo certificate and approved routes<br/>Loopback 18081"]
    A --> Y["Cafe release A or B"] --> D[("Orders and receipts")]
    B --> Z["Todo release A or B"] --> F[("Private task lists")]
```

## Try the two apps together

Install the [application dependencies](../README.md#run-the-independent-checks) and [isolated HTTPS tools](phase-09.md#rehearse-without-a-domain). Run these commands from Earvin.

```sh
npm run setup:cafe
npm run setup:todos
npm run acceptance:shared
```

The rehearsal runs inside its own loopback network. It builds signed versions of both complete applications, starts two PostgreSQL clusters and uses a local certificate authority. Watch for these results.

1. Both sites answer on the same ports with different certificates. A request naming one app during TLS and the other in its Host header receives HTTP 421. The Todo site returns 404 for the cafe menu.
2. With three carts open, the test deliberately loses the cafe's DNS ownership record. The renewal sweep exits with an error for the cafe and still enables Todo's new route. A second operation renews Todo's certificate while the cafe keeps its previous certificate.
3. Customers check out after promotion. Rolling the cafe back preserves the new board route. Rolling Todo back closes that route. Restarting the edge reloads both sites from disk.
4. With the Todo database stopped, the cafe still answers a signed-out menu request. After the database returns, the checked task is still there. At phone, tablet and desktop sizes the cafe customer's paid receipt still totals $13.85.

Look in `artifacts/https/shared/` for cart and receipt screenshots.

## Prepare a shared edge

Use this setup for applications managed by one trusted owner. The supported application preset remains Linux, Node 24, Wardell, Kofu and PostgreSQL. Each app needs its own [signed origin and route list](phase-11.md), release store, private port, database, secrets and signing authority. Give each app its own service account. If you use [remote deployment](phase-08.md), provision separate agent and receiver instances with independent private sockets, management addresses and credentials. The supplied agent and receiver units describe one pair. Never point two receivers at one release store.

Set up the signed applications and verify their private listeners first. Prepare a new edge directory as the [edge account](phase-09.md#prepare-a-host-when-you-have-a-real-domain). The inventory supports 2–16 distinct hostnames with distinct numeric loopback ports. Use `domain init` for a single hostname. The addresses below belong to the isolated rehearsal. Replace them and both names before planning a public installation.

```json
[
  {"origin":"https://cafe.earvin.test","port":18080,"addresses":["127.0.0.1"]},
  {"origin":"https://todos.earvin.test","port":18081,"addresses":["127.0.0.1"]}
]
```

Save that array as `sites.json` outside the requested directory. Supply only the three fields shown. Earvin generates a separate ownership token for every hostname.

```sh
EDGE=/var/lib/earvin-edge/site
earvin domain init-many "$EDGE" sites.json
earvin domain records "$EDGE"
earvin domain records "$EDGE" todos.earvin.test
```

Each record lists the TXT proof and the complete expected A and AAAA sets. Publish each proof at its own name. Follow the [edge setup](phase-09.md) to start one NGINX master with this directory as its prefix, configure the issuer and enable the renewal timer. Only this edge should bind ports 80 and 443. The initial configuration serves challenge files from a separate directory for each site. The timer uses the same commands as the owner.

```sh
earvin domain check "$EDGE"
earvin domain renew "$EDGE"
earvin domain probe "$EDGE"
```

For an inventory, a sweep returns `ok` and an ordered `sites` list. Check each entry. A failed host gives the command a nonzero exit code even if the next host succeeded. Repeat the operation with the exact hostname to see its individual result or error. The optional selector is a hostname without a scheme or port.

## Refresh just one application

A release that adds a path needs an owner refresh before visitors can reach that path. After promoting the board, run the following.

```sh
earvin domain renew "$EDGE" todos.earvin.test
earvin domain probe "$EDGE" todos.earvin.test
```

A renewal first checks DNS ownership, addresses and the signed origin returned by the private listener. Earvin reads the active route list and validates it again. It can refresh a route without replacing a certificate. A writer lock serializes changes. Earvin replaces only the selected virtual host in a pending configuration, tests the entire file with NGINX, then swaps it into place. If the reload or fingerprint check fails it restores the previous configuration and requests another reload. Check both sites after any failure.

If a sweep fails, read the `host` and `step` on the failed entry. For example, `listener discovery` means Earvin could not match the running HTTPS listener with its workers before switching configurations. `TLS handshake` means Earvin reached the check for the expected certificate on a fresh connection. Inspect the live certificate and NGINX logs before retrying. Use the single-host command above for a more detailed diagnostic in a private terminal. A sweep omits the raw error to keep local paths and command output private.

A failed DNS check leaves the previous configuration in place. It cannot extend a certificate's lifetime. Fix the record before expiry. A shared NGINX failure, invalid sibling configuration or host-wide resource exhaustion can affect every application.

Treat membership as fixed after initialization. To change the host list, provision a new private directory and rehearse the change on an isolated machine first. Preserve the previous edge directory and plan a listener handoff. Editing the original JSON or rerunning initialization does not update a running edge. The tests cover two applications on an isolated IPv4 address. Larger installations, live internet DNS and public issuers require separate validation.

## Measurements and tests

The engine and CLI passed 99 tests with zero skips and 100% measured line, branch and function coverage. The independent package install passed seven checks, including enrollment of two hostnames. All 31 cafe deployment checks and the standalone and shared HTTPS browser runs passed. The local summaries live under `artifacts/phase-12/`. The percentage describes the compiled engine and CLI, with separate acceptance tests for the example applications.

Run the following sequentially after the correctness checks. The HTTPS commands repeat the browser journeys before timing the requests.

```sh
npm run bench:todos
npm run bench:https
npm run bench:shared
npm run bench
```

### Shared listener

In the shared test, three clients requested the cafe menu and the Todo list concurrently. Each client waited for both responses before starting its next pair. Every measured pair included 22 dishes and 20 tasks, including the expected burger price and final task ID. Each row includes five rounds of 300 samples after warm-up.

| Workload | Median units/s | Median time | p95 | p99 |
| --- | ---: | ---: | ---: | ---: |
| Cafe reads only | 767.71 | 3.38 ms | 7.76 ms | 11.16 ms |
| Todo reads only | 880.77 | 2.96 ms | 7.69 ms | 11.57 ms |
| Completed pairs | 782.33 | 3.16 ms | 8.62 ms | 17.56 ms |

One pair counts as two verified responses. The three workloads run in sequence, so host conditions can change between them. These local figures establish the first shared baseline. The standalone tests below use different concurrency. Raw rounds are in `artifacts/https/shared-phase-12.json`.

### Initial application and deployment runs

These medians compare the saved optimized Phase 11 run with the first Phase 12 trial on Node 24.13.0. The trial applied the shared hostname setting to single sites as well. The final implementation retains the earlier single-site configuration. Historical comparisons include changes in machine load. The private deployment benchmark runs without the shared public edge. Its results matter for operators, but they cannot measure the cost of adding a second public hostname.

| Workload | Phase 11 optimized | Phase 12 |
| --- | ---: | ---: |
| Warm plan | 8.04 ms | 26.25 ms |
| CLI plan | 54.20 ms | 102.54 ms |
| Signed build | 5,425.40 ms | 7,864.89 ms |
| Verification | 104.16 ms | 102.89 ms |
| Unpacking | 129.70 ms | 134.78 ms |
| Warm remote preflight | 1.75 ms | 1.78 ms |
| Fresh remote preflight | 3.68 ms | 3.86 ms |
| Local approval through drain | 236.96 ms | 283.25 ms |
| Local rollback through drain | 1,149.86 ms | 1,284.42 ms |
| Committed recovery | 77.85 ms | 83.27 ms |
| Remote approval through drain | 250.01 ms | 285.72 ms |
| Remote rollback through drain | 1,154.42 ms | 1,248.59 ms |
| Direct cafe reads/s | 4,436.53 | 4,895.93 |
| Candidate reads/s | 4,645.04 | 2,070.24 |
| Two-worker reads/s | 6,103.13 | 2,980.88 |
| Inner NGINX reads/s | 4,515.10 | 1,488.15 |
| Inner NGINX cart edits/s | 216.43 | 121.20 |
| Cafe HTTPS reads/s | 4,719.56 | 4,621.62 |
| Todo HTTPS reads/s | 4,728.14 | 2,243.26 |
| Todo HTTPS edits/s | 242.57 | 167.41 |

The largest changes went in different directions. Direct cafe reads rose 10.4%, while inner NGINX reads fell 67.0% and their p95 rose from 2.72 to 8.20 ms. Warm planning took more than three times as long. The planning, private NGINX and application request handlers were unchanged. Host load varied during the measurements. The cause of these differences remains open.

Local reports are in `artifacts/phase-12.json`, `artifacts/https/menu-phase-12-trial.json` and `artifacts/https/todos-phase-12-trial.json`. Compare them with the earlier `phase-11-optimized` files. The tests measured a local Linux network and disposable PostgreSQL stores.

### Isolate the Todo configuration change

Run `EARVIN_COMPARE_TODO=yes npm run acceptance:todos`. This repeats the single-site Todo rehearsal and then compares the original single-site NGINX setting with the larger hostname hash bucket proposed for shared edges. The earlier single-host configuration differs only in that directive and whitespace. Each run restarts the outer listener and verifies all public probes. Both settings use the same signed release, database, session, certificate and 20 tasks. Four groups per setting alternate the starting order. Each setting contributes 20 measured rounds per workload. The detailed results are in `artifacts/https/todos-edge-phase-12.json`.

| Configuration in paired trial | Reads/s | Edits/s |
| --- | ---: | ---: |
| Original single-site default (`previous`) | 2,715.94 | 171.38 |
| Proposed shared setting (`current`) | 2,303.40 | 172.97 |

The larger bucket setting lost on read throughput in all four paired groups. Pooled median reads dropped 15.2%. Median edits rose 0.9%. This difference does not account for the entire historical drop. The measured versions ran at different times under varying load.

The original Phase 12 renderer limits the larger hostname setting to shared configurations. A comparison with the original renderer confirmed byte-for-byte single-site output before and after TLS activation. This also avoids reloading a working single-site edge just because Earvin was upgraded. The shared configuration remained byte-for-byte identical to the one exercised in the dual-application trial.

### Single-site measurements before tuning

After restoring the original single-site configuration, all 99 tests and the seven independent installation checks passed again. Both standalone browser rehearsals passed at 1440, 834 and 390 pixels. The table compares the final run with the optimized Phase 11 baseline.

| Operation | Phase 11 optimized | Phase 12 final | Change |
| --- | ---: | ---: | ---: |
| Todo reads/s over HTTPS | 4,728.14 | 2,634.71 | −44.3% |
| Todo edits/s over HTTPS | 242.57 | 202.45 | −16.5% |
| Restored cafe reads/s on loopback | 4,907.76 | 2,569.26 | −47.6% |
| Restored cafe reads/s over HTTPS | 4,719.56 | 2,182.53 | −53.8% |

At this point throughput was still an open issue. The loopback path bypasses the public HTTPS listener and slowed significantly as well. A useful next comparison would pin the host workload and alternate complete Phase 11 and Phase 12 runs on the same machine, including planning and the private proxy. Avoid estimating production capacity from these samples.

The original JSON reports are `artifacts/https/todos-phase-12.json` and `artifacts/https/menu-phase-12.json`. The shared and private benchmarks above retain their original runs because the final change affected only the single-site public listener.

## Follow-up

Read [the performance review](phase-12-performance.md) for the updated planner, per-host connections and Todo list queries. The measurements on this page describe the original release. On the first successful refresh after upgrading, an existing HTTPS site needs one reload to enable its new upstream pool. Each hostname gets its own pool when it is refreshed.
