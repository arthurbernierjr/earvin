# Running Earvin services on Linux

Start with the receiver and agent for private deployment. Add the edge and renewal service once you have an approved release and a hostname. The timers are optional. Installing a package leaves all units stopped on a new host.

The units expect a built installation under `/opt/earvin`, Node 24 at `/usr/local/bin/node` and NGINX at `/usr/sbin/nginx`. The [Linode walkthrough](../docs/linode.md) installs a kit with its own Node at `/opt/earvin/node`. Use that path in the installed agent, receiver, renewal and monitor units when following the walkthrough. The kit does not add `earvin` to the shell's search path.

## Assign the accounts

| Unit | Account | Files and connections |
| --- | --- | --- |
| [Agent](earvin-agent.service) | `earvin` | Management HTTPS listener, `host.key`, `host.crt` and the grants database in `/var/lib/earvin-agent` |
| [Receiver](earvin-receiver.service) | `earvin-app` | Private application listener, signed releases in `/var/lib/earvin-cafe` and the command socket at `/run/earvin-link/cafe.sock` |
| [Public edge](earvin-edge.service) | `earvin-edge` | HTTP challenges, public TLS and the generated NGINX file under `/var/lib/earvin-edge/site` |

Restrict the `earvin-link` group to the agent and receiver accounts. The receiver and its signed workers share an account, so deploy only applications trusted with that account's data. Keep the build signing key off the server.

## Prepare a host

Create the accounts and groups before starting services. Make the environment files under `/etc/earvin` root-owned with mode `0600`.

* In `agent.env`, set `EARVIN_AGENT_PORT` and the intended private `EARVIN_ADDRESS`. The default address is loopback. Provision the agent's certificate and key in its private state directory. The certificate must cover the management host used for pairing.
* In `cafe.env`, set `EARVIN_APPLICATION`, `EARVIN_SITE`, `EARVIN_PORT`, `EARVIN_PUBLIC_KEY` and `EARVIN_VERSIONS`. The last two point to readable files. Supply `POSTGRES_URI`, `SECRET` and `KOFU_SESSION_KEY` here. Complete the separately approved database setup before the first release.
* For a public site, initialize the site directory as `earvin-edge` with `earvin domain init` or `init-many`. Match each private port to its receiver. Publish the returned DNS records. Review the issuer's terms before setting `EARVIN_ACCEPT_TERMS=yes` and `EARVIN_ACME_EMAIL` in `edge.env` for renewal.

Install the selected units in `/etc/systemd/system` and run `sudo systemctl daemon-reload`. Starting the agent requests the receiver. Check each service individually. The agent can listen even when its connection to the receiver fails.

```sh
sudo systemctl is-active earvin-receiver.service
sudo systemctl is-active earvin-agent.service
```

From a paired workstation, run `earvin remote "$PROFILE" preflight`. Expect `idle` on a new server. After approval, run `earvin remote "$PROFILE" report` and compare `serving` to the signed file's digest. If a clean restart leaves an idle receiver with retained releases, review `resume` and confirm its token before expecting the app to serve again. If it says `reconciling`, follow [interruption recovery](../docs/phase-07.md).

## Check the edge and timers

Start the public edge with the generated configuration. With a ready release and verified DNS, run the [renewal service](earvin-renew.service) once and inspect its result. The [renewal timer](earvin-renew.timer) schedules a check five minutes after boot and every twelve hours from the last activation, with up to thirty minutes of randomized delay. The [monitor timer](earvin-monitor.timer) first runs the [monitor service](earvin-monitor.service) two minutes after boot and schedules subsequent checks one minute after each run finishes. Enabling a timer after its boot deadline can trigger an immediate run.

```sh
sudo systemctl is-active earvin-edge.service
systemctl list-timers 'earvin-*'
sudo journalctl -u earvin-renew.service -u earvin-monitor.service -n 40 --no-pager
```

The one-shot units can be inactive between runs. A failed monitoring run can still have saved an incident. Compare the last recorded result with current health. These examples use the kit's Node and run under the account that owns the site directory.

```sh
sudo -u earvin-edge /opt/earvin/node /opt/earvin/dist/cli/earvin.js domain history /var/lib/earvin-edge/site
sudo -u earvin-edge /opt/earvin/node /opt/earvin/dist/cli/earvin.js domain status /var/lib/earvin-edge/site
```

History requires a prior monitor run. A stale observation means the timer missed checks or the clock moved backwards. Check the timer and journal before drawing conclusions about current availability.

## Verify a later HTTPS reload

First issuance adds the HTTPS listener. A later certificate replacement or a change to the signed routes must also identify the existing listener in `/proc` and wait for old workers to stop accepting connections. Check that the installed edge and renewal units both run as `earvin-edge` with `CAP_NET_BIND_SERVICE` in their ambient and bounding sets. Matching the master's capabilities lets the renewal process inspect its descriptors under normal Linux access checks. Host restrictions can still block that inspection.

After an approved route change on a rehearsal host, run `sudo systemctl start earvin-renew.service`. Check the journal for `activated`, run full status and try the changed route over HTTPS. A result of `current` means the existing configuration and certificate already matched. That run skipped the reload. If listener discovery fails, compare the installed units with the supplied files and inspect the host's process visibility rules. Keep the working certificate in place.
