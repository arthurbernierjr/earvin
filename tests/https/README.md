# Local HTTPS rehearsals

Run from the repository root through [tests/https.mamba](../https.mamba). It prepares the signed inputs before creating a network that contains only loopback. The modules in this folder expect that isolated environment.

| Command | Scenario |
| --- | --- |
| `npm run acceptance:https` | [cafe.mamba](cafe.mamba) checks host and certificate validation, loses and restores DNS proof during a rollout, then rolls back and restarts with the same customer receipts. |
| `npm run acceptance:todos` | [todos.mamba](todos.mamba) keeps multiple viewers and tabs open through a route change. It checks revision conflicts, stale tabs and the availability of `/api/board` before and after refresh and rollback. |
| `npm run acceptance:shared` | [shared.mamba](shared.mamba) runs both hosts on one IP with independent certificates, release stores and databases. It checks route changes, DNS failures and a Todo database outage against the other host and the incident journal. |

## How isolation works

1. The launcher builds the required archives using the [VM bundle helpers](../vm/README.md). It creates temporary home and resolver files, chooses the scenario and passes the original network namespace ID to `unshare`.
2. [network.mamba](network.mamba) confirms the new namespace has a different ID and only the loopback interface. It enables local listeners on ports 53, 80 and 443 inside that namespace and launches Bubblewrap. The host filesystem is mounted read-only except for the test workspace and evidence directory.
3. [issuer.mamba](issuer.mamba) starts Pebble, retrieves its temporary certificate authority root and configures child-process trust for Node, OpenSSL and Chromium. Certbot talks to Pebble on loopback. The selected scenario serves local DNS records and actual HTTP-01 challenges through NGINX.
4. The scenario exercises the application, closes its services and returns to the issuer. The launcher removes the temporary workspace. Screenshots remain under `artifacts/https/`. Shared runs also save HTML dashboards and screenshots under `artifacts/https/status/`.

## Host requirements

Start with the [project prerequisites](../../README.md) and Playwright Chromium. The Linux host must allow user, network and PID namespaces and provide `unshare`, `setpriv`, `ip`, `bwrap`, `/usr/sbin/dnsmasq`, OpenSSL and curl. The launcher accepts executable paths in `EARVIN_NGINX`, `EARVIN_CERTBOT`, `EARVIN_PEBBLE` and `EARVIN_CERTUTIL`. Set `EARVIN_PG_BIN` to the PostgreSQL tools directory if discovery needs help.

If startup fails before the first DNS check, inspect the namespace and tool errors first. Running a scenario directly bypasses the temporary resolver, isolated listeners and local trust setup it depends on.
