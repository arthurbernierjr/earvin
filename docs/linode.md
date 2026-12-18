<!--
First installation of Goat Cafe on an empty, dedicated Linode. Follow the
machine labels to keep the signing key on the workstation and the database
credentials on the server. A separate SSH tunnel lets the operator enroll,
approve a release and check HTTP privately before publishing DNS records.
The public steps request a real certificate. A test receipt gives the owner
a record to check during the restore drill and the first code rollback.
-->

# Advanced setup for signed Goat Cafe releases

**Looking for the guided CLI?** Open the [project guide](../README.md) and start with `earvin .`. That workflow manages Git, PM2 and NGINX for you. This page is for operators setting up the separate signed receiver, deployment approvals and restore drills. Use a dedicated host for each mode.

By the end of step 8 you can fetch the cafe through an SSH tunnel and prove which signed file serves it. You can stop there without publishing DNS records. Step 9 opens the site to the public and requests a real certificate. Step 10 uses a test receipt to check recovery. Goat Cafe simulates payment. Use disposable customer data throughout.

This walkthrough uses the private release candidate on **one fresh Linux x64 server**, a non-root SSH login with sudo, and a Linux x64 build machine. Keep a separate SSH session open for recovery. Check the SSH host key against a trusted console before sending files. Restrict SSH to your own address. Keep PostgreSQL, the agent and the application listener private. Open public TCP 80 and 443 only for the public step.

**Stop on any failed command.** Use Bash. Keep the workstation shell open so its variables survive. Commands headed *Server* run in the SSH session. Do not paste the whole page into either machine. These are single-install instructions. Repeating the setup over an existing app can replace keys and break customer sessions.

### Know which terminal you are in

| Terminal | Where you type | When you use it |
| --- | --- | --- |
| A | Your workstation, starting in the Earvin repository | Build and sign. The last command in step 3 opens a server shell in this same window. Step 7 returns you to the workstation. |
| B | A second workstation window | Start the tunnel in step 7. Leave it running through approval and rollback. |
| C | A separate emergency SSH session | Keep this open so you can still inspect the machine if a service fails. |

Keep a private note of the server login, the **absolute Earvin repository path**, the printed **LAB directory**, the signed origin and both release hashes. Never put credentials or invitation contents in those notes. Keep your cloud firewall closed to web traffic during setup. The package installer may briefly start the default web server.

### Choose a stopping point

* **No server changes.** Finish through the local archive verification in step 3. Skip the SSH check in step 1 and stop before the transfer block. A hostname under `.test` works for this exercise. A real hostname later requires its own reviewed commit, plan and signed archive.
* **Private server test.** Complete step 8. You should see the expected digest and HTTP 200 through the tunnel. No DNS changes or certificate order are required.
* **Public trial.** Continue only after the private checks pass. Step 9 publishes the site. Step 10 checks whether a receipt survives a code rollback.

## 1. Match the machines

**Workstation.** From the Earvin repository, check Node 24, npm 11 installed beside that Node binary, Git, jq, OpenSSL, nano and the C library. The build needs `/usr/bin/bwrap` from Bubblewrap and permission to create unprivileged user and network namespaces. Run the build as your normal user. If policy blocks the namespace check, use a compatible isolated builder. On the server run `uname -m` and `getconf GNU_LIBC_VERSION` too. The example build used x86_64 and glibc 2.35, as on Ubuntu 22.04 x64. A newer server with different glibc needs a matching build environment. The kit carries your exact Node binary. The server compares platform, architecture, Node patch version, ABI and glibc with the build report. Do not edit the report to get around a mismatch.

```bash
uname -m
getconf GNU_LIBC_VERSION
node -v
npm -v
type -P git jq openssl nano ssh scp curl tar sha256sum
test -x "$(dirname "$(node -p process.execPath)")/npm"
/usr/bin/bwrap --unshare-all --ro-bind / / /usr/bin/true
```

For a server trial only, verify the remote host key before accepting it and compare the two machines.

