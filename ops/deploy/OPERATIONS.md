# Production deployment operations handoff

Read this file and `ops/deploy/README.md` before changing CI/CD, deployment helpers, PM2, production files, server permissions, SSH configuration, or application runtime behavior.

This document contains no secret values. Never add private keys, passwords, `.env` contents, database URLs, OAuth credentials, MongoDB credentials, or email credentials to it.

## Non-negotiable rules

1. Never run Prisma migrations (`prisma migrate`) or `prisma db push` against production. Explicitly authorized production maintenance may use database CLIs or application APIs to read and update the records needed for the task, subject to the maintenance requirements below. Automated deployment workflows remain database-free: do not add database queries, seeds, or database setup/check scripts to CI/CD or deployment helpers.
2. Never invoke `hosting/vps-setup.sh`, `hosting/scripts/04-database-setup.sh`, the legacy `deploy/deploy_on_server.sh`, or another hosting installer as part of CI/CD.
3. Before changing, replacing, or deleting any existing production file, create a timestamped, permission-restricted backup on the server. Do not prune backups automatically.
4. Production `.env` stays on the server. Do not source it, print it, upload it, put it in an artifact, or store its values in GitHub.
5. The server has multiple Node versions. Never use `nvm use stable` or an ambient `node`, `npm`, `pnpm`, or PM2 path for the panel.
6. Do not run a broad PM2 operation such as `restart all`, `delete all`, `pm2 kill`, `save`, or `resurrect`. Panel deployment may touch only the single audited process named `setup-ns`. Explicitly authorized production maintenance may update and restart the specific Nightscout instance identified by the user, after verifying its exact PM2 name and ID; leave all other processes unchanged.
7. Do not modify firewall rules as part of deployment work.
8. Use strict SSH host-key verification. Do not make a runtime `ssh-keyscan` result the trust decision and do not disable host verification.

## Authorized production maintenance

Production inspection and changes are permitted within the user's authorized task, including correcting stored instance settings and restarting the affected PM2 instance. These maintenance operations are distinct from the automated panel deployment and helper-update procedures described here and in `README.md`; their database-free and `setup-ns`-only scope does not prohibit authorized instance maintenance. Authorization already given in the conversation remains valid for that task and does not need to be requested again.

Before a production change, verify the live target and available disk space, and create a timestamped, permission-restricted backup on the server of the affected records, files, and process configuration. Keep secret values on the server and out of command arguments, logs, documentation, and tool output. Limit database reads and writes to the relevant instance and settings, verify the expected record count and existing values before updating, and preserve unrelated data. Use the existing deployment lock when changing files or state shared with deployment operations.

Update the authoritative stored setting as well as the affected runtime configuration so that a later instance restart does not undo the repair. If saved PM2 configuration must change, back it up and change only the verified instance's entry; do not use a global `pm2 save`. Preserve the instance's verified interpreter and working directory. After any authorized restart, verify the loaded setting and instance health, and report the result without exposing secrets. Retain backups for recovery.

The prohibition on production Prisma migrations and `prisma db push` applies to maintenance as well as deployment.

## Stable production topology

| Purpose | Value |
| --- | --- |
| Host | `nsromania.info` |
| Public IPv4 | `45.134.39.79` |
| Audited OS | Ubuntu 24.04.4 LTS |
| Canonical application base | `/var/log/nightscout` |
| Legacy path | `/usr/local/nsromania/nightscout` is a symlink to `/var/log/nightscout` |
| Live panel | `/var/log/nightscout/setup` |
| Application backups | `/var/log/nightscout/backup` |
| Application artifact inbox | `/var/log/nightscout/incoming` |
| Candidate extraction root | `/var/log/nightscout/.staging` |
| Deployment control | `/var/log/nightscout/.deployment-control` |
| Helper package inbox | `/var/log/nightscout/helper-updates` |
| GitHub deploy home | `/var/log/nightscout/.github-deploy-home` |
| Panel port | `127.0.0.1:11000` |
| Public URL | `https://setup.nsromania.info` |
| Health endpoint | `/api/health` (does not import or call auth/Prisma services) |
| Additional hosting servers | `d1.nsromania.info` (31.220.43.162) since 2026-11-17; see `ops/servers/README.md` |

The live production environment file is `/var/log/nightscout/setup/.env`. Its last verified metadata was `ktomy:nightscout` mode `0600`. The application deployment copies it into a fully prepared candidate immediately before activation; it never includes it in the uploaded artifact.

### Node and PM2

The only supported panel runtime paths are:

```text
Node: /usr/local/nvm/versions/node/v22.12.0/bin/node
npm:  /usr/local/nvm/versions/node/v22.12.0/bin/npm
PM2:  /usr/local/lib/node_modules/pm2/bin/pm2
PM2_HOME: /root/.pm2
PM2 dump: /root/.pm2/dump.pm2
Process name: setup-ns
```

