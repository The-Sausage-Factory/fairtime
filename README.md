# Fairtime

Fairtime studies what UK broadcasters put out, with politics as the main lens: what each
channel airs, how much is new, repeated or live, who appears, and — later — what was said
and whether claims went unchallenged.

This repo is the **master record**. It holds no code: it explains how the Fairtime repos and
services fit together, every setup step taken in GitHub, Cloudflare and Hetzner, and the
decisions behind them.

## The repos

| Repo | Role |
|---|---|
| **fairtime** (this one) | Documentation: architecture, decisions, setup, runbooks, handover |
| [fairtime-capture](https://github.com/The-Sausage-Factory/fairtime-capture) | Archives the UK TV listings feed twice a day; keeps the episode-guide cache (TVmaze, TheTVDB) |
| [fairtime-schedules](https://github.com/The-Sausage-Factory/fairtime-schedules) | Works out every airing's status (new, repeat, live, film…) and the schedule-explorer data |
| [fairtime-server](https://github.com/The-Sausage-Factory/fairtime-server) | Scripts that build the server `fairtime-1` from scratch |

All are private. The listings feed is a dev/test source that may not be redistributed.

## How it works, in one picture

```mermaid
flowchart LR
  feed[UK TV listings feed<br/>dp247/Freeview-EPG] --> cap
  guides[TVmaze / TheTVDB] --> cap
  subgraph GitHub Actions
    cap[fairtime-capture<br/>05:17 + 16:47 UTC] --> sch[fairtime-schedules<br/>06:41 + 18:11 UTC]
  end
  cap -- releases --> gh[(GitHub Releases)]
  sch -- releases --> gh
  cap -- copy --> r2[(Cloudflare R2<br/>bucket fairtime)]
  sch -- copy --> r2
  r2 -- loader<br/>07:25 + 19:00 UTC --> db
  db -- backup 03:15 UTC --> bk[(R2 bucket<br/>fairtime-backups)]
  hc[Healthchecks.io<br/>email alerts] -. pings .- db
  subgraph fairtime-1 [Hetzner server fairtime-1]
    db[(PostgreSQL 17)]
    web[web app<br/>placeholder for now]
    tun[cloudflared]
  end
  you[You, in a browser] --> access[Cloudflare Access<br/>email sign-in]
  access --> tun --> web
```

## Where to start

| You want to… | Read |
|---|---|
| Pick up where the last session stopped | [docs/handover.md](docs/handover.md) |
| Understand the whole system | [docs/architecture.md](docs/architecture.md) |
| Know why something is the way it is | [docs/decisions.md](docs/decisions.md) |
| See exactly what was set up in each service | [docs/setup/](docs/setup/) — [GitHub](docs/setup/github.md), [Cloudflare](docs/setup/cloudflare.md), [Hetzner](docs/setup/hetzner.md), [Healthchecks](docs/setup/healthchecks.md) |
| Do a routine job (add a Mac, rotate a token, rebuild the server) | [docs/runbooks.md](docs/runbooks.md) |

## Key addresses

| What | Where |
|---|---|
| Web app (sign-in required) | https://app.fairtime.org.uk |
| Server | `ssh fairtime@46.224.29.186` |
| Archive | Cloudflare R2 bucket `fairtime` |
| Domain | `fairtime.org.uk` (Cloudflare Registrar) |

Secrets are never written in these docs: they say where each one is kept and what it can do.
