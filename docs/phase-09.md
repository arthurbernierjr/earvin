<!-- Follow one public hostname from DNS proof through certificate renewal. The isolated rehearsal shows what to inspect when ownership checks fail while a certificate is still live. -->

# Give Goat Cafe one address through every release

Imagine a customer opens the menu on Friday, leaves the tab open and pays on Saturday. You shipped a menu update overnight. The server also renewed its certificate. The address in that tab must still identify the same cafe. A rollback should restore the earlier code while the customer's receipt stays in PostgreSQL.

Earvin uses two NGINX listeners. The outside listener proves the site's identity and handles HTTPS. The inside listener knows which signed release should receive the next order. A new certificate leaves the release decision alone. Switching releases leaves the certificate alone.

```text
                        Owner’s DNS
                   TXT + A and/or AAAA
                             │
                             ▼
Owner's timer ───► domain renew ───────► Certbot ───► ACME issuer
                       │                     │              │
              check signed origin       write token         │
                       │                     ▼              │
                       │            HTTP challenge ◄────────┘
                       │                port 80
                       │
Browser ── HTTPS ──► Edge NGINX ───► Loopback NGINX ───► Wardell + Kofu
           443         │               ▲   │                 │
                  private keys         │   └─ old checkout   ▼
                                       │                 PostgreSQL
Private operator ──► agent ──► receiver and signed releases
```

## Rehearse without a domain

