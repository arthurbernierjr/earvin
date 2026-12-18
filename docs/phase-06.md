<!-- Use the retained release examples to review rollback, resume after a clean stop and archive eviction. The cafe keeps its current prices and paid orders throughout. -->

# Phase 6 · Bring back the kitchen software, keep the receipts

At lunch, Ann paid $13.85 for two hamburgers and a taco. After lunch, the cafe raised the price of a hamburger from $5.95 to $8. Then the owner asked to bring back the previous application.

Which price should Ann see? Her receipt should still say $5.95 per burger. Bob, placing a new order, should see $8. A rollback must change the program that answers the next request while preserving both facts in PostgreSQL.

```text
       r042 serving ──────► r044 serving ──────► r042 restored
              │                    │                    │
       r043 fails privately    Ann pays $13.85     Receipt is $13.85
              │                Burger becomes $8   New burger is $8
              └────────────────────┴────────────────────┘
                    One PostgreSQL database throughout
```

## Keep a release you can actually use

Build fresh signed archives with the [Goat Cafe setup](../README.md). Keep the public key separately. Use a dedicated directory for each application and environment. Supply your current binding version file with positive integers, never the secret values. Set the three runtime credentials in the environment.

```sh
dist/cli/earvin.js traffic --port 18080 --public-key "$PUBLIC" \
  --store "$HOME/.earvin/goat-cafe" --bindings "$VERSIONS"
```

Earvin creates the last directory with owner-only permissions. A second console cannot open that catalog while the first owns it. Without `--store`, closing the console loses the catalog. Without `--bindings`, the app still checks its three required references and key proofs against PostgreSQL, but Earvin has no independent inventory to detect a newly retired version. Supply the inventory for that check.

Use the [traffic console](phase-05.md) to stage and approve two distinct releases. A successful switch saves the signed archive bytes along with its plan fingerprint, source commit, site, schema, version references and retention limit. You can move the input file after staging. Earvin does not depend on the original path.

## Review the change before switching

Send each line separately. Replace placeholders with values from the console. The names r042 and r044 label the example builds. The console uses the full SHA-256 digest of the signed archive.

```text
status
releases
rollback <r042 digest>
```

Compare the live `observed` digest with the plan's `fromDigest`. Check the target digest, commit and version references. Planning verifies the retained signature, archive integrity, runtime and available versions without starting the old application. The current cafe keeps serving. Use `discard` if anything looks wrong.

```text
confirm <approval token from this plan>
status
releases
```

Confirmation consumes that preview. Earvin reads the retained archive again and starts a fresh private process. The existing database must recognize its schema, model declarations, registry, physical tables and keys. The live app stays in place while the candidate passes readiness, browser asset checks, signed-out menu authorization and its smoke script. The supervisor rechecks readiness and the inventory immediately before switching.

After NGINX confirms the new generation and drains the old one, Earvin records a new rollback event. The original promotion remains in the history. Check that `observed` now matches the intended target and verify a receipt from before the switch. Neither rollback nor resume calls initialization, a seed command or a migration.

## Keep the right archives

Goat Cafe sets `rollout.keepReleases` to five. Each signed release can select a limit from two through fifty. The newly activated release sets the limit. Activating the same digest moves it to the front. The two most recently activated distinct digests stay pinned. A failed candidate takes no slot.

| Action with a limit of two | Retained, newest first | Removed |
| --- | --- | --- |
| Activate A, then B | B, A | None |
| Roll back to A | A, B | None |
| Resume A | A, B | None |
| Activate C | C, A | B |

Earvin saves a new archive before signaling the proxy. Activation history, the list of retained releases and cleanup commit together in a private SQLite database using Node 24's built-in module. Read [the upgrade notes](phase-07.md#upgrade-an-existing-store) before opening a previous catalog. Node may print an experimental warning on stderr. Deleted archive space can be reused by SQLite. The file may keep its high-water size. Events remain after archive cleanup. NGINX keeps browser assets separately until the session ends so an older open page can finish loading. On a new session only activated releases have their assets installed.

## When to stop