`setup-ns` belongs to the root PM2 daemon, not the `ktomy` PM2 daemon. Noninteractive SSH has a different PATH from an interactive shell, so use the absolute paths above with a minimal explicit environment.

Release artifacts rewrite `npm start` to `node server.js`, so both the audited Node 22.12.0 `npm start` definition and the `node server.js` definition created by activation resurrect correctly. Operators and agents must not run `pm2 save` without a separate review: root PM2 supervises hundreds of Nightscout processes, so saving the whole daemon has a much larger scope than this panel.

The panel itself saves the root PM2 list (`saveProcessListIfHealthy` in `src/lib/services/nsruntime.ts`) after it starts, stops, or deletes Nightscout instances, but only when at least 90% of non-module apps are online. Consequently, the saved `setup-ns` entry reflects whatever definition is live at that moment, normally the activation's `node server.js` with the pinned interpreter, `/var/log/nightscout/setup` working directory, and `PORT=11000`.

### Reboot resurrection

`pm2-root.service` (`Type=forking`, `ExecStart=pm2 resurrect`) only finishes starting after every saved app is launched, which takes more than 10 minutes for ~400 Nightscout instances. On 2026-10-17 a 10-minute `TimeoutStartSec` made systemd kill the whole cgroup mid-resurrect; PM2 then wrote a dump with 332 of 334 apps stopped, and the automatic restart resurrected almost nothing. The repository copies of the protections installed on 2026-10-17 live in `ops/pm2/`:

| Server file | Purpose |
| --- | --- |
| `/etc/systemd/system/pm2-root.service.d/timeouts.conf` | `TimeoutStartSec=infinity`, `TimeoutStopSec=5min` |
| `/etc/systemd/system/pm2-root.service.d/dump-guard.conf` | `ExecStartPre` running the dump guard with the pinned Node |
| `/usr/local/sbin/nsromania-pm2-dump-guard.mjs` | Before resurrect: snapshot a healthy `dump.pm2` into `/var/log/nightscout/backup/pm2-dumps/`; replace a dump with fewer than 50% online apps by the newest healthy `dump.pm2.bak` or snapshot, keeping the rejected file there. Always exits 0. |

The pre-change unit, drop-in, and both dumps are backed up in `/var/log/nightscout/backup/pm2-boot-fix-20261017T224008Z`. After changing these files run `systemctl daemon-reload`; it does not restart PM2.

### MongoDB CPU priority and OOM protection

MongoDB (`mongod.service`) and every Nightscout instance (all inside `pm2-root.service`) share 8 vCPUs. Without a
CPU weight, the cgroup v2 `cpu` controller was not enabled inside `system.slice`, so mongod competed thread-by-thread
with ~400 Node processes. Under load (2026-11-14/15, with hypervisor steal around 20%) that starved mongod, timed out
driver heartbeats and kept the whole host overloaded. Slow MongoDB operations fell from about 1,000 to about 10 per minute
within two minutes of the fix, applied 2026-11-15 without restarting mongod.

| Server file | Purpose |
| --- | --- |
| `/etc/systemd/system/mongod.service.d/priority.conf` | `CPUWeight=1000` (other services keep 100), `OOMScoreAdjust=-900`; repository copy in `ops/mongod/` |

Setting any `CPUWeight` enables the `cpu` controller in `system.slice`, so each service (mongod, `pm2-root`, nginx,
MySQL, ...) is now scheduled as one group; idle share still flows to busy groups. The pre-change state is recorded in
`/var/log/nightscout/backup/mongod-priority-20261115T174510Z`. To revert: remove the drop-in, `systemctl daemon-reload`,
then `systemctl set-property --runtime mongod.service CPUWeight=100` and write `0` to the mongod PID's `oom_score_adj`.

### Nginx access log and instance usage statistics

Since 2026-11-15 `/etc/nginx/nginx.conf` writes `/var/log/nginx/access.log` in the `vcombined` format
(`$host:$server_port` prefix, otherwise `combined`), which GoAccess reads natively (`--log-format=VCOMBINED`). The
previous file is in `/var/log/nightscout/backup/nginx-vhostlog-20261115T161422Z`. Logs rotate daily and keep 14 days.

The `ops/usage-stats` cron job (`/etc/cron.d/nsromania-usage-stats`, 02:15) aggregates the previous day into the
standalone MySQL table `nightscout.ns_domain_daily_stats` (not in the Prisma schema). Since 2026-11-18 it also adds
the counts of each additional hosting server, fetched through that server's host agent (`usage-stats`). See
`ops/usage-stats/README.md`.

### CPU steal and memory monitoring

Since 2026-11-15 a lightweight collector records hypervisor CPU steal (from `/proc/stat` every 5 seconds, one CSV line
per minute) as evidence for the hosting provider. Since 2026-11-19 20:18 UTC the same line also records memory: in use,
lowest available, swap, swapping, major faults, PSI memory pressure and OOM kills (`/proc/meminfo`, `/proc/vmstat`,
`/proc/pressure/memory`). See `ops/cpu-steal/README.md`; the report is generated with
`./ops/cpu-steal/report.sh --from YYYY-MM-DD --to YYYY-MM-DD` (read-only, no sudo), and `./ops/cpu-steal/chart.sh >
chart.html` draws steal, our CPU use, load and memory as one HTML page (last 24 hours by default).

