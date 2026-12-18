<!-- Trace the two isolated builds into an Earvin/1 archive. The format section distinguishes the content hash from the signed file digest a receiver checks. -->

# Phase 2 · A release that travels

Ann orders lunch on her phone. Her browser needs the stylesheet and scripts that go with the page her server just sent. Shipping only the server bundle would leave her with a broken cafe. Earvin packages those files as one unit and checks the unit again before unpacking it.

## What a successful build means

1. Review the fingerprint from plan. Build repeats the checks and captures the bytes as they are compared with the committed Git blobs. The worker never copies the checkout or imports the developer's node_modules.
2. Run npm ci offline from the SHA-512 content cache, then npm run build and npm test. A separate clean production install omits development dependencies and bin links. Install hooks and implicit pre/post scripts are disabled. Projects that require native install hooks need another preset.
3. Read Wardell's selected directory. A random directory name would make two identical builds appear different. Derive a six-character directory suffix from the four output files and rewrite the pointer to match. The short name only serves Wardell's directory convention.
4. Repeat in a new workspace. Compare every byte of the compressed payload before signing. Any difference, failed script or missing required file stops the release.
5. Sign with Ed25519 and verify the result before writing a new file. On the receiver, compare the complete archive SHA-256, authenticate with an independently trusted public key, check the expected plan and runtime, and validate the inventory before extraction.

## What if a model changed?

Suppose a customer can now order at most 98 of any one dish. The old limit was 99. The database table might still look identical. Earvin asks Wardell for the model definitions in each isolated build and signs their fingerprint in `provenance.layout`. The [layout reader](../packages/engine/layout.mamba) constructs the factory from the production tree with temporary settings and no live database. It must be able to inspect the models before the app connects. Keep the factory quiet and move data-dependent work to startup. The builder expects one fingerprint on standard output. A log message on that stream stops the build.

At private startup, Earvin computes the fingerprint again from the real app. The signed release, running models and initialized store must agree. To change a database contract, prepare and rehearse a compatible migration separately.

The verified state says the archive passed these checks. Production approval, private candidate checks, traffic switching, database migration and rollback come later.

## Builder boundary

The tested builder uses Linux x64, glibc 2.35, Node 24.13.0, npm 11.6.2 and Bubblewrap. It expects a merged /usr layout with /usr/lib64 and an npm CLI installed next to node. Set EARVIN_NPM_CACHE to select a warmed npm cache or use the npm_config_cache setting. Direct launches otherwise use the user's default .npm directory. An empty cache fails closed.

The worker gets isolated namespaces, system utilities and libraries, a read-only Node and npm toolchain, temporary storage and a fresh environment. Only installation sees a read-only cache containing selected tarball bytes. Compilation can write to .wardell. Tests see a read-only project. Git metadata, the caller's home directory, runtime credentials and signing key are never mounted. Each invocation has a 90-second deadline. The CLI reports the failed stage and withholds script output. Reproduce the indicated script in a disposable development environment to diagnose failures.

This is a single-operator builder for reviewed projects. It has no tenant scheduling, disk quota, VM isolation or remote key service. Keep credentials out of source and package metadata. The private path filters and checks for some credential patterns cannot discover every hardcoded secret. The signed archive contains readable source and is not encrypted.

## What travels

| Input | Release contents |
| --- | --- |
| Wardell | app.mamba, MambaScript under controllers, database, models, routes, services and views |
| Kofu | .wardell/current.json, selected main.js, manifest.json, public/client.js and public/client.css |
| Runtime | package.json, package-lock.json, production node_modules and deploy/smoke.mamba |
| Evidence | Application, plan fingerprint, Git commit, lock digest, four package versions, builder format, npm version, target runtime, build count, model fingerprint and candidate settings |

The receiver checks the same platform, CPU architecture, Node patch version, ABI and glibc version. The current dependency policy handles positive OS and CPU selectors. This preset expects a styled Kofu build and matching installed versions for all applicable production lock entries. It does not support arbitrary project layouts. Root test files, frontend inputs, deployment configuration, ignored files, maps, other builds, npm's internal lock and development-only packages stay out. Vendor files such as licenses and examples can remain inside installed dependencies.

## Earvin/1 format

The file begins with the ASCII line Earvin/1 and a newline, then a 64-byte Ed25519 signature, then gzip bytes. The signed message is that same prefix followed by the gzip bytes. The decompressed first line is JSON containing provenance and a sorted list of path and length pairs. File contents follow in that order. The receiver rejects duplicate or unsorted names, invalid paths, impossible sizes and extra bytes. It creates a private directory exclusively, writes regular files and recreates only the Wardell and Mamba CLI links. It cleans up a partial extraction on a caught write failure. Use a trusted parent directory and a fresh destination.

Archive limits are 64 MiB compressed, 128 MiB expanded, 2 MiB for the JSON line, 20,000 entries and 32 MiB per file. The format is memory resident. The contentDigest identifies the unsigned compressed stream including provenance. The digest identifies the complete signed file. Keep the latter and the plan fingerprint in a trusted release record. Only the public key belongs on a receiver.

## Acceptance and measurement

Run the commands in the README. The acceptance suite starts the direct application, then boots a relocated release after deleting its disposable source checkout. Each gets a separate temporary PostgreSQL store, a single explicit seed and independent credentials. It checks the served asset bytes, ten routes, concurrent checkout, account boundaries and the three Chromium journeys. The same receipt must survive a restart and a new login.

The benchmark times three full CLI build commands with one signing key. Each command includes both clean builds. All three reports and signed digests must agree. Five verification and five unpack commands use fresh processes. The direct and relocated cafe then use the Phase 1 workloads sequentially. Differences on one machine can include scheduling and cache effects. Neither path has a proxy.

## Local evidence · December 15, 2026

The 50 Earvin tests passed without skips. Node reported 100% of lines, branches and functions across the compiled CLI and seven engine modules. This scope excludes the fixture, test harness and build helpers. The independently installed 19-file Earvin tarball also completed the signed transfer. Seven cafe domain cases passed. Both the direct and relocated applications passed all ten HTTP routes and kept the $13.85 receipt after restart and fresh login at 1440, 834 and 390 pixels.

Three CLI builds using one key produced the same signed digest across six isolated compilations. The 1,612-file archive measured 7,264,924 bytes. Median times were 5.88 seconds for the double build and signature, 134 ms for verification and 166 ms for verification plus extraction. The saved example used a separate key and matched the benchmark content digest.

| Local workload | Direct | Relocated |
| --- | ---: | ---: |
| Menu reads per second | 3,020.54 | 3,015.32 |
| Menu p95 | 3.55 ms | 3.70 ms |
| Cart edits per second | 235.70 | 247.35 |
| Cart p95 | 7.35 ms | 7.32 ms |
| Single restart | 188.61 ms | 197.26 ms |

The loaded planner median rose from 14.70 to 17.01 ms and fresh CLI planning rose from 56.74 to 63.96 ms compared with the earlier run. Track this on future runs. This comparison cannot establish a persistent slowdown or a speedup. All transfers ran on one host, without a remote agent or external service.
