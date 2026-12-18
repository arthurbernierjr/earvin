<!-- This loopback HTTP exercise follows a checkout and a late script download across an NGINX reload. Consult it for generation headers and worker drain order. -->

# Phase 5 · Switch traffic while lunch is in progress

Ann has two hamburgers and a taco in her cart. Her phone has loaded the page, but the script is still on its way. At the next table, someone has already pressed Checkout. You approve a new release. Which build finishes the order? Which script should the phone download?

Earvin gives each question its own answer. A request already accepted by the old NGINX worker can finish on the original cafe. New connections reach the replacement. Each page names the exact script and stylesheet that match its HTML, so a slow phone can still finish loading the original page.

```text
                       One loopback address
                              │
                      NGINX master
                       ┌──────┴──────┐
                  old worker     new worker
                  finishing      accepting
                       │             │
                     r042          r044
                       └──────┬──────┘
                        PostgreSQL

   r042 HTML ───► /_earvin/<digest of r042>/client.js
   r044 HTML ───► /_earvin/<digest of r044>/client.js
```

## Run the whole exercise

Follow the [setup instructions](../README.md) first. Use Linux, a non-root account, PostgreSQL 15+, Chromium and NGINX built with `--with-http_sub_module`. The default binary is `/usr/sbin/nginx`. Set `EARVIN_NGINX` to an absolute path for another installation. The master uses an isolated temporary prefix and binds only to IPv4 loopback. There is no need to edit a system configuration or restart an existing service.

```sh
npm run acceptance
```

The last exercise signs two real Goat Cafe builds with different HTML, JavaScript and CSS. It uses a disposable database and synthetic accounts. Watch for the r044 menu response while the r042 checkout is still in flight. The delayed request is part of a test fixture. The example application has no slow checkout switch.

## Operate the local console

Build and verify two releases with the same trusted signing identity. Follow [the database setup](phase-04.md) once, retaining the same three environment values. Rebuild older archives to sign the drain interval. Start the console from the Earvin root using the path to your trusted public key.

```sh
dist/cli/earvin.js traffic --public-key "$PUBLIC" --port 18080
```

The first response is `idle`. No cafe listens on that URL yet. Replace each placeholder below with the corresponding value from your verified build report. Use an absolute archive path. Send one line at a time.

```text
{"archive":"/path/to/r042.earvin","fingerprint":"<r042 plan>","digest":"<r042 SHA-256>"}
status
approve <r042 SHA-256>
status
```

Look for `ready` and compare the returned fingerprint and digest to your reviewed values before approval. Once active, open the reported origin. Create a cart. Leave that page open while you stage a new build.

```text
{"archive":"/path/to/r044.earvin","fingerprint":"<r044 plan>","digest":"<r044 SHA-256>"}
status
approve <r044 SHA-256>
status
```

Before the second approval, `observed` should be r042 and `staged` should be r044. After approval, `observed` should be r044 and `staged` should be null. The console processes lines in order. During a long approval, inspect responses in a second terminal.

```sh
curl -i http://127.0.0.1:18080/_wardell/ready
```

Check `X-Earvin-Release` against the archive digest. `X-Earvin-Generation` identifies that particular activation. A new generation prevents an old response for the same build from satisfying a new switch. Earvin probes a fresh connection and requires a successful readiness response. A null observation means it could not verify a healthy target. The last recorded state alone is insufficient.

Use `discard` to stop an unapproved candidate. Use `stop`, Ctrl+C or end of input to close the session. Piping commands from a file also ends the session when input runs out.

## What can fail

| Moment | Effect |
| --- | --- |
| Signature, database, smoke or fresh readiness check fails | The proposed cafe cannot receive traffic. An existing cafe keeps serving. |
| Approval digest differs | The candidate remains staged for review or discard. |
| NGINX rejects the proposed configuration | Earvin runs `nginx -t` before replacing the current file. The old master receives no reload signal. |
| Earvin loses confirmation after starting or reloading NGINX | The session enters `reconciling`. It preserves the candidate handles and blocks further promotions and discards. Inspect the live URL and order history before ending the session. |

A successful probe through the new worker starts the drain check. Earvin waits for the previous worker IDs to disappear from the master's Linux child list, probes the new generation again, then stops the old Wardell process. The cafe signs a 30-second drain interval. NGINX gives retiring workers that interval and allows 35 seconds between upstream reads. Wardell receives 30,000 ms for its own shutdown. Earvin allows an extra two seconds for cleanup at each shutdown boundary. These waits happen in sequence. A request that outlasts the grace can still be interrupted. Check the receipt before retrying a checkout. The proxy disables upstream retries.

## Scope and evidence

The HTML filter recognizes the two exact Kofu attributes checked during private qualification. NGINX serves verified copies of client.js and client.css under digest-specific URLs. It retains every promoted pair until the session ends. Budget disk space accordingly. Dynamic responses use `no-store`. Older client code still needs an API it understands.

This is a local HTTP exercise. It has no public listener, TLS setup, automatic rollback, persistent asset store or coordinator crash recovery without a private release store. See [Phase 7](phase-07.md) for recovery with `--store`. Use only trusted applications. The processes run under your account. Stopping the session removes the temporary proxy directory and its copies of the assets. It leaves the database alone.

The acceptance test compares both asset pairs byte for byte with independently unpacked archives. A delayed browser then opens the sign-up form using the old script after the old app exits. A fresh tab does the same on the replacement. Three signed-in browsers edit their original carts across the switch, reload, check out, and confirm the $13.85 receipt after signing in again. Screenshots are under `artifacts/nginx/`.

## Local results · December 16, 2026

All 66 Earvin tests passed without skips. Node measured 100% line, branch and function coverage across both compiled CLI modules and all 15 compiled engine modules. This scope excludes the sample cafe, dependencies, tests and benchmark harness. The 37-file npm tarball installed independently. Its console staged and activated the signed cafe, observed the correct digest and stopped on end of input.

All seven cafe tests and 15 browser order journeys passed. In the final acceptance run, the first r044 menu response arrived 134 ms after the slow checkout started. The r042 request completed at 6,815 ms. Its original order appeared once in history. A separate direct shutdown test completed a 5.7-second response after Wardell received SIGTERM. The suite also verified rejection of malformed NGINX configuration and preserved both candidates when the new target lost readiness after reload.

| Local setup | Menu reads/s | Menu p95 | Cart edits/s | Cart p95 |
| --- | ---: | ---: | ---: | ---: |
| Direct checkout | 3,148 | 3.27 ms | 208 | 7.92 ms |
| Unpacked release | 3,133 | 3.50 ms | 232 | 7.44 ms |
| One supervised candidate | 3,171 | 3.37 ms | 199 | 9.91 ms |
| Alternating between two candidates | 3,539 | 3.69 ms | 181 | 8.70 ms |
| NGINX to one active candidate | 2,556 | 3.86 ms | 197 | 8.15 ms |

Each setup ran 3,000 measured reads with six readers and 500 edits with one writer. Through NGINX, median throughput fell 19.4% for reads and 0.9% for edits against the supervised candidate. The menu p95 rose by 0.49 ms. These sequential measurements include the application and database. A single run cannot isolate the cause of the difference.

With the replacement already staged and no deliberately stalled request, approval through confirmed drain took 185 ms. This measures the entire promotion and cleanup, not an outage. See `artifacts/phase-05.json` for the measurements, including the separate build and startup samples.
