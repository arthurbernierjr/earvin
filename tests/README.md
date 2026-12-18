# Testing Earvin

Run these commands from the repository root with Node 24. Each npm test script below builds the CLI and engine first. The tests import those compiled modules from `dist/`. The [project guide](../README.md) covers installation and host prerequisites.

## Check the first deployment instructions

After the build, the [catalog exercise](../README.md#make-a-first-contribution) runs just the README case in [guide.mamba](guide.mamba). It reads the actual examples, uses disposable Git state and verifies how the runtime reader handles a forced add. This is a small place to start before setting up the full test stack.

## Choose a test

| Command | What it exercises |
| --- | --- |
| `npm test` | [suite.mamba](suite.mamba) registers the Node tests, including signed builds, real PostgreSQL and NGINX processes, interrupted deployments and recovery. |
| `npm run coverage` | Runs the same suite with Node coverage thresholds for compiled code under `dist/`. |
| `npm run test:install` | [consumer.mamba](consumer.mamba) packs and installs Earvin in a temporary npm project, then tests the installed command through deployment, recovery and controller restart. |
| `npm run acceptance` | Runs the [Goat Cafe browser exercises](acceptance/README.md) directly, on two private workers and through a switching proxy. |
| `npm run acceptance:recovery` | Runs [backup.mamba](backup.mamba) separately, including recovery of both apps after losing the source cluster. |
| `npm run acceptance:server` | [server.mamba](acceptance/server.mamba) installs the npm package and keeps customer sessions active while a private agent and receiver deploy and roll back both applications. |
| `npm run acceptance:https`, `npm run acceptance:todos`, `npm run acceptance:shared` | Exercise a [local certificate authority and HTTPS edge](https/README.md) with the cafe, the task board or both. |
| `npm run acceptance:all` | Runs recovery, the three cafe exercises and the three HTTPS scenarios. The installed-package test and [disposable VM](vm/README.md) have separate entry points. |

For a short walkthrough, `npm run example` prints doctor and plan results for a scratch checkout. `npm run example:release` also builds and transfers an archive. It keeps the unpacked app, signed bytes, public key and verification report together under a fresh `artifacts/release-*` directory.

## Follow a release through the suite

1. [fixture.mamba](fixture.mamba) commits a clean copy of a spec app in a temporary Git repository. [planning.mamba](planning.mamba) checks the manifest, Git identity, dependency pins and approval fingerprint. [routes.mamba](routes.mamba) checks path declarations at both ends of the transfer.
2. [portable.mamba](portable.mamba) passes the archive and public key to an independent receiver. [release.mamba](release.mamba) changes bytes, metadata and file paths to test each verification step, including failures with a valid signature.
3. [candidate.mamba](candidate.mamba) starts real workers, tests first boot and qualification, and follows promotion through rollback. [observe.mamba](observe.mamba) isolates socket and readiness behavior. [menu.mamba](menu.mamba) checks how the reference cafe shares reads across concurrent requests.
4. [interrupt.mamba](interrupt.mamba) kills a controller at named checkpoints and compares live traffic with the recovered journal. [storage.mamba](storage.mamba) checks catalog migration and Linux write counts. [diagnostics.mamba](diagnostics.mamba) checks history limits and how reports handle an unidentified server.
5. [remote.mamba](remote.mamba) exercises pairing, preflight and remote approval. [domain.mamba](domain.mamba) supplies controlled DNS and TLS responses. [monitor.mamba](monitor.mamba) follows incidents through recovery and reopens the journal offline.

## Guided deployment and recovery

[rescue.mamba](rescue.mamba) exercises the menu with a temporary home, Git checkout and simulated SSH transport. It verifies version approval, ciphertext, large uploads, managed stores and real local PostgreSQL and MongoDB restores. Provide MongoDB server and database tools on PATH or under the ignored `artifacts/tools/mongo/` directory. The tests never need a cloud database.

Run `npm run acceptance:portable` to exercise all six guided recipes with real local NGINX and PM2. [The portable rehearsal](acceptance/portable.mamba) replaces SSH, systemd and privileged accounts with isolated directories and listeners. It recovers a lost site, stages a version, promotes it, rolls back and discards a second candidate.

## Fixture boundaries

Run as a regular Linux user. The suite uses PostgreSQL 15 or newer, Git, OpenSSL, an isolated build environment, NGINX and Linux `/proc`. Prepare both spec applications and their cached dependencies before running signed builds. Browser exercises also need Playwright Chromium. The tests create their own clusters and keys. They do not need production application credentials.

Three files require a parent process. [listen.mamba](listen.mamba) expects the loopback preload and IPC channel, [runner.mamba](runner.mamba) deliberately kills itself during an interruption test, and [offline.mamba](offline.mamba) changes DNS resolution in the child CLI. Run them through their owning tests.

Generated screenshots, receipts and timelines live under `artifacts/` relative to the working directory. Repeated runs can replace files with the same name. Save a run's evidence before repeating a scenario if you want to compare results.
