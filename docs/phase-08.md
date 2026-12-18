<!-- Set up the private agent and receiver, then follow a paired operator through staging and approval. Check the revocation scope here before replacing a lost profile. -->

# Send a tested cafe release to your own server

Imagine you have two files called `cafe.earvin`. One passed checkout in Chromium yesterday. The other came from this morning’s build. The filenames tell you nothing about which one you approved. Keep the plan fingerprint and the archive SHA-256 from the test run. Earvin checks both against the signed bytes on the receiving server. It never rebuilds the application there.

```text
Build machine                         Your private Linux VM
┌─────────────────┐                  ┌──────────────────────────┐
│ tested archive  │    TLS 1.3       │ earvin                   │
│ paired CLI      ├─────────────────►│ certificate + grants     │
└─────────────────┘                  └─────────────┬────────────┘
                                         private Unix socket
                                     ┌─────────────▼────────────┐
                                     │ earvin-app               │
                                     │ verify → stage → approve │
                                     │ retained release catalog │
                                     └─────────────┬────────────┘
                                                   ▼
Private cafe requests ──────────────► NGINX on loopback
                                          ├── r042 ──┐
                                          └── r044 ──┴── PostgreSQL
```

The two decisions belong to different people, even if you do both jobs. The owner chooses the machine, app, signing key, database and operator. The operator chooses which trusted build to run. One paired profile controls the configured cafe. Anyone with that profile can deploy or roll back its approved code. Keep it private.

## Owner setup

Use a dedicated, trusted Linux x64 VM with systemd, glibc, the matching Node 24 runtime, PostgreSQL and NGINX with the HTTP substitutions module (`--with-http_sub_module`). Use a private management network. The cafe stays on loopback. The HTTPS certificate below is for the deployment endpoint only.

1. Install the built Earvin package and its production dependency under `/opt/earvin`. Check that `/usr/local/bin/node /opt/earvin/dist/cli/earvin.js --help` works. The application user should only be able to read the installation. Copy the two packaged `systemd/earvin-*.service` files to `/etc/systemd/system/`. Review paths before enabling either unit.
2. Create separate non-login accounts `earvin` with primary group `earvin` and `earvin-app` with primary group `earvin-link`. The agent unit adds `earvin-link` as a supplementary group. Keep everyone else out of that group. The socket is inside `/run/earvin-link`. Neither unit needs root privileges or a shell.
3. Create `/var/lib/earvin-agent` owned by `earvin` with mode 0700. Place a dedicated TLS private key in `host.key` (0600) and its certificate in `host.crt`. The certificate must identify the exact management hostname or IP in its subject alternative names. Distribute the invitation using a separate authenticated, confidential channel. The CLI verifies the certificate chain, host name and exact leaf fingerprint. Certificate replacement requires a new invitation and profile.
4. Keep the build signing key off this host. Supply its trusted public key and the current JSON binding versions in owner-controlled files readable by `earvin-app`. For the fixture the inventory is `{"POSTGRES_URI":1,"SECRET":1,"KOFU_SESSION_KEY":1}`. Put the actual values only in the private cafe environment. Use distinct, stable keys for Wardell and Kofu.
5. Before the first deployment, follow [the database procedure](phase-04.md) as the application account. Approve initialization and seeding separately using the trusted first archive. Both steps are local owner operations. For a populated database, check compatibility and backups first. A remote stage never initializes or seeds the database.

Create root-owned mode 0600 environment files. These examples use reserved names and addresses. Replace them with the private server’s settings. The receiver’s application name and origin must match the signed manifest.

```ini
# /etc/earvin/agent.env
EARVIN_ADDRESS=192.0.2.10
EARVIN_AGENT_PORT=9443
```

```ini
# /etc/earvin/cafe.env
EARVIN_APPLICATION=goat-cafe
EARVIN_SITE=https://goat.codedysseus.example
EARVIN_PORT=18080
EARVIN_PUBLIC_KEY=/etc/earvin/release-public.pem
EARVIN_VERSIONS=/etc/earvin/bindings.json
# Add POSTGRES_URI, SECRET and KOFU_SESSION_KEY here before starting.
```

The units keep agent credentials and cafe state in separate directories. The receiver and its trusted cafe processes share the application account. This design assumes the owner trusts the signed application with that account’s data. Use a separate machine for untrusted workloads. The agent has no remote commands for arbitrary paths, shells, SQL, changing service units or editing another site.

```sh
systemctl daemon-reload
systemctl enable --now earvin-agent.service
systemctl is-active earvin-agent.service earvin-receiver.service
```

Run the following as the agent account, using a new output filename. The site URL and the management URL serve different purposes.

```sh
earvin invite /var/lib/earvin-agent https://192.0.2.10:9443 /var/lib/earvin-agent/first.invite
```

