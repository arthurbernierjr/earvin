<!-- This study separates Git inspection, coordinator recovery and cafe reads. See the old generation on a pooled socket for the reason proxy observations open fresh connections. -->

# Where deployment time goes

A slow plan keeps the operator waiting. A slow menu keeps a customer waiting. Recovery time measures a third thing. An order can finish successfully while the coordinator is reconnecting. The measurements below keep those costs separate.

## Four Git reads for a plan

Earvin asks Git for the directory prefix, commit and full branch name together. One tagged listing then describes the index and every untracked file in the project. Earvin compares the staged mode, blob ID and path against the committed tree. An unmatched entry on either side blocks planning.

Earvin still opens the files and hashes the bytes itself. That matters when someone marks a file `assume-unchanged`. Git can skip looking at the working file, but a builder must know which bytes will reach the server. At the end Earvin reads the identity again. Even switching to a second branch at the same commit invalidates the plan.

The planning test checks four Git invocations, down from seven. It also checks a nested directory, a staged-only file, a mode change and a branch switch. A time limit in a test would tell us more about the machine than the work the planner did.

## Reconnecting a live worker

A coordinator that died after committing an activation must authenticate the stored release before it finishes the switch. Earvin still verifies the archive SHA-256 and Ed25519 signature, decompresses the complete payload, validates its index, dependencies, platform and binding versions, and checks the live process and generation.

The gzip trailer gives a hint about the space needed for decompression. Earvin caps the initial chunk at 32 MiB and still limits total expansion to 128 MiB. A corrupt size field fails verification. The process reads its libc version once and returns fresh target objects. Preview and recovery skip an additional hash of the compressed content used only for reports. The report produced by verify or unpack still includes that hash.

## Checking the worker after a switch

The first browser acceptance run stopped during rollback because Earvin could not confirm the target after drain. A focused test then reproduced an old generation on a pooled HTTP socket. Asking a client to close a connection after the response does not guarantee a fresh connection for the request.

Each proxy observation now opens a new connection to the loopback listener, accepts only a 200 response with a literal true readiness value, caps the body at 4 KiB and keeps the 800 ms deadline. It follows no redirects. Earvin still compares both the digest and the generation with its checkpoint. If the new worker cannot be verified, the session enters reconciliation without committing the switch.

## Sharing one menu read

Two authenticated customers ask the same cafe for the same menu. If both requests arrive before the query starts, one Wardell query can serve both. Each application has its own queue. As soon as the query starts, Earvin’s Goat Cafe example removes that entry. It saves no menu between reads.

Suppose the first query starts while a hamburger costs $5.95. The owner changes the price to $8 before that query finishes. A later reader starts a separate query and can see $8 immediately. An earlier cart still holds its original quote. The tests check both outcomes, including concurrent reads from two different releases before either worker restarts.

This optimization belongs to the example’s customer-independent menu. Never share account details, carts or order histories this way. A menu that varies by customer, tenant or currency would also need separate queries. Authentication, order revision checks and PostgreSQL commit durability remain in place.

## Reading the benchmark

Run `npm run bench` after the checks in the [README](../README.md). Compare `artifacts/phase-08-optimized.json` with `artifacts/phase-08.json` and `artifacts/phase-07-optimized.json`. The repositories ignore these local results. The updated report retains all five throughput rounds and the three individual recovery samples.

The benchmark uses 30 in-process plans and 15 fresh CLI processes. Recovery deliberately kills a coordinator after commit and times reopening the store through confirmation of the active digest. The menu workload uses six concurrent readers. Cart edits use one writer and wait for each update. Both alternate between the two live workers. Every response is checked. Authenticated deployment timings include TLS over loopback and omit wide-area network latency.

## Results on Node 24.13

| Operation | Phase 7 optimized | Phase 8 | Phase 8 optimized |
| --- | ---: | ---: | ---: |
| In-process plan | 14.79 ms | 45.54 ms | 30.80 ms |
| CLI plan | 57.89 ms | 60.83 ms | 56.83 ms |
| Committed resume recovery | 102.61 ms | 116.30 ms | 69.64 ms |
| Shared menu reads per second | 5,188 | 3,757 | 3,959 |
| Shared cart edits per second | 198 | 155 | 201 |
| Local approval through drain | 256.81 ms | 243.09 ms | 244.92 ms |
| Local rollback preview | 85.66 ms | 87.77 ms | 57.81 ms |
| Local rollback confirmation through drain | 1,149.92 ms | 1,126.47 ms | 1,099.26 ms |

Recovery took 69.58, 93.83 and 69.64 ms. All three were faster than the two earlier medians. CLI planning and shared edits also recovered their earlier levels in this run. In-process planning still took 16.01 ms longer than the optimized Phase 7 measurement.

The five shared menu rounds ranged from 2,912 to 4,974 reads per second. The 5.4% median gain over Phase 8 is small compared with that range. The result remains 23.7% below the optimized Phase 7 run. Shared menu p95 latency rose from 3.56 to 3.65 ms. The query-count test demonstrates that the application can combine simultaneous reads. These timings alone cannot establish a repeatable throughput gain.

Two controls also lost ground. Restored-archive edits dropped from 201 to 186 per second and single private candidate edits from 195 to 188. The direct and NGINX edit rates rose. No database durability settings changed. Profile the individual Git launches and database round trips under controlled host load before assigning a cause to those differences.

All 80 tests passed with zero skips and 100% line, branch and function coverage for the compiled engine and CLI. The full browser and API run produced 30 passing checks. The independent package installation passed, as did a second isolated switch and rollback run. The raw results and sanitized check summaries are under `artifacts/phase-08-optimized.json` and `artifacts/phase-08-optimized/`.
