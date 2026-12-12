# Handover

Where Fairtime stands, what's next, and what to watch. Update this at the end of every working
session. *Last updated: 12 December 2026 (late evening, web app live; channel page written).*

## State

- **Capture** runs twice a day and archives the full listings; the episode-guide cache updates
  after each run.
- **Schedule analysis** gives every airing a status twice a day and writes the explorer data.
- **R2** receives a copy of every release file after each run (since 11 Dec). Releases are still
  the primary copy.
- **Server `fairtime-1`** is built (stages 1 and 2): PostgreSQL running; a placeholder page at
  https://app.fairtime.org.uk behind email sign-in, tested end to end.
- **R2 loader** (stage 3, fairtime-server `stage3-loader.sh` + `loader/`) is written and tested
  against the real 9–12 Dec files, and **installed on `fairtime-1` on 12 Dec 2026**: first run
  loaded 4 pulls (9–12 Dec), 69,755 airings (97% with descriptions, 784 superseded), database
  174 MB. Runs at 07:25 and 19:00 UTC.
  How it fills the database: [D-20](decisions.md#d-20--how-the-loader-fills-the-database-12-dec-2026),
  [D-21](decisions.md#d-21--the-loader-runs-on-the-host-from-a-systemd-timer-12-dec-2026).
- **Backup and alerts** (stage 4, fairtime-server `stage4-backup.sh` + `backup/`) **installed on
  12 Dec 2026**: nightly backup at 03:15 UTC to the `fairtime-backups` bucket (first dump in,
  daily and monthly); the loader and backup report to Healthchecks.io, which emails on a failed or
  missing run. Restore was tested locally (a damaged database got all 69,755 airings back); it
  hasn't been run on the server.
- **rclone** on the server is rclone's own current release (v1.76.1), not Ubuntu's 1.60, which
  got "501 Not Implemented" from R2 (see [Hetzner setup](setup/hetzner.md#building-the-server)).
  [D-22](decisions.md#d-22--nightly-database-backup-to-its-own-r2-bucket-12-dec-2026),
  [D-23](decisions.md#d-23--alerts-through-healthchecksio-12-dec-2026).
- **Web app** (stage 5, fairtime-server `stage5-web.sh` + `web/`) is **installed and live** at
  https://app.fairtime.org.uk (12 Dec 2026): the schedule explorer's views on the live database (channel, region, week and day
  pickers; status tiles; main-channel comparison; week strip; day schedule with "how was this
  decided"; biggest programmes; show drill-down). FastAPI with htmx, rendered on the server
  ([D-24](decisions.md#d-24--the-web-app-python-rendered-on-the-server-with-htmx-12-dec-2026)),
  reading through the read-only role `fairtime_web`
  ([D-25](decisions.md#d-25--the-app-reads-the-database-through-a-read-only-role-12-dec-2026)).
  Checked against the real 9–12 Dec files: figures match a direct SQL count; every view answers
  in under 0.2 s. The Docker image itself hasn't been built yet (no Docker in Claude's workspace);
  the stage 5 script builds it on the server and checks the page.
- **Channel page** (`/channel/<channel>`, fairtime-server PR #6) is **written and tested, not yet
  deployed**: one network over any range of days, with presets; hours by status per day or week;
  time-of-day mix; the main channels compared over the same days; every show with its usual slot;
  regional versions' own programmes; late schedule changes, with retimes kept apart. Programme
  types and presenters/guests are placeholders until that data is captured
  ([D-26](decisions.md#d-26--a-channel-page-for-any-range-of-days-12-dec-2026)). Checked against
  the real 9–12 Dec files: its hours match the explorer's for the same week.
- **Prototype UI:** a Claude Data artifact, the schedule explorer
  (https://claude.ai/artifact/Eb8WLKE4rba1NqUCQapo8D). It holds a copy of the 10 Dec data and
  doesn't refresh itself; the web app replaces it once installed. Views: channel, region and day pickers; status mix; main-channel
  comparison; week strip; day schedule with "how was this decided"; biggest programmes; show
  drill-down.

## Next steps, in order

1. **Check the first scheduled runs:** loader 19:00 (should reload 12 Dec, replaced by the 18:11
   status run) and 07:25 (adds 13 Dec); backup 03:15. Healthchecks shows each; details in
   `journalctl -u fairtime-loader -e` / `-u fairtime-backup -e`.
2. **Switch the pipelines to read from R2** and stop writing Releases, once R2 has matched them for
   a few days.
3. **Deploy the channel page:** merge fairtime-server PR #6, then re-run stage 5 (the
   [runbook](runbooks.md#update-or-check-the-web-app)) and open
   https://app.fairtime.org.uk/channel/bbc-one.
4. **Programme types** for the channel page
   ([D-27](decisions.md#d-27--programme-types-from-the-episode-guide-then-listing-rules-12-dec-2026)):
   fairtime-schedules writes each airing's type from the guide cache's TVmaze `type` and `genres`
   (already fetched), with listing rules for news, live sport and films; the loader adds the
   columns; the page shows hours and share by type, with the unclassified share.
5. **Presenters and guests**
   ([D-28](decisions.md#d-28--presenters-and-guests-three-sources-names-kept-unresolved-12-dec-2026)):
   capture fetches TVmaze cast with the guide (`embed[]=cast`, no extra calls); a name finder on
   descriptions; then vet broadcasters' own programme pages (BBC first) as a third source.
6. Then: search, a page for the loader's runs.
7. **Sausage-NAS** nightly copy of the R2 bucket.
8. Then programme selection, and a content-capture proof of concept (Freeview tuner on
   Sausage-NAS, transcription on the Mac Studio).

## Open issues

| Issue | Note |
|---|---|
| Law & Order on 5USA | About 7% "probably new" after the guide fix. Capture's overseas lookup should find the US show from the 13 Dec runs; check it. |
| Columbo, Jesse Stone, The X-Files | Now "unknown" instead of "repeat": their guide match came from part of the title, so they need an episode match ([D-10](decisions.md#d-10--reject-guide-matches-that-cant-be-right-10-dec-2026)). |
| ITV1 London label | The region map labels ITV1's London version `ITV1London` (no space), so pages show that. Cosmetic; fix in `explorer_regions.csv`. |
| Channel 4 on Sat 12 Dec | The channel page shows almost the whole day as film. Check it's right and not a status rule misfiring. |
| Truncated titles | Feed titles cut off (e.g. "MOTD Live: Women's Super…") appear as separate shows. |
| Archive gap | 18 and 20 June 2026 are mentioned in capture's README but aren't archived. The archive starts 8 Dec 2026. |
| `CAPTURE_TOKEN` expiry | Check the date; renew before it lapses ([runbook](runbooks.md#renew-the-capture_token)). |
| Actions minutes | About 25 a day of 2,000 a month; watch as the guide cache grows. |
| Region mapping | Channel Islands use ITV Meridian South; Channel 4 uses ad areas; Wales takes Channel 4 Midlands. May need correcting. |
| Sign-in page name | Shows `little-resonance-f7c3`; cosmetic. |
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