| Server file | Purpose |
| --- | --- |
| `/usr/local/sbin/nsromania-cpu-steal` | Collector (stdlib Python, reads only `/proc`); repository copy in `ops/cpu-steal/` |
| `/etc/systemd/system/nsromania-cpu-steal.service` | Enabled, `Restart=always`, sandboxed, `CPUQuota=5%`, `MemoryMax=64M` |
| `/var/log/nsromania-cpu-steal/steal-YYYY-MM.csv` | Data, about 8 MB/month, kept indefinitely; writing stops below 2 GiB free. November 2026 continues in `steal-2026-11.2.csv` after the memory columns were added |
| `/etc/sysstat/sysstat` | `HISTORY=60` (was 7), so `sar` files are now `/var/log/sysstat/saYYYYMMDD`; previous file in `/var/log/nightscout/backup/sysstat-history-20261115T215121Z` |

Install or update with `./ops/cpu-steal/install.sh`, which backs up replaced files to
`/var/log/nightscout/backup/cpu-steal-<UTC>` and restarts only `nsromania-cpu-steal.service`. The same collector runs on
d1 since 2026-11-18 (`NSROMANIA_SSH_TARGET=ktomy@d1.nsromania.info` for `install.sh`, `report.sh` and `chart.sh`). The
memory update was installed on 2026-11-19 at 20:17 UTC on both servers; the previous collector and unit are in
`/var/log/nightscout/backup/cpu-steal-20261119T201732Z` (main) and `cpu-steal-20261119T201756Z` (d1).

### Additional hosting servers

Since 2026-11-17 instances with `ns_domain.server = 'd1'` run on `d1.nsromania.info` (31.220.43.162); NULL means this
server. The panel, MySQL and DNS stay here. The panel controls d1 as root over SSH with
`/root/.ssh/nsromania-servers/id_ed25519` (pinned `known_hosts` next to it): on d1 that key belongs to the locked
`nsagent` user and can only run the validated host agent or forward to d1's MongoDB, which the panel reaches through
`nsromania-server-tunnel@d1.service` on `127.0.0.1:27118`. The panel `.env` has the `NS_REMOTE_SERVERS` and
`NS_SERVER_D1_*` keys. Architecture, provisioning, instance moves, rollback and failure behavior:
`ops/servers/README.md`.

