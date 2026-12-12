# Architecture

How Fairtime runs and where its data lives. The reasons are in [decisions.md](decisions.md).

## The funnel

| Stage | What happens | State (Dec 2026) |
|---|---|---|
| 1. Capture | Archive every channel's listings, every day | Running |
| 2. Track and analyse schedules | Airing status per programme, channel and region | Running; prototype UI |
| 3. Select programmes | Pick programmes, by hand or by rule, for deeper analysis | Not started |
| 4. Analyse content | Transcripts, who appeared, what was said, contradictions | Not started |

Listings only look forward (today plus about 8 days), so a day not captured is lost for good.
That is why capture runs on its own and never depends on the server.

## Components

| Part | Where | What it does |
|---|---|---|
| Capture | GitHub Actions, `fairtime-capture` | Fetches the full XMLTV pull at 05:17 and 16:47 UTC and stores the day's latest pull. After each run, the Episode guide job looks titles up on TVmaze and TheTVDB and updates the guide cache. |
| Schedule analysis | GitHub Actions, `fairtime-schedules` | At 06:41 and 18:11 UTC, runs the status pipeline on the newest pull and writes status files, explorer files and the running "seen before" history. |
| Archive | Cloudflare R2 bucket `fairtime` (and, for now, GitHub Releases) | The source of truth. Every workflow copies its release files to R2 when it finishes. |
| Server | Hetzner Cloud CPX12 `fairtime-1`, Nuremberg | PostgreSQL 17, the web app (the schedule explorer, read-only on the database) and the Cloudflare tunnel, all in Docker. The R2 loader, on the host, loads each day's files into PostgreSQL. |
| Access | Cloudflare Tunnel and Access, domain `fairtime.org.uk` | The server connects out to Cloudflare; Access asks for email sign-in before anything reaches the server. |
| Home node (later) | Sausage-NAS and Mac Studio | Freeview tuner recordings and transcription. Video stays at home. |

## Rules the design keeps

- **The database can always be rebuilt from R2.** Only what people enter in the app lives just in the database, and that is backed up nightly to R2.
- **Capture never depends on the server.**
- **Two copies of everything that can't be recreated:** R2, plus a nightly copy on Sausage-NAS (to set up).
- **Video stays at home,** kept only as long as transcription needs it.
- **The server opens SSH only,** by key only. Web traffic arrives only through the tunnel, after sign-in.
- **No secrets in repos, docs or chat.** Each secret lives in exactly one place, listed in the setup docs.

## Daily timeline (UTC)

| Time | Job |
|---|---|
| 05:17 | Archive EPG (capture) → Episode guide straight after |
| 06:41 | Daily status (schedules) |
| 16:47 | Archive EPG → Episode guide |
| 18:11 | Daily status |
| 03:15 | Database backup on `fairtime-1` → R2 bucket `fairtime-backups` |
| 07:25, 19:00 | R2 loader on `fairtime-1`: copy new files from R2, load them into PostgreSQL |

Each job copies its outputs to R2 at the end. A failed scheduled run emails the repo owner. The loader and the backup report each run to Healthchecks.io, which emails if one fails or doesn't happen ([D-23](decisions.md#d-23--alerts-through-healthchecksio-12-dec-2026)).

## R2 layout

| Key | What |
|---|---|
| `capture/epg-YYYY-MM/epg_YYYY-MM-DD.xml.gz` and `.sha256` | Each day's listings pull |
| `capture/guide/guide_cache.json.gz` | Episode-guide cache, replaced daily; weekly copies under `capture/guide/weekly/YYYY-Www/` |
| `schedules/status-YYYY-MM/status_YYYY-MM-DD.csv.gz`, `network_summary_YYYY-MM-DD.csv` | Each day's airing statuses |
| `schedules/history/history.json.gz` | Running history for the "seen before" rule (weekly copies too) |
| `schedules/explorer/explorer_airings.csv.gz`, `explorer_regions.csv` | Newest schedule-explorer data (weekly copies too) |

Keys follow the GitHub release tag and asset name: `<repo prefix>/<tag>/<asset>`.

Database backups are in a separate bucket, **`fairtime-backups`**, so the server's backup token
can't touch the archive ([D-22](decisions.md#d-22--nightly-database-backup-to-its-own-r2-bucket-12-dec-2026)):

