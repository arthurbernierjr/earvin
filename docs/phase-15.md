<!-- Prepare the independent keys and receipts before a server loss. Follow the encrypted snapshot through offline verification and a private restore into a new database. -->

# Recover a lost application and its database

**Using the guided CLI?** Follow [Back up a guided site](../README.md#back-up-a-guided-site) for `earvin backup DOMAIN`. The procedure here uses a signed archive, a public key and an approved plan.

A customer paid for lunch and started another order. The server died. Rolling back to yesterday’s release can recover the menu code. Where do the paid receipt and open cart come from?

Earvin packages a signed release and a snapshot of **one dedicated PostgreSQL database** in an encrypted file. Take one backup per application. A shared HTTPS listener does not make two applications one recovery point.

```text
  Approved archive ── verify publisher, plan and digest ─┐
                                                       ├─ encrypt ─► private backup
  Dedicated database ── check identity and dump data ───┘                 │
                                                                         │
  Independent key + trusted receipts ─────────────────────────────────────┘
                                   │
                         authenticate offline
                                   │
                      restore into a NEW database
                                   │
               check marker, schema, readiness and smoke
                                   │
                       publish recovered archive
                                   │
                  operator checks customer records
                                   │
                      separate traffic approval
```

## Prepare while the application is healthy

Use the same Linux and Node target as the release. Install PostgreSQL client tools compatible with the source and destination. The recovery CLI defaults to `/usr/lib/postgresql/16/bin`. Set `EARVIN_PG_BIN` to another trusted absolute directory containing `psql`, `pg_dump`, `createdb` and `pg_restore` if necessary. In a checkout, use `dist/cli/earvin.js` in place of `earvin`.

Use a private directory outside Git and the web root. In a **new** key directory, generate one key with the following commands. Preserve that key independently before taking the first backup. Never overwrite an old key to make a new one.

```sh
umask 077
KEY_DIR=$(mktemp -d "$HOME/earvin-keys.XXXXXXXX")
KEY="$KEY_DIR/recovery.earvin-key"
openssl rand -out "$KEY" 32
```

Earvin requires 32 raw bytes in an owner-only regular file with one link. A password, a hex string and the Ed25519 signing key are unsuitable. Record which key belongs to each snapshot. Test that another authorized operator can retrieve it. Losing it makes the data unrecoverable.

Keep these items separately from the backup.

- The trusted Ed25519 public key `PUBLIC`, approved plan fingerprint `DIGEST` and release SHA-256 `SHA256` from the [build](../README.md). The original private signing key is unnecessary for recovery.
- Both original runtime secrets, `SECRET` and `KOFU_SESSION_KEY`, in your secret manager. The recovery key alone cannot reproduce customer sessions.
- Host configuration, service units, domain ownership records, certificates, deployment permissions and any external uploads. The backup excludes this infrastructure, monitor history, other databases and PostgreSQL cluster roles.

## Capture and authenticate

Set `ARCHIVE` to the signed build serving the application. Have your secret manager supply the two runtime keys and `POSTGRES_URI` for its seeded database. The URI needs an explicit role and database name. Use `sslmode=verify-full` for network connections. Explicit `sslmode=disable` is supported for localhost, 127.0.0.1 or a private Unix socket. The only supported query parameters are `host` for a socket directory, `port` and `sslmode`. Do not embed database credentials in shell arguments.

Choose a new file under a private directory you control, with enough space for the entire snapshot. Pause schema changes and deployments until capture finishes. Ordinary application writes can continue during the [PostgreSQL snapshot](https://www.postgresql.org/docs/16/app-pgdump.html).

```sh
BACKUP="$HOME/cafe-$(date -u +%Y%m%dT%H%M%SZ).earvin-backup"
earvin backup --archive "$ARCHIVE" --public-key "$PUBLIC" \
  --expect "$DIGEST" --digest "$SHA256" --key-file "$KEY" --out "$BACKUP"
```

Save the returned `checksum` as `BACKUP_SHA256` in a trusted record. It identifies this encrypted file. The separate `digest` identifies the release. Copy the encrypted file off the source machine to private storage with version retention. Check the **copy** on a recovery machine by setting `BACKUP` to the copied file and using the original receipt.

```sh
earvin backup-verify --backup "$BACKUP" --checksum "$BACKUP_SHA256" \
  --public-key "$PUBLIC" --expect "$DIGEST" --digest "$SHA256" --key-file "$KEY"
```

For a new release, require `layout: matched` in the offline result. This means the signed model fingerprint and the saved database identity agreed, including the seventh field for model layout. It cannot tell you whether a dump will restore or whether the tables still have the expected physical schema. Check those on a separate PostgreSQL cluster.

An older encrypted snapshot can report `layout: unrecorded`. Keep the old keys and release pins. Rehearse its restoration in isolation and check a known customer record. To capture another backup, first rebuild and qualify the compatible application with a signed layout. An older release without that fingerprint cannot create a new backup with this CLI.

Expect `authenticated`, the application ID, release digest, checksum and creation time. This check needs no database. It authenticates the container, checks its structure and verifies the signed application. Only a restoration exercises the database. The creation time records packaging after the dump. It is not a transaction timestamp.

## Restore on a clean, isolated host

Use only backups from a trusted source. [PostgreSQL restores can execute code from the source](https://www.postgresql.org/docs/16/app-pgrestore.html). Keep the replacement cluster private, prevent outbound production side effects and fence the failed writer before cutover. Check the source and destination with a second operator. Set `POSTGRES_URI` to an existing **maintenance database on the replacement cluster**, commonly `postgres`. The recovery role needs permission to create a database. Restore the original pair of runtime secrets. Use a new database name and an unused archive path.

```sh
RECOVERED="$HOME/cafe-recovered.earvin"
earvin restore --backup "$BACKUP" --checksum "$BACKUP_SHA256" \
  --public-key "$PUBLIC" --expect "$DIGEST" --digest "$SHA256" \
  --key-file "$KEY" --target cafe_recovered --out "$RECOVERED"
```

Earvin checks the stored application, schema, origin, binding versions and key proof before creating a database from `template0`. It imports the dump in one transaction under the recovery role without replaying object owners, privileges or tablespaces. Review access grants before exposure. Earvin checks the restored marker and starts the signed app privately. Earvin compares the running models with the database identity and any layout signed into the release. Wardell checks the physical schema when it connects. Earvin runs the signed readiness and smoke checks and stops the private worker before writing the release file.

**Look for `restored`, the correct target, the original digest and the expected pass count.** Both example applications require three passes. Configure the application connection for the newly restored database, never the maintenance database. Check representative records and permissions. Do not run `state-init` or `state-seed`. Reconcile writes since the snapshot with any independent order records before approving the [traffic switch](../README.md). Earvin never reroutes live requests during restore.

If a target or output already exists, choose a new one. On failure after database creation, quarantine the new database and review it before deciding whether to remove it. Earvin never drops it automatically. After an interruption inspect the output directory for an unpublished private `.earvin-recovery-*` directory. Treat a recovered release as plaintext. Never serve the directory.

## Plan for data loss and rehearse

Choose a backup interval based on how much recent work you can afford to lose. This command captures a snapshot. It provides no continuous WAL replay, scheduling, offsite transfer or automatic failover. A later write may be absent even if the backup command was still running. Retain earlier verified copies until the replacement has passed a drill. Rotate the recovery key for new snapshots and retain old keys for the matching retention window.

The v1 format uses AES-256-GCM with a fresh 12-byte nonce and a 16-byte tag. The format marker is authenticated. Earvin [finishes authentication](https://nodejs.org/api/crypto.html#decipherfinaloutputencoding) before interpreting the encrypted header, signed release or custom-format dump. The dump stays in memory and passes through pipes. Budget several times the combined size in RAM. The compressed release limit is 64 MiB and the custom dump limit is 128 MiB. Each client command has a three-minute timeout. Run the CLI separately from the request handler. For larger databases use a database-level recovery plan.

Run `npm run acceptance:recovery` after preparing both examples. Each drill destroys the disposable source cluster, archive and unpacked tree, restores to another cluster and restarts PostgreSQL. Todo checks a completed task, a second viewer, a later missing write and a stale revision. Goat Cafe checks the paid order, a $2.85 open cart and a second checkout. Run `npm run bench:recovery` to time three captures, offline checks and fresh restores per app. Include host provisioning, backup transfer, validation and traffic approval separately in your own recovery estimate.
