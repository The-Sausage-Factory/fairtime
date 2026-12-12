# Handover

Where Fairtime stands, what's next, and what to watch. Update this at the end of every working
session. *Last updated: 12 December 2026.*

## State

- **Capture** runs twice a day and archives the full listings; the episode-guide cache updates
  after each run.
- **Schedule analysis** gives every airing a status twice a day and writes the explorer data.
- **R2** receives a copy of every release file after each run (since 11 Dec). Releases are still
  the primary copy.
- **Server `fairtime-1`** is built (stages 1 and 2): PostgreSQL running but empty; a placeholder
  page at https://app.fairtime.org.uk behind email sign-in, tested end to end.
- **Prototype UI:** a Claude Data artifact, the schedule explorer
  (https://claude.ai/artifact/Eb8WLKE4rba1NqUCQapo8D). It holds a copy of the 10 Dec data and
  doesn't refresh itself. Views: channel, region and day pickers; status mix; main-channel
  comparison; week strip; day schedule with "how was this decided"; biggest programmes; show
  drill-down.

## Next steps, in order

1. **R2 loader on the server:** a daily job that fetches new files from R2 into PostgreSQL. Needs a
   read-only R2 token for the server, stored root-only like `tunnel.env`.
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

## How we work

- Ross runs anything that touches the server or a dashboard, and pastes the result back. Claude's
  workspace can't SSH to the server.
- Server changes are scripts in fairtime-server, safe to re-run, run as
  `ssh fairtime@46.224.29.186 "sudo bash -s" < script.sh`.
- Secrets never go in chat, repos or docs.
- Decisions get an entry in [decisions.md](decisions.md); setup steps go in [setup/](setup/).
- Working results first; structural choices are confirmed before building.