| Change on this server (2026-11-17) | Backup |
| --- | --- |
| `d1` A record in `/etc/bind/zones/nsromania.info.header` | `/var/log/nightscout/backup/dns-d1-record-20261117T203007Z` |
| DDL `ALTER TABLE ns_domain ADD COLUMN server VARCHAR(32) NULL DEFAULT NULL, ALGORITHM=INSTANT` (by hand, no Prisma migration) and the `.env` keys | `/var/log/nightscout/backup/multi-server-20261117T211226Z` |
| Panel key, pinned host key, tunnel unit and `/etc/nsromania/servers/d1.env` | `/var/log/nightscout/backup/panel-access-20261117T210450Z` (nothing was replaced) |
| `ktomy` moved to d1; its vhost here became a forwarder, removed at 22:24 once no client used it (backup `forwarder-ktomy-20261117T222442Z`) | `/var/log/nightscout/backup/migrate-ktomy-20261117T211532Z` |
| `ktomy` finalized: removed from root PM2 and from `dump.pm2`/`dump.pm2.bak` only; its MongoDB database and user dropped here after comparing them with the move's dump | `/var/log/nightscout/backup/finalize-ktomy-20261117T220554Z`; restore command in `migrate-ktomy-20261117T211532Z/RESTORE-MAIN-DB.txt` |
| 2026-11-18 02:30–05:19 UTC: the 200 sites with the smallest MongoDB footprint moved to d1 with `batch-migrate.sh` (not finalized; main keeps stopped apps, forwarder vhosts and database copies). `rusu-sofia` failed (invalid environment variable names) and was rolled back. Afterwards main had 187 active sites (load about 5, 15 GB available) and d1 201 | `/var/log/nightscout/backup/batch-migrate-20261118T023056Z`, per site `migrate-SUB-20261118T*` |
| 2026-11-18: usage collector updated (adds additional servers' counts) and day 2026-11-17 re-collected | `/var/log/nightscout/backup/usage-stats-20261118T023431Z` (previous script, cron file, that day's rows) |
| 2026-11-18 06:52 UTC: forwarder vhosts removed for the 155 moved sites with no request on main since 15 minutes after their move (one `nginx -t` and reload); 45 forwarders kept (old xDrip/okhttp clients, Loop, an ESP32 display) | `/var/log/nightscout/backup/forwarders-20261118T065216Z` (vhosts, `removed.txt`) |
| 2026-11-18 06:54 UTC: 17 `ns_domain_environment` names with spaces, a tab or a trailing `:` cleaned to `[A-Za-z0-9_]` on 10 sites (and 2 exact duplicate rows of `mstry9` deleted); those 10 instances restarted with the corrected names: on main `pm2 restart --update-env` with only those variables plus the same keys set in their `dump.pm2` entries, on d1 through the host agent | `/var/log/nightscout/backup/envnames-fix-20261118T065446Z` (rows, `ROLLBACK.txt`, `dump.pm2` before each restart) |
| 2026-11-18 06:50–07:30 UTC: the 200 moved sites finalized (stopped apps removed from root PM2 and from `dump.pm2`/`dump.pm2.bak` one entry at a time) and main's database copies dropped with `migrate-instance.sh dropmain` after checking each against its move's dump. Afterwards root PM2 here held 188 apps (187 sites and `setup-ns`), all online, matching `dump.pm2` | per site `finalize-SUB-20261118T*` and `migrate-SUB-20261118T*/RESTORE-MAIN-DB.txt`; loop log `/var/log/nightscout/backup/batch-migrate-20261118T023056Z/cleanup.log` |
| 2026-11-19 22:17 UTC: `rusu-sofia` moved to d1 after the stale database copy its failed attempt had left on d1 was dumped and dropped there; finalized 22:23; main database copy dropped 22:32 (`dropmain`); forwarder kept | `/var/log/nightscout/backup/d1-leftover-rusu-sofia-20261119T221718Z` (d1 copy), `/var/log/nightscout/backup/migrate-rusu-sofia-20261119T221750Z`, `finalize-rusu-sofia-20261119T222344Z` |
| 2026-11-19 22:26 UTC: 44 of the 46 remaining forwarder vhosts removed (one `nginx -t` and reload): 42 had no request here that day, `poweredbyinsulin` only a scanner, `andreeanitescu`'s xDrip had last called here at 14:42 and already reached d1 directly. Kept: `bali` (an xDrip still calling here) and `rusu-sofia` (moved minutes earlier) | `/var/log/nightscout/backup/forwarders-20261119T222613Z` (vhosts, `removed.txt`, `ROLLBACK.txt`) |
| 2026-11-19 22:36–23:45 UTC: the 80 sites with the largest MongoDB footprint moved to d1 with `batch-migrate.sh` (no failures), then finalized and main's database copies dropped one site at a time (23:46–00:03); forwarder vhosts kept. Afterwards root PM2 here held 107 apps (106 sites and `setup-ns`), all online, matching `dump.pm2`; MongoDB data 24 → 11 GB | `/var/log/nightscout/backup/batch-migrate-20261119T223623Z` (`results.tsv`, `batch.log`, `cleanup.log`), per site `migrate-SUB-*`, `finalize-SUB-*`, `RESTORE-MAIN-DB.txt` |
| 2026-11-20 10:26 UTC: 73 of the 82 forwarder vhosts removed (one `nginx -t` and reload): 52 had no request here since 15 minutes after their move, 21 none since 06:16 (late clients that have since switched), including `rusu-sofia`. Kept, still called in the last hours: `andreicozos`, `bali`, `dariusica`, `edithardeleanu`, `hun`, `ioanatopala`, `kitty`, `mirunaamelie`, `tudoramaliaalex` | `/var/log/nightscout/backup/forwarders-20261120T102641Z` (vhosts, `removed.txt`, `ROLLBACK.txt`) |
| 2026-11-20 10:35 UTC: host agent with `pm2-describe` and `vhost-forward` installed on d1, usage collector updated on both servers (main now skips requests forwarded by additional servers) | d1 `/var/log/nightscout/backup/host-agent-20261120T103512Z`; `usage-stats-20261120T103529Z` (main), `usage-stats-20261120T103530Z` (d1) |
| 2026-11-20 23:33 UTC: host agent refusing reserved environment variable names (`NODE_*`, `LD_*`, `OPENSSL_*`, `PATH`, ...; instances run in root PM2) installed on d1; only the agent file changed (`authorized_keys` and sudoers identical). Checked before: no `ns_domain_environment` row and no app in either server's `dump.pm2` used such a name. Panel `f337230` (same rule when saving and starting) deployed 23:36 | d1 `/var/log/nightscout/backup/host-agent-20261120T233310Z` |
| 2026-11-20 10:37 UTC: `ktomy` moved back from d1 to main with `migrate-instance.sh migrate-back` (its root PM2 entry added to `dump.pm2`/`dump.pm2.bak` alone, vhost created from `_template`), then `finalize-back` and `dropremote`; d1 keeps a forwarder vhost to main | `/var/log/nightscout/backup/migrateback-ktomy-20261120T103707Z` (`RESTORE-D1-DB.txt`) |

### TLS certificate