Run this first on a non-root Linux account with Node 24 and the [cafe prerequisites](../README.md#run-the-independent-checks). The additional tools are util-linux with unshare and setpriv, iproute2, Bubblewrap, dnsmasq at `/usr/sbin/dnsmasq`, curl, OpenSSL, NSS certutil, Certbot and [Pebble](https://github.com/letsencrypt/pebble). The rehearsal used Certbot 5.11.0 and Pebble 2.10.3. Supply absolute paths through `EARVIN_CERTBOT`, `EARVIN_PEBBLE`, `EARVIN_CERTUTIL` and `EARVIN_NGINX` if needed. The account needs permission to create user and network namespaces. No machine-wide DNS or trust changes are needed.

```sh
npm run acceptance:https
```

The harness builds signed releases from disposable Git commits, then uses a network namespace with only loopback. It changes the unprivileged port range inside that namespace so the test services can bind 53, 80 and 443. It mounts a temporary resolver file, creates a fresh browser trust store and removes the test authority and keys on exit. Neither the browser nor the probes bypass certificate validation.

Look for two issuance events. The first makes the site available. While three browsers hold open carts, the harness advances only the renewal decision clock. It replaces the ownership proof with an incorrect value and verifies that the original certificate still answers. Once the proof is restored, the CA validates a new HTTP challenge and Earvin verifies the replacement fingerprint. The browsers pay on the second release, reload the original release after rollback, survive a database and proxy restart, then sign in again. Screenshots are under `artifacts/https/`.

The isolated name cannot prove that an Internet resolver has seen a record, a firewall admits outside traffic or a public CA will issue for a real hostname. A public rollout requires those separate checks.

## Prepare a host when you have a real domain

1. Choose one direct hostname and a dedicated Linux address with free TCP ports 80 and 443. This walkthrough serves one application and expects traffic to arrive directly at NGINX. To share these ports, use [a multi-site edge](phase-12.md). It does not provision DNS, a CDN, a wildcard certificate or a central reverse proxy.
2. Set the app's signed production origin and the receiver's `EARVIN_SITE` to the same lower-case HTTPS origin. Omit paths, credentials, explicit ports and the trailing slash. Build and approve the release using [the private deployment guide](phase-08.md). The active receiver must already answer on its configured loopback port. Use a private management address for the agent and limit management traffic to trusted operators.
3. Install NGINX with HTTP SSL and sub modules, Certbot, OpenSSL and the built Earvin package. The example units assume `/usr/sbin/nginx`, `/usr/local/bin/node` and `/opt/earvin`. Adapt the units for your installation. Create the dedicated `earvin-edge` system account and group without access to the receiver's store, application secrets or the agent's credentials. Prepare `/var/lib/earvin-edge` owned by that account with mode 0700. Leave the child directory `site` absent for initialization.
4. As the edge account, set `ORIGIN`, `CAFE_PORT` and `IPV4` to the actual values. Use the same port as the receiver's `EARVIN_PORT`. Add further approved addresses as separate arguments. Keep this directory outside source control.

```sh
SITE=/var/lib/earvin-edge/site
earvin domain init "$SITE" "$ORIGIN" "$CAFE_PORT" "$IPV4"
earvin domain records "$SITE"
```

Publish the returned `TXT.name` and `TXT.value` exactly. Some DNS control panels append the zone automatically. Check the resulting fully qualified name. Publish every returned A and AAAA value on the cafe hostname. A stale IPv6 record can send a customer to another machine even if the IPv4 record is right. Earvin checks both address families against the expected set from the host's resolver. Keep the TXT record for future renewals.

```sh
earvin domain check "$SITE"
```

Expect `verified` to be true. A mismatch stops issuance. Check the DNS zone, cache lifetime, receiver port and signed origin before trying again. Reinitializing the directory would change the ownership token.

## Start HTTPS and arm the timer

A release can change while the issuer is validating a domain. Earvin checks the private generation, archive digest and route list before replacing the edge configuration and again after the handshake. It also checks an unchanged certificate before reporting success. If those values drift, a pending change is refused or the previous configuration is reloaded. Wait for the rollout to finish, review the current release and run renewal again. A later deployment can still change routes, so check full status after each route change.

Review the public issuer's terms first. On an authorized public host, place `EARVIN_ACCEPT_TERMS=yes` and `EARVIN_ACME_EMAIL` with a monitored address in a root-owned mode 0600 file at `/etc/earvin/edge.env`. Leave `EARVIN_ACME_DIRECTORY` unset. The public path selects Let's Encrypt. The test path requires a loopback Pebble directory and a name ending in `.test`.

Install the three edge and renewal unit files from `systemd/` in the system unit directory. The edge starts with HTTP only. It serves a constrained [HTTP-01 challenge](https://letsencrypt.org/docs/challenge-types/#http-01-challenge) from the [Certbot webroot](https://eff-certbot.readthedocs.io/en/stable/using.html#webroot) and redirects other requests to the configured HTTPS origin. Make sure the host accepts external connections on both ports before starting the first renewal.

```sh
systemctl daemon-reload
systemctl enable --now earvin-edge.service
systemctl start earvin-renew.service
systemctl enable --now earvin-renew.timer
systemctl list-timers earvin-renew.timer
```

Run `earvin domain probe "$SITE"` as the edge account. Repeat the visitor journey from a separate network before announcing a public hostname. Check the menu, account creation, login and checkout, then reload the previous orders page. The probe checks the shell, deep links, signed-out API denials, JavaScript and CSS content types, and inaccessible paths including Wardell health checks, configuration, source and dependencies. The [signed route lists](phase-11.md) come from the active application. After a route change, run `earvin domain renew "$SITE"` to refresh the edge, then repeat the probe and test the changed endpoints.

## What happens when renewal fails?

The timer checks at boot and every twelve hours with up to thirty minutes of jitter. The renewal window starts with one third of the certificate lifetime remaining, capped at thirty days. The command uses an exclusive SQLite transaction to prevent concurrent writers. A process exit releases the lock. An early check verifies the live certificate and can finish activating an already-issued pair without requesting another one.

A DNS or readiness error leaves the serving configuration alone. After issuance, OpenSSL verifies the name, chain and server purpose. Earvin stages a private pair, runs NGINX configuration validation and replaces the configuration atomically. A new TLS connection must present the expected fingerprint. If confirmation fails, Earvin restores the earlier configuration and requests a reload. The previous pair remains available for restart. Keep the edge directory private and track disk usage as certificate versions accumulate.

Monitor failed service runs and expiry independently. Check `journalctl -u earvin-renew.service`, the private Certbot log directory and the edge service status. Fix the cause, run the service once, then repeat the probe. Never delete working keys to trigger a retry. The management listener uses its own pinned certificate and enrollment process.

## Measure the cost

`npm run bench:https` repeats the isolated journey and then measures authenticated menu reads on the same release and database through each listener. Six clients each make 100 reads per round. Each path runs five rounds twice with reversed order and separate warm-ups. Each response must contain 22 dishes, with the original hamburger ID first and its price set to $8. New runs write `artifacts/https/menu-phase-16.json`. See [the preflight and menu measurements](phase-09-performance.md) for the comparison. This measures warm, local requests, including the extra proxy hop. It cannot predict an Internet customer's first TLS handshake. Run `npm run bench` separately for the comparable deployment and recovery baseline.

## Rehearsal results · December 16, 2026

The local run passed 88 tests with zero skips and 100% line, branch and function coverage for the compiled engine and CLI. The independent package installation and 30 standard acceptance checks passed. The isolated run added two successful ACME authorizations, renewal refusal with the wrong TXT record, a new live certificate, and three browser histories after rollback and restart. Each customer still had a single $13.85 receipt. The service files passed systemd unit verification. The rehearsal called the timer command directly and simulated the renewal window. It did not wait for a scheduled system service or contact a public issuer.

Two intermittent failures surfaced during verification. A new worker could answer while a retiring worker still accepted requests. Earvin now checks the old worker's inherited listening descriptor before declaring the handoff. The PostgreSQL outage test also caught a cancelled liveness poll overwriting a completed readiness failure. Earvin now preserves the last observed result on cancellation.

The same-cafe HTTPS test recorded 2,919 warm menu reads per second through the edge and 2,826 through loopback across 6,000 measured reads per path. Their ranges overlapped. These measurements support comparable performance on this machine.

| Measurement | Optimized Phase 8 | Phase 9 |
| --- | ---: | ---: |
| Plan in process | 30.80 ms | 9.38 ms |
| Plan via CLI | 56.83 ms | 52.04 ms |
| Signed build | 5,407.58 ms | 5,408.16 ms |
| Local approval through drain | 244.92 ms | 254.76 ms |
| Local rollback confirmation through drain | 1,099.26 ms | 1,118.23 ms |
| Committed recovery | 69.64 ms | 71.90 ms |
| Remote enrollment on loopback | 35.27 ms | 38.83 ms |
| Remote preflight on loopback | 4.03 ms | 11.90 ms |
| Remote approval through drain | 258.35 ms | 263.28 ms |
| Remote rollback through drain | 1,122.04 ms | 1,129.10 ms |
| Single candidate menu reads/s | 3,650 | 3,148 |
| Two-worker menu reads/s | 3,959 | 3,633 |
| Two-worker cart edits/s | 201 | 189 |
| Inner NGINX menu reads/s | 2,671 | 2,500 |
| Inner NGINX cart edits/s | 204 | 180 |

Remote preflight had the largest relative increase. The five Phase 9 trials ranged from 3.72 to 17.72 ms, compared with 3.06 to 14.65 ms previously. The [follow-up comparison](phase-09-performance.md) separates fresh and reused connections and measures original and updated signed releases against one database. The baseline exercises the existing private listeners independently of the new HTTPS proxy. Raw measurements live in `artifacts/phase-09.json` and `artifacts/https/menu.json`. The local check summaries live in `artifacts/phase-09/`.
