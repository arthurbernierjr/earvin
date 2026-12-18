# Application acceptance tests

Run `npm run acceptance` from the repository root to follow Goat Cafe through three exercises in order. Prepare the cafe dependencies with `npm run setup:cafe` and install Playwright Chromium as described in the [project guide](../../README.md). The fixtures use a temporary PostgreSQL cluster on a private Unix socket. Set `EARVIN_PG_BIN` to select a PostgreSQL 15+ installation. The switch exercise also needs NGINX.

## Six deployment recipes

Run `npm run acceptance:portable` on Linux with Git, npm, PM2, curl, ss, Bash and NGINX available. Set `EARVIN_NGINX` to the executable if needed. [portable.mamba](portable.mamba) uses temporary local Git repositories, private ports and an isolated PM2 home. It exercises a static build, an npm service, a dependency-free Node entry, plain MambaScript, Kofu and both Wardell starter layouts. Run the Todo fixture setup first. The framework cases reuse its installed modules offline and supply a temporary session key. The two Wardell starter cases use SQLite. It rotates synthetic settings and checks the HTTP response and PM2 dump. The test substitutes local paths, user switching, systemd and the SSH connection. It makes no changes to a remote server.

## What each exercise proves

| Entry point | What changes | Evidence to inspect |
| --- | --- | --- |
| [cafe.mamba](cafe.mamba) | Runs the built spec app, a relocated signed copy and a supervised candidate. Each run checks asset bytes, the API and a browser restart. | `artifacts/cafe/`, `artifacts/relocated/` and `artifacts/candidate/` |
| [shared.mamba](shared.mamba) | Two releases share a database on separate ports. They edit one cart and race to pay it. A committed price change must reach both menus while the old quote survives. | `artifacts/shared/` and the final SQL comparison of the paid order |
| [switch.mamba](switch.mamba) | NGINX keeps r042 active when r043 fails readiness. It admits r044 while an old checkout drains, then rolls back and resumes using retained bytes. | `artifacts/nginx/` contains screenshots, `timeline.json` and the HTML and PNG release receipt. |

The [browser driver](browser.mamba) builds three independent carts at 1440, 834 and 390 pixels. It waits until all carts exist before running the change callback. Each customer pays for two burgers and a taco. [rollback.mamba](rollback.mamba) checks the original $13.85 payments against stored cents after a new customer's burger changes to $8. [receipt.mamba](receipt.mamba) displays the archive, commit and generation identifiers from the four successful activations.

## Check the installed package through the remote agent

Run `npm run acceptance:server` separately for [server.mamba](server.mamba). It installs an npm tarball in a clean project and deploys Todo and Goat Cafe in turn. The agent holds the TLS identity, and only the receiver gets application credentials. Three clients check real customer data while the operator submits a mismatched approval, promotes the correct digest and rolls back. The same sessions must work after receiver restart and reviewed resume. The final check revokes the operator's access.

The customer loop defaults to 120 seconds per application. Set `EARVIN_SOAK_SECONDS` to a nonnegative integer to adjust that window. The exercise waits for the operator sequence as well as the clients, so a short window can finish before the last traffic change.

## Reuse the fixtures

- [runtime.mamba](runtime.mamba) starts Wardell directly. [private.mamba](private.mamba) supplies app credentials and approves initialization and seeding for one digest. [postgres.mamba](postgres.mamba) owns the cluster and its stop/start callback. Finish asynchronous work inside the callback so cleanup happens after the last request.
- [twins.mamba](twins.mamba) builds the release pair with one temporary signer. The optional third build fails private readiness. [crash.mamba](crash.mamba) lets the interruption tests kill the coordinator while the parent keeps the application requests alive.
- [contract.mamba](contract.mamba) exercises the cafe through HTTP. Its Wardell journey leaves a paid receipt and an open dessert order for later checks. [tasks.mamba](tasks.mamba) keeps a Todo viewer's cookie and CSRF token together so each action runs as the same viewer.
- [disaster.mamba](disaster.mamba) runs both applications through encrypted backup, offline verification and restore into another cluster. Run `npm run acceptance:recovery` for the recovery and rejection cases.

## Binding versions

[bindings.json](bindings.json) is strict JSON consumed directly by the CLI. Its three values are positive integer versions for `POSTGRES_URI`, `SECRET` and `KOFU_SESSION_KEY`. Keep these in sync with `refs` in [fixture.mamba](../fixture.mamba). The credentials themselves are generated at runtime and stay outside the plan.
