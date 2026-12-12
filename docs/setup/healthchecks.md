# Healthchecks.io setup

Healthchecks.io emails when a scheduled job reports a failure, or doesn't report at all (a stopped
server, a broken timer). Each job pings a secret URL at the start and end of every run, with its
exit status and the last lines of its log
([D-23](../decisions.md#d-23--alerts-through-healthchecksio-12-dec-2026)).

## Account and checks (12 Dec 2026)

1. Sign up at healthchecks.io (free **Hobbyist** plan: 20 checks). The email address you sign up
   with gets the alerts (**Integrations** → Email is on by default).
2. Project: rename the default project to **Fairtime**.
3. **Add Check** twice, setting each one's **Schedule** to **Cron**, time zone **UTC**:

| Name | Cron | Grace time | Pinged by |
|---|---|---|---|
| `fairtime-1 loader` | `25 7,19 * * *` | 1 hour | `/opt/fairtime-loader/run.sh` |
| `fairtime-1 backup` | `15 3 * * *` | 1 hour | `/opt/fairtime-backup/backup.sh` |

4. Copy each check's **ping URL** (`https://hc-ping.com/…`) straight into the stage 4 prompts
   ([fairtime-server README](https://github.com/The-Sausage-Factory/fairtime-server#stage-4-nightly-backup-and-alerts-stage4-backupsh-backup)).
   Anyone with a ping URL could mark a check up or down, so treat them like secrets: they live
   only in `/srv/fairtime/healthchecks.env` on the server (root only).

Stage 4 runs a backup and a loader run straight away, so both checks turn green.

## What an alert means

| Email says | Likely cause | Look at |
|---|---|---|
| Check is **down**, last ping "failure" | The job ran and failed; the email and the check's log show its last lines | `journalctl -u fairtime-loader -e` or `-u fairtime-backup -e` |
| Check is **down**, no recent ping | The job didn't run: server off, timer disabled, or no network | `ssh` in; `systemctl list-timers 'fairtime-*'` |
| Loader failed, R2 errors | The read-only token was deleted or expired | [Rotate the server's read-only R2 token](../runbooks.md#rotate-the-servers-read-only-r2-token) |
| Loader failed after a Daily status failure | Usually not: the loader just finds nothing new. Check the GitHub run. | GitHub Actions |