Both servers serve the same GlobalSign AlphaSSL wildcard certificate (`*.nsromania.info`, `nsromania.info`) through
the shared include `/etc/nginx/certs_paths` (one `ssl_certificate` and one `ssl_certificate_key` line, included by
every vhost). The private key `/etc/nginx/cert/star_nsromania_info.key` (root `0600`, the same key on both servers)
has been reused for every renewal; check that a new certificate's public key matches it before installing.

| Item | Value |
| --- | --- |
| Live bundle | `/etc/nginx/cert/star_nsromania_info_2027.crt` (root `0644`), valid 2026-12-01 to **2027-06-18** |
| Chain in the bundle | leaf → `GlobalSign GCC R46 AlphaSSL CA 2025` → `GlobalSign Root R46` cross-signed by Root R3 (`r3r46cross2019.crt`, until 2029-03-18), so clients that only trust R3 (old Android/xDrip) still validate |
| Previous bundle | `/etc/nginx/cert/star_nsromania_info.crt` (R6 chain, expires 2026-12-31), kept unchanged |

GlobalSign hands out only the leaf; build the bundle from the leaf, the intermediate named in its "CA Issuers" URL and
the matching R3 cross-certificate from GlobalSign's cross-certificate page, and verify both trust paths with `openssl
verify` before installing. Domain validation is a temporary apex TXT record
(`_globalsign-domain-verification=...`) in `/etc/bind/zones/nsromania.info.header`; bump the serial, run
`named-checkzone`, `rndc reload nsromania.info`, and remove the record once the certificate is issued.

| Change (2026-12-01) | Backup |
| --- | --- |
| 21:53 UTC: GlobalSign verification TXT added to the zone header (serial `2026120101`) | `/var/log/nightscout/backup/dns-globalsign-txt-20261201T215341Z` |
| 22:00 UTC: new bundle installed under a new name and `certs_paths` pointed at it, `nginx -t` and reload on main; same at 22:01 on d1. To roll back, point `certs_paths` at the previous bundle and reload nginx | main `/var/log/nightscout/backup/ssl-renew-20261201T220055Z`, d1 `/var/log/nightscout/backup/ssl-renew-20261201T220110Z` (each holds `certs_paths` and the whole `/etc/nginx/cert`) |
| 22:05 UTC: both GlobalSign verification TXT records (2025 and 2026) removed (serial `2026120102`) | `/var/log/nightscout/backup/dns-globalsign-txt-remove-20261201T220503Z` |

### `ns_domain` maintenance (2026-11-17)

| Change | Backup and rollback |
| --- | --- |
| `db_exists` set to 1 for 259 sites whose database and user exist (the edit form had reset it to 0 on every save since 2025-05; fixed in code the same day). Afterwards all 388 sites matched MongoDB. | `/var/log/nightscout/backup/dbflag-fix-20261117T215448Z` (`changed-ids.txt`, `ROLLBACK.txt`) |
| `last_updated` now `DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` (`ALGORITHM=INSTANT`); existing values unchanged. MySQL refreshes it on any change of the row; panel edits also set it explicitly. | `/var/log/nightscout/backup/last-updated-on-update-20261117T220328Z` (`ROLLBACK.sql`) |

### Accounts and privilege boundaries

- `nsdeploy` is the locked GitHub Actions account. Its key has an OpenSSH forced command and `restrict`; it cannot obtain a shell or forward ports.
- `nsdeploy` has passwordless sudo only for `/usr/local/sbin/nsromania-activate-release` with validated arguments.
- `ktomy` is the ordinary administrative/upload account used by `update-server-helpers.sh`. Helper installation requires an interactive sudo password. Do not add a passwordless helper-update sudo rule.
- GitHub does not receive an administrative sudo password or any application/database secret.

The last verified GitHub deployment public-key fingerprint was:

```text
SHA256:4pilkCW2bjPgX+ch8sVa7WGu1AJ1Z5gulrNLRmgLIxM
```

Treat this as a dated verification value; re-verify it whenever the deployment key is rotated.

### Installed server helpers

| Repository source | Production target | Mode |
| --- | --- | --- |
| `activate-release.sh` | `/usr/local/sbin/nsromania-activate-release` | `0755` |
| `authorized-command.sh` | `/usr/local/libexec/nsromania-deploy-command` | `0755` |
| `validate-artifact.py` | `/usr/local/libexec/nsromania-validate-artifact` | `0755` |
| `health-check.mjs` | `/usr/local/libexec/nsromania-health-check.mjs` | `0755` |
| `port-check.mjs` | `/usr/local/libexec/nsromania-port-check.mjs` | `0755` |
| `nsromania-github-deploy.sudoers` | `/etc/sudoers.d/nsromania-github-deploy` | `0440` |
| `update-deploy-helpers-on-server.sh` | `/usr/local/sbin/nsromania-update-deploy-helpers` | `0755` |
| `validate-helper-update.py` | `/usr/local/libexec/nsromania-validate-helper-update` | `0755` |

The exact allowlist, target paths, and modes are enforced by `validate-helper-update.py` and cross-checked by tests. Update all helper definitions together; do not copy an individual helper over the installed root-owned file.

### Locks and unusual permissions

- `/var/log/nightscout/.deployment-control/deployment.lock`: root-owned `0600`; shared by application activation, helper installation, and bootstrap.
- `/var/log/nightscout/.deployment-control/helper-update.lock`: root-owned `0600`; serializes helper updates.
- `/var/log/nightscout/.deployment-control/upload.lock`: owned by `nsdeploy`, mode `0600`; serializes application artifact uploads.
- `/var/log/nightscout/.deployment-control` is currently root-owned mode `2711`.
- The private helper upload and work directories inherit setgid and are currently mode `2700`. The receiver permits only `0700` or `2700` with the exact expected owner/group.

Do not “normalize” the setgid modes without investigating the hosting filesystem and ownership model. They provide no group access because the group permission bits are zero.

## GitHub configuration

The manual workflow is `.github/workflows/deploy-production.yml`. It is `workflow_dispatch` only, refuses refs other than `refs/heads/main`, uses a constant production concurrency group, and does not cancel an active deployment.

The `production` GitHub Environment is configured with an exact `main` branch policy and no required reviewer (removed on 2026-11-15; single maintainer, who is the only dispatcher). Re-add a required reviewer if anyone else gains write access to the repository.

Environment secrets:

- `PRODUCTION_SSH_PRIVATE_KEY`
- `PRODUCTION_SSH_KNOWN_HOSTS`

Environment variables:

- `PRODUCTION_SSH_HOST=nsromania.info`
- `PRODUCTION_SSH_PORT=22`
- `PRODUCTION_SSH_USER=nsdeploy`
- `PRODUCTION_URL=https://setup.nsromania.info`

