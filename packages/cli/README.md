# Using the command entry points

[earvin.mamba](earvin.mamba) handles help, option checks, dispatch and process exit codes. A checkout uses `dist/cli/earvin.js` after the root build. An installed package exposes the same entry as `earvin`.

## Two files named earvin.mamba

The file in this folder is Earvin’s own command dispatcher. A file with the same name in the root of **your application** describes a deployment. Start with [the catalog recipe](../../README.md#keep-credentials-off-github) and merge [the ignore rules](gitignore.txt) into your application before creating private settings. `earvin init` writes a full Kofu + Wardell manifest. It leaves Git rules alone. For a plain Node service or static site, write the compact recipe directly.

## The guided terminal

Run `earvin history DOMAIN` to inspect a guided site. In [guide.mamba](guide.mamba), `releases` validates the returned records and asks for the exact domain only when changing traffic. In [ubuntu.mamba](ubuntu.mamba), `history` reads the active marker under a shared lock. The first line identifies the live route and Git commit. Each following line records a successful activation. The `rollback` operation rechecks the snapshot under an exclusive lock and uses the same NGINX switch as a deployment. A fingerprint in `retired` invalidates a reused PM2 slot. These records stay on the host, separate from the signed receiver’s journal.

[recipes.mamba](recipes.mamba) selects the maintained or custom recipe, checks dependencies and maps the project to a service or a static directory. [guide.mamba](guide.mamba) reads the folder and saved host, confirms the domain and controls SSH. [screen.mamba](screen.mamba) handles masked prompts and the arrow-key menu. [ubuntu.mamba](ubuntu.mamba) defines the installation, two PM2 slots, NGINX switch and checks. [dns.mamba](dns.mamba) finds the nearest DNS zone, checks the expected servers and records, then verifies HTTPS from the workstation. [portable.mamba](portable.mamba) prepares the npm build, PM2 launch and listener checks for Node or stages a directory for NGINX for static sites. [runtime-settings.mamba](runtime-settings.mamba) validates runtime keys and reads the operator’s ignored file into the SSH input stream. [site.mamba](site.mamba) preserves the loopback listener used by older static profiles. Start with the [project walkthrough](../../README.md).

[versions.mamba](versions.mamba) handles [staging and promotion](../../README.md#stage-a-version-before-launch). The server records a pending build under the site lock. Ubuntu returns a hash of the pending ticket. After confirmation the CLI sends the hash back. Ubuntu rechecks the ticket and active release before switching traffic. A second developer who discards and rebuilds the same version creates a new ticket. The original confirmation can no longer promote it.

For guided monitoring, [incidents.mamba](incidents.mamba) uses the same SSH and public probes as check. It keeps a private database per saved profile on the workstation. Run `earvin monitor DOMAIN` for one full observation or append `--watch` to repeat it in the foreground. Read `earvin incidents DOMAIN` offline. The shared [monitor engine](../engine/monitor.mamba) groups failures and keeps the last 64 changes. Only the signed edge uses its quick sampling path.

[rescue.mamba](rescue.mamba) handles the guided backup menu, private storage, Git reconstruction, offline verification and export. [snapshot.mamba](snapshot.mamba) reads the active slot and managed database over SSH. On a replacement it imports one Git commit and the database under separate unprivileged accounts. [guide.mamba](guide.mamba) then runs the deployment checks before replacing the local login profile. [streams.mamba](streams.mamba) handles the versioned encrypted file, including reading the original guided format. [external.mamba](external.mamba) runs PostgreSQL and MongoDB clients on the workstation and restores to a separate database. See [guided backups](../../README.md#back-up-a-guided-site) for the recovery drill.

## Check a project locally

Set `APP` to the application directory and `VERSIONS` to a JSON file containing one positive integer per declared binding. Keep connection strings and key values out of that file.

```sh
earvin doctor --dir "$APP" --bindings "$VERSIONS"
earvin plan --dir "$APP" --bindings "$VERSIONS" --json
```

If the project needs an initial manifest, `earvin init --dir "$APP" --origin "$ORIGIN"` reads [template.txt](template.txt) and creates `earvin.mamba` exclusively. Set `ORIGIN` to the intended HTTPS origin. Review the server, branch, schema and route lists, then commit the project before planning. Doctor can report several local problems in one run. Plan also checks the configured branch and committed files.

Use the plan's `fingerprint` for `--expect`. After building, use the outer `digest` for `--digest` and approval. The build report's `contentDigest` covers only the compressed payload.

## Choose the command channel

[traffic.mamba](traffic.mamba) reads one line at a time from a foreground session. With a trusted public key, a dedicated private store and runtime bindings already configured, start it with

```sh
earvin traffic --public-key "$PUBLIC" --port 18080 --store "$STORE" --bindings "$VERSIONS"
```

Read the initial reconciliation response. Enter `report` for a health sample, `releases` for retained digests or `trace REQUEST_ID` for the recorded steps of one request. To stage a new release, send one JSON object with `archive`, `fingerprint`, `digest` and an optional `requestId`. Compare the staged digest before entering `approve SHA256 REQUEST_ID`. A rollback or resume first returns a review token for `confirm TOKEN`. Closing stdin or entering `stop` shuts down the session and its listener.

[server.mamba](server.mamba) runs the persistent agent and receiver, plus pairing and remote commands. A paired client sends archive bytes to the private management endpoint. For an uncertain result, query `earvin remote "$PROFILE" trace "$REQUEST_ID"` and inspect `report` before deciding what to do. Keep the operator profile private.

Domain commands use positional arguments. Run `earvin domain status "$EDGE" --html` as the edge owner to produce a self-contained report. A nonzero exit can accompany a valid report showing a site that needs attention.