| Key | What | Kept |
|---|---|---|
| `daily/fairtime_YYYY-MM-DD.dump` | `pg_dump -Fc` of the whole database | 7 days |
| `monthly/fairtime_YYYY-MM.dump` | The first backup of each month | 6 months |

## Server `fairtime-1`

| Item | Detail |
|---|---|
| Plan | Hetzner CPX12: 1 vCPU, 2 GB RAM, 40 GB disk, 20 TB traffic, €13.79 a month incl. VAT |
| Address | 46.224.29.186 (IPv4 and IPv6) |
| OS | Ubuntu 26.04 LTS, automatic security updates |
| Login | `ssh fairtime@46.224.29.186`; SSH keys only, no passwords; root also key only |
| Firewall | ufw allows SSH (22) only; fail2ban on SSH |
| Memory | 2 GB plus a 2 GB swap file |
| Services | `/srv/fairtime/compose.yaml`: `db` (PostgreSQL 17 on 127.0.0.1:5432, data in `/srv/fairtime/pgdata`), `web` (the Fairtime app: FastAPI, built from fairtime-server `web/`, connecting as the read-only role `fairtime_web`), `tunnel` (cloudflared) |
| Secrets on the server | `/srv/fairtime/.env` (database password), `/srv/fairtime/tunnel.env` (tunnel token), `/srv/fairtime/r2-read.env` (read-only R2 token), `/srv/fairtime/r2-backup.env` (backup-bucket token), `/srv/fairtime/healthchecks.env` (ping URLs); all root-only |
| Loader | `/opt/fairtime-loader` (`run.sh`, `load.py`, `schema.sql`), systemd `fairtime-loader.timer`; local copy of the R2 files it uses in `/srv/fairtime/r2` |
| Backup | `/opt/fairtime-backup` (`backup.sh`, `restore.sh`), systemd `fairtime-backup.timer`; newest dump also kept in `/srv/fairtime/backups` |
| Tools on the host | rclone (rclone's own release, installed by stage 3), Python 3 with psycopg, Postgres client |
| Build | `fairtime-server`: `bootstrap.sh` (stage 1), `stage2-tunnel.sh` (stage 2), `stage3-loader.sh` (stage 3), `stage4-backup.sh` (stage 4). All safe to re-run. |

## Database

Loaded from R2 by the loader ([D-20](decisions.md#d-20--how-the-loader-fills-the-database-12-dec-2026)),
so it can be rebuilt at any time with `run.sh --rebuild`.

| Table | Holds |
|---|---|
| `airing` | One row per airing (channel, start): the newest pull's status, rule and confidence; network, show, scope, `count_once`; guide match; description, sub-title, categories, episode numbers; `first_pull`, `last_pull`; `superseded` if a newer pull dropped it; full-text `search` |
| `channel` | Every channel: name, logo, kind, network |
| `pull` | Each day loaded: files, SHA-256, time span, counts |
| `region_channel` | Each viewer region's version of BBC One, BBC Two, ITV and Channel 4 |
| `load_run` | Each loader run and its summary |

Airtime uses `count_once and not superseded`. Hours for one viewer also need `region_channel`,
since `count_once` counts every region's opt-outs once (BBC One sums to about 35 hours a day).

## Web access

```
browser → https://app.fairtime.org.uk
        → Cloudflare Access (application "Fairtime", policy "Ross": allow Ross's email, one-time PIN)
        → Cloudflare Tunnel "fairtime-1" (published route app.fairtime.org.uk → http://web:80)
        → cloudflared on fairtime-1 → web container (the app) → PostgreSQL as fairtime_web (read only)
```

## Data sizes (Dec 2026)

| Data | Size |
|---|---|
| Raw listings | about 2 MB a pull, under 1 GB a year |
| Episode-guide cache | about 16 MB |
| Daily status and explorer files | 1–5 MB a day |
| Database | about 280 MB for the first four pulls (70,000 airings); about 6,000 new airings a day, a few GB a year with descriptions and the search index |

## Monthly running cost

| Item | Cost |
|---|---|
| Hetzner CPX12 | €13.79 incl. VAT |
| Cloudflare R2 | free under 10 GB-month (archive plus backups; a backup is about 7 MB now) |
| Healthchecks.io (Hobbyist) | free |
| Cloudflare Tunnel and Access (Free plan) | free |
| GitHub Actions | free within 2,000 minutes a month (about 750 used) |
| Domain `fairtime.org.uk` | yearly registry fee, at cost |
