<!--
Start here to choose a local rehearsal, inspect the implementation or
deploy to a server you own. Follow one Goat Cafe order through a change
of workers to see what stays in PostgreSQL when the code rolls back.
Examples using dist/cli run from the built checkout. Remote examples use
the installed earvin command. The final sections list the independent
checks and the fixtures, system tools and reference builds they need.
-->

# Earvin

**Your provider. One Ubuntu VM. A home for your projects.** Deploy Kofu and Wardell, Node.js apps and static sites from your terminal. Bring a GitHub repository, an SSH key and a server you control. Describe your app in `earvin.mamba`. Earvin supplies the MambaScript parser. Your project keeps its own language and dependencies.

This beta has two deployment workflows. The guided CLI below handles Git, npm, NGINX and optional public HTTPS. The separate signed release engine builds twice, starts a private candidate and requires approval to switch traffic. Its current preset uses Wardell, Kofu and PostgreSQL with Goat Cafe and Todo as reference applications.

**I want to launch my app.** [Install Earvin](#install-the-beta), [set up your server](#your-first-site-on-ubuntu), [pick a recipe](#choose-a-maintained-recipe) and [check the files that go into Git](#keep-credentials-off-github). Finish with [the guided deployment](#guided-ubuntu-deployment). You can stop there.

**I want to understand or change Earvin.** [Trace a guided deployment](#trace-a-guided-deployment) from a terminal prompt to an NGINX switch, [run a focused test](#make-a-first-contribution) or [follow a signed release](#follow-a-release-through-the-source) through the separate engine.

> **Before your first commit** — Treat `earvin.mamba` as public. Commit the recipe and the names of required settings. Never put passwords, tokens, private keys or database URLs with credentials in this file. For a guided Node service, keep values in ignored `secrets.mamba`. The full [Kofu + Wardell release manifest](#add-guided-hosting-to-a-full-kofu-and-wardell-release-manifest) has a separate credential setup. [Check your ignore rules first](#keep-credentials-off-github). Installing Earvin does not edit your app’s `.gitignore`.

## Install the beta

Earvin is a deployment CLI for an Ubuntu server you control. It runs on your workstation and connects over SSH. Start with a disposable server and a repository you trust. Review what the app does at startup before handing it production credentials.

Use a Linux x64 workstation with Node.js 24, npm, Git and OpenSSH. The guided path targets Ubuntu x64. You can try a project preview without connecting to a server. The CLI has one runtime npm dependency, `mambascript@2.0.4`, with no further packages in its runtime tree. Marked and Playwright support development. Your app and the tools on Ubuntu have their own requirements. If you have the beta archive, run `npm install --global ./codecomeup-earvin-0.1.0-beta.1.tgz` in its directory. Once the beta is published, use the npm tag instead.

```sh
npm install --global @codecomeup/earvin@beta
earvin recipes
```

For example, put this `earvin.mamba` at the root of a Node app that has an npm start script. Replace the hostname and GitHub repository. Make the server listen on `process.env.HOST` and `process.env.PORT`. It should answer a GET request at `/`. After checking the [ignore rules](#keep-credentials-off-github), commit the manifest and push it to the project’s main branch.

```mamba
shop =
  recipe: 'node'
  origin: 'https://shop.example.com'
  repository: 'OWNER/shop'
  exposure: 'https'
share shop
```

Run `earvin . --preview` from the project. Check the domain, branch and startup command. Once you’ve completed the [Ubuntu setup](#your-first-site-on-ubuntu), run `earvin .` and follow the prompts. Keep SSH keys and private settings off GitHub. See [the six recipes](#choose-a-maintained-recipe), [staging a version](#stage-a-version-before-launch) and [recovery](#back-up-a-guided-site).

**Beta limits.** Stage shares production data and uses the spare worker. A rollback switches code and does not reverse database writes. Keep an independent backup and rehearse a restore before using this on a business-critical site.

## Your first site on Ubuntu

**Pick your provider. Bring one Ubuntu VM. Let Earvin cook.** Your domain, your code and the machine stay under your control. Run a portfolio, a shop and an API on the same server. Earvin sets up the web server, builds each app and checks it before sending visitors there. Sharing a VM can cut hosting bills and save hours of repeated setup.

Earvin is **cloud-provider agnostic**. It uses SSH from your workstation. There’s no Earvin agent to keep running on the VM and no provider API key to hand over. This version targets Ubuntu x64 with a direct public IPv4 address. You still manage the machine, its updates, capacity and backups. A single server going down affects every site on it.

### 1. Pick the domain

Start with a domain you own. The **registrar** is the company where you registered it. Sign in and find **Nameservers**. Leave them alone for now. Write down the addresses people should visit. We’ll use `example.com` for the main site and `shop.example.com` for a second app. Replace both names throughout. If you already have a live site, try an unused name such as `preview` first.

On your own computer you’ll need Linux x64, Node 24 with npm in the same installation, Git, tar, OpenSSH and the Earvin CLI. From a source checkout run `npm ci --ignore-scripts` and `npm run build` once. Substitute `node /absolute/path/to/earvin/dist/cli/earvin.js` for `earvin` below. Your app doesn’t need to install MambaScript to use a recipe.

### 2. Create your local SSH key

SSH lets your terminal prove who you are to the server. You can reuse a trusted key. To make a dedicated pair, use an unused filename, set a passphrase when asked and never overwrite an existing key. If your shell has no key agent, run `eval "$(ssh-agent -s)"` before `ssh-add`.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/earvin -C "earvin-workstation"
ssh-add ~/.ssh/earvin
cat ~/.ssh/earvin.pub
```

Copy the single public line beginning with `ssh-ed25519`. The **.pub** file is what the VM provider needs. The file without that suffix is private. It stays on your workstation. Earvin asks for its **path**. Never paste its contents into the terminal prompt, GitHub or a recipe. [Ubuntu’s OpenSSH guide](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) covers key authentication.

### 3. Create the VM and attach the public key

Choose a fresh Ubuntu 24.04 LTS x64 image. In the provider’s **SSH keys** panel, add your public line and select that key for this VM **before creating it**. Record the login name and public IPv4 privately. Allow TCP 22 from your workstation and public TCP 80 and 443 for HTTPS sites. Leave database and app ports private. Keep the provider’s web console available.

In that console, read the host fingerprint with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. On your workstation replace the sample login and documentation address below. Compare the ED25519 fingerprint before accepting. Stop on a mismatch. The last two commands run on the VM.

```bash
ssh -i ~/.ssh/earvin ubuntu@192.0.2.42
sudo -n true
exit
```

A successful sudo check returns quietly. Fix login or passwordless sudo before moving on. Some images use `root` for the first login. Enter that actual username in Earvin. Leave NGINX and PM2 installation to the CLI.

### 4. Point DNS at the VM

Nameservers tell the internet **who answers questions about your domain**. An A record tells visitors **which IPv4 address to use**. If the registrar already manages your DNS, keep its default nameservers and open its DNS records editor. You can run Earvin without moving DNS to the VM provider.

**Using a separate DNS provider?** Add the domain there first. Copy and verify the existing zone, including email MX, TXT, verification and other service records. Coordinate any DNSSEC and DS changes with both providers. Copy the complete assigned set of nameservers into the registrar’s custom nameserver setting. Keep the old zone working during the change. Once delegated, edit records at the new provider. [Example of a nameserver change](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/).

In the active zone, add only the names you want. Select **A**, enter the label in **Name** or **Host**, and paste your VM’s actual IPv4 in **Value**. Leave TTL at the provider default. The address below is reserved for examples.

| Name | Value | What a visitor gets |
| --- | --- | --- |
| `@` | `192.0.2.42` | The root domain, `example.com`. Some editors use a blank field here. |
| `shop` | `192.0.2.42` | Only `shop.example.com`. Repeat for any other individual site. |
| `www` | `192.0.2.42` | `www.example.com`. Add it as an alias if the main site should answer. |
| `*` | `192.0.2.42` | Optional default for otherwise unmatched names such as `demo.example.com`. |

A [wildcard](https://developers.cloudflare.com/dns/manage-dns-records/reference/wildcard-dns-records/) leaves the root separate. Existing DNS names can block the wildcard even if they lack an A record. For a handful of projects, individual records make it easy to see what goes where. Each actual site still needs a recipe or alias and a certificate. Earvin requests certificates for the listed names only.

**Check before deploying.** With `dig` installed, run these from your workstation. Use the full domain in the query.

```bash
dig +short NS example.com
dig +short A example.com
dig +short A shop.example.com
dig +short AAAA shop.example.com
```

Expect the assigned nameservers, then one VM IPv4 for each configured name and an empty AAAA answer for this IPv4 setup. Use DNS-only records. An active proxy, another A address, a CNAME or an IPv6 record can prevent Earvin from confirming the route. Review any existing service before moving it.

**Why is my phone seeing the old site?** Resolvers remember earlier answers, even that a name was missing. That delay is called propagation. A previous [TTL](https://developers.cloudflare.com/dns/manage-dns-records/reference/ttl/) of 3,600 seconds can leave an old address cached for an hour. Nameserver changes have their own caches. Compare `dig @ns1.provider.example shop.example.com A +short` using your real assigned nameserver with your ordinary query. If the provider answers correctly and your resolver still differs, wait and try again. If the provider is wrong too, fix the zone or record. Earvin pauses when DNS is wrong.

### 5. Decide whether GitHub needs a key

For a public repository, skip this step. For a private one, put `access: 'deploy-key'` in your app recipe, commit it and push. The first deploy makes a second key pair **on Ubuntu**. This one lets the VM read a single GitHub repository. It has a different job from the key that lets you sign in to Ubuntu.

```bash
earvin . --preview
earvin .
```

During setup, open the repository settings link Earvin prints. Choose **Deploy keys → Add deploy key**, name it for the site, paste the public line shown by Earvin and leave **Allow write access** unchecked. Save it, return to the terminal and type `ready`. The private half stays on the VM. Use a separate [GitHub deploy key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys) for each repository. If this is your first recipe, use the [Kofu and Wardell example](#start-with-kofu-and-wardell) before running these commands.

## Guided Ubuntu deployment

Open a terminal in the folder that contains `earvin.mamba`. Try the preview first. It reads your settings without starting an SSH connection.

```bash
earvin . --preview
earvin .
```

Select **Connect Ubuntu or add a site**. Enter the VM login and the local private key path when prompted. For public HTTPS, choose **Show A record value here** in a private terminal to check DNS. Read the plan and type the exact domain to confirm. Earvin installs the shared tools, prepares the site and checks it. See [first site setup](#your-first-site-on-ubuntu) if you need the workstation or VM requirements.

### Start with Kofu and Wardell

Your checkout already tells Earvin how the app works. The two things it cannot know are which repository to fetch and where the app should live. In a standard Kofu + Wardell project, put these four lines in `earvin.mamba`.

```mamba
app =
  origin: 'https://cafe.example.com'
  repository: 'OWNER/cafe'
share app
```

Run `earvin . --preview`. Look for the recipe, branch, database and exposure before connecting. Earvin reads `package.json` and recognizes Kofu and Wardell together or separately. The full Goat Cafe and Todo layout also checks the locked dependencies, app entry, browser entry, server entry and smoke file. That path runs the build and tests, seeds a fresh PostgreSQL database once and checks readiness and smoke tests before the switch. A smaller Wardell notes starter uses its own start script without assuming a seed or smoke suite.

By default the guide fetches `main` from a public GitHub repository and keeps the listener private. The HTTPS origin identifies the application even in a private rehearsal. To go public, add `exposure: 'https'` at the same indentation as `origin` before registering the hostname. Use `access: 'deploy-key'` for a private repository. You can set `branch`, `aliases` and `nameservers` here too. Earvin always asks you to confirm the domain before deployment.

### What stays on the server?

Run `earvin .` from your workstation. The guided CLI reads the recipe, checks the Git revision and opens SSH connections for the work you approve. Your SSH private key stays on your computer. Ubuntu fetches the commit and runs the site. You can close your laptop after deployment.

```text
Workstation                     Your Ubuntu server
earvin .   ── SSH ───────────►  fetch → build → check → switch
                                            │
Visitor    ── HTTPS ─────────►  NGINX ──────┬── static files
                                            └── PM2 → app on loopback
```

Use `earvin check cafe.example.com` from the same workstation. Earvin reads the private host profile, checks the app and NGINX over SSH and checks public routing for HTTPS sites. If you change computers, keep a secure copy of your operator profiles and arrange SSH access. A saved profile contains private server details.

### Turn on UFW for a dedicated Ubuntu server

UFW is Ubuntu’s host firewall. It affects every site on the machine. To request it, add `ufw: yes` alongside `origin` in the recipe. For the longer manifest format, put it inside `hosting`. Preview the change before confirming the domain.

```mamba
app =
  recipe: 'node'
  origin: 'https://catalog.example.com'
  repository: 'OWNER/catalog'
  exposure: 'https'
  ufw: yes
share app
```

* **Omitted or set to `no`** — Earvin leaves the firewall alone. Removing this field never turns protection off.
* **Fresh host** — Earvin expects SSH on TCP 22. It checks for other listeners and firewall rules before enabling UFW. A private recipe allows SSH only. HTTPS adds TCP 80 for web traffic and certificate validation and TCP 443 for HTTPS. Keep the provider console available. A three-minute timer returns a newly enabled firewall to inactive if a second SSH connection fails to confirm it. Review any staged rules before retrying.
* **Existing firewall** — Earvin checks the active policy and preserves it. An HTTPS recipe expects explicit public TCP 80 and 443 rules. If you started with SSH only, review the web rules before adding a public site. A provider firewall is a separate control.

### What happens after a restart?

For a PM2 app, Earvin checks the candidate, switches NGINX, runs `pm2 save` as that site’s service account and verifies the saved process and paths. It enables a systemd unit to run `pm2 resurrect` at boot. There is no extra prompt. Direct static sites only need NGINX. If saving fails after the switch, the site may already be serving traffic. Review disk space and the site account before restarting the server.

The process list brings workers back. It cannot recover a deleted database. For the advanced signed release workflow, see the [dedicated Linode exercise](docs/linode.md). It uses a separate receiver, tests an order through a rollback and checks a restored backup. Use a different VM for that exercise.

### Stage a version before launch

Your café has a new checkout screen. You want to build it this afternoon, leave customers on the current checkout and decide when to launch. Choose **stage** instead of **update**. Earvin prepares one private candidate on the same Ubuntu machine. Your public address still leads to the old checkout.

```sh
earvin .
```

1. Start in the registered project with the release commit pushed to its configured GitHub branch. Choose **stage**. Enter a new version such as `1.4.0` and one line of release notes such as “Keep special instructions when editing an order”. Use 1–140 printable ASCII characters. Leave secrets out.
2. Check the commit and domain. **A staged Node worker starts immediately and takes the spare rollback slot.** It can send emails, run jobs and write to the same database and uploads as production. Check schema compatibility and avoid duplicate background jobs first. Use a separate test site with separate data for destructive testing.
3. Type the exact hostname. Earvin builds and checks the candidate without changing NGINX. Run the next command from any folder to see the live build, recent activations and the private candidate.

```sh
earvin releases shop.example.com
```

Look for **PRIVATE** beside the expected version and commit. **LIVE** identifies the current build. **PAST** is history, so a repeated build number can mean a rollback. To launch the private build, run the following and confirm the domain.

```sh
earvin promote shop.example.com
earvin check shop.example.com
```

Earvin checks that the same candidate is still pending, checks its readiness and switches the route to the existing build without rebuilding. Try a real checkout on the site. If the new screen breaks, use `earvin rollback shop.example.com` to return to the previous eligible build. Orders and uploads stay in place.

Changed your mind before launch? Run `earvin discard shop.example.com` and confirm. Discard withdraws the candidate. It does not undo writes or resurrect a displaced worker. Resolve a pending candidate before updating, staging again or rolling back. A version already promoted on this site cannot be reused while its history is present. The server keeps the labels alongside the activation log. The CLI shows up to 25 activations. This is a single switch for new requests. There are no percentage rollouts or tester invitations.

### See what changed and roll back

Your café just launched a new checkout. The server answers health checks, but a customer tells you the order button disappeared. You can look up the previous build and switch back from any folder on the workstation you used to deploy.

```bash
earvin history cafe.example.com
earvin rollback cafe.example.com
earvin check cafe.example.com
```

You can also run `earvin .` inside a registered project and select **history** or **rollback**. Reading history makes no changes. The report shows up to 25 activations with the newest first. Times are in UTC.

```text
STATE       BUILD    DATE AND TIME          ACTION     COMMIT
LIVE        r3       2026-12-18 14:20:00    deploy     0e9b4dc56132
PREVIOUS    r2       2026-12-18 11:10:00    deploy     6def217f3089
PAST        r1       2026-12-17 19:05:00    imported   97dca962e21c
```

In this example, **r3** serves customers. **r2** is the one build Earvin can switch back to. **r1** is a record of an older activation. An imported entry is the build Earvin found when you upgraded an existing site. Its time comes from the previous deployment marker. Earvin cannot reconstruct earlier deployments. Two builds can share a Git commit when you deploy the same code again with different settings.

**Before you confirm**, check that the older code can read today’s database and that its original runtime settings are still safe. A rollback changes the serving process or static directory. Orders, migrations, uploaded files and other shared data stay where they are. A service can use credentials from its earlier deployment. If you rotated a compromised key, deploy a corrected build with current credentials instead.

Type the exact domain to proceed. Press Enter without typing to cancel. Earvin locks the site and checks that your selection is still current. It checks the previous worker and its private listener or the old static index, validates the route, and reloads NGINX. A failed local routing check triggers an attempt to restore the previous configuration. The CLI then checks the site from your workstation. If public verification fails, check the live release and DNS before retrying.

```text
Before      LIVE r3       PREVIOUS r2
Rollback    LIVE r2       PREVIOUS r3
Rollback    LIVE r3       PREVIOUS r2
```

A second rollback reverses the first while both builds are available. Once an update starts replacing the spare PM2 worker, that older build is no longer a safe fallback. If the replacement fails, the current site stays live and you may need to deploy a fix. To return to code listed only as **PAST**, revert the change in Git and deploy the resulting commit.

**Where the history lives.** Each site keeps an activation log with its active build marker on the Ubuntu server. Earvin reads it over SSH. No background Earvin service or cloud account is required. A lost server also loses its local history. Keep independent backups of application data.

### Monitor a site from your workstation

Someone sends you a screenshot of a blank page. By the time you open the site it works. Was there a problem? `earvin check` can tell you what responds now. To keep evidence for the next report, open a registered project with `earvin .` and select **monitor**, **watch** or **incidents**.

```sh
earvin monitor cafe.example.com
```

Replace the example with the primary hostname saved on this computer. A single sample checks the app and PM2 or the static index, NGINX and the local route through SSH. For public sites your workstation also checks DNS and HTTPS for the configured names. If DNS points elsewhere, Earvin stops before contacting that destination. A private site skips the public checks.

For a release you want to follow, keep this command open in a second terminal.

```sh
earvin monitor cafe.example.com --watch
```

Earvin checks immediately, waits 60 seconds after each sample finishes, then checks again. **Ctrl+C stops the watch.** It installs no monitoring service on Ubuntu. If you close the terminal or put the computer to sleep, you lose visibility until checks resume. Use a workstation that stays awake for longer runs. The monitor requires a known SSH host key and a working saved login without a password prompt.

### Read an incident timeline

An SSH failure can mean your laptop lost access while customers could still order. Look at the public HTTPS result alongside the server report before deciding to roll back. An incident records a failed check. Its timestamps describe when this computer observed the problem.

```sh
earvin incidents cafe.example.com
```

Read the newest entry first. **OPENED** marks the first failure. Repeated identical failures increase the count without adding duplicate events. **CHANGED** shows which symptoms replaced the old ones. **RECOVERED** means a later sample passed. **STALE** means the last sample is at least five minutes old or the clock went backwards. Take another sample before acting.

The last 64 transitions per saved site stay in a private SQLite file under `~/.config/earvin/incidents-<site-id>/`. The journal stores the hostname, times, counts and fixed symptoms. It leaves out keys, server addresses, raw SSH output and response bodies. You can read it offline with the saved profile. Other workstations have their own histories. On Node 24 you may see a warning about the built-in SQLite module.

A single monitor run exits successfully when all applicable checks pass. The incident command exits successfully when the last result is fresh and clear. Missing, stale and failing observations produce a nonzero exit status. Neither `check` nor `incidents` changes the timeline. Use `earvin history` for deployments and rollbacks.

### Back up a guided site

A release went wrong, but the server and orders are fine? Use **rollback**. Lost the server or deleted yesterday’s orders? A rollback cannot bring those orders back. You need an earlier copy of the data. Run a backup while the site is healthy and repeat before a risky change. Each copy captures one site. Pick a schedule based on how much work you can afford to lose.

Open `earvin .` in the registered project and choose **backup**. Or run the following from any directory on the operator’s computer, replacing `shop.example.com` with the primary hostname.

```bash
earvin backup shop.example.com
earvin backup-verify shop.example.com
```

**What’s inside?** The live Git commit and its tracked files, active runtime settings (including credentials), the opt-in uploads folder and the recipe’s declared database. The deployment lock holds the release steady during SSH capture. External database tools then run on the workstation. Pause writes first if you need a consistent set.

**What do I still own?** This is a per-site backup for guided Node and static recipes. Back up other directories, object storage, undeclared databases, third-party services and credentials you’ve rotated separately. For a signed archive use the [signed recovery procedure](docs/phase-15.md). The guided copy excludes Git history beyond the live commit, SSH keys, certificates, machine configuration, build outputs generated during deployment, incident logs and previous releases. Commit dependency locks. Rebuilding can require npm access.

**Before you rely on it**, check the commit, UTC time and database label. If you expected a database and see `none`, stop and check which service stores your data. The CLI verifies the encrypted bytes, reconstructs the Git checkout and checks its files. For [SQLite](https://www.sqlite.org/lang_vacuum.html#vacuuminto) it runs an integrity check. For [PostgreSQL](https://www.postgresql.org/docs/current/app-pgrestore.html) it reads the custom dump through `pg_restore` without executing SQL. Install a compatible PostgreSQL client on your workstation first. Practice a full restore separately.

New guided backups stream through private files on disk. The old 96 MiB encoded output limit is gone. Older encrypted points still open. Allow several times the expected data size for temporary plaintext, base64, extracted data and ciphertext. Set `TMPDIR` on a private volume with space before you start. A forced shutdown can leave temporary files behind. Allow for the 20-minute SSH timeout, one-hour external client timeout and per-file and encryption format limits. Use dedicated backups for larger stores.

### Keep uploads with their database

A customer's receipt lists an order number, but the photo they attached lives in a file. Restoring only the order leaves a broken photo link. Give the app one persistent folder and include the database that holds the order.

```mamba
shop =
  recipe: 'node'
  origin: 'https://shop.example.com'
  repository: 'OWNER/shop'
  database: 'external-postgres'
  uploads: yes
share shop
```

**Files.** In a guided service recipe, set `uploads: yes`, deploy, then have the app save and read files under `process.env.UPLOAD_DIR`. Move existing files separately. Earvin keeps this folder outside each build, with no public file route. Your app must authorize downloads. Use regular files and directories with short portable names. GNU tar’s ustar format, a 64 MiB directory listing limit and available disk space apply. Links, devices and special files are rejected. Static builds have no runtime upload folder.

**One external database.** Use `external-postgres` and put `POSTGRES_URI` in ignored `secrets.mamba`, or choose `mongodb` and put `MONGO_URI` there. Earvin adds the variable automatically. Use one named application database. Redeploy older MongoDB recipes once so their live environment identifies the store. Keep credentials out of Git and terminal history. Both the app and the computer taking the backup need authorized network access.

Install matching PostgreSQL clients (`pg_dump`, `createdb`, `pg_restore`) or MongoDB Database Tools (`mongodump`, `mongorestore`) on your workstation. Use a single host URI and a database name beginning with a letter, followed by letters, digits or underscores, up to 48 characters in all. Use percent-encoded credentials and your provider’s verified TLS settings. The PostgreSQL adapter accepts host, port and sslmode options. Specify MongoDB’s authentication database explicitly when needed.

1. Pause writes, including background jobs, if files and rows must agree. The application and database snapshots happen separately. Load `EARVIN_SOURCE_URI` privately from a secret manager in the backup shell. It must exactly match the app's connection string.
2. Run `earvin backup shop.example.com`. Check for **Uploads · verified** and the expected database label. Clear the shell variable with `unset EARVIN_SOURCE_URI`. Resume writes when capture succeeds. Offline verification uses the saved archive. MongoDB verification checks compressed file integrity. Practice a real restore before trusting any backup.
3. For recovery, supply `EARVIN_RESTORE_URI` privately with a **different database name** on the recovery server. Choose **External database** in `earvin restore shop.example.com`. Review the new name and type the exact domain. PostgreSQL requires permission to create a new database. MongoDB adds a random suffix to the requested name. A failed import can leave a partial database. Inspect it and retry with a fresh name.
4. Check a known record and the corresponding upload. Set `EARVIN_RESTORE_URI` to the actual restored database, including any suffix. Only then choose **Fresh Ubuntu**. Type the restored database name when prompted. This step connects the replacement app to that database. It does not run a second import. Update your ignored project secrets for future deployments and clear the shell variable.

The archive covers one application database. Keep provider backups for cluster settings, roles, other databases and point-in-time recovery. See the [PostgreSQL dump guide](https://www.postgresql.org/docs/current/app-pgdump.html) and MongoDB’s [dump](https://www.mongodb.com/docs/database-tools/mongodump/) and [restore](https://www.mongodb.com/docs/database-tools/mongorestore/) guides.

### Keep two things safe

Earvin encrypts each backup with AES-256-GCM on the workstation and publishes it after verification. It creates a random 32-byte key per primary hostname. The key stays local. **Anyone with both files can read the site’s credentials. Lose the key and Earvin cannot recover the data.**

| What to save | Where it lives by default | Where to copy it |
| --- | --- | --- |
| Encrypted file with the complete timestamp and checksum in its name | `~/.local/share/earvin/backups/shop.example.com/` | Off this computer, with its original name |
| Private key | `~/.config/earvin/keys/shop.example.com.key` | A separate protected location you can reach after losing this computer |

To use a mounted drive, set `export EARVIN_BACKUP_DIR=/absolute/path/to/backups` **before** all three commands. Point it to the parent of the domain folders. Keep that drive mounted and the same setting in each shell. Earvin never uploads a copy or schedules a backup for you. A second folder on your laptop alone won’t survive a lost laptop.

### Restore a guided site

You can start from another computer without the old SSH profile. Install Earvin and the same tools. Put the encrypted file back inside the correct domain folder and the matching key at its original path. Own the directories and restrict them to mode `700`. Keep the raw key file at mode `600`. Run `backup-verify` against that copy first. If authentication fails, check the original filename, contents and key. Keep the original intact.

```bash
earvin restore shop.example.com
```

Select the UTC recovery point if there’s more than one. Compare the verified commit and date before proceeding. **Cancel** is selected initially.

**Local folder** is the rehearsal. Choose a new absolute path outside any repository on a private disk. Type the exact domain to confirm. Inside that folder, `project/` holds a shallow Git checkout. Beside it, `production.env` and `runtime.env` are plaintext. They can be empty for a static site. Data appears as `app.sqlite`, `data.pgdump` or `data.mongo.gz`. Opted-in files appear under `uploads/`. Recovered settings can still point to production. Replace them before running a rehearsal. Never commit the parent directory. Use disposable services and test credentials for rehearsals. Confirm a known order or row exists before starting any automatic seed.

**Fresh Ubuntu** rebuilds the site on a replacement server. Only use a backup and app code you trust. The replacement will execute the app’s build and start scripts.

1. Prepare Ubuntu with your public SSH key. For several sites, repeat the restore once per primary name on the same replacement. Earvin refuses an existing site directory. PostgreSQL recovery requires a new role and database.
2. If the old server can still take orders, pause writes and take a final copy. For HTTPS, repoint the affected A records and wait for DNS. Changing DNS can interrupt service before the replacement is ready. Check other sites before moving a wildcard.
3. Choose **Fresh Ubuntu**, supply the replacement login and your local key path, review the commit and confirm the exact domain. Earvin sends the verified source over SSH, restores managed data, rebuilds the app and runs its normal readiness and routing checks. It requests HTTPS again for public sites. You don’t need the original GitHub server key to recover the commit.
4. Wait for **Replacement verified**. Earvin updates the local profile only after the final checks pass. Add the new read-only deploy key for a private repository before your next update. Revoke the lost VM’s access. Rotate compromised credentials.
5. Run `earvin check shop.example.com`. Visit the site, verify a known record and test a new write. Keep the original backup. If setup stops midway, inspect the replacement before retrying. A partial install can reserve the site. A failed final check may leave the replacement serving traffic while your local profile still points to the old machine.

### Choose a maintained recipe

Type `earvin recipes` for the list. Write one of these names in the `recipe` field to choose it explicitly. If you omit it, only Kofu and Wardell are detected automatically. Earvin never needs a global MambaScript install on your workstation to read the manifest.

| Recipe | What Earvin prepares |
| --- | --- |
| `kofu-wardell` | A Kofu build with a Wardell server. Uses the full checks above for reference apps. The notes starter gets `WARDELL_KOFU`, a persistent session key and a Wardell readiness check. |
| `kofu` | Runs the build and start scripts, provides `KOFU_ORIGIN` and keeps the same generated `KOFU_SESSION_KEY` across releases. |
| `wardell` | Starts the API through npm and checks `/_wardell/ready`. A managed PostgreSQL role and database are the default. |
| `mambascript` | Runs your app’s build script if present, then its start script. Include the compiler in your app if that script runs `mamba server.mamba`. |
| `node` | Runs an npm script or a JS entry point. You decide whether there is a build step. |
| `static` | Serves published files directly from NGINX. It only runs an npm install and build if you ask for a build. |

### Choose where data lives

Imagine an API where yesterday's notes need to survive today's release. Keep the data outside the build. Add one `database` field to a service recipe. For example, a Wardell notes app on one machine can use this setup.

```mamba
notes =
  recipe: 'wardell'
  origin: 'https://notes.example.com'
  repository: 'OWNER/notes'
  database: 'sqlite'
share notes
```

| Setting | What your process receives |
| --- | --- |
| `sqlite` | `SQLITE_FILE` points to a private, persistent path. The app opens the file and owns its schema. |
| `postgres` | Earvin provisions PostgreSQL locally and passes a site-specific `POSTGRES_URI`. |
| `external-postgres` | Supply `POSTGRES_URI` in ignored `secrets.mamba` for an existing PostgreSQL service. |
| `mongodb` | Supply `MONGO_URI` in `secrets.mamba` for a MongoDB service you already run. Earvin includes that key automatically. |
| `none` | No managed database. This is the default outside Wardell. Choose `external-postgres` for a PostgreSQL connection you want backed up. |

The app must support the driver and variable you choose. Static sites cannot consume runtime secrets. The full Goat Cafe and Todo recipe uses PostgreSQL and generated credentials. Keep its full release manifest if you need external PostgreSQL. Selecting a different database never migrates existing data. Plan backups, schema compatibility and a restore test before switching.

### Name a custom recipe

Suppose the team calls its store front end “showroom”. Its server requires a custom build and reports readiness at `/status`. Put its name and conventions in the project so the next developer runs the same command.

```mamba
store =
  recipe: 'showroom'
  base: 'node'
  origin: 'https://store.example.com'
  repository: 'OWNER/store'
  build: 'bundle'
  start: 'serve:prod'
  health: '/status'
share store
```

Use a lowercase name with letters, digits and hyphens. Choose `base: 'node'` for a supervised HTTP process or `base: 'static'` for files. For the latter, replace `start` and `health` with `output: 'dist'`. Keep the commands behind the named npm scripts. Earvin can build a site using any tool available to those scripts. Custom recipes currently use the same two execution paths as the built-ins. Extra system packages, runtime installers and arbitrary privileged commands are outside this format.

### Deploy a Node HTTP service

Suppose your API is written in JavaScript and already runs with `npm start`. Keep that code and its dependencies. Earvin reads `earvin.mamba` with its own parser. Put the file next to `package.json` in the root of the Git repository.

```mamba
app =
  recipe: 'node'
  origin: 'https://catalog.example.com'
  repository: 'OWNER/catalog'
  health: '/healthz'
share app
```

Replace the owner, repository and domain. The app must accept HTTP on the address in `process.env.HOST` (loopback) and the numeric port in `process.env.PORT`. Earvin picks the port on each deploy. For Express, pass `Number(process.env.PORT), process.env.HOST` to `app.listen`. Have your health route answer an unauthenticated GET with a small success response when ready. Keep sensitive data out of this response. If the home page works for that, omit `health` and Earvin checks `/`.

**What happens on the server?** Earvin fetches the exact Git revision. It runs `npm ci` with a lockfile or `npm install --no-package-lock` with only a package manifest. Commit a lockfile for repeatable dependency selection. Earvin starts `npm run start` in a private PM2 slot and checks the response and listener before switching NGINX. A failed readiness check leaves the old route in place.

| Your project | Add alongside `health` |
| --- | --- |
| A TypeScript service with a compile step | `build: 'build'` runs `npm run build` before startup. |
| A custom production script | `start: 'serve:prod'` runs `npm run serve:prod`. |
| A single Node file | `entry: 'src/server.cjs'` runs Node directly. Omit `start`. A dependency-free entry needs no `package.json`. |

Use script names, never shell commands. This first adapter targets a single Node 24 HTTP service started from the repository root. Workers, other package managers, monorepo orchestration and database provisioning are separate concerns. Use an existing database connection through the runtime settings below.

### Keep credentials off GitHub

Suppose the catalog API calls a supplier. Your teammate needs to know the app expects `API_TOKEN`. Only the people operating the service need the token itself. **Commit `earvin.mamba` with names only. Never paste credentials into it, even in a comment or a private repository.** Earvin reads the project after Git can already have shared it.

**1. Set the boundary first.** Work at the root of the app’s Git repository. Merge these lines into its `.gitignore` before creating any private file. Installing Earvin leaves your Git rules alone. The same block ships in [packages/cli/gitignore.txt](packages/cli/gitignore.txt).

```gitignore
# Earvin reads these on the operator's computer. Commit earvin.mamba.
secrets.mamba
.env*
.npmrc
*.key
*.pem
node_modules/
production.env
runtime.env
.earvin/
.earvin-local/
*.earvin-key
*.earvin-backup
.earvin-recovery-*/
earvin-verify-*/
```

Check Git’s decision from that same folder.

```sh
git check-ignore -v -- secrets.mamba
git ls-files -- secrets.mamba
```

The first command should show the matching rule from your project’s `.gitignore`. The second must print **nothing**. Stop if either result differs. Git can track a file that someone added before the rule existed or added by force. Guided deployment also refuses a commit containing `.env` files, including `.env.example`. Use a name such as `settings.example` for a public list of placeholders.

**2. Write the shared recipe.** Save this as `earvin.mamba` beside `package.json`. Replace the GitHub owner, repository and hostname. This example assumes `npm start` and a working `/healthz` route. Its first deployment stays private. For a public site, set `exposure: 'https'` before registering the hostname and complete [DNS setup](#4-point-dns-at-the-vm).

```mamba
catalog =
  recipe: 'node'
  origin: 'https://catalog.example.com'
  repository: 'OWNER/catalog'
  branch: 'main'
  exposure: 'private'
  health: '/healthz'
  secrets: ['API_TOKEN', 'SUPPLIER_ID']
share catalog
```

`catalog` is a local name. `share catalog` gives Earvin that same object. Indent every field equally. Use one assignment and one matching `share` in each file. Earvin reads literal data. Imports, function calls and computed settings are rejected. Leave out `secrets` and skip the private file if your app needs no values.

**3. Preview before handling a key.** Run `earvin . --preview`. Look for `catalog.example.com`, `main`, `private`, `/healthz` and `Runtime settings · 2 declared`. This works before the private file exists. It checks the recipe and counts the names. It cannot tell you whether your supplier will accept the token, whether Git ignored the file or whether the server is reachable.

**4. Supply private values locally.** On Linux, create the file with owner-only permissions. If the file already exists, check that it is a regular file you own and edit it in place. Keep the values out of shell commands and terminal recordings.

```sh
(umask 077 && set -C && : > secrets.mamba)
```

For an existing regular file you own, run `chmod 600 secrets.mamba`. Open `secrets.mamba` in a local editor. Replace these two placeholders there. The object in this file must be called `secrets`.

```mamba
secrets =
  API_TOKEN: 'replace-with-your-supplier-token'
  SUPPLIER_ID: 'replace-with-your-account-id'
share secrets
```

The app reads `process.env.API_TOKEN` and `process.env.SUPPLIER_ID` at runtime. Use one nonempty, single-line string per key, including numeric IDs. Avoid values containing both kinds of quote. Match the names exactly, with no duplicates or extras. Use at most 128 names, each starting with an uppercase letter and containing up to 96 uppercase letters, digits or underscores in total. Earvin reserves launch controls such as `HOST`, `PORT`, `PATH` and `NODE_OPTIONS`.

| If your app uses | What to put in the private file |
| --- | --- |
| A managed PostgreSQL or SQLite database | Earvin supplies `POSTGRES_URI` or `SQLITE_FILE`. Leave that key out of both lists. |
| `database: 'external-postgres'` or `database: 'mongodb'` | Add the real `POSTGRES_URI` or `MONGO_URI` here. Earvin adds its name to the required set automatically. |
| Kofu | Leave the origin and session key to Earvin. The full reference Kofu + Wardell recipe manages its own credentials. |
| A static website | Omit the private file. A browser can read anything you ship in the site. Keep private API calls in a server app. |

**5. Check what you are about to share.** Stage the two public files by name. Review the staged file list and the contents of `earvin.mamba` in your editor. Repeat both Git checks above. If the project is otherwise ready, commit the public files and push the configured branch. Start `earvin .` and follow the [deployment prompts](#guided-ubuntu-deployment).

```sh
git add -- .gitignore earvin.mamba
git diff --cached --name-only
git check-ignore -v -- secrets.mamba
git ls-files -- secrets.mamba
```

**If a value slipped into Git**, stop the push. For a staged private file, `git rm --cached -- secrets.mamba` removes the index entry while keeping the local copy. For a value in the manifest, remove it and stage the corrected manifest. If a credential entered history or was shared, revoke or rotate it immediately. Removing a file from the latest revision leaves earlier copies intact. Follow [GitHub’s sensitive data guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) and review [how Git ignores files](https://git-scm.com/docs/gitignore) before resuming.

**Where do the values go?** For a guided Node deployment with declared settings, Earvin checks Git’s ignore decision and the exact key set. It sends the settings over SSH standard input to a restricted plaintext file for the new slot. Node reads it at startup. Deploy only trusted repositories. Build scripts and the running app share an OS account that can read existing slot files. Keep credentials out of build output, logs and responses. To rotate a token, edit the local file and redeploy. Verify the new service, revoke the old token and remember that a rollback may bring back a worker configured with the old value.

### Deploy a static build

For a front end that generates `dist/index.html`, use this manifest. The build can be written in any language available on the host that your npm script can invoke.

```mamba
site =
  recipe: 'static'
  origin: 'https://guide.example.com'
  repository: 'OWNER/catalog-guide'
  build: 'build'
  output: 'dist'
share site
```

For a folder of finished files, omit `build` and point `output` at the folder containing `index.html`. Omit both for a plain website at the repository root. Prefer a dedicated public directory. Treat its contents as public. Earvin copies common web assets, including nested CSS, JavaScript, images, fonts and media. It skips hidden files, symlinks and dependency directories. JSON files and source maps are outside the current allowlist. NGINX serves the new directory directly. Missing paths return 404. There is no per-site PM2 worker, runtime secret injection or automatic single-page-app fallback.

### Preview, deploy and check

Run `earvin . --preview` to read the plan offline. Both configuration files accept a single literal object and its matching `share`. Earvin rejects computed values, imports and extra statements. Keep executable build logic in your project scripts. The preview validates the manifest without opening the secrets file or contacting the server.

Commit the manifest and ignore rule, push the branch and keep the checkout clean. Run `earvin .` and confirm the target. For the Node example, run `earvin check catalog.example.com` to inspect the service. Start with `private` for a loopback rehearsal. For a public deployment, choose `https` before registering the hostname and follow the DNS prompts below. The saved site identity includes the exposure mode and the Node health path. Choose those before the first deployment.

### Compatibility with pinned static manifests

**Deployment only.** Guided backup and restore require a tracked `earvin.mamba` in the deployed commit. This externally pinned example lacks one.

Save this example as `earvin.mamba` in an empty folder. The optional `commit` field pins the exact branch tip of GitHub’s public Spoon-Knife example. Check the branch tip before trying it. This page references a missing GIF. A working home page alone cannot establish that every asset loaded.

```mamba
website =
  preset: 'static'
  name: 'spoon-knife'
  production:
    origin: 'https://spoon.earvin.test'
    branch: 'main'
  hosting:
    access: 'public'
    repository: 'octocat/Spoon-Knife'
    commit: 'd0dd1f61b33d64e29d8bc1372a94ef6a2fee76a9'
    exposure: 'private'
share website
```

1. Run `earvin .`. Select **Connect Ubuntu or add a site** with the arrow keys and Enter. Escape cancels the next action. Any operations already completed remain in place.
2. Enter the IPv4 address as `user@IP`. The default user is `ubuntu`. Enter the **path** to your SSH key, for example `~/.ssh/id_ed25519`. The dot before `ssh` matters. Earvin masks both entries. Verify a new SSH host fingerprint against your provider console.
3. Check the domain and short commit on screen. Type the exact domain to authorize setup. Enter alone cancels. The CLI copies your Node and npm distribution, installs PM2 and NGINX, and creates separate Git and web accounts. It clones public source over HTTPS. No GitHub key or database is required for this example.
4. Earvin publishes the directory containing `index.html`, validates the NGINX configuration and reloads it. A private deployment binds the web listener to loopback. The `.test` name is a label. It does not create a DNS record. An independent status check works from any folder on the same workstation.

```bash
earvin check spoon.earvin.test
```

**Read the result.** A new static site reports whether the index exists, NGINX is active and the page answers. Check the browser for missing assets. Sites registered with the older static listener still use PM2 and can warn about missing references. Register a fresh hostname to use a build directory with direct NGINX hosting.

**For the next release**, update the pinned commit to the current branch tip, reopen the folder and select **update**. Earvin refuses a different Git revision. Each guided deployment keeps build directories on disk. Monitor disk space. The guided CLI can switch back one build. For an encrypted copy of a guided Node or static site, see [Back up a guided site](#back-up-a-guided-site). The signed release engine has its own retention and interruption recovery procedures.

### Add guided hosting to a full Kofu and Wardell release manifest

Start with the app's existing manifest. Add this block alongside `production`. Keep your actual repository name and intended production origin in the manifest. Commit the project at its own Git root and push that exact revision before deployment.

```mamba
  hosting:
    access: 'public'
    repository: 'OWNER/REPO'
    database: 'local-postgres'
    environment: 'generated'
    exposure: 'private'
```

* **Source.** For a public repo, select `public`. For a private repo select `deploy-key`. The wizard gives you a GitHub settings link and a public key to add with write access off. It pins [GitHub’s published SSH host key](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). Confirm the key before continuing. Private npm dependencies need a separate distribution solution. The server must be able to install every locked dependency.
* **Data.** Local PostgreSQL uses a dedicated role, a Unix socket and one seed operation. Generated signing keys stay on the server. For an already prepared external database use `database: 'external'` and `environment: '.env.production'`. Earvin skips local setup and seeding. Verify compatibility and take a backup before updating an existing database.
* **Secrets.** If supplying a file, ignore `.env.production` in Git first. Use a single unquoted `NAME=value` per line with distinct values at least 24 characters long. Include `SECRET` and `KOFU_SESSION_KEY`. Include `POSTGRES_URI` only for an external database. The initial transfer uses SSH stdin. Updates preserve existing credentials.
* **Exposure.** Choose `private` for a rehearsal. For an HTTPS installation on a new or shared Earvin host, configure your real hostname and DNS first, allow inbound web traffic and select `https`. Review the [subscriber agreement](https://letsencrypt.org/repository/) before providing an email. The CLI uses Certbot and its renewal timer. Verify public access separately. A saved host cannot silently change its repository, exposure or database policy.

### Give a second site its own address

Imagine a cafe at `example.com` and an ordering app at `order.example.com`. The same VM answers both. Your DNS provider sends visitors to the machine. NGINX chooses the right site from the name the visitor typed.

```text
example.com        ──┐                 ┌── cafe      → private PM2 slots
                     ├── one VM → NGINX┤
order.example.com  ──┘                 └── ordering  → private PM2 slots
```

1. Open the second project. Set its own `production.origin` and repository. For a public deployment, set `hosting.exposure` to `'https'`. Keep the same IP out of both manifests.
2. Run `earvin .`. Choose **Use server for example.com** to reuse the login. Earvin gives the project its own accounts, build directory, ports and NGINX configuration. The projects share system packages. A new local PostgreSQL project gets its own database and role.
3. Choose **Show A record value here** when you are ready to copy the IPv4 address. Leave it hidden if you are recording. The direct IPv4 preset assumes the SSH address is also the public web address. A private SSH endpoint, CDN or separate load balancer needs a different setup.
4. Open your domain registrar and find the nameservers. Compare them with the names your DNS provider assigned to the zone. If they match, edit records at that provider. Your registrar may have a separate DNS editor that is inactive. If they differ, find out who hosts the active zone before changing delegation. A mistaken switch can interrupt email and other sites.
5. In that zone, use the records below. Some providers want full names instead of short labels. Use the provider's default TTL unless you have a reason to change it.

| Type | Name in the example.com zone | Value | When to use it |
| --- | --- | --- | --- |
| A | @ | Server IPv4 | The root site |
| A | order | Same IPv4 | Only the ordering app |
| A | * | Same IPv4 | Optional default for otherwise unmatched subdomains |

A wildcard does not cover the root. If a wildcard already resolves `order` to this server, you can skip the explicit order record. Explicit records can override the wildcard. Earvin configures only the names you list. It never uses a DNS wildcard to request a wildcard certificate. A name with no configured site should not serve your first customer’s homepage.

For two names serving **the same app**, put the additional hostname under `hosting.aliases`. Set `hosting.nameservers` to your provider's actual list for an automatic comparison. The examples below are placeholders. Both lists are optional. Leave them out if you don't need them.

```mamba
    aliases: ['www.example.com']
    nameservers: ['ns1.provider.example', 'ns2.provider.example']
```

Check each name before the first installation. The primary name owns the local profile. Run `earvin check example.com` to test the group, including its aliases. A separate app uses its own primary name and profile. An alias must also be accepted by your application's host and origin policy. Existing sites cannot silently change their names.

### When the browser can't see a site

**Local site responding** means NGINX answered on the VM. **Public HTTPS responding** means your workstation reached the expected IPv4 address with a trusted certificate, the intended NGINX route and a successful or redirect response. Earvin checks the initial response. It does not follow redirects or exercise an entire customer journey.

| What Earvin sees | What to try |
| --- | --- |
| No zone or different nameservers | Check the registrar, parent delegation and DNS provider. Compare the full set of assigned names. |
| A missing or wrong | Check the active zone, @ versus the subdomain label, older A records and proxy settings. A CNAME cannot share its name with an A record. |
| AAAA detected | Confirm where IPv6 traffic goes. This guided preset uses IPv4. Keep records that serve other systems intact. |
| A recent edit still shows old values | Your resolver may have cached the previous answer or a missing record. Wait for the prior cache lifetime, then reopen the folder. |
| Connection failed | Check the cloud firewall, Ubuntu firewall and NGINX. Allow inbound TCP 80 for validation and 443 for HTTPS. Keep app and database ports private. |
| Certificate or route failure | Check the certificate names, expiry, CAA policy, renewal timer, active server name and Certbot logs. Avoid repeated certificate requests while DNS is wrong. |

The CLI reports one resolver's view. When a lookup fails, Earvin pauses before requesting a certificate. Correct the record, then run `earvin .` again. A completed deployment can be checked from any folder. The CLI never changes your registrar settings.

**Capacity depends on the applications.** Each running Node worker and PM2 daemon consumes memory. Budget room for a second slot, builds, the database and TLS. The shared installer targets projects controlled by one trusted operator. Separate service users do not provide full tenant isolation.

### What stays on your machine

Earvin puts the SSH login, address and key **path** under `~/.config/earvin/hosts/` in a private file keyed by domain. Keep the entire directory out of source control. Never paste a key, credential, IP address or connection string into the manifest. If setup stops, check the last completed step. The first deployment can have installed packages or generated credentials before a later check failed.

For a signed application with a durable approval history, verified rollback and disaster recovery, follow the [advanced server procedure](docs/linode.md) on a different empty server. Choose the deployment mode before installing either stack.

## Start with a customer's order

Suppose a customer is checking out while you ship a new menu. After approval, the proxy sends new requests to the new version. Goat Cafe gives the old workers up to 30 seconds to finish requests already in progress. Both versions use the same database, so today's receipts remain if you restore yesterday's code. If a checkout loses its response, check Previous Orders before trying again.

```text
Workstation   clean commit → plan → build twice → sign
                                                 │
Server        receiver ← private agent ←─────────┘
                 │
                 ├── starts and checks a private candidate
                 └── switches the proxy after approval

Customer      browser → HTTPS edge → proxy → serving app → PostgreSQL
```

The receiver controls the proxy. Customers never contact the agent. The private management connection and the public website have different certificates. Follow the [architecture walkthrough](docs/architecture.md) to inspect the exact handoff in code.

## Choose your starting point

- **Set up the signed receiver for the cafe.** Follow the [Linode walkthrough](docs/linode.md) on a fresh host. Start with the private check before exposing a hostname.
- **Understand a failed switch.** Open the [operator guide](docs/README.md) to distinguish a rollback from restart, reconciliation or database restoration.
- **Inspect the implementation.** Read the [CLI entry points](packages/cli/README.md), then the [engine guide](packages/engine/README.md). The [service definitions](systemd/README.md) show which account owns each process.
- **Run the evidence yourself.** The [application fixtures](spec/README.md), [test guide](tests/README.md), [benchmarks](benchmarks/README.md) and [build utilities](tools/README.md) live in the source checkout. Run `npm run docs` to build the offline handbook and open `artifacts/handbook/index.html`.

Use the full source checkout for the examples, tests and handbook. The server kit includes the built CLI, engine, MambaScript and a copy of Node. It omits the example projects and test harness. Wherever this guide uses `earvin`, a built checkout can use `dist/cli/earvin.js` and the unpacked server kit can use `/opt/earvin/node /opt/earvin/dist/cli/earvin.js`.

## Trace a guided deployment

Imagine that your catalog health check passes on your laptop and fails on the VM. What stops a bad build from taking over the domain? Start with a checkout and follow one `earvin .` call. The guided path uses SSH. The signed archive workflow has its own receiver and [a separate source tour](#follow-a-release-through-the-source).

1. **What did the operator ask for?** In [the CLI entry point](packages/cli/earvin.mamba), follow a folder argument into [guide](packages/cli/guide.mamba). [The manifest reader](packages/engine/manifest.mamba) inspects the syntax tree without running the file. [Recipe selection](packages/cli/recipes.mamba) turns the fields into a launch plan. For our catalog the plan says `npm run start`, a private port and `/healthz`. Find the early return for `--preview`. Everything below it still has to succeed.
2. **Which bytes will run?** Follow `revision` into [the Git checks](packages/engine/source.mamba). Compare the reviewed commit with the branch pushed to GitHub. The VM fetches that revision. Your local working directory stays on your laptop. The exception worth following is the [runtime settings reader](packages/cli/runtime-settings.mamba). It takes the values from the ignored file and returns bytes for SSH standard input.
3. **Where does the new process start?** In [ubuntu.mamba](packages/cli/ubuntu.mamba), look for `release`, the site lock and the selection of the spare port. [portable.mamba](packages/cli/portable.mamba) builds under the application account and passes Node the path to the settings file for that port. PM2 starts a second process. For static sites, follow `staticFiles` instead. NGINX serves a new directory.
4. **What if the catalog fails?** Find `exit 75` in the release script and its translation in `guide.mamba`. On an ordinary Node update, a candidate that never answers its health check is removed before `publish` can move the route. Customers keep the previous worker. On a first deployment there is no previous worker. Check the app’s port binding and health route before retrying. A passing HTTP check says nothing about the correctness of the supplier’s prices.
5. **Who decides when to switch?** A normal deploy joins `release` and `publish` under one lock. Staging joins `release` and `stage` instead. Follow the ticket hash in [versions.mamba](packages/cli/versions.mamba) to see how approval stays tied to that candidate even if someone reuses its version label. A subsequent `earvin check` uses the host profile saved on the workstation. [Incident history](packages/cli/incidents.mamba) records changes there too.

### Make a first contribution

Start with a question you can answer without an Ubuntu server. For example, can a new developer follow the two-file recipe without committing a token? From the repository root on Linux x64 with Node 24, Git and npm, try the focused example check.

```sh
npm ci --ignore-scripts
npm run build
node -r mambascript/register --test --test-name-pattern="README catalog" tests/guide.mamba
```

Open [the guided tests](tests/guide.mamba) beside the [two-file example](#keep-credentials-off-github). Trace the fake token through the temporary Git checkout. Change one required name in your working copy of the example, run the test again and explain the mismatch. Undo that edit before submitting a change. This check uses local files and Git only.

Edit the MambaScript in `packages/`. The build replaces the JavaScript in `dist/`. For a behavior change, show the failure in a focused test first. Include the command, expected result and actual result with synthetic data. Check the [test guide](tests/README.md) and [host prerequisites](#run-the-independent-checks) before running the full suite. Run `npm run coverage` for the compiled runtime and `npm run test:install` for an independent installation. For a documentation change, run `npm run docs` and read the resulting page. Keep private profiles and real deployment logs out of the diff.

## Follow a release through the source

1. Open the [cafe manifest](spec/goat-cafe/earvin.mamba). Find `production.origin` and `rollout.drainSeconds`. In [plan.mamba](packages/engine/plan.mamba), find `plan` to see how those settings, the commit and the binding versions enter the fingerprint.
2. In [builder.mamba](packages/engine/builder.mamba), follow `build` through `reproduce` and `seal`. The archive digest covers the signed file. Compare it with the fingerprint in the output of `npm run example:release` below.
3. Find `stage` and `promote` in [traffic.mamba](packages/engine/traffic.mamba). Where does the receiver pause for approval? Follow `activate` to `gateway.route` and then `drain` in [nginx.mamba](packages/engine/nginx.mamba).
4. Read the [switch test](tests/acceptance/switch.mamba) to see how it holds a checkout open during the switch. Compare the receipt with the release digest after rollback. The order belongs to PostgreSQL and the digest identifies the code serving it.

## Deploy a second application

[Goat Cafe](spec/goat-cafe/earvin.mamba) needs menus, cart operations and a signed-out access check. [Todo](spec/todos/earvin.mamba) needs filter pages and Kofu actions. Both use one Earvin executable. Start with [the application guide](docs/phase-11.md) to declare the routes, decide what to probe and rehearse a rollback.

**Upgrading an earlier alpha?** Add the route lists and rebuild each release you plan to serve or roll back to. Older archives lack the signed route policy. Keep your original recovery tools and backups until you have verified the replacement releases.

## Try it with Goat Cafe

Use Node 24, npm and Git on Linux. The example makes a disposable local Git repository from the complete cafe. It uses synthetic secret versions. No domain or hosting account is required.

```sh
npm ci --ignore-scripts
npm run example
```

Look for a commit, target, rollout policy and two digests. Run the example again with the same files and tools. The fingerprints should match. Change the inventory version for a key and the fingerprint should change.

## Build the cafe twice and take it with you

Use a Linux x64 host with glibc, Node 24, npm 11 beside Node, and Bubblewrap at `/usr/bin/bwrap` with unprivileged namespaces enabled. The first command warms the local npm cache. The actual builds run offline.

```sh
npm run setup:cafe
npm run example:release
```

Open the printed directory under `artifacts/`. It contains the archive, a disposable public key, a report and a verified release directory. The example deletes the original checkout and signing key before unpacking. The content digest should repeat with the same toolchain and inputs. Each example uses a fresh key so the signed file digest changes.

## Inspect your own application

After `npm ci --ignore-scripts`, build the CLI from the Earvin root. Set `APP` to your project directory and `VERSIONS` to a separate JSON inventory with one positive integer per binding, such as `{"POSTGRES_URI":1,"SECRET":1,"KOFU_SESSION_KEY":1}`. Never put credentials in this file. The planner cannot check whether the server has the actual secrets.

The preset assumes Node 24, a Wardell application factory, Kofu browser and server entry points, a smoke script and pinned registry dependencies. See [the complete fixture](spec/goat-cafe/) and [the manifest](spec/goat-cafe/earvin.mamba). Skip `init` if `earvin.mamba` exists. Choose your real origin before a server deployment. The `.example` name below is for local planning.

```sh
npm run build
dist/cli/earvin.js init --dir "$APP" --server cafe-01 --origin https://cafe.example --branch main
dist/cli/earvin.js doctor --dir "$APP" --bindings "$VERSIONS"
```

The preset creates one file and initially exposes just the home page and versioned assets. Fill in its route lists, then commit the project on its configured branch. Review the JSON from the first command and set `PLAN` to its `fingerprint` before running the second.

```sh
dist/cli/earvin.js plan --dir "$APP" --bindings "$VERSIONS" --json
dist/cli/earvin.js plan --dir "$APP" --bindings "$VERSIONS" --expect "$PLAN"
```

A mismatch means the plan needs review again.

Warm the same npm cache with `npm ci --ignore-scripts` in a disposable copy of the app. Set SIGNER to a private Ed25519 PEM file outside the checkout with owner-only permissions. Set PUBLIC to its independently trusted public key in SPKI PEM format. ARCHIVE and DEST must be unused paths in a directory you control.

```sh
dist/cli/earvin.js build --dir "$APP" --bindings "$VERSIONS" --expect "$PLAN" --sign-key "$SIGNER" --out "$ARCHIVE" --json
```

Keep the returned `digest` as SHA256. Transfer the archive, pin the plan fingerprint and SHA256 separately, then run the following on a matching Linux runtime. No project, npm cache or private key is needed on the receiver.

```sh
dist/cli/earvin.js verify --archive "$ARCHIVE" --public-key "$PUBLIC" --expect "$PLAN" --digest "$SHA256"
dist/cli/earvin.js unpack --archive "$ARCHIVE" --public-key "$PUBLIC" --expect "$PLAN" --digest "$SHA256" --out "$DEST"
```

## Set up the database and start a private candidate

For the Goat Cafe preset, choose a dedicated, disposable PostgreSQL 15+ database with an empty public schema. Supply POSTGRES_URI and two independent high-entropy keys, SECRET for Wardell and KOFU_SESSION_KEY for Kofu, in the process environment. Reuse these three values across both releases. Keep them out of commands, Git and the version inventory.

After verifying the archive, review the target and menu. Run these two commands **once** using that same archive. The first creates the tables. The second adds the sample menu and refuses to overwrite existing records.

```sh
dist/cli/earvin.js state-init --archive "$ARCHIVE" --public-key "$PUBLIC" --expect "$PLAN" --digest "$SHA256" --approve-init
dist/cli/earvin.js state-seed --archive "$ARCHIVE" --public-key "$PUBLIC" --expect "$PLAN" --digest "$SHA256" --approve-seed
```

For each candidate, use that release’s archive, trusted public key, plan fingerprint and file digest. Rebuild older archives that lack a signed route policy before using them for traffic or rollback. The signed policy now includes the retention limit, shutdown grace, schema and binding versions.

```sh
dist/cli/earvin.js candidate --archive "$ARCHIVE" --public-key "$PUBLIC" --expect "$PLAN" --digest "$SHA256" --check
```

Remove `--check` to keep the cafe running. Earvin prints the private URL once the probes pass. Open it on this computer and press Ctrl+C in the terminal when finished. Add `--json` for machine-readable output. The runner verifies its own fresh extraction and never uses a previously unpacked directory.

To see the full seeded cafe tested locally without supplying credentials, use `npm run acceptance` after the setup below. Read [Shared durable state](docs/phase-04.md) for the two-release walkthrough and [Private candidate execution](docs/phase-03.md) for the checks and failure behavior.

## Switch the cafe while customers are ordering

Use a non-root Linux account with access to its own process tree under /proc. Earvin starts an isolated NGINX master on loopback. It needs an NGINX binary with the HTTP sub module at /usr/sbin/nginx or an absolute path in EARVIN_NGINX. A system service is unnecessary.

```sh
dist/cli/earvin.js traffic --public-key "$PUBLIC" --port 18080 --store "$HOME/.earvin/goat-cafe" --bindings "$VERSIONS"
```

Leave the console open. Paste one line of JSON with the fields `archive` (local file path), `fingerprint` (plan) and `digest` (signed file). When the response says `ready`, compare both hashes against your build report. Type `approve` followed by a space and that exact digest to start serving. Repeat for the second build. See [Switch traffic](docs/phase-05.md) for the complete exchange, recovery limits and the delayed checkout test.

## Restore an earlier release

Type `releases` in the traffic console. Check the live digest with `status`. Type `rollback` followed by the full digest of the release you want to restore. Read the proposed change. Enter `confirm` followed by the one-time approval token to recheck the archive against today's database and switch traffic. Type `discard` to cancel.

Before opening a store created by an earlier build, read [the catalog upgrade instructions](docs/phase-07.md#upgrade-an-existing-store). The first open migrates its release data.

The private directory selected by `--store` retains signed archives and successful activation events across clean stops. Omit it for an in-memory session. After a clean stop, reopen the store with the same trusted key and current version inventory. Type `resume`, review the proposed release, then enter `confirm TOKEN` with the returned `approval` value to serve it. [Rollback and retention](docs/phase-06.md) walks through the cafe order, cleanup policy, failure cases and limits.

## Reconnect after an interruption

With `--store`, the approved cafe and NGINX can outlive a killed coordinator. Run the same traffic command on the same Linux host, with the same private directory, port, trusted key and bindings. Read the first response. An `active` response identifies the verified target. If the response says `reconciling`, inspect `status` and `releases`, then use `reconcile` to check again. Leave the console open. EOF, Ctrl+C and `stop` shut down the session.

Give each deployment a stable `requestId` in its JSON and include it after the digest in `approve SHA256 REQUEST_ID`. Repeating the request returns its recorded phase. Check the live release separately. [Recover an interrupted switch](docs/phase-07.md) walks through an order that finishes while Earvin is offline, including what to do if its result is unknown.

## Deploy to a server you own

The owner installs two unprivileged systemd services, trusts a release signing key and prepares the cafe database. The operator then pairs over HTTPS with an invitation that expires after five minutes. Keep the invitation and operator profile outside the repository. The agent can accept a signed release and a separate switch approval. It offers no remote shell.

```sh
earvin enroll "$INVITATION" "$PROFILE"
earvin remote "$PROFILE" preflight
earvin remote "$PROFILE" stage "$ARCHIVE" "$PLAN" "$SHA256" cafe-042
earvin remote "$PROFILE" status
# Check the staged digest against the tested release before approving.
earvin remote "$PROFILE" approve "$SHA256" cafe-042
```

Follow [the owner and operator guide](docs/phase-08.md) for account boundaries, certificate setup, revocation, recovery and the full Goat Cafe VM test. The agent and receiver unit files are included in the package under `systemd/`. Installation does not start a service.

## See what is running

Use `report` in the traffic console or run these commands with a paired profile.

```sh
earvin remote "$PROFILE" report
earvin remote "$PROFILE" trace cafe-042
```

Look at `serving` for the release that passed both live checks. A null result means Earvin could not confirm a healthy target. The trace follows a deployment request through the journal. A successful trace can outlive the release it describes.

[Read a release report](docs/phase-10.md) explains how to distinguish a failed deployment from a database outage. After `npm run acceptance`, open `artifacts/nginx/receipt.html` to inspect a real switch, rollback and restart.

## Give the cafe an HTTPS address

Start with [the domain and renewal guide](docs/phase-09.md). For one hostname, use `earvin domain init`. To serve several applications on the same IP, see [two applications on one HTTPS listener](docs/phase-12.md). The cafe and deployment agent stay private. The owner sets the expected addresses and publishes a TXT record. Earvin checks those records and the active release’s signed origin before calling Certbot. The included timer checks twice a day.

For a rehearsal without public DNS, use the isolated Linux test described in the guide. It signs releases for `cafe.earvin.test`, starts its own DNS server and certificate authority, and runs checkout, renewal and rollback in Chromium. The test needs additional system tools.

```sh
npm run acceptance:https
npm run bench:https
```

## Share ports 80 and 443

Goat Cafe and Todo can now run at the same time behind one NGINX edge. Each application has its own release store, private listener, database and certificate. An operator can refresh one hostname while another has a DNS problem. Start with the [shared edge guide](docs/phase-12.md) for the inventory, the owner commands and the isolated rehearsal.

## Check every site on the edge

Run `earvin domain status "$EDGE"` as the edge owner. It checks DNS, TLS, application readiness, the saved NGINX configuration and local HTTPS responses. A failed check on one host leaves the other results available. For a lighter check, run `earvin domain status "$EDGE" --quick`. It verifies the homepage’s release links and skips asset downloads, secondary pages and access tests. Use full status after deployments and for incident diagnosis. Append `--html` to either command to save a [private dashboard](docs/phase-13.md) you can open offline. The command returns 1 when a site needs attention.

## See what changed while you were away

Run `earvin domain monitor "$EDGE"` as the edge owner to record one check. Run `earvin domain history "$EDGE"` to see which sites failed, what changed and when they recovered. Append `--html` to the history command for an offline timeline. Only the monitor command writes observations. Keep its SQLite file and private heartbeat together. Start with [the incident guide](docs/phase-14.md) to set up the optional timer and understand when a full check is required. No timer starts during installation.

## Recover after losing a server

Use `earvin backup` to encrypt a signed release and its dedicated PostgreSQL database together. Keep the recovery key, application keys, public key and receipts separately. Run `earvin backup-verify` on the offsite copy. Use `earvin restore` on a replacement cluster to verify the app against a fresh database before deciding whether to switch traffic. The [recovery guide](docs/phase-15.md) covers key setup, command arguments, failure handling and the two-app drill.

## Run the independent checks

The guided recovery tests also run a disposable MongoDB instance. Put `mongod`, `mongoimport`, `mongoexport`, `mongodump` and `mongorestore` on PATH or in the ignored `artifacts/tools/mongo/` directory. Use GNU tar and coreutils on Linux.

The candidate tests, installation check, browser and benchmark suites require OpenSSL, PostgreSQL 15+ server tools, the NGINX binary described above and a non-root account. For tests only, you can also put a trusted NGINX executable at artifacts/tools/nginx. On Debian-style installations the harness finds the highest installed version. Elsewhere set EARVIN_PG_BIN to the directory containing initdb and pg_ctl. Run the browser install once if Chromium is missing.

```sh
npm run setup:cafe
npm run setup:todos
npx playwright install chromium
npm test
npm run coverage
npm run test:install
npm run acceptance
npm run bench
```

The acceptance suite uses a private database socket, generated keys and a loopback-only listener. It starts its own local processes. Tests write synthetic screenshots under artifacts/cafe, artifacts/relocated, artifacts/candidate, artifacts/shared and artifacts/nginx. The deployment benchmark writes `artifacts/phase-16.json`. HTTPS results use `artifacts/https/*-phase-16.json`. Checkout marks a simulated order paid and does not process a card.

After installing the [isolated HTTPS prerequisites](docs/phase-09.md), run the full two-app checks from the repository root.

```sh
npm run acceptance:all
npm run acceptance:server
npm run bench:recovery
npm run bench:todos
npm run bench:https
npm run bench:shared
```

For a paired comparison, set `EARVIN_REFERENCE` to the absolute path of a trusted, built Earvin checkout before running the three HTTPS benchmarks. They execute that checkout’s code and require its matching dependencies, fixtures, and test helpers. Leave it unset for the current build alone. Run `npm run bench:approval` with the same reference to compare local promotion on identical signed releases. The [Phase 15 tuning report](docs/phase-15-tuning.md) explains the paired runs, renewal drill, and monitoring overhead.

See [Phase 12 performance](docs/phase-12-performance.md) for the Git checks, HTTPS connection reuse and the comparison between one busy Todo board and six independent viewers. See [the Phase 11 paired comparison](docs/phase-11-performance.md) to run the previous engine and application alongside the update. See [preflight and menu performance](docs/phase-09-performance.md) for the difference between warm and fresh connections, and [planning, recovery and shared-worker performance](docs/phase-08-performance.md) for the workload, safety checks and comparison method.

Read [the original contract](docs/phases-00-01.md) and [the release format](docs/phase-02.md) for the limits, release states and benchmark protocol.