```bash
read -rp 'SSH login (user@address): ' HOST
ssh "$HOST" 'uname -m && getconf GNU_LIBC_VERSION && systemctl --version'
```

Choose a new lower-case hostname you control, such as `cafe.your-domain.com`. It becomes part of the signed plan. Leave DNS alone for now. You need a trusted npm cache or registry access for the locked packages, including Wardell, Kofu and MambaScript 2.0.4. If a private package is missing, ask for the matching release artifacts. A sibling checkout or a replacement lock file would change the build.

## 2. Build the kit and prepare a clean cafe

**Workstation.** Start in the full Earvin source checkout. Set `WORK` to the absolute path of an existing private directory outside the repository, with room for several builds. Check with `mountpoint` before choosing an external drive. The kit builder runs its copied Node binary there, so the volume must allow execution. Use a fresh directory for each rehearsal. The kit contains Earvin and Node. The cafe travels separately.

```bash
EARVIN_ROOT=$PWD
CLI=$EARVIN_ROOT/dist/cli/earvin.js
read -rp 'Absolute path to private work directory: ' WORK
[[ "$WORK" = /* && -d "$WORK" ]]
umask 077
export TMPDIR="$WORK"
LAB=$(mktemp -d "$WORK/earvin-deploy.XXXXXXXX")
printf 'Keep this directory private: %s\n' "$LAB"
APP=$LAB/app
npm ci --ignore-scripts
npm run kit -- "$LAB/earvin.tgz"
mkdir "$APP"
set -o pipefail
tar -C spec/goat-cafe --exclude=.wardell --exclude=node_modules --exclude=.git --exclude='.env*' -cf - . | tar -C "$APP" -xf -
cp tests/acceptance/bindings.json "$LAB/"
cd "$APP"
nano earvin.mamba
```

Replace only `https://goat.codedysseus.example` with your HTTPS origin, without a path, port or trailing slash. Save. Check the staged file list for anything private. Use your own Git identity for the commit. This repository stays local.

```bash
git init -b main
git add .
git diff --cached --stat
```

Read the staged list before committing. If it includes secrets, dependencies or generated files, stop here.

```bash
git commit -m 'Configure my cafe origin'
export EARVIN_NPM_CACHE="$(npm config get cache)"
npm ci --ignore-scripts
git status --short
```

Expect an empty status. A clean commit pins what you intend to ship. The install also warms npm's cache for the two offline builds.

## 3. Sign one release

**Workstation.** The three values in `bindings.json` are version numbers. The actual database address and keys will live on the server. Generate the signing key **only for the first release**. Keep it private. Before clearing the work directory, save the key in protected long-term storage, back it up separately and preserve the app's Git history and release records.

```bash
cd "$LAB"
(set -C && openssl genpkey -algorithm ED25519 > signer.pem)
chmod 600 signer.pem
(set -C && openssl pkey -in signer.pem -pubout > release-public.pem)
node "$CLI" doctor --dir "$APP" --bindings bindings.json
node "$CLI" plan --dir "$APP" --bindings bindings.json --json >plan.json
PLAN=$(jq -er .fingerprint plan.json)
jq '.details | {source, production: .configuration.production, secretVersions}' plan.json
```

Review the commit, origin, branch and version numbers before signing. The build checks the plan fingerprint again.

```bash
node "$CLI" build --dir "$APP" --bindings bindings.json --sign-key signer.pem \
  --expect "$PLAN" --out app.earvin --json >report.json
SHA=$(jq -er .digest report.json)
node "$CLI" verify --archive app.earvin --expect "$PLAN" --digest "$SHA" --public-key release-public.pem
jq '.provenance | {application,target, candidate: .candidate.origin}' report.json
printf 'Plan %s\nArchive %s\n' "$PLAN" "$SHA"
```

Verify the hostname, application and target. The plan describes what to build. The archive digest identifies the actual bytes. You need both. **Stop here for an offline rehearsal.** Keep this terminal for enrollment if you are proceeding with a server trial.

