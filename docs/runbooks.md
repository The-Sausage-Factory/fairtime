# Runbooks

Routine jobs, step by step. Commands run in Terminal on a Mac unless stated.

## Log in to the server

```bash
ssh fairtime@46.224.29.186
```

`fairtime` has sudo without a password. Services live in `/srv/fairtime`:

```bash
cd /srv/fairtime
sudo docker compose ps              # what's running
sudo docker compose logs -f tunnel  # follow a service's log (db, web, tunnel)
sudo docker compose restart web
```

## Add a new computer

1. On the new Mac: `ls ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -C "ross-<machine>"`
2. `pbcopy < ~/.ssh/id_ed25519.pub`, then github.com → Settings → SSH and GPG keys → New SSH key.
3. From a computer that can already log in:
   ```bash
   ssh fairtime@46.224.29.186 'ssh-import-id-gh The-Sausage-Factory && sudo ssh-import-id-gh The-Sausage-Factory'
   ```
   Or from the Hetzner web console as root: `ssh-import-id-gh The-Sausage-Factory` and
   `sudo -u fairtime ssh-import-id-gh The-Sausage-Factory`.
4. Test from the new Mac: `ssh fairtime@46.224.29.186`.

To remove a computer, delete its key on GitHub and its line from
`~/.ssh/authorized_keys` for both `fairtime` and `root` on the server.

## Locked out of SSH

1. Hetzner Cloud → `fairtime-1` → **Console** (`>_`). Log in as root with the root password
   (Rescue → Reset root password if forgotten).
2. `fail2ban-client unban --all` if repeated failures blocked you.
3. `ssh-import-id-gh The-Sausage-Factory` to reload your keys (the console types `;` for `:`).

## Re-run or rebuild the server

Every stage is safe to re-run on the existing server. To rebuild from nothing: create a new
server (see [Hetzner setup](setup/hetzner.md)) with your SSH key, then run the stages in order from
the [fairtime-server](https://github.com/The-Sausage-Factory/fairtime-server) README: 1 and 2, then 3
with the read-only R2 token (its first run loads every day from R2), 4 for backups and alerts, and
5 for the web app. Everything the loader brings in can be rebuilt from R2, but **your genre and
status edits (`show_override`, `show_override_log`) can't**: restore the latest backup after stage 5
to get them back.

## Rotate the tunnel token

1. Cloudflare → Networking → Tunnels → `fairtime-1` → refresh or rotate the token, and copy it.
2. Re-run stage 2 with the new token (the `read -rs` command in the fairtime-server README).
   Without a new token, stage 2 keeps the saved one.

## Rotate the R2 token

1. Cloudflare → R2 → API Tokens: create a new Object Read & Write token for bucket `fairtime`.
2. Update `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` in **both** fairtime-capture and
   fairtime-schedules (Settings → Secrets and variables → Actions).
3. Run Archive EPG by hand and check its **Copy to R2** step says "… copied, … already there".
4. Delete the old token.

## Rotate the server's read-only R2 token

1. Cloudflare → R2 → API Tokens: create a new **Object Read only** token for bucket `fairtime`
   ([Cloudflare setup](setup/cloudflare.md#read-only-token-for-the-server-loader-12-dec-2026)).
2. Re-run stage 3 with the new values (the `read -rs` lines in the fairtime-server README); it
   checks the token reads and can't write.
3. Delete the old token.

## Restore the database from a backup

`sudo /opt/fairtime-backup/restore.sh` lists the backups in `fairtime-backups`.
`sudo /opt/fairtime-backup/restore.sh latest --yes` replaces the database with the newest one
(or give a day, `2026-12-13`, or a month, `2026-12`). The loader is paused while it runs and
catches up from R2 on its next run. Rebuilding from the archive (below) is the alternative for
everything the loader brings in. It isn't for your edits on the Shows page, which only the backup holds.

On a rebuilt server: stages 1 to 4 first (stage 4 needs the same backup token), then restore.

## Rotate the backup token

1. Cloudflare → R2 → API Tokens: a new **Object Read & Write** token for `fairtime-backups` only
   ([Cloudflare setup](setup/cloudflare.md#backup-bucket-and-its-token-12-dec-2026)).
2. Re-run stage 4 with just the two token values (leave the ping URLs out; they're kept).
3. Delete the old token.

## An alert email from Healthchecks.io

See [what an alert means](setup/healthchecks.md#what-an-alert-means). After fixing, run the job by
hand (`sudo systemctl start fairtime-loader` or `fairtime-backup`); the check turns green.

## Check the loader

On the server: `systemctl list-timers fairtime-loader` (next run), `journalctl -u fairtime-loader -e`
(last run's output), or in the database:
`select id, ok, finished_at, summary from load_run order by id desc limit 3;`
Run it now with `sudo systemctl start fairtime-loader`.

## Update or check the web app

From your Mac, in the fairtime-server folder: `scp -rq web fairtime@46.224.29.186:/tmp/fairtime-web`
then `ssh fairtime@46.224.29.186 "sudo bash -s" < stage5-web.sh`. It rebuilds the image and checks
the page answers. On the server, `sudo docker compose -f /srv/fairtime/compose.yaml ps web` shows its
health and `... logs --tail 50 web` its log. If the page says the database has no listings, check
the loader. The app reads through `fairtime_web`, which can't change anything.

## Reload the database from R2

`sudo /opt/fairtime-loader/run.sh --rebuild` empties the loaded tables and loads every day again,
oldest first (a few seconds a day). Needed after an older day's status file is replaced; the
loader reports "changed, but older than the newest loaded day … skipped" when that happens.

## Renew the CAPTURE_TOKEN

Daily status reads capture's releases with `CAPTURE_TOKEN`, a fine-grained GitHub token. When it
expires the job fails.
1. github.com → Settings → Developer settings → Fine-grained tokens → regenerate (read-only
   *Contents*, repository fairtime-capture only).
2. Update the `CAPTURE_TOKEN` secret in fairtime-schedules.

## Check R2 has everything

Each workflow's **Copy to R2** step prints `R2 fairtime/<prefix>: N copied, M already there` in its
log and summary. A run where everything says "already there" means R2 and Releases match.

## Run a workflow by hand

GitHub → repo → **Actions** → choose the workflow → **Run workflow**. Archive EPG triggers Episode
guide automatically when it succeeds.

## Give someone else access to the app

Cloudflare → Zero Trust → Access controls → Applications → Fairtime → policy `Ross` → add their
email under Include → Emails (or make a second policy). They sign in with an emailed code.
