<!-- Compare fresh and reused TLS connections for preflight, then examine menu batching. The paired trial shows how to check a suspected slowdown against the same database. -->

# Preflight and menu performance

## What can safely be reused?

A second preflight might arrive one millisecond after the first. In that millisecond an operator could revoke access, a different process could take the port, or an upload could fill the disk. Earvin can keep the connection open. It has to ask the questions again.

A resident client keeps at most one idle TLS socket per active pool. It can follow enrollment with preflight, status or the release list on that connection. A different origin, different certificate text or a clock outside the pinned leaf's validity period selects a new pool. New sockets verify the certificate chain, hostname and leaf fingerprint. TLS session resumption is disabled. Each call reads the current operator file, and the agent executes a prepared SQLite query against the current grants. An upload still gets a second authorization check once its body arrives.

Stage, approval and rollback operations use one-shot sockets. The remote operator client sends each command once. If the connection fails during a deployment, inspect status before deciding what to do.

Each standalone CLI invocation starts a new process. It cannot use the previous process's connection. The remote benchmark records two paths for every trial.

- `preflightMs` measures the first check immediately after enrollment in the same process.
- `freshPreflightMs` reads the same profile again, parses the certificate and establishes a separate TLS connection. It excludes Node process startup and runs against the same idle receiver. This second sample follows the first, so the server may already have warm filesystem pages.

Both checks traverse the HTTPS agent and the private Unix socket, inspect free space and memory, and try binding the configured loopback port. The integration test occupies the port between checks and then revokes access. It counts actual TLS connections so a timing fluctuation cannot disguise a skipped check.

## Which price belongs on the menu?

Suppose two customers open the menu together. Their requests may share a query if both arrive before it starts. A third customer arrives after an operator changes the hamburger price from $5.95 to $8. That customer needs a new query even if the first two responses are still on the way.

```text
Time ──────────────────────────────────────────────────────────►

Ann ──┐
Bob ──┴─ close batch ── read menu A ────────── encode A once
                                  │             ├─ Ann's response
                                  │             └─ Bob's response
                       price edit commits
                                  │
                                  └─ Cal ── read menu B ── encode B
```

Each cafe keeps the field selections for dishes and categories. Every new batch reads both tables in parallel and joins the results by category ID. A missing category fails the batch. The menu view converts prices from cents to dollars.

Readers in the same batch share one JSON encoding. The cafe can also keep one menu of up to 256 dishes and 256 KiB for comparison. A later batch can reuse those bytes only if every public field and the order of the rows still match. Changing a price directly in SQL must reach the next reader even if the revision stays the same. Each reader authenticates separately and gets a private response marked `no-store`.

## Reproduce the comparison

Run `npm run coverage`, `npm run test:install` and `npm run acceptance` first. The isolated HTTPS run needs the [additional Linux tools](phase-09.md#rehearse-without-a-domain). Run `npm run bench:https` and `npm run bench` sequentially on an otherwise idle machine. The former also repeats the HTTPS checkout, renewal and rollback journey.

The menu benchmark uses six concurrent readers and five measured rounds of 600 authenticated requests per path after warm-up. The HTTPS comparison repeats each path in reverse order. Compare medians and tail latency within the same workload. The HTTPS run reads the menu after a price change and a restart. The deployment baseline uses the original seeded prices.

## Measurements · December 16, 2026

These are local medians. The historical columns are separate runs, so changes in host load can affect the comparison. Higher rates are better. Lower elapsed times are better.

| Workload | Phase 8 optimized | Phase 9 original | Phase 9 updated |
| --- | ---: | ---: | ---: |
| Remote preflight with new TLS connection | 4.03 ms | 11.90 ms | 3.03 ms |
| Remote preflight reusing TLS | — | — | 1.85 ms |
| Candidate menu reads/s | 3,650 | 3,148 | 4,171 |
| Two-worker menu reads/s | 3,959 | 3,633 | 3,497 |
| NGINX menu reads/s | 2,671 | 2,500 | 3,038 |
| Isolated HTTPS menu reads/s | — | 2,919 | 3,302 |
| Two-worker cart edits/s | 201 | 189 | 208 |
| NGINX cart edits/s | 204 | 180 | 188 |

The five new preflight trials ranged from 1.03 to 4.91 ms on reused connections and 2.60 to 10.75 ms on new ones. Reuse removes a handshake. The fresh path still pays for one, so the full difference from the older run cannot be attributed to connection reuse.

The standard two-worker run lost 3.7% and its 95th percentile went from 3.70 to 4.04 ms. Direct menu throughput rose 26.4% while its 95th percentile rose from 3.32 to 3.68 ms. Cart edits fell 28.4% in the direct app, 31.8% after relocation and 17.9% on a single candidate. The cart code was unchanged. These results prompted the paired check below.

Other changes from the original Phase 9 run include slower engine planning (9.38 to 10.84 ms), CLI planning (52.04 to 56.23 ms), building (+5.0%), remote enrollment (+11.7%), local rollback (+3.1%), remote approval (+1.9%) and remote rollback (+0.6%). Local approval improved 9.4% and recovery improved 4.3%. The full deployment trials are in `artifacts/phase-09.json` and `artifacts/phase-09-optimized.json`. The isolated runs are in `artifacts/https/menu.json` and `artifacts/https/menu-optimized.json`.

## Compare signed releases side by side

Use the same version of Earvin for both builds. Phase 11 requires signed routes, so rebuild any earlier baseline from source with the new manifest. Before changing the application, build a baseline fixture in a new private directory. After the change, rebuild Earvin and supply that same directory to the comparison. Use only a trusted local fixture. The benchmark executes both applications using the trust roots supplied with their builds.

```sh
npm run build
fixture=$(mktemp -d)
MAMBA_TYPECHECK=error node -r mambascript/register tests/vm/build.mamba "$fixture" https://cafe.earvin.test
# After the application changes, in the same shell
npm run build
MAMBA_TYPECHECK=error node -r mambascript/register benchmarks/compare.mamba "$fixture"
```

Each version runs two signed releases, r042 and r044. All four processes share the same disposable database, user and cart. The benchmark compares the full menu across the four workers before timing. In each pair the two versions take turns going first, in the order AB, BA, BA, AB. Each version contributes 20 measured rounds per workload, with 12,000 menu reads, 2,000 alternating-worker cart edits and 2,000 single-worker cart edits. The report stores individual rounds and the release digests in `artifacts/phase-11-optimized/paired.json` for new runs. The Phase 9 results remain in `artifacts/phase-09-optimized/paired.json`.

| Median operations/s across 20 rounds | Original | Updated | Change |
| --- | ---: | ---: | ---: |
| Two-worker menu | 4,057.63 | 4,142.75 | +2.1% |
| Alternating cart writes | 199.19 | 195.72 | −1.7% |
| Single-worker cart writes | 207.55 | 214.43 | +3.3% |

The shared menu slowdown did not repeat here. The differences between pairs were larger than the overall change, so the evidence supports comparable two-worker throughput. The candidate cart result also changed direction. The paired harness does not measure unpacked direct and relocated processes independently. Those two cart declines remain unconfirmed, and alternating cart writes still warrant observation.

## Correctness checks

All 90 Earvin tests passed with 100% line, branch and function coverage of the compiled engine and CLI. The clean installation passed, along with 30 Goat Cafe acceptance checks. In the isolated HTTPS rehearsal, losing the TXT proof prevented renewal and left the current certificate in place. Restoring proof allowed renewal with three open carts. The same $13.85 order survived rollback, database and proxy restart, and sign-in on desktop, tablet and mobile. Check summaries are in `artifacts/phase-09-optimized/`.
