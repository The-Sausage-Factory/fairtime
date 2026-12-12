# GitHub setup

Account: **The-Sausage-Factory** (Ross's personal account). All Fairtime repos are private.

## Repos

| Repo | Created | Contents |
|---|---|---|
| `fairtime-capture` | 8 Dec 2026 | Listings archiver and episode-guide cache |
| `fairtime-schedules` | 9 Dec 2026 | Airing-status pipeline and explorer data |
| `fairtime-server` | 12 Dec 2026 | Server build scripts |
| `fairtime` | 12 Dec 2026 | This documentation |

Each was created empty on github.com (no README, .gitignore or licence) and filled by Claude.

## Workflows

| Repo | Workflow | When | Does |
|---|---|---|---|
| capture | **Archive EPG** (`archive-epg.yml`) | 05:17 and 16:47 UTC, or Run workflow | Fetches the listings, checks the feed's health (fails if STALE or THIN), stores the day's pull in release `epg-YYYY-MM`, copies to R2 |
| capture | **Episode guide** (`episode-guide.yml`) | After each successful Archive EPG run | Looks titles up on TVmaze and TheTVDB, updates release `guide`, copies to R2 |
| schedules | **Daily status** (`daily-status.yml`) | 06:41 and 18:11 UTC, or Run workflow | Runs the pipeline on the newest pull; updates releases `status-YYYY-MM`, `explorer`, `history`; copies to R2 |

Run any of them by hand from **Actions → (workflow) → Run workflow**. A failed scheduled run
emails the account owner.

## Secrets

Set under each repo's **Settings → Secrets and variables → Actions → Repository secrets**. Values
are never shown again once saved, and never appear in logs.

| Secret | Repos | What it is | Where it comes from |
|---|---|---|---|
| `TVDB_API_KEY` | capture | TheTVDB API v4 key | thetvdb.com account |
| `TVDB_PIN` | capture | Only for a subscriber ("user-supported") TVDB key | thetvdb.com account |
| `CAPTURE_TOKEN` | schedules | Fine-grained GitHub token, read-only *Contents* on fairtime-capture, so the pipeline can download capture's releases | github.com → Settings → Developer settings → Fine-grained tokens. **Check its expiry date** and renew before it lapses, or Daily status fails. |
| `R2_ACCOUNT_ID` | capture, schedules | Cloudflare account ID (the 32-character part of the R2 endpoint) | Cloudflare → R2 |
| `R2_ACCESS_KEY_ID` | capture, schedules | R2 API token's access key | Cloudflare → R2 → API Tokens |
| `R2_SECRET_ACCESS_KEY` | capture, schedules | R2 API token's secret | Same; shown once at creation |

Optional repository **variable** `R2_BUCKET` overrides the bucket name (default `fairtime`).

Things learned:
- Secrets must be **repository secrets** on the **Secrets** tab. Environment secrets, variables,
  Codespaces or Dependabot secrets aren't seen by these workflows (that's why capture's first R2
  run copied nothing).
- Paste secrets straight into GitHub, never into chat.

## SSH keys on the account

Under **Settings → SSH and GPG keys**: the MacBook Air key (`ross-macbook`) and the Mac Studio key.
The server fetches them with `ssh-import-id-gh The-Sausage-Factory` — see
[runbooks](../runbooks.md#add-a-new-computer).

## Releases (being replaced by R2)

| Release tag | Repo | Assets |
|---|---|---|
| `epg-YYYY-MM` | capture | `epg_YYYY-MM-DD.xml.gz`, `.sha256` |
| `guide` | capture | `guide_cache.json.gz` (replaced each run) |
| `status-YYYY-MM` | schedules | `status_YYYY-MM-DD.csv.gz`, `network_summary_YYYY-MM-DD.csv` |
| `history` | schedules | `history.json.gz` (replaced each run) |
| `explorer` | schedules | `explorer_airings.csv.gz`, `explorer_regions.csv` (replaced each run) |

## Actions usage

About 25 minutes a day (mostly the episode-guide job), against GitHub Free's 2,000 minutes a month
for private repos. Check **Settings → Billing and plans** now and then as the guide cache grows.