Repository variable:

- `NEXT_PUBLIC_RECAPTCHA_SITE_KEY`

Do not add production `DATABASE_URL`, `SHADOW_DATABASE_URL`, `MONGO_URL`, OAuth, email, or other runtime credentials to GitHub.

The build job has no production environment or SSH key. A fresh protected deploy job downloads one opaque artifact, verifies its SHA-256 and size, and only then receives the environment-scoped SSH credentials.

### Hosting provider key (d1 snapshots)

Since 2026-11-19, by the owner's decision, the GitHub environment `hosthatch` (exact `main` branch policy) holds the
secret `HOSTHATCH_API_KEY`, a HostHatch API key used only by `.github/workflows/d1-snapshot.yml` (weekly snapshot of
d1, newest 2 kept). Unlike the deployment key, which a forced command confines to release activation, a HostHatch key
cannot be scoped: it can do anything the account owner can, including cancelling d1 and deleting snapshots. Keep it
in that one environment, give it to no other workflow, and rotate it by creating the new key, replacing the secret
and revoking the old key. This is the only provider credential in GitHub; the rule above against runtime credentials
still applies.

The workflow deletes the provider snapshots it made itself (names `auto-d1-*`) beyond the newest 2. That is a
deliberate exception to "do not prune backups automatically", which keeps applying to the backups under
`/var/log/nightscout/backup`. Details: `ops/servers/HOSTHATCH-API.md`, "Scheduled snapshots".

## Normal application deployment

1. Ensure the desired commit is on `main` and CI is green.
2. Open **GitHub → Actions → Deploy production → Run workflow**.
3. Select `main`.
4. Verify the run reports the exact requested commit from the public `/api/health` endpoint.

The workflow builds and tests with Node `22.12.0` and pnpm `10.32.0`. Prisma client generation uses a dummy unreachable URL; it does not use or contact production. The standalone artifact includes runtime files but explicitly excludes every `.env*` file and Prisma migrations.

Activation validates capacity, archive structure, the current application, pinned runtime, PM2 ownership, and DB-free health before changing the live directory. It then:

1. Prepares a complete sibling candidate.
2. Copies the server-only `.env` with mode `0600`.
3. Stops only `setup-ns`.
4. Atomically renames the complete live directory into a timestamped backup.
5. Moves the candidate into place.
6. Recreates only `setup-ns` using the exact Node interpreter and `server.js`.
7. Requires the exact commit locally and publicly.

On activation failure, the failed release is preserved and the prior release is restored and health-checked. A lost SSH connection (`HUP`) also enters rollback.

## Normal deployment-helper update

From a clean local checkout whose `main` exactly matches its upstream, run:

```bash
./ops/deploy/update-server-helpers.sh
```

That is the only normal command required. Do not run anything separately on the server.

The command:

1. Runs all deployment safeguard tests locally.
2. Packages exactly the eight allowlisted helpers with a manifest and checksum.
3. Uploads the package using key-based SSH as `ktomy`.
4. Requests the sudo password interactively on the server.
5. Uses the installed trusted validator before candidate code can run.
6. Backs up every existing target, the prior state file, directory metadata, and the validated package.
7. Atomically installs each file and verifies hashes, ownership, modes, sudoers syntax, PM2 PID, and DB-free health.
8. Restores every prior helper on `ERR`, `HUP`, `INT`, `TERM`, or post-install verification failure.

