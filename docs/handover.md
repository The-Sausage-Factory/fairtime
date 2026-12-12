# Handover

Where Fairtime stands, what's next, and what to watch. Update this at the end of every working
session. *Last updated: 12 December 2026.*

## State

- **Capture** runs twice a day and archives the full listings; the episode-guide cache updates
  after each run.
- **Schedule analysis** gives every airing a status twice a day and writes the explorer data.
- **R2** receives a copy of every release file after each run (since 11 Dec). Releases are still
  the primary copy.
- **Server `fairtime-1`** is built (stages 1 and 2): PostgreSQL running; a placeholder page at
  https://app.fairtime.org.uk behind email sign-in, tested end to end.
- **R2 loader** (stage 3, fairtime-server `stage3-loader.sh` + `loader/`) is written and tested
  against the real 9–12 Dec files on a local PostgreSQL: about 4 seconds a pull, 69,755 airings,
  97% with descriptions, 784 marked superseded. **Not installed on the server yet** (step 1 below).
  How it fills the database: [D-20](decisions.md#d-20--how-the-loader-fills-the-database-12-dec-2026),
  [D-21](decisions.md#d-21--the-loader-runs-on-the-host-from-a-systemd-timer-12-dec-2026).
- **Prototype UI:** a Claude Data artifact, the schedule explorer
  (https://claude.ai/artifact/Eb8WLKE4rba1NqUCQapo8D). It holds a copy of the 10 Dec data and
  doesn't refresh itself. Views: channel, region and day pickers; status mix; main-channel
  comparison; week strip; day schedule with "how was this decided"; biggest programmes; show
  drill-down.

## Next steps, in order

1. **Install the R2 loader (Ross):** create the read-only R2 token
   ([Cloudflare setup](setup/cloudflare.md#read-only-token-for-the-server-loader-12-dec-2026)),
   then run stage 3 from the
   [fairtime-server README](https://github.com/The-Sausage-Factory/fairtime-server#stage-3-the-r2-loader-stage3-loadersh-loader)
   and paste the summary back. Expect 4 pulls (9–12 Dec, or more by then) and about 70,000
   airings. Then check the 19:00 run the next day: `journalctl -u fairtime-loader -e`.
2. **Nightly database backup to R2** (pg_dump), with a token that can only write backups.
3. **Switch the pipelines to read from R2** and stop writing Releases, once R2 has matched them for
   a few days.
4. **The web app** at app.fairtime.org.uk, replacing the `web` placeholder (same service name,
   port 80), starting from the explorer's views and reading PostgreSQL.
5. **Sausage-NAS** nightly copy of the R2 bucket.
6. Then programme selection, and a content-capture proof of concept (Freeview tuner on
   Sausage-NAS, transcription on the Mac Studio).

## Open issues

| Issue | Note |
|---|---|
| Law & Order on 5USA | About 7% "probably new" after the guide fix. Capture's overseas lookup should find the US show from the 13 Dec runs; check it. |
| Columbo, Jesse Stone, The X-Files | Now "unknown" instead of "repeat": their guide match came from part of the title, so they need an episode match ([D-10](decisions.md#d-10--reject-guide-matches-that-cant-be-right-10-dec-2026)). |
| Truncated titles | Feed titles cut off (e.g. "MOTD Live: Women's Super…") appear as separate shows. |
| Archive gap | 18 and 20 June 2026 are mentioned in capture's README but aren't archived. The archive starts 8 Dec 2026. |
| `CAPTURE_TOKEN` expiry | Check the date; renew before it lapses ([runbook](runbooks.md#renew-the-capture_token)). |
| Actions minutes | About 25 a day of 2,000 a month; watch as the guide cache grows. |
| Region mapping | Channel Islands use ITV Meridian South; Channel 4 uses ad areas; Wales takes Channel 4 Midlands. May need correcting. |
| Sign-in page name | Shows `little-resonance-f7c3`; cosmetic. |
| Loader alerts | A failed loader run is only in the journal and `load_run`; nothing emails. Add an alert (e.g. a dead-man check) with the backup job. |
| Status vs listings timing | The 06:41 status run uses the morning pull; capture's 16:47 run then replaces that day's XMLTV. Until 18:11 re-runs status, a few dozen airings (about 25 of 48,000) don't find their description. The 19:00 load fixes it. |
| Feed time offset | Every time in the feed is `+0000` so far. Status files drop the offset; the loader takes it from the XMLTV, so British Summer Time should still load correctly, but check the first pull after 29 Mar 2027. |
| Older day replaced | If a past day's status file is ever regenerated, the loader skips it and says so; run `run.sh --rebuild` ([runbook](runbooks.md#reload-the-database-from-r2)). |

## How we work

- Ross runs anything that touches the server or a dashboard, and pastes the result back. Claude's
  workspace can't SSH to the server.
- Server changes are scripts in fairtime-server, safe to re-run, run as
  `ssh fairtime@46.224.29.186 "sudo bash -s" < script.sh`.
- Secrets never go in chat, repos or docs.
- Decisions get an entry in [decisions.md](decisions.md); setup steps go in [setup/](setup/).
- Working results first; structural choices are confirmed before building.