- **Before the switch**. If a binding was retired, the schema changed, a signature fails or the candidate never becomes ready, inspect `status` and `releases`. Correct the cause or choose another compatible release. A used token cannot authorize another attempt.
- **After a signal**. A missing confirmation or failed catalog transaction leaves the session in `reconciling`. Inspect the live response headers and customer order history. The last recorded event can differ from what is serving. Earvin blocks further changes and keeps the candidate handles. Never repeat an uncertain checkout automatically.
- **After a clean stop**. Reopen the same directory and port with the same trusted key. Review `releases`, then type `resume`. Confirm its new token. Resume starts the most recently confirmed build. It runs every private check again. A clean restart is different from losing the coordinator halfway through a switch. Phase 7 covers interrupted operations.

The catalog contains application code. Protect it like the releases themselves. Keep independent backups of the database, release archives and key material. A compatible model fingerprint and passing smoke test cannot prove that every application-level change is reversible.

## Reproduce the proof

Run `npm run acceptance` after the prerequisites in the README. The final exercise builds three signed versions of the whole cafe. It deletes both incoming good archives before requesting rollback and keeps three browser tabs open. The test checks the original tokens, receipt IDs, owners, quantities and integer-cent prices against PostgreSQL. It then stops the traffic session, restarts the disposable database, reopens the store, approves resume and repeats the reads. Screenshots for all three sizes are in `artifacts/nginx/`.

## Local evidence · December 16, 2026

All 68 Earvin tests passed with no skips. Node reported 100% line, branch and function coverage across both compiled CLI modules and all 16 compiled engine modules. That measurement excludes the cafe, dependencies, test harness and benchmarks. All seven cafe domain tests passed. The 39-file npm tarball installed outside the checkout. A second process using that installed CLI resumed the same signed build after deletion of the incoming archive.

All 15 Chromium order journeys passed at 1440, 834 and 390 pixels across the direct, unpacked, private, shared and proxied runs. The r043 candidate failed readiness before receiving traffic. The first r044 menu response arrived 128 ms after the slow r042 checkout started. That checkout completed exactly once at 6,820 ms. The test separately observed the supervisor in its draining state while the checkout remained open.

The three r044 tabs still read their receipts after rollback. Each browser loaded r042 again, retained its login and displayed its original order after a clean application and database restart. Each customer then signed out and signed back in to verify the same order. The restart covered local processes on the same host. It did not reboot the host or simulate coordinator failure.

The ignored file `artifacts/nginx/timeline.json` contains the three signed build identities, the refused digest and the four successful activations in order. The rejected release has no activation event. Compare `390-rollback.png` with `390-history.png` in that directory to check the phone receipt across restart.

### Local benchmark

Each setup used six readers for 3,000 measured menu requests and one writer for 500 measured cart edits. The proxy run used an on-disk release store.

| Setup | Menu reads/s | Menu p95 | Cart edits/s | Cart p95 |
| --- | ---: | ---: | ---: | ---: |
| Direct checkout | 2,956 | 4.13 ms | 201 | 7.62 ms |
| Unpacked release | 3,013 | 3.95 ms | 205 | 8.14 ms |
| One supervised candidate | 2,868 | 3.92 ms | 218 | 10.74 ms |
| Alternating between two candidates | 3,923 | 3.88 ms | 183 | 9.13 ms |
| NGINX to one active candidate | 2,572 | 5.36 ms | 211 | 8.66 ms |

Against one supervised candidate in the same run, the proxy path handled 10.3% fewer menu reads and 3.1% fewer edits per second. Compared with Phase 5, proxied throughput rose 0.6% for reads and 7.2% for edits. Menu p95 increased from 3.86 to 5.36 ms. Edit p95 increased from 8.15 to 8.66 ms. One sequential run on a shared host cannot establish a persistent regression or explain its cause.

Approval through drain took 225 ms for an already staged promotion, up from 185 ms in Phase 5. Rollback preview took 90 ms. Confirmation through drain took 1,242 ms, including fresh extraction and qualification while the existing release could serve. These are single elapsed times for complete operations. They do not measure downtime. The benchmark output is in `artifacts/phase-06.json`.
