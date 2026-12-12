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
| Server | Hetzner Cloud CPX12 `fairtime-1`, Nuremberg | PostgreSQL 17, the web app (placeholder for now) and the Cloudflare tunnel, all in Docker. |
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

Each job copies its outputs to R2 at the end. A failed scheduled run emails the repo owner.

## R2 layout

| Key | What |
|---|---|
| `capture/epg-YYYY-MM/epg_YYYY-MM-DD.xml.gz` and `.sha256` | Each day's listings pull |
| `capture/guide/guide_cache.json.gz` | Episode-guide cache, replaced daily; weekly copies under `capture/guide/weekly/YYYY-Www/` |
| `schedules/status-YYYY-MM/status_YYYY-MM-DD.csv.gz`, `network_summary_YYYY-MM-DD.csv` | Each day's airing statuses |
| `schedules/history/history.json.gz` | Running history for the "seen before" rule (weekly copies too) |
| `schedules/explorer/explorer_airings.csv.gz`, `explorer_regions.csv` | Newest schedule-explorer data (weekly copies too) |

Keys follow the GitHub release tag and asset name: `<repo prefix>/<tag>/<asset>`.

## Server `fairtime-1`

| Item | Detail |
|---|---|
| Plan | Hetzner CPX12: 1 vCPU, 2 GB RAM, 40 GB disk, 20 TB traffic, €13.79 a month incl. VAT |
| Address | 46.224.29.186 (IPv4 and IPv6) |
| OS | Ubuntu 26.04 LTS, automatic security updates |
| Login | `ssh fairtime@46.224.29.186`; SSH keys only, no passwords; root also key only |
| Firewall | ufw allows SSH (22) only; fail2ban on SSH |
| Memory | 2 GB plus a 2 GB swap file |
| Services | `/srv/fairtime/compose.yaml`: `db` (PostgreSQL 17 on 127.0.0.1:5432, data in `/srv/fairtime/pgdata`), `web` (nginx placeholder, to be replaced by the app), `tunnel` (cloudflared) |
| Secrets on the server | `/srv/fairtime/.env` (database password), `/srv/fairtime/tunnel.env` (tunnel token); both root-only |
| Build | `fairtime-server`: `bootstrap.sh` (stage 1), `stage2-tunnel.sh` (stage 2). Both safe to re-run. |

## Web access

```
browser → https://app.fairtime.org.uk
        → Cloudflare Access (application "Fairtime", policy "Ross": allow Ross's email, one-time PIN)
        → Cloudflare Tunnel "fairtime-1" (published route app.fairtime.org.uk → http://web:80)
        → cloudflared on fairtime-1 → web container
```

## Data sizes (Dec 2026)

| Data | Size |
|---|---|
| Raw listings | about 2 MB a pull, under 1 GB a year |
| Episode-guide cache | about 16 MB |
| Daily status and explorer files | 1–5 MB a day |
| Database | a few GB a year (about 50,000 airings a day) |

## Monthly running cost

| Item | Cost |
|---|---|
| Hetzner CPX12 | €13.79 incl. VAT |
| Cloudflare R2 | free under 10 GB-month |
| Cloudflare Tunnel and Access (Free plan) | free |
| GitHub Actions | free within 2,000 minutes a month (about 750 used) |
| Domain `fairtime.org.uk` | yearly registry fee, at cost |