The receiver never starts, stops, restarts, reloads, deletes, saves, kills, or resurrects a PM2 process. It requires the application PID to be identical before and after the update.

The authoritative installed-helper record is:

```text
/var/log/nightscout/.deployment-control/helper-version.json
```

Uploaded helper packages and backups are intentionally retained. Do not infer the active helper version from the newest staging directory; read the state file and verify installed hashes.

## Bootstrap and recovery

`bootstrap-server.sh` is only for initial installation, recovery, or deployment-key/account changes. Normal helper edits use `update-server-helpers.sh`.

For bootstrap/recovery:

1. Use a new unique staging directory; never overwrite an older staging file.
2. Stage the complete `ops/deploy` helper set and the audited public key.
3. Compare local and remote SHA-256 values and verify the public-key fingerprint.
4. Record the root `setup-ns` PID before the operation.
5. Run the bootstrap interactively as root.
6. Record the backup path printed by bootstrap.
7. Verify the same PID, helper hashes/modes, sudoers, key restriction, and application health afterward.

Bootstrap acquires the shared deployment lock before taking the point-in-time helper backup. It does not restart the application or change firewall rules.

Do not delete a failed release, failed helper set, old staging directory, uploaded package, or backup during recovery. Preserve it first, diagnose the failure, and restore only from a verified backup. Any manual recovery change must itself be backed up before replacement.

## Safe validation commands

Local validation:

```bash
./ops/deploy/test.sh
git status --short
git rev-parse HEAD
git rev-parse '@{upstream}'
```

The local SSH client should use `-F /dev/null` because the development machine's system SSH client configuration was previously found with unsafe ownership. Always retain `StrictHostKeyChecking=yes`.

The production noninteractive shell does not currently expose `curl` on PATH. Use the pinned Node health helper instead:

```bash
/usr/local/nvm/versions/node/v22.12.0/bin/node \
    /usr/local/libexec/nsromania-health-check.mjs \
    http://127.0.0.1:11000/api/health \
    EXPECTED_COMMIT

/usr/local/nvm/versions/node/v22.12.0/bin/node \
    /usr/local/libexec/nsromania-health-check.mjs \
    https://setup.nsromania.info/api/health \
    EXPECTED_COMMIT
```

Read the live application commit from `/var/log/nightscout/setup/RELEASE_SHA`. Query root PM2 only with the explicit Node, PM2, `PM2_HOME=/root/.pm2`, and minimal PATH values documented above.

Always check both filesystems before a production write:

```bash
df -h / /var/log/nightscout
```

## Migration cutover and rollback window

Production traffic moved to `45.134.39.79` on 2026-08-23. The Porkbun API reports both
`ns1.nsromania.info` and `ns2.nsromania.info` glue records at the new address, and the old and new
authoritative servers both serve zone serial `2026082302` with the apex and nameserver A records at the new address.

The retired application host at `194.55.154.47` temporarily relays TCP ports 80 and 443 to the new VPS. Its Nginx
boot enablement is disabled, while `nsromania-cutover-relay-http.service` and
`nsromania-cutover-relay-https.service` are enabled and active. Keep that host and both relays available for at least
72 hours after every `.info` parent nameserver publishes the new glue. Do not infer completion only from recursive
resolver answers. Query every authoritative `.info` parent directly and allow at least one complete 3600-second glue
TTL after they all agree.

The old databases are a rollback source, not an active replica; they diverged as soon as traffic entered the new VPS.
A rollback after cutover therefore requires an explicit data reconciliation before routing writes back to the old
applications.

The new VPS uses native Nginx, BIND, MySQL, MongoDB, Node, and PM2 services. Docker was used only for the validated
MongoDB 6 to 7 to 8 storage upgrade and was purged after cutover. Retained recovery data on the new VPS includes:

```text
/srv/nsromania-migration/source-archives/mongodb-filesystem-20260822T205046Z.tar.zst
/srv/nsromania-migration/rollback/pre-final-logical-restore-mongodb8-20260822T234743Z
/srv/nsromania-migration/rollback/pre-final-mysql-20260822T234743Z.sql.zst
```

These paths are root-only and contain production data. Do not copy, inspect, or prune them during an ordinary
application deployment.

## Overload incident maintenance (2026-11-15)

The full incident note (timeline, root cause, every change with its backup path, before/after numbers and follow-ups)
is kept locally in `ops/incidents/2026-11-14-overload.md`. That directory is git-ignored, so operational write-ups are
not committed.

In short, hypervisor CPU steal doubled to about 20% on a host with little headroom. That starved mongod, which
competed as one of about 400 processes, and started a reconnect/retry loop (load 300–450). A latent Nightscout default
amplified it: a 30 s pool idle time against a 60 s reload, about 1,400 SCRAM logins per minute. The resolution was:

