# Repeat the isolated Goat Cafe test

This is a destructive test fixture for a fresh, disposable Linux guest. Use a new image for every run. Do not use a developer workstation, an existing database or a customer machine as the guest. Keep the image, deployment credentials and control socket in a mode 0700 temporary directory outside Git. There is no cloud account or inbound public route.

## Which process runs where

| File | Runs on | Role |
| --- | --- | --- |
| [build.mamba](build.mamba) | Host | Prepares three signed cafe archives, reports and a shared verification key. Use the default origin for this VM. |
| [guest.mamba](guest.mamba) | Guest only | Initializes the store and accepts a fixed set of test operations on the second serial device. The `low` operation fills the guest's root disk until about 384 MiB remains. |
| [control.mamba](control.mamba) | Host | Sends a single console command through `$RUN/control` and waits for the matching acknowledgement. |
| [deploy.mamba](deploy.mamba) | Host | Uses the paired HTTPS agent for release operations and the separate console for test faults. Checks the neighboring site as well as the cafe. |
| [todos.mamba](todos.mamba) | Host | Prepares the two Todo archives for the [isolated HTTPS tests](../https/README.md). The Goat Cafe guest does not need them. |

The private control socket and the forwarded agent port serve different purposes. If the agent responds but a console command times out, inspect the second serial device and its socket mapping. The console helper waits for `DONE-` followed by the exact command name. Guest setup prints `READY` after starting the agent.

## Prepare the signed input

From the repository root, complete the local prerequisites in the [README](../../README.md), set `BUNDLE` and `RUN` to two new private directories, and run the following on the host.

```sh
npm run build
node -r mambascript/register tests/vm/build.mamba "$BUNDLE"
node_modules/.bin/mamba --strict -p tests/vm/guest.mamba > "$RUN/guest.js"
```

The builder generates distinct r042 and r044 applications plus a signed r043 with failing readiness. It exercises the healthy archives locally and deletes the temporary signing key. Copy only `trusted.pem`, `r042.json` and `r042.earvin` from the bundle to the guest’s `/fixture`. The owner needs that first archive for the initial schema and menu. The guest deletes its copy before the receiver starts. Every subsequent stage transfers bytes through the paired agent.

## Guest contract

The reference run used an x64 KVM guest with two vCPUs, 3072 MiB RAM, a sparse 3 GiB ext4 root disk, systemd, a working clock, loopback, a private network interface and two serial devices. Provide these guest dependencies before boot.

| Resource | Required setup |
| --- | --- |
| Software | Matching Node 24 at `/usr/local/bin/node`, NGINX at `/usr/sbin/nginx` with HTTP substitutions, PostgreSQL 16 under `/usr/lib/postgresql/16/bin`, BusyBox with `httpd`, `chown` and `fallocate`, and systemd-socket-proxyd. |
| Accounts | UID/GID 900 postgres, 901 earvin, UID 902 earvin-app with GID 902 earvin-link, 903 earvin-site. Include earvin in earvin-link. Keep the accounts non-login. |
| Installation | Copy the compiled `dist` tree and production `node_modules` under `/opt/earvin`. Install the two packaged units. Let the fixture start them after database setup. |
| Fixtures | Put the compiled guest.js under `/fixture`. Put the single word `disposable` in `/fixture/earvin-test-only`. Copy the inventory from r042.json’s `provenance.candidate.versions` to `/fixture/bindings.json`. Start with an empty PostgreSQL data directory. |
| Identity | Provide a fresh localhost TLS key and certificate in `/var/lib/earvin-agent`. Set a subject alternative name of IP 127.0.0.1 for the forwarded agent. Set `EARVIN_ADDRESS` to the guest’s private interface address and `EARVIN_AGENT_PORT=9443` in `/etc/earvin/agent.env`. The guest generates its own application secrets. |
| Neighbor | Serve `/sibling/index.html` containing exactly `separate-site` and a newline with BusyBox httpd as earvin-site on guest port 8090. |
| Cafe | Use a guest socket unit on port 8080 with systemd-socket-proxyd forwarding to 127.0.0.1:18080 as earvin-site. This exposes the loopback cafe solely inside the test network. |

Compile the guest with the same compiler as the host. Run it in a test-only systemd service after basic.target, using the following service settings. Keep stderr on the first console. The second serial device handles a fixed set of fixture operations. No network service exposes those controls.

```ini
[Service]
ExecStart=/usr/local/bin/node /fixture/guest.js
StandardInput=tty
StandardOutput=tty
TTYPath=/dev/ttyS1
StandardError=file:/dev/console
```

## Run and collect evidence

Before boot, issue two invitations against the offline guest’s authentication directory. Copy that directory **including the SQLite database** into the fresh image. Keep both invitation files on the host. Start the guest promptly so enrollment completes inside five minutes.

```sh
node dist/cli/earvin.js invite "$GUEST_AUTH" https://127.0.0.1:39443 "$RUN/invite"
node dist/cli/earvin.js invite "$GUEST_AUTH" https://127.0.0.1:39443 "$RUN/expired"
```

Use restricted guest networking with host loopback forwards 39443 → 9443, 39080 → 8080 and 39090 → 8090. Attach guest serial port two to a Unix socket named `$RUN/control`. Start the fixture, neighbor and cafe socket at boot. Once both Earvin units are listening, run the acceptance driver.

```sh
MAMBA_TYPECHECK=error node -r mambascript/register tests/vm/deploy.mamba "$RUN" "$BUNDLE"
```

Expect the browser receipts at 1440, 834 and 390 pixels before the final expiry check. Keep the VM running until the last PASS line. The driver lets the second invitation expire in real time. Only retain the test results and synthetic screenshots in `artifacts/remote`. Shut down the disposable VM and discard its image, temporary keys, invitation files and profile.