An invitation contains a bearer secret, the endpoint and its public certificate. It expires in five minutes. Check the two machines’ clocks. The database holds hashes of invitations and paired tokens. The agent consumes the invitation in one conditional update.

## Operator workflow

Choose a private location outside the project for both files. Set `ARCHIVE`, `PLAN` and `DIGEST` from the verified build report and file. The plan is `provenance.plan` and the archive hash is `digest`. The inner content digest identifies a different value.

```sh
earvin enroll "$INVITATION" "$PROFILE"
earvin remote "$PROFILE" preflight
earvin remote "$PROFILE" stage "$ARCHIVE" "$PLAN" "$DIGEST" cafe-044
earvin remote "$PROFILE" status
```

Look for `ready` and compare the staged digest with the tested archive. The old digest should still be in `observed` if a release was already running. Check the planned site, binding versions and operator decision before approving.

```sh
earvin remote "$PROFILE" approve "$DIGEST" cafe-044
earvin remote "$PROFILE" status
earvin remote "$PROFILE" releases
```

A successful switch reports `active` with the expected observed digest. The old worker drains existing requests. An operator can use `discard` to abandon a pending candidate or review. A release ID such as `cafe-044` identifies a single request. Reuse it only when retrying the same request. Choose a fresh ID after a recorded rejection or discard.

Preflight checks for at least 768 MiB free on both the catalog and temporary filesystems, 512 MiB free host memory, and either an unoccupied cafe listener or a verified active generation. It runs again for staging and approval. These limits provide a minimum reserve for two slots. They cannot predict peak application memory, cgroup limits or storage consumed by other services later. The agent admits one transfer at a time and limits the body to 64 MiB. An interrupted upload never reaches the receiver until its entire body arrives.

## If something changes

| Situation | Operator response |
| --- | --- |
| Connection drops | Check `status` and `releases` first. A lost reply can follow a completed operation. Use `reconcile` to recheck an ambiguous switch. |
| The listener is busy | Identify the service using that port. Pick a free port for a new store. Leave an unrelated site running. |
| Low space or memory | Recover capacity outside the release store. Repeat preflight. Keep the retained archives and the current generation intact. |
| Roll back | Run `earvin remote "$PROFILE" rollback "$PREVIOUS_DIGEST"`. Review the returned plan, then run `earvin remote "$PROFILE" confirm "$APPROVAL"`. Existing orders and prices stay in PostgreSQL. |
| Clean receiver restart | For an idle session with retained releases, request `resume`, review its digest, then `confirm` its fresh token. A clean stop takes the cafe offline until this step. Restarting only the agent leaves the receiver running. |
| Operator loses their profile | As the agent account run `earvin revoke /var/lib/earvin-agent`. This invalidates **every** paired operator and outstanding invitation. Issue replacements individually. The agent checks access again after reading the upload. Revoking cannot undo work already handed to the receiver. |

## What was exercised

Run `npm run coverage`, `npm run test:install`, `npm run acceptance` and finally `npm run bench` after [local setup](../README.md). Coverage includes all compiled CLI and engine modules. The benchmark times five local switches and five authenticated loopback switches. Each uses the same two signed builds and includes old-worker retirement. Loopback does not measure internet transfer speed.

The additional VM harness is separate and requires a disposable guest. It is deliberately absent from the npm package.

- On the host, `node -r mambascript/register tests/vm/build.mamba "$BUNDLE"` builds r042, deliberately unhealthy r043 and r044 with one disposable signing identity. The healthy archives must both pass the full local Wardell API journey. The harness exports their exact bytes, reports and the public key.
- For the isolated KVM run, the guest used two virtual CPUs, 3 GiB RAM, a 3 GiB disposable disk, PostgreSQL 16, Node 24 and the shipped units. The test-only guest fixture expects a fresh image, the sentinel described in `tests/vm/guest.mamba`, service accounts 900–902, the initial seed archive and public configuration under `/fixture`. The owner console uses a separate serial device. Never install this fixture on a real server. It deliberately fills the test disk and restarts services.
- The host harness expects the private control socket named `control`, a fresh `invite` and a second unused ticket named `expired` in the run directory. Forward loopback ports 39443, 39080 and 39090 to the agent, a test-only proxy to the cafe, and an independent HTTP site returning `separate-site` followed by a newline. Run `node -r mambascript/register tests/vm/deploy.mamba "$RUN" "$BUNDLE"`. The test waits out the unused ticket’s actual lifetime.
- Three real Chromium sessions start on r042, submit orders on r044 and reload receipts on r042. A new price survives rollback and a database restart. The test also checks interrupted delivery, wrong digest, failed readiness, disk pressure, invitation reuse and expiry, revocation, service identities and the other site. The restart is a service and database restart within the VM. No public domain or cloud account participates.