- mongod CPU priority;
- `MONGO_MAX_IDLE_TIME_MS=600000` on every instance;
- a one-time stop/start of all instances;
- removal of 37 orphaned or unused instances: 12 `ns_domain` rows set to `active = 0`, and the apps deleted from PM2.

Afterwards PM2 held 380 apps, all online, and load was 20–30 with steal still about 17%. More capacity is the main
follow-up.

### Nightscout MongoDB pool idle time

Every instance must run with `MONGO_MAX_IDLE_TIME_MS=600000`. Nightscout 15's default of 30 s is shorter than its 60 s
data reload, so without this setting each instance re-authenticates its whole pool every minute. Since `2fbf865` the
panel sets this default in `tryStartDomain` (`src/lib/services/nsruntime.ts`), and a per-domain environment variable
overrides it. Running instances keep it in their saved PM2 environment. Check with
`grep -c MONGO_MAX_IDLE_TIME_MS /root/.pm2/dump.pm2` or by counting `"Successfully authenticated"` lines in
`mongod.log`, which should be close to 0 per minute.

## Last verified production snapshot

This section records the new production VPS after migration on 2026-08-23. It is dated evidence, not a substitute for
read-only revalidation.

| Item | Verified value |
| --- | --- |
| Live application commit | `9be6cc676902d0b439fb4e3de7f98934142f5c59` |
| Root PM2 | 355 applications plus one module; all applications online on unique loopback ports |
| HTTP port validation | 355 checked; 355 HTTP 200; zero timeouts; zero non-200 responses |
| Panel saved command | `/usr/local/nvm/versions/node/v22.12.0/bin/npm start` |
| Panel cwd | `/var/log/nightscout/setup` |
| Panel health | Local and public health matched the exact live commit |
| Deployment account | Locked `nsdeploy`; forced command and restricted key installed |
| Deployment helpers | All eight files matched the audited repository checksums and modes |
| MongoDB | Native 8.3.8, FCV 8.0, loopback-only authentication; 360 databases and 3,559 collections |
| MySQL | Native 8.0.46, loopback-only; all migrated `nightscout` and `acme` tables checked OK |
| DNS | BIND zone serial `2026082302`; Porkbun ns1/ns2 glue set to `45.134.39.79` |
| `/` and `/var/log/nightscout` capacity | 338 GiB total, about 238 GiB available, 30% used |
| Emergency swap | 8 GiB, enabled, `vm.swappiness=1`, unused at verification |
| UFW | Active; public SSH, DNS, HTTP, and HTTPS rules installed |

The one-time deployment bootstrap backup created during migration is:

```text
/var/log/nightscout/backup/bootstrap-20260823T012112Z
```

## Previous production snapshot

This section is historical evidence, not a substitute for read-only revalidation. It was recorded on 2026-08-15 after the helper updater was installed and exercised successfully.

| Item | Verified value |
| --- | --- |
| Installed helper source commit | `b5362ea88e7926a1353e4756e2adfa5a77c3bcd4` |
| Helper source CI run | `31896062530`, successful |
| Live application commit | `21fac7a891bfd730f67f151e255ed24f96113573` |
| Last successful manual deployment run | `31892535646` |
| Helper package SHA-256 | `31dc37a7f102c6bdbff13a450ca60e8b7bdaf7fb475c99517001ec5eef2f3467` |
| Helper state | `installed` at `2026-08-15T16:41:57Z` |
| `setup-ns` PID | `3940846` before and after bootstrap/helper update |
| Root PM2 | 352 records total; exactly one `setup-ns`, status `online` |
| Panel command | `/var/log/nightscout/setup/server.js` |
| Panel cwd | `/var/log/nightscout/setup` |
| Panel interpreter | `/usr/local/nvm/versions/node/v22.12.0/bin/node` |
| Local/public health | Healthy at exact live commit |
| `/var/log` capacity | 50 GiB total, about 10 GiB available, 79% used |
| `/` capacity during initial audit | About 271 MiB available, 97% used; not rechecked at final validation, so check it before future writes |
| UFW | Inactive; deliberately left unchanged |

Relevant retained backups:

```text
/var/log/nightscout/backup/20260815T152605Z-before-21fac7a891bfd730f67f151e255ed24f96113573
/var/log/nightscout/backup/bootstrap-20260815T151650Z
/var/log/nightscout/backup/bootstrap-20260815T163346Z
/var/log/nightscout/backup/bootstrap-20260815T164127Z
/var/log/nightscout/backup/helpers-20260815T164157Z-before-b5362ea88e7926a1353e4756e2adfa5a77c3bcd4.gXj3wGhU
```

The successful helper backup contains all eight previous installed helpers, directory metadata, the validated package/checksum, and a record that the state file did not previously exist. Earlier stopped preflight attempts and their staging data were deliberately retained rather than deleted.

No production database command, query, migration, seed, or connection was used while creating or validating this deployment system.
