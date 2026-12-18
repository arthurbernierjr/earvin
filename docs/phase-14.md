<!-- Follow an incident from the first failed sample to a full recovery check. Consult the sampling rules and optional timer setup if the history is empty or stale. -->

# Did the site recover?

A customer reports that Todo stopped loading while the cafe still took orders. By the time you open the dashboard, both sites work. A fresh [status check](phase-13.md) tells you what works now. If monitoring was running, the incident history also tells you what Earvin saw while the customer was waiting.

**Using the guided Ubuntu CLI?** Follow [Monitor a site from your workstation](../README.md#monitor-a-site-from-your-workstation) for the agentless workflow. The remaining steps here use the separate signed HTTPS edge and its own incident database.

## Start with one observation

Sign in as the owner of the [HTTPS edge](phase-12.md). Set `EDGE` to the private directory used for `domain init` or `domain init-many`. Run the first command once to start the journal.

```sh
earvin domain monitor "$EDGE"
earvin domain history "$EDGE"
```

Each monitor invocation checks the entire inventory once. It never starts a background process. On a healthy pair, the first result reports `mode` as `full`, `healthy` as 2 and an empty `changes` list. The next check can use `quick`. Running ordinary status leaves no history. The history command reads local records without DNS, TLS or application traffic.

To focus on one host on a shared edge or save a private report, use the following commands.

```sh
earvin domain history "$EDGE" todos.earvin.test
umask 077
folder=$(mktemp -d)
earvin domain history "$EDGE" --html > "$folder/incidents.html"
```

Open the file locally. It has no scripts or external resources. It cannot update itself. A saved report shows freshness at the time it was written. Run history again to check whether the monitor has fallen behind.

## Follow an incident

Suppose Todo loses access to PostgreSQL. A check that cannot verify application readiness reports **App unverified**. Several things could cause that symptom. Inspect the [release report](phase-10.md) and database before deciding what to restart.

| Observation | Change recorded | What to do |
| --- | --- | --- |
| Todo fails while the cafe passes | `opened` for Todo | Check the affected app. The cafe has a separate record. |
| Todo fails the same way again | No new event | Look at the consecutive failure count and the first observation time. |
| The database comes back, but the saved route list is wrong | `changed` for Todo | Compare the signed routes with the listener. The incident stays open. |
| A full walk passes | `recovered` for Todo | Confirm the customer can complete their task. The entry retains the original start time. |

Events are newest first. Each carries the mode, the observed time, the start of that incident and the symptoms before and after the change. All times are UTC. They mark observations. An outage could begin or end between samples, and a short outage could pass unseen. A certificate entering its renewal window can open an incident while customers continue using the site.

### How Earvin chooses a check

- **Full** on first use, at least every 15 minutes of regular checks, after a missed interval of five minutes or more, after a backward clock change and while any host has an open incident.
- **Quick** between full walks when every host recently passed. It checks DNS, TLS, the private release identity, configuration and the homepage’s two versioned asset links. Other pages, asset downloads and access rules wait for a full check.

A quick failure opens an incident immediately. Recovery requires the next full walk to pass for that site. A successful manual status check never closes the incident. Always run full status when deciding whether a deployment is ready.

History marks each host `clear`, `open`, `unobserved` or `stale`. A new inventory member is unobserved until the next monitor run. A sample at least five minutes old or dated in the future is stale. If the last observation failed, its symptoms remain visible even when stale. Both commands return 0 for a clear report and 1 for issues or invocation errors. Check stdout for a complete report and stderr for errors.

## Optional Linux timer

The package includes `systemd/earvin-monitor.service` and `systemd/earvin-monitor.timer`. Installation leaves both disabled. The example assumes the layout and owner from the [edge setup](phase-09.md). Adjust the Node, CLI and private directory paths for your machine. The service reads no certificate issuer environment file and deliberately has no dependency that would start or repair a stopped web server.

After the manual check works, an administrator can install the units from the package directory.

```sh
sudo install -m 0644 systemd/earvin-monitor.service systemd/earvin-monitor.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now earvin-monitor.timer
systemctl list-timers earvin-monitor.timer
journalctl -u earvin-monitor.service -n 20
```

The first run is scheduled two minutes after boot or when a past-due timer is enabled. Subsequent runs are scheduled about one minute after completion. The service has a four-minute timeout. A nonzero result can mark a service run failed even when it successfully recorded an incident. Inspect its JSON and the next timer deadline. Restrict access to system logs because transitions identify hosts. No messages leave the machine. Stop future checks with `sudo systemctl disable --now earvin-monitor.timer`.

## Private state and limits

The edge owner keeps `monitor.sqlite` in the private domain directory. Earvin rejects linked files, unexpected ownership and group or public permissions. A transaction covers the whole inventory. An overlapping monitor cannot overwrite another run. If recording fails, readers keep the previous committed report. The next completed run removes records for hosts no longer in the inventory.

After a healthy quick check, `monitor.pulse` holds the new observation time and the identity of the last committed inventory. A reader uses it only when that identity matches. A full check, inventory change or incident replaces the identity in SQLite. A missing or obsolete pulse therefore leaves the older journal time in effect. Keep the files private together. The pulse never moves the full-check deadline.

Earvin retains the current state and the last 64 transitions per host. It saves no response bodies, credentials, addresses, release hashes or DNS challenges. Hostnames and timestamps are still private. Keep the database and reports outside the web root. This is a local view of the edge. A machine that loses power cannot report its own failure. Use an independent external check for public reachability.

## Rehearse with the full apps

Follow the [isolated HTTPS prerequisites](phase-09.md) and run `npm run acceptance:shared`. The rehearsal changes Todo’s route list, removes the cafe’s DNS proof and interrupts the Todo database while retaining shopping carts and tasks. Compare the offline `history-outage.html` and `history.html` in `artifacts/https/status/`. The cafe should have one opening and recovery. Todo should have two of each.
