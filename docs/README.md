<!-- Start here to find the procedure for a release or incident. The last section groups the historical measurements by the question each experiment tested. -->

# Earvin operator guide

Start with [the guided terminal workflow](../README.md). The [advanced Linode guide](linode.md) covers the separate signed deployment mode. The [architecture guide](architecture.md) shows where a release goes and which processes handle requests.

For a guided site, start with [what belongs in Git](../README.md#keep-credentials-off-github), [rollback](../README.md#see-what-changed-and-roll-back) or [guided recovery](../README.md#restore-a-guided-site). To contribute, [follow a guided deploy](../README.md#trace-a-guided-deployment) and try the catalog test.

The numbered guides record how Earvin grew. Early examples use a single cafe and describe the checks available at the time. For a new application, read the [signed route requirements](phase-11.md) before building. Rebuild any older release you intend to serve if it lacks those routes, including a rollback target.

## Choose the right recovery procedure

The table below covers the signed release engine. A guided SSH site uses the commands linked above.

| What happened? | Where to start |
| --- | --- |
| The new code is wrong and the database is healthy. | [Preview a rollback](phase-06.md). Compare the live digest with the proposed starting point. The earlier code will read today's database. |
| Someone stopped the console cleanly. | [Resume a retained release](phase-06.md) from the same persistent store. Review the proposed digest before confirming. |
| The console vanished during a switch. | [Reconnect on the same running host](phase-07.md). Keep the store and temporary files intact. Compare the journal with the live generation before deciding whether to act. |
| The host or database is gone. | [Restore an encrypted backup](phase-15.md) into a fresh database. Check customer records, reconcile later writes and approve traffic separately. Prepare the key and test a restore while the original host is healthy. |

If a checkout lost its reply, look up the original order before retrying. A deployment trace can tell you which release took traffic. Only the application can tell you whether the order was paid.

## Take a release from source to traffic

1. **Review the inputs.** The [original release contract](phases-00-01.md) explains the clean checkout, version inventory and plan fingerprint. Use the [application guide](phase-11.md) to decide which pages, guarded APIs and actions to expose.
2. **Keep the right identifiers.** The [archive format](phase-02.md) explains the double build and signature. Use the plan fingerprint for `--expect` and the SHA-256 of the complete signed archive for `--digest`. The build report calls these `provenance.plan` and `digest`. Check each guide's variable assignments before copying commands. The remote examples call the plan `PLAN` and the archive hash `DIGEST`. The recovery examples call them `DIGEST` and `SHA256`.
3. **Prepare the store once.** Follow [first boot](phase-04.md) for an empty database. Keep the same application keys across releases. If a worker starts but never becomes ready, follow the [private candidate checks](phase-03.md) through the database, browser assets and smoke script.
4. **Stage and approve.** Use the [local traffic console](phase-05.md) to watch an old checkout finish as new requests move to the replacement. For a separate server, follow [owner setup and operator enrollment](phase-08.md). Review both identifiers before approval.
5. **Check the visitor path.** Follow [DNS and certificate setup](phase-09.md) for one hostname or [shared HTTPS setup](phase-12.md) for several. If a release or rollback changes routes, refresh the affected host and test the changed paths.

## Investigate a report from a user

- **Which release is answering?** Read a [release report and request trace](phase-10.md). A rollback can bring back the same digest under a new generation. The report checks the current service. The trace follows one earlier request.
- **Why does one page fail?** Run [full domain status](phase-13.md) as the edge owner. A quick check can pass while the orders page is broken. The HTTPS walk runs locally, so check public reachability from another network as well.
- **Did it recover before I looked?** Read [incident history](phase-14.md). Only the monitor records observations. A manual status check leaves no history, and a gap between samples can hide a short outage.

## Reproduce a result

Use a source checkout for the example manifests, smoke scripts, tests and benchmarks. Follow the [repository setup and independent checks](../README.md#run-the-independent-checks) from the project root. Paths under `artifacts/` refer to local outputs. A comparison against another checkout executes its code, so use a trusted reference.

| Question | Measurements to compare |
| --- | --- |
| Why does a fresh command cost more? | [Git reads and coordinator recovery](phase-08-performance.md), [fresh and reused TLS connections](phase-09-performance.md) and [repeated plans and preflight](phase-11-performance.md) |
| Do simultaneous users share work? | [One busy board versus six independent viewers](phase-12-performance.md) and [paired menu and board trials](phase-15-tuning.md) |
| How much does checking sites affect visitors? | [Full and quick snapshots](phase-13-performance.md), [incident journal writes in a separate process](phase-14-performance.md) and [the later monitoring comparison](phase-15-tuning.md) |
| How long does a restore take? | [Recovery drill timings](phase-15-performance.md) cover small local databases. Budget separately for a new host, file transfer, record checks and traffic approval. |