**Workstation, terminal A.** Transfer only the named files. The first copy of the app lets the owner initialize a database before granting remote access.

```bash
sha256sum earvin.tgz report.json plan.json app.earvin release-public.pem bindings.json >SHA256SUMS
sha256sum SHA256SUMS
ssh "$HOST" 'mkdir -m 700 earvin-first'
scp earvin.tgz report.json plan.json app.earvin release-public.pem bindings.json SHA256SUMS "$HOST:earvin-first/"
ssh "$HOST"
```

## 4. Prepare the empty VM

**Server.** Compare the first hash with the one still on the workstation. Every file must then print `OK`. Stop if you see existing services on the requested ports, an existing Earvin install, an unknown database cluster or a shared web server. The next steps assume an unused machine.

```bash
cd "$HOME/earvin-first"
sha256sum SHA256SUMS
sha256sum -c SHA256SUMS
sudo ss -lntp
sudo test ! -e /opt/earvin && sudo test ! -e /etc/earvin && echo 'Empty installation paths'
```

Continue only after you see `Empty installation paths`, verified checksums and no conflicting listeners. An existing installation needs inspection before you touch it.

```bash
sudo apt update
sudo apt install -y nginx openssl certbot curl jq postgresql-common
```

Only on this new, dedicated machine, stop the default NGINX service. Earvin starts its own NGINX processes. Check the PostgreSQL packages your host already offers.

```bash
sudo systemctl disable --now nginx.service
apt-cache policy postgresql-16
```

