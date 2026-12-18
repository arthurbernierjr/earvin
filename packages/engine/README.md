# Reading the deployment engine

For a failed operation, start with the evidence the command returned. A plan fingerprint identifies reviewed inputs. A release digest identifies a complete signed file. A generation identifies one activation of that file. The same digest can appear under several generations after rollback or restart.

## When planning or signing stops

[plan.mamba](plan.mamba) gathers independent prerequisite failures before asking [source.mamba](source.mamba) to compare the working tree, index and committed branch. A successful doctor run can therefore precede a failed plan. Check the selected branch, staged changes, untracked files and executable bits. For a manifest error, follow the location into [manifest.mamba](manifest.mamba) and [routes.mamba](routes.mamba). The project definition must be literal data.

[builder.mamba](builder.mamba) takes one verified source snapshot into two independent builds. Each build uses Bubblewrap, an offline npm cache and a separate production install. For a missing tarball, check the target platform and warm the lockfile's cache with `npm ci --ignore-scripts` in the application checkout. If the two compressed outputs differ, look for changing content in the files selected by [payload.mamba](payload.mamba). [archive.mamba](archive.mamba) checks the complete file, signature, plan and runtime before extraction. Compare the exact Node, ABI, architecture and libc metadata on both machines.

[layout.mamba](layout.mamba) runs inside each build from the assembled production tree. It loads the app factory with the planned origin and disposable credentials, hashes the models using [store.mamba](store.mamba), then stops the app. For `Expected one model fingerprint`, check for extra output on stdout. For `Isolated layout failed`, check that the factory can construct and stop the app offline with only runtime dependencies.

## When a candidate fails

[candidate.mamba](candidate.mamba) selects the runtime bindings and starts a process group through [worker.mamba](worker.mamba). The child loads [loopback.mamba](loopback.mamba) before [boot.mamba](boot.mamba). These processes run trusted signed code under the application account. The listener guard controls the expected Node binding and reports its port to the supervisor.

* For a shared-state refusal, check [store.mamba](store.mamba). The initialized database records application identity, model layout, binding versions, key proof and the Wardell registry. Setup and seeding require separate approvals. Inspect a partially initialized store before trying another operation.
* For a probe rejection, look at the reported stage in [probes.mamba](probes.mamba). The checks distinguish liveness, readiness, shell markup, signed browser files, guarded paths and the application's smoke command. The supervisor withholds raw child output.
* For a restore rehearsal, [vault.mamba](vault.mamba) authenticates the encrypted backup. [backup.mamba](backup.mamba) independently verifies the embedded archive. A `matched` result compares its signed model fingerprint with the enclosed marker. Older archives can report `unrecorded`. Restore then relies on the private worker to compare the actual models with the recovered database identity. Rebuild with a signed layout before taking a new backup. Retain the separately recorded backup checksum and release identities.

## When a switch is uncertain

The [remote agent](remote.mamba) checks operator credentials. The [receiver](receiver.mamba) preflights the configured host and forwards a bounded operation to [traffic.mamba](traffic.mamba). The same coordinator serves the local console.

1. Read `report` and `trace REQUEST_ID`. [diagnostics.mamba](diagnostics.mamba) samples the listener while [retention.mamba](retention.mamba) reads the SQLite journal. A recorded activation alone cannot establish what is serving now.
2. Compare the observed generation with the intended switch. [nginx.mamba](nginx.mamba) starts or reloads the private master and waits for retiring workers. [lifecycle.mamba](lifecycle.mamba) checks allowed release transitions. The coordinator also records intermediate checkpoints around reload and activation.
3. Inspect the two slots before reconciliation. [recovery.mamba](recovery.mamba) checks a surviving process against the generation and digest. [ownership.mamba](ownership.mamba) checks the Linux process identity, including its boot ID and start tick. If ownership remains uncertain, preserve the store and inspect the listener and application writes before stopping anything.

## When the public site differs from the private app

[domain.mamba](domain.mamba) owns DNS proof, certificate checks and renewal. [edge.mamba](edge.mamba) renders public NGINX sections from the enrolled hosts and checked routes. Run a full `earvin domain status "$EDGE"` as the edge owner after a route change. [status.mamba](status.mamba) compares the private generation before and after checking local HTTPS. The public `domain probe` also exercises the public address.

If renewal reports a failed release recheck, compare the serving digest, generation and routes before retrying. A rollback can serve the same archive under a new generation. The renewal lock excludes other renewals while a deployment can still change the private listener.

[monitor.mamba](monitor.mamba) records changed symptoms and recoveries in a separate owner journal. A healthy quick scan can update a heartbeat tied to the saved baseline. Use `domain history` for the saved timeline and `domain status` for fresh observations. [dashboard.mamba](dashboard.mamba) turns either result into an offline HTML document when requested.
