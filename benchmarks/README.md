# Measuring Earvin

Run from the repository root on the same host you use for the [test suite](../tests/README.md). The workloads exercise actual applications and verify their responses. A failed check stops the run. Keep the JSON under `artifacts/` together with the Node version, application revisions and host configuration when comparing runs.

## Choose a workload

| Command | Measurements |
| --- | --- |
| `npm run bench` | [baseline.mamba](baseline.mamba) measures planning, signed builds, verification, unpacking, cafe reads and edits, restarts, switching and recovery. [remote.mamba](remote.mamba) repeats the switch over an authenticated loopback connection. |
| `npm run bench:approval` | [approval.mamba](approval.mamba) stages and promotes the same two cafe archives on both coordinators. Set `EARVIN_REFERENCE` to a trusted, compiled checkout. Each of eight trials per build starts with a new catalog. The timing separates staging, approval, and their combined duration. With eight samples the nearest-rank p95 is the single slowest observation. |
| `node --max-old-space-size=96 -r mambascript/register benchmarks/guided-backup.mamba` | [guided-backup.mamba](guided-backup.mamba) measures local upload framing and authenticated extraction with a 256 MiB file. Use a private TMPDIR with at least 3 GiB free. It compares every restored byte and excludes Git, database and network time. |
| `npm run bench:recovery` | [disaster.mamba](disaster.mamba) records encrypted backup, offline verification and restore times for three snapshots of each app. The last restored database also undergoes a restart and customer checks. |
| `npm run bench:https` | [https.mamba](https.mamba) compares six authenticated menu readers on the inner listener and the HTTPS edge after the cafe's price change. |
| `npm run bench:todos` | [todos.mamba](todos.mamba) reads a twenty-task board with six workers and serializes updates to one task, checking each new revision. |
| `npm run bench:shared` | [shared.mamba](shared.mamba) measures both sites separately and together. [status.mamba](status.mamba) measures status, monitoring and dashboard rendering, then checks how each operation affects customer throughput. |

The three HTTPS commands run inside the [isolated HTTPS rehearsals](../tests/https/README.md). They require the same DNS, certificate, browser and namespace tools. Start them through npm so the local issuer and disposable stores exist when measurement begins.

## Read the numbers

[series.mamba](series.mamba) runs ten warm-up actions per worker, then five measured rounds. Each worker awaits its own response and assertions before starting the next action. Six workers at 100 actions per round yield 3,000 timed observations. The latency fields use nearest-rank percentiles over those observations. `roundsPerSecond` holds each round's completed actions per second, and `medianPerSecond` summarizes those five rates.

In a paired application run, [listener.mamba](listener.mamba) alternates the two builds in a balanced order. Each build contributes eight trials with five rounds each. The comparison uses the median of all 40 round rates. Earlier reports with 20 rates per build used half as many trials. Each trial still exercises the same requests.

Each shared pair consists of a menu read and a Todo list read started together. Its timer ends when both responses pass their checks. Three workers can therefore have three requests in flight per site. Compare pair rates with other pair rates. Dashboard rendering uses microseconds, while operator calls and request latencies use milliseconds.

Compare the same boundaries across runs. CLI planning includes process startup. Resident planning reuses a loaded engine. Staging includes qualification, so read it alongside approval and drain time. The shared-worker restart includes PostgreSQL. Remote measurements stay on loopback and exclude wide-area network latency.

## Compare two builds

Use a trusted, already compiled reference checkout. These comparisons load its JavaScript and may run its CLI and signed applications. Build the current checkout first with `npm run build`. In the commands below, set `REFERENCE` to the earlier checkout's absolute path.

```sh
node -r mambascript/register benchmarks/compare-plans.mamba "$REFERENCE"
node -r mambascript/register benchmarks/preflight.mamba "$REFERENCE"
EARVIN_REFERENCE="$REFERENCE" npm run bench:https
EARVIN_REFERENCE="$REFERENCE" npm run bench:todos
EARVIN_REFERENCE="$REFERENCE" npm run bench:shared
```

[compare-plans.mamba](compare-plans.mamba) requires identical fingerprints for the same scratch commit on both engines. [preflight.mamba](preflight.mamba) uses [paired.mamba](paired.mamba) to separate enrollment, normal preflight and fresh TLS connections. The cafe and Todo comparisons use [listener.mamba](listener.mamba) to alternate edge configurations against a common database. The shared comparison uses separate monitor journals for the two builds.

**Check the edge configuration before comparing dashboards.** Both dashboard versions must recognize the same generated site configuration. RC.2 and RC.3 use different upstream settings, so each correctly rejects the other's file even with healthy applications. Run `npm run bench:shared` with `EARVIN_REFERENCE` unset for this upgrade. The individual Todo and cafe comparisons can alternate their own edge configurations, so keep the reference for those and for approval.

When upgrading an existing edge, run `earvin domain renew "$EDGE"` as the edge owner with the required DNS proof and privileges. Check every site with `earvin domain status "$EDGE"` using the same Earvin version. A current certificate can be reused when refreshing the configuration. Keep the old binary available until the refreshed configuration and customer checks pass.

For an application comparison, set `BUNDLE` to a trusted earlier cafe bundle containing the signed r042 and r044 archives, their JSON reports and `trusted.pem`. Both reports must declare `https://cafe.earvin.test` and a route contract. [compare.mamba](compare.mamba) runs the earlier and current pairs on one store. Passing the optional reference checkout adds planning, preflight and NGINX trials.

```sh
node -r mambascript/register benchmarks/compare.mamba "$BUNDLE" "$REFERENCE"
```

To isolate the NGINX server-name hash setting on one Todo release, use `EARVIN_COMPARE_TODO=yes npm run acceptance:todos`. [compare-edge.mamba](compare-edge.mamba) restarts and probes each configuration before measuring the same board.

## Remote approval on the same machine

Run `EARVIN_REFERENCE=/absolute/path/to/trusted-build npm run bench:remote-approval` with a built reference and its installed dependencies. The reference runs code, so use a checkout you trust. Both versions must provide the same `trial` interface in `remote.mamba`. Four rounds run previous, current, current, previous. Each of the sixteen private deployments starts with its own certificate, operator and active cafe. Each version receives the same two signed releases. Inspect the individual observations in `artifacts/phase-16/remote-approval.json`. The median describes a typical switch. With eight samples per version the reported p95 is the slowest observation. Loopback cannot predict internet latency or Linode disk speed.

## Many names on one listener

After the build, run `EARVIN_NGINX=/path/to/nginx node -r mambascript/register benchmarks/vhosts.mamba`. The trial starts a temporary NGINX listener on loopback, loads 200 site blocks from the Ubuntu recipe and checks the expected route header and forwarded host for each name. An unknown host must receive 404. The test deliberately shares one HTTP origin to isolate routing. It does not measure memory for 200 Node apps or exercise certificate issuance.