If you see a candidate version, skip this next block. Otherwise follow the [PostgreSQL Ubuntu instructions](https://www.postgresql.org/download/linux/ubuntu/) to add the repository. Review the setup prompt before agreeing.

```bash
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt update
```

Install PostgreSQL 16. Check that the cluster is online on 5432 and leave it accessible only locally.

```bash
sudo apt install -y postgresql-16
pg_lsclusters
sudo install -d -m 0755 /opt/earvin /etc/earvin
sudo tar --no-same-owner --no-same-permissions -xzf earvin.tgz -C /opt/earvin
sudo chmod -R a+rX /opt/earvin
NODE=/opt/earvin/node
EC=/opt/earvin/dist/cli/earvin.js
"$NODE" "$EC" --help
(cd /opt/earvin && ./node -r mambascript/register tools/check-host.mamba "$HOME/earvin-first/report.json")
```

Look for `"ok": true`. This checks the target, NGINX modules, OpenSSL and at least 768 MiB free on the installation and temporary volumes. The receiver independently requires 768 MiB free on each of its store and temporary volumes and 512 MiB of free memory at preflight, staging and approval. Allow additional space for the database, five releases and backups. The host check alone cannot validate a signature or a firewall.

## 5. Separate the accounts and set the keys

**Server.** The agent authenticates the operator. The receiver runs the app. Only the edge listens publicly. The agent joins the receiver's socket group through its service unit. Use [PostgreSQL peer authentication](https://www.postgresql.org/docs/16/auth-peer.html) on the local Unix socket. The following query must show `earvin-app` and `earvin_cafe`. If it fails, inspect the cluster's local authentication rules. Never set a blanket trust rule.

```bash
sudo groupadd --system earvin-link
sudo useradd --system --user-group --no-create-home --shell /usr/sbin/nologin earvin
sudo useradd --system --gid earvin-link --no-create-home --shell /usr/sbin/nologin earvin-app
sudo useradd --system --user-group --no-create-home --shell /usr/sbin/nologin earvin-edge
sudo install -d -m 0700 -o earvin -g earvin /var/lib/earvin-agent
sudo install -d -m 0700 -o earvin-edge -g earvin-edge /var/lib/earvin-edge
sudo install -d -m 0750 -o root -g earvin-link /var/lib/earvin-bootstrap
sudo install -m 0644 release-public.pem bindings.json /etc/earvin/
sudo install -m 0640 -g earvin-link app.earvin /var/lib/earvin-bootstrap/
(cd / && sudo -u postgres createuser -p 5432 earvin-app)
(cd / && sudo -u postgres createdb -p 5432 --owner=earvin-app earvin_cafe)
(cd / && sudo -u earvin-app psql -h /var/run/postgresql -p 5432 -d earvin_cafe -c 'select current_user, current_database()')
```

The management certificate identifies the loopback endpoint the operator will reach through SSH. Put its expiry on your calendar. Replacing it requires fresh enrollment. The public site's renewal timer handles only the customer certificate.

```bash
AUTH=/var/lib/earvin-agent
sudo -u earvin test ! -e "$AUTH/host.key" && sudo -u earvin test ! -e "$AUTH/host.crt" &&
  sudo -u earvin openssl req -x509 -newkey rsa:3072 -nodes -days 365 \
  -subj /CN=localhost -addext subjectAltName=IP:127.0.0.1 \
  -keyout "$AUTH/host.key" -out "$AUTH/host.crt"
sudo chmod 600 "$AUTH/host.key"
ORIGIN=$(jq -er .provenance.candidate.origin report.json)
PLAN=$(jq -er .fingerprint plan.json)
SHA=$(jq -er .digest report.json)
printf '%s\n' "$ORIGIN" "$PLAN" "$SHA"
```

Compare these values to the workstation. Stop if they differ. Run this block once, with shell tracing disabled. Keep an encrypted copy of the environment separately. The initialized database checks both application keys and all three binding versions. Changing the environment and inventory alone will prevent startup.

```bash
set +x
printf '%s\n' EARVIN_ADDRESS=127.0.0.1 EARVIN_AGENT_PORT=9443 |
  sudo bash -c 'umask 077; set -C; cat > /etc/earvin/agent.env'
sudo bash -c 'umask 077; set -C; cat > /etc/earvin/cafe.env' <<SETTINGS
EARVIN_APPLICATION=goat-cafe
EARVIN_SITE=$ORIGIN
EARVIN_PORT=18080
EARVIN_PUBLIC_KEY=/etc/earvin/release-public.pem
EARVIN_VERSIONS=/etc/earvin/bindings.json
POSTGRES_URI=postgresql://earvin-app@localhost/earvin_cafe?host=%2Fvar%2Frun%2Fpostgresql&port=5432&sslmode=disable
SECRET=$(openssl rand -hex 48)
KOFU_SESSION_KEY=$(openssl rand -hex 48)
SETTINGS
sudo stat -c '%a %U %n' /etc/earvin/{agent,cafe}.env
```

Both files should show `600 root`. The shell refuses to overwrite existing files. If one already exists, stop and check the installation history. Never regenerate the application keys to troubleshoot startup.

## 6. Prove the app works before starting the services

**Server.** Run each operation as the receiver account with the same environment systemd will use. Check the digest against the workstation again. Run the first two operations only on the empty cafe database. The first creates the tables. The second loads seven categories and 22 dishes. The last starts a temporary candidate and stops it after the probes. If the initialization stops partway through, inspect [the store procedure](phase-04.md) before doing anything else.

```bash
cd /
PINS=(--archive /var/lib/earvin-bootstrap/app.earvin --expect "$PLAN" --digest "$SHA" --public-key /etc/earvin/release-public.pem)
BOOT=(sudo systemd-run --pipe --wait --collect --uid=earvin-app --gid=earvin-link --property=EnvironmentFile=/etc/earvin/cafe.env "$NODE" "$EC")
"${BOOT[@]}" state-init --approve-init "${PINS[@]}"
"${BOOT[@]}" state-seed --approve-seed "${PINS[@]}"
"${BOOT[@]}" candidate --check "${PINS[@]}"
```

Install all the service and timer definitions. Point them at the kit's Node binary. Start only the receiver and the agent. Check both are active. At this point there is no public website.

```bash
for unit in /opt/earvin/systemd/earvin-*.{service,timer}; do
  sed 's|/usr/local/bin/node|/opt/earvin/node|g' "$unit" | sudo tee "/etc/systemd/system/$(basename "$unit")" >/dev/null
done
sudo systemd-analyze verify /etc/systemd/system/earvin-*.{service,timer}
sudo systemctl daemon-reload
sudo systemctl enable --now earvin-receiver.service earvin-agent.service
sudo systemctl is-active earvin-receiver.service
sudo systemctl is-active earvin-agent.service
sudo ss -lntp | grep 9443
```

The last line should bind only to `127.0.0.1:9443`. A failed check means stop here. Read `sudo journalctl -u earvin-agent -u earvin-receiver -n 60 --no-pager` privately.

## 7. Pair your workstation

**Workstation, second terminal.** Start [a local SSH forward](https://man.openbsd.org/ssh.1) to each private listener. Enter the same SSH login. Leave this terminal open. A quiet connection is normal. If either port is in use, fix the conflict first. Use the same local port every time you reopen this profile.

```bash
read -rp 'SSH login (user@address): ' HOST
ssh -NT -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 \
  -L 127.0.0.1:39443:127.0.0.1:9443 -L 127.0.0.1:39080:127.0.0.1:18080 "$HOST"
```

**Server, original SSH session.** Create a single-use ticket for the address seen from the workstation. You have five minutes to claim it. The command below exits the original SSH shell and leaves the separate tunnel running.

```bash
sudo -u earvin "$NODE" "$EC" invite "$AUTH" https://127.0.0.1:39443 "$AUTH/first.invite"
sudo install -m 0600 -o "$(id -un)" "$AUTH/first.invite" "$HOME/earvin-first/first.invite"
exit
```

**Workstation, original shell.** Treat the resulting profile like an SSH private key. The CLI pins the server's certificate. If enrollment fails, inspect the clock, port and certificate. Use a new ticket filename if the first one expires. Never disable TLS checks.

```bash
cd "$LAB"
scp "$HOST:earvin-first/first.invite" .
chmod 600 first.invite
node "$CLI" enroll first.invite operator.json
REMOTE=(node "$CLI" remote "$LAB/operator.json")
"${REMOTE[@]}" preflight
```

Expect `{"paired":true}` and then a receiver with `"state":"idle"`. A preflight failure is a reason to fix the host before uploading. Clean up the consumed ticket copies after pairing. Save the profile in protected storage before clearing the work directory.

## 8. Make the first release serve privately

**Workstation.** Use one unique request ID per intended deployment, up to 80 letters, digits, underscores or hyphens. Expect `"state":"ready"` from stage. Compare its `fingerprint` and `digest` with the local values. The trace shows phases and digests. Check the signed origin in your verified build report. If a reply goes missing, inspect `status` and the trace before acting again.

```bash
"${REMOTE[@]}" stage app.earvin "$PLAN" "$SHA" cafe-001
"${REMOTE[@]}" trace cafe-001
jq '.provenance.candidate.origin' report.json
printf 'Plan %s\nDigest to approve: %s\n' "$PLAN" "$SHA"
```

When the digest matches your signed build, approve it.

```bash
"${REMOTE[@]}" approve "$SHA" cafe-001
"${REMOTE[@]}" report
curl -fsS -o /dev/null -w 'Cafe HTTP %{http_code}\n' http://127.0.0.1:39080/
```

Expect `health` to be `healthy`, `serving` to match the full archive digest and the last line to read `Cafe HTTP 200`. **You can stop here.** The tunnel carries this read privately. Use the real HTTPS origin for browser sign-in and checkout.

## 9. Give customers a public address

**Server, new SSH session.** Continue only with your own real hostname and public IPv4 address. Use `ssh "$HOST"` from the original workstation. Recreate these shell variables on every new server login. Keep the site directory absent until the first init.

```bash
ORIGIN=$(jq -er .provenance.candidate.origin "$HOME/earvin-first/report.json")
SITE=/var/lib/earvin-edge/site
EDGE=(sudo -u earvin-edge /opt/earvin/node /opt/earvin/dist/cli/earvin.js domain)
cd /
read -rp 'Server public IPv4 address: ' IPV4
"${EDGE[@]}" init "$SITE" "$ORIGIN" 18080 "$IPV4"
"${EDGE[@]}" records "$SITE"
```

At your DNS provider enter the exact A and `_earvin` TXT records printed. Some panels automatically append the zone. Check the resulting complete names. Keep the proof for renewal. For this IPv4-only walkthrough remove conflicting AAAA records for this new hostname and leave DNS proxying off. Wait for propagation. Rerun `records` to redisplay the proof, never `init`. Open TCP 80 and 443 in both the host and cloud firewalls for this site. [HTTP-01 validation](https://letsencrypt.org/docs/challenge-types/#http-01-challenge) needs port 80 again for renewal.

```bash
"${EDGE[@]}" check "$SITE"
sudo systemctl enable --now earvin-edge.service
sudo systemctl is-active earvin-edge.service
```

Proceed only after the DNS check succeeds. Review the [Let's Encrypt subscriber agreement](https://letsencrypt.org/repository/). The next block accepts the terms and requests a real certificate. Run it only if you agree. Use an address you monitor.

```bash
read -rp 'ACME contact email: ' EMAIL
printf 'EARVIN_ACCEPT_TERMS=yes\nEARVIN_ACME_EMAIL=%s\n' "$EMAIL" |
  sudo bash -c 'umask 077; set -C; cat > /etc/earvin/edge.env'
```

After the environment file is in place, start issuance. On retry, check the existing settings and begin here.

```bash
sudo systemctl start earvin-renew.service
"${EDGE[@]}" probe "$SITE"
"${EDGE[@]}" status "$SITE"
sudo systemctl enable --now earvin-renew.timer earvin-monitor.timer
sudo systemctl start earvin-monitor.service
"${EDGE[@]}" history "$SITE"
systemctl list-timers 'earvin-*'
```

If issuance fails, read `sudo journalctl -u earvin-edge -u earvin-renew -n 80`. Check the outside path to TCP 80, A, AAAA and TXT before retrying. Keep existing certificates. The first issuance starts HTTPS. A later certificate replacement or route change also needs to identify the existing listener under `/proc`. Verify that handoff separately using the [service guide](../systemd/README.md).

**From a different network**, open the real HTTPS URL on your phone. Verify the certificate, create a test account and order two hamburgers and a taco. Expect a total of $13.85. After checkout, refresh `/orders` and save the order number and total. The public cafe manifest allows `/orders` and `/orders/new`. Selecting a receipt in the app can change the browser address to `/orders/<id>`, which the public edge rejects on a direct visit. Return to `/orders` for the refresh.

## 10. Rehearse your first recovery

**Server.** Follow the [backup and recovery guide](phase-15.md) before proceeding. For the first release, the archive is `/var/lib/earvin-bootstrap/app.earvin`, the public key is `/etc/earvin/release-public.pem` and the plan and archive hashes are the values you recorded in step 3. Use the same `earvin-app` account and `cafe.env` as step 6 for capture. Restore on a separate cluster with a role that can create a database. Check the saved receipt there. Keep the recovery key, environment secrets and signing key securely away from the server. Exit the server shell and keep the tunnel open.

**Workstation, original shell.** Make one visible change. In the editor, replace `Your usual. And more.` with `Your recent orders.` in the history heading. Use the existing signing key, database and profile. Leave `SHA` set to the first archive digest for rollback.

```bash
cd "$LAB"
nano "$APP/app/kofu/routes.mamba"
git -C "$APP" diff -- app/kofu/routes.mamba
git -C "$APP" commit -m 'Update the order history heading' -- app/kofu/routes.mamba
node "$CLI" plan --dir "$APP" --bindings bindings.json --json >plan-002.json
PLAN2=$(jq -er .fingerprint plan-002.json)
jq '.details | {source, production: .configuration.production}' plan-002.json
```

Check the new commit and the unchanged hostname. Keep the second build and its report alongside the first.

```bash
node "$CLI" build --dir "$APP" --bindings bindings.json --sign-key signer.pem \
  --expect "$PLAN2" --out app-002.earvin --json >report-002.json
SHA2=$(jq -er .digest report-002.json)
node "$CLI" verify --archive app-002.earvin --expect "$PLAN2" --digest "$SHA2" --public-key release-public.pem
"${REMOTE[@]}" stage app-002.earvin "$PLAN2" "$SHA2" cafe-002
"${REMOTE[@]}" trace cafe-002
printf 'Plan %s\nArchive %s\n' "$PLAN2" "$SHA2"
```

When the candidate is ready and the hashes match, approve it. Expect `serving` to equal `SHA2`.

```bash
"${REMOTE[@]}" approve "$SHA2" cafe-002
"${REMOTE[@]}" report
```

Refresh `/orders`. Confirm the new heading and the same receipt before requesting a rollback preview.

```bash
"${REMOTE[@]}" releases
"${REMOTE[@]}" rollback "$SHA"
```

Read the proposed source and destination. Only if they match your intent, copy the fresh `approval` value into the hidden prompt. Use the same operator profile and the same running receiver.

```bash
read -rsp 'Reviewed approval token: ' APPROVAL
printf '\n'
"${REMOTE[@]}" confirm "$APPROVAL"
unset APPROVAL
"${REMOTE[@]}" report
```

Expect `serving` to equal the original `SHA`. Refresh `/orders` again. The old heading should return and the same $13.85 receipt should remain. Rollback switched the code while both releases used the same database.

## Reopen the workstation after pairing

Use this if terminal A was closed **after enrollment**. Reopen terminal B with the step 7 tunnel if necessary. In terminal A start from the same Earvin repository. Use the original private directory, never a new one. The following commands only read existing records and ask for status.

```bash
umask 077
CLI=$PWD/dist/cli/earvin.js
read -rp 'SSH login (user@address): ' HOST
read -rp 'Saved absolute LAB path: ' LAB
APP=$LAB/app
cd "$LAB"
export TMPDIR="$LAB"
export EARVIN_NPM_CACHE="$(npm config get cache)"
PLAN=$(jq -er .fingerprint plan.json)
SHA=$(jq -er .digest report.json)
REMOTE=(node "$CLI" remote "$LAB/operator.json")
"${REMOTE[@]}" status
```

If a second build already exists, recover `PLAN2` and `SHA2` from `plan-002.json` and `report-002.json` as in step 10. Read `trace cafe-002` before you decide what remains to do. A lost response can mean the change already succeeded.

## If you lose access

- **The tunnel closed.** Reopen it on the same ports and inspect `status`, `report` and `trace cafe-001` before repeating any action.
- **The server restarted.** Check both private units and PostgreSQL. After a clean stop, run `"${REMOTE[@]}" resume`, inspect the digest and use the confirmation procedure above with its new token. Enabled services alone do not guarantee that an app resumed.
- **The receiver reports reconciling.** Run `"${REMOTE[@]}" reconcile`. Keep the original store. If ownership remains uncertain after a crash, preserve logs and the catalog. Follow [interruption recovery](phase-07.md) or restore to a separate host. Never replay an approval to force progress.
- **A profile is lost.** On the server run `sudo -u earvin /opt/earvin/node /opt/earvin/dist/cli/earvin.js revoke /var/lib/earvin-agent`. This invalidates **every** profile and outstanding invitation for that agent. Pair authorized operators again with new filenames.
- **You finished testing.** Close the SSH tunnel with Ctrl+C. The remote app continues serving. Shutting the tunnel does not stop a public website or end VM billing.

The automated HTTPS rehearsal uses isolated Linux processes, a private certificate authority and disposable data. Verify your Linode's host configuration, public DNS, scheduled renewals and reboot behavior on that machine.
