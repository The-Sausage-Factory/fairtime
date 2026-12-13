# Decisions

Each decision records what was decided, why, and what was ruled out. Newest last.
To change one, add a new entry that replaces it, and mark the old one **Replaced by D-nn**.

## Project and scope

### D-01 · Reframe the project as a funnel (Dec 2026)
**Decided:** The project moves from "politics in the media" to a funnel: capture every channel's
listings → track and analyse schedules → select programmes → analyse their content. Politics is
the main lens for the deeper analysis.
**Why:** Channel programming has to be understood before politicians' airtime can be put in
context, and every later stage joins onto the listings.

### D-02 · Name: Fairtime (Dec 2026)
**Decided:** The project is called Fairtime (was Media Round). Three parts: capture, schedule
analysis, programme analysis. Scope covers TV and later radio.
**Ruled out:** "Airtime", closest in meaning but too common.

### D-03 · Start a fresh codebase (Dec 2026)
**Decided:** New repos from scratch, hosted rather than on a Mac. The old Media-Round repo is
kept for reference only (its Hansard and Members clients and name indexes may be reused).
**Why:** The original project folder and database were lost; the new build must be rebuildable
from archives that don't live on one machine.

### D-04 · Capture first, before any design work (Dec 2026)
**Decided:** A standalone hosted daily listings archiver was built before anything else.
**Why:** The feed only looks forward; every day not captured is lost for good.

### D-05 · Listings source: dp247/Freeview-EPG for development (Dec 2026)
**Decided:** Use the free dp247/Freeview-EPG XMLTV feed for development; repos stay private
because it isn't licensed for redistribution. A licensed feed (PA Media, Gracenote) is deferred
until the idea has proved its worth.

### D-06 · Claims wording (Dec 2026)
**Decided:** A claim found to be false is labelled "contradicted by source, not challenged on
air", never "lie".

## Schedule analysis

### D-07 · Hours mean what one viewer sees (10 Dec 2026)
**Decided:** Airtime is measured as one viewer in one region sees it (about 168 hours a week per
channel), with a region selector. Regions follow BBC One's 16 regional services; each network is
taken at the version shown there.
**Ruled out:** Counting every regional opt-out as extra hours, which gave BBC One 257 hours a
week and inflated its news share.

### D-08 · U&Dave ja vu is a +1 channel (10 Dec 2026)
**Decided:** Treated as a timeshift copy of U&Dave (99% of its listings are U&Dave's an hour
later). A scan of all channels found no other hidden +1 channel.

### D-09 · A clean show name in the pipeline (10 Dec 2026)
**Decided:** `fairtime-schedules` adds a `show` column without listings markers ("New:", a
film's year, "… including Look East"), so one show groups together however it is listed.
**Why:** "New: QI XL" and "QI XL" were being counted as different shows.

### D-10 · Reject guide matches that can't be right (10 Dec 2026)
**Decided:** A guide show is rejected if it only matches by ignoring a leading "The" while an
exact-name show exists (or the lookup used part of the title), or if it belongs to another
broadcaster and the listing's series is well past its last series. Overseas shows found from part
of a title decide only on a description match.
**Why:** Wrong matches (Cops → BBC Two's The Cops; Castle, Minder, Law & Order → same-named UK
shows) gave confident but wrong statuses. An honest "unknown" is better than a lucky "repeat".
**Trade-off:** Some shows that were right by luck (Columbo, The X-Files) are now "unknown".

## Hosting and storage

### D-11 · Hybrid hosting (Dec 2026)
**Decided:** Cloud server and database for the app; a home node (Sausage-NAS, Mac Studio) later
for tuner recording and transcription.

### D-12 · Archive in Cloudflare R2 (10 Dec 2026)
**Decided:** Move the archive from GitHub Releases to Cloudflare R2, with a nightly copy on
Sausage-NAS. During the move, every workflow copies its releases to R2; Releases stop once R2 has
matched them for a few days.
**Why:** Durable, S3-compatible, no download fees, and free at Fairtime's size (10 GB-month free).
**Ruled out:** Staying on GitHub Releases (a release mechanism, not a data store; every reader
needs a GitHub token).

### D-13 · Capture and analysis stay on GitHub Actions (10 Dec 2026)
**Decided:** The scheduled jobs keep running on GitHub Actions and write to R2; the server only
reads.
**Why:** Already working, free within limits, and capture survives a server failure.

### D-14 · PostgreSQL, self-hosted (10 Dec 2026)
**Decided:** PostgreSQL 17 in Docker on the server, bound to the server only.
**Why:** Several writers (loader, app, later the home node) and full-text search for transcripts.
**Ruled out:** SQLite (single writer); managed Postgres such as Neon (its free plan stops writes
past 1 GB; paid plans cost more than the server).

### D-15 · Server: Hetzner, CPX12 (12 Dec 2026)
**Decided:** Hetzner Cloud CPX12 (1 vCPU, 2 GB, 40 GB, €13.79 a month incl. VAT), Nuremberg,
Ubuntu 26.04 LTS.
**Why:** The planned CX23 and CAX11 (cheaper, 4 GB) were "temporarily not available" for new
servers. The CPX02 (1 GB) was too small for Postgres plus the app. A DigitalOcean 2 GB Droplet
costs about the same.
**Later:** Moving to a CX23 may be possible if it returns (same 40 GB disk).

### D-16 · Only SSH open; web through Cloudflare Tunnel (12 Dec 2026)
**Decided:** The firewall allows SSH only, by key only. The web app is reached through a
Cloudflare Tunnel, which connects outwards, so no web ports are opened.

### D-17 · Domain fairtime.org.uk via Cloudflare Registrar (12 Dec 2026)
**Decided:** Register `fairtime.org.uk` with Cloudflare (at-cost, DNS on Cloudflare at once,
DNSSEC), as a UK individual, with auto-renew.
**Why:** `.org.uk` reads as public-interest, which suits the project's aim. Ross's existing test
domain wasn't on Cloudflare.
**Later:** If Fairtime becomes commercial, consider adding `fairtime.co.uk` or `.uk` and changing
the registrant type to a sole trader or company.

### D-18 · Private access with Cloudflare Access (12 Dec 2026)
**Decided:** The app lives at `app.fairtime.org.uk` behind Cloudflare Access, allowing only Ross's
email, by one-time PIN. Zero Trust team domain `fairtime`, Free plan.
**Why:** Nothing is public until Ross chooses to share it.

### D-19 · A master documentation repo (12 Dec 2026)
**Decided:** `fairtime` holds the architecture, decisions, setup steps, runbooks and handover,
linking the code repos. Each code repo keeps its own README for how its code works.

### D-20 · How the loader fills the database (12 Dec 2026)
**Decided:** One row per airing (channel, start), holding the **newest pull's view**; an airing
that has gone out keeps the status from the last pull that listed it. An airing a newer pull
should have listed but didn't is kept and marked `superseded`. A `pull` table records each day
loaded. The XMLTV **descriptions, sub-titles, categories and episode numbers are joined in**, with
a weighted full-text search column.
**Why:** The newest view is what the app shows and what airtime is measured on; it is about
6,000 new rows a day rather than 48,000. Every pull stays in R2, so the history of status changes
can be loaded later if wanted. Descriptions are needed for drill-down and search.
**Ruled out:** Every pull's view of every airing (about 17 million rows a year, mostly repeats of
the same facts); statuses only (the app would need a second load for descriptions).

### D-21 · The loader runs on the host, from a systemd timer (12 Dec 2026)
**Decided:** `load.py` (Python, `python3-psycopg` from Ubuntu) and `rclone`, run by a systemd timer
at 07:25 and 19:00 UTC, about 45 minutes after each Daily status run. It keeps a local copy of the
R2 files it uses in `/srv/fairtime/r2`, and connects to PostgreSQL on 127.0.0.1. A day is reloaded
only when its files' SHA-256 change.
**Why:** No image to build or keep updated; the server already had rclone and the Postgres client.
The local copy makes reloads and rebuilds fast and doesn't re-download.
**Token:** its own **read-only** R2 token, bucket `fairtime` only, root-only on the server. The
install script refuses a token that can write.

### D-22 · Nightly database backup to its own R2 bucket (12 Dec 2026)
**Decided:** `pg_dump -Fc` at 03:15 UTC to the bucket `fairtime-backups`, with a Read & Write token
limited to that bucket. 7 daily copies and 6 monthly ones; the job deletes older copies itself.
The dump is checked with `pg_restore --list` before upload; `restore.sh` puts one back.
**Why:** R2 tokens can be limited to buckets but not to folders, so a backup token for the
`fairtime` bucket could also change the archive. Today everything in the database can be rebuilt
from R2, so the backup mainly saves a rebuild; it becomes essential once the app stores what
people enter. Short retention keeps R2 under its free 10 GB as the database grows.
**Ruled out:** A `backups/` folder in the archive bucket (the token risk above).

### D-23 · Alerts through Healthchecks.io (12 Dec 2026)
**Decided:** The loader and the backup ping Healthchecks.io (free Hobbyist plan) at the start and
end of each run, with the exit status and log tail. Each check has the job's cron schedule and an
hour's grace; it emails Ross if a run fails or doesn't arrive.
**Why:** It also catches the server being off or a timer not firing, which a script sending its
own email can't. The server needs no mail setup.
**Ruled out:** No alerts (failures would sit unseen in the journal).

### D-24 · The web app: Python, rendered on the server, with htmx (12 Dec 2026)
**Decided:** FastAPI and Jinja templates, with htmx so the controls update the page in place; charts
are SVG drawn on the server. One page, the schedule explorer's views first, every view held in the
address bar. It runs as the `web` service (one worker, 384 MB limit), built on the server from
fairtime-server `web/` by `stage5-web.sh`.
**Why:** Same language as the loader and the pipelines; no JavaScript build or second toolchain; small
enough for the 2 GB server. The explorer's rules carry over as SQL and Python.
**Ruled out:** Node/SvelteKit (a second language and a build step for a few views); Metabase or Grafana
(quick charts, but about 1 GB of memory and little control over views like the week strip).

### D-25 · The app reads the database through a read-only role (12 Dec 2026)
**Decided:** The app connects as `fairtime_web`, which can only `SELECT` (granted on every table, and
by default on tables created later), defaults to read-only transactions and a 20-second statement
limit. Its password is generated on the server into `/srv/fairtime/web.env`, root only. The install
script checks the role can't create or change a table.
**Why:** A fault in the web app can't change or delete the listings. The loader keeps the `fairtime`
user.
**Ruled out:** The app using the `fairtime` user. When the app comes to store what people enter, that
gets its own tables and grants.

### D-26 · A channel page for any range of days (12 Dec 2026)
**Decided:** The web app gets a page per network, `/channel/<slug>` (`bbc-one`, `itv1`, `channel-5`),
for depth beyond the explorer's week: any date range with presets, hours by status per day (per
week past 62 days), a time-of-day mix with Ofcom's peak (18:00–22:30), the main channels over the
same days, every show with its usual slot, regional versions' own programmes, and late schedule
changes. It uses the explorer's rules, so its hours match the explorer's for the same week. Days
after today are flagged as the planned schedule. A dropped airing whose slot now holds the same show
is a *retime*, not a change. Built first from data already in the database; programme types and
people follow as their data is captured.
**Why:** Ross wants depth per channel (types, presenters, guests, beyond the week). Building the page
on what exists ships something now and gives the new data a place to land.
**Ruled out:** Waiting for genre and people data before building any of it; a separate app.

### D-27 · Programme types from the episode guide, then listing rules (12 Dec 2026)
**Decided:** Every **show** gets one genre: News, Sport, Game Show, Film, Drama, Comedy, Home and
Garden, Entertainment, Documentary, Children's, Other, or Unclassified when nothing places it.
In order: rolling-news channel; film status; children's channel; sport and news title rules; the
matched guide show's TVmaze type and genres (or TheTVDB's genres), with home, property, garden and
antiques titles as Home and Garden; then home and entertainment title rules; music channels are
Other. fairtime-schedules keeps a running `show_genres.csv.gz` of every show's signals and
reclassifies all of them each run; the loader replaces the `show_genre` table from it.
**Why:** Free, already fetched, and honest about its gaps: Unclassified is kept apart from Other so
the gap can be measured (9% of the main channels' hours on 9–12 Dec). Genre per show, not per
airing, so a rule fix reaches the whole archive without reprocessing old pulls. Documentary and
Children's were added to Ross's list: documentaries are about 5% of the main channels' hours, and
children's channels need their own genre.
**Ruled out:** TVmaze alone (too many gaps on UK daytime and regional shows); a genre column per
airing; a paid feed before the free sources have been measured; folding documentaries into Other.

### D-28 · Presenters and guests: three sources, names kept unresolved (12 Dec 2026)
**Decided:** Presenters from TVmaze cast lists, fetched with the episode guides
(`embed[]=cast`, no extra API calls). Guests from names found in programme descriptions. Then
broadcasters' own programme pages (BBC first), once vetted as a source. Every name is stored as
found, with its source, and isn't treated as a known person until matched: the capture/resolution
split from Media Round.
**Why:** No one source covers both regular presenters and one-off guests. Keeping names unresolved
stops a name clash (a presenter sharing an MP's name) becoming a false fact.
**Ruled out:** Minting people from raw names; scraping broadcasters' pages before checking their
terms and how stable they are.

### D-29 · Five statuses; films Unknown until seen before (12 Dec 2026)
**Decided:** The app shows five statuses: **Live** (live / new, live), **New** (new, channel
marker, recent import, and latest-series episodes not seen before but with no guide date yet),
**New to TV** (streamed first), **Repeat**, and **Unknown**. Film is a genre now, not a status: a
film is Unknown until the same channel has an earlier airing of it that went out, then Repeat.
The pipeline's detailed statuses are kept, and shown in the programme detail.
**Why:** Fewer, plainer categories for reading the schedule. Counting "probably new" as New is
right most of the time; the rule that decided it is still shown. Nothing tells us whether a film
is a TV premiere, so Unknown is the honest answer until a film source is added.
**Ruled out:** Films as Repeat by default (wrong for TV premieres); New to TV for a film's first
appearance in the archive (over-counts while the archive is young); keeping "Probably new"
separate.

### D-30 · Your genre and status edits, kept in the app's own tables (12 Dec 2026)
**Decided:** The Shows page lets Ross set a show's **genre** and **status**. A genre replaces the
automatic one everywhere in the app. A status (Live, New, New to TV, Repeat) fills in only the
show's airings the pipeline left Unknown, including films not yet seen before on that channel;
airings with a real signal keep theirs. Edits are stored in the database, in the app's own tables
`show_override` (the current edit per show) and `show_override_log` (every change, with the
Cloudflare Access email and time), created by stage 5 from fairtime-server `web/schema.sql`.
`fairtime_web` gets write access to those two tables only (this narrows D-25: the listings stay
read-only, and stage 5 checks both). The loader never touches them, and `--rebuild` keeps them.
**Why:** Fix what the classifier gets wrong, and fill status gaps, without waiting for pipeline
changes, while keeping the pipeline's own answer visible ("(auto)") and every change accountable.
Filling Unknown only means an edit can't hide a real new-or-repeat signal.
**Ruled out:** A status edit replacing every airing's status; feeding edits back to
fairtime-schedules through R2 (nothing but the app reads genres yet); edits in a file in GitHub.
**Consequence:** the edits exist only in the database and its nightly backup, not in R2.

### D-31 · Weekly blurbs aren't repeats; a review list finds what needs deciding (13 Dec 2026)
**Decided:** Three parts, so new programmes are found and set right without a hand-kept list.
1. **fairtime-schedules:** a description seen on the same channel one to four weeks earlier,
   within two hours of the same time, is a weekly programme's stock blurb, not evidence of a
   repeat: the airing stays Unknown (rule "weekly slot…"). The history keeps each description's
   ten most recent start times and channels (version 2). Known live sport programmes (Final Score,
   Football Focus…) are Live by a list, like regional news; regional editions in brackets
   ("Look North (Yorkshire)") match the live news list.
2. **Shows page, Needs review:** shows with a decision open, including airings still to come:
   probably live (Sport or News with undecided airings), weekly blurb, Unknown airings, no
   genre, new in the last two weeks.
3. **Probably live** gets a one-click Set Live, which (per D-30) fills that show's Unknown airings
   every week from then on.
**Why:** Final Score reuses one description weekly, so it was called a repeat from its second week
and a status edit (which only fills Unknown) couldn't correct it. Turning weak evidence into
Unknown lets an edit fill it, and the review list surfaces each new case once.
**Ruled out:** Treating a description seen on many days as stock (that also hides real repeats,
such as a concert shown all week); letting a status edit override every airing; only adding
programmes to the live lists by hand.
**Measured:** on the 13 Dec pull, 194 TV airings move from Repeat to Unknown and nothing else
changes; the history file roughly doubles in size.

### D-32 · Accounts: Access signs in, the app decides; admin and viewer, Pro and Basic (13 Dec 2026)
**Decided:** Cloudflare Access stays the sign-in (D-18), and the app adds its own accounts in
`app_user`: an email gets in only with an active row there (403 otherwise). The app checks each
request's signed Access token (`Cf-Access-Jwt-Assertion`: signature, issuer, AUD tag, dates) and
takes the email from it, never from the plain email header. Two **roles**: *admin* (changes data,
manages people, sees the audit log, sees every page) and *viewer* (changes nothing but their own
saved views). Two **plans**: *Pro* (the schedule explorer, channel and programme pages: the
listings) and *Basic* (the Shows summary only; other pages are hidden, a direct address is 404).
Every change goes in one append-only `audit_log`, which replaces `show_override_log` (its rows are
copied; the old table is dropped one release later). Viewers will suggest genre or status fixes as
**recommendations** for an admin to approve, and admins share saved views; those tables exist, their
pages come next. Users are disabled, never deleted. The app's tables now come from numbered
migrations (fairtime-server `web/migrations/`), each applied once by stage 5. Design:
https://claude.ai/artifact/HaLNN7318rZcgGPQ3qyo4w
**Why:** Showing the listings to invited people counts as redistribution (D-05), so what someone
may see has to be controlled per person, not just who may sign in. The app is configured as if the
feed were licensed; Pro is held back by giving it to no one but an internal test account.
**Ruled out:** trusting the `cf-access-authenticated-user-email` header (anything on the server's
network could send it); Postgres row-level security (one database role serves everyone); separate
editor and viewer roles; deleting users (the log must always name a real person).
**Later:** adding people to the Access policy is by hand; the Users page could do it through the
Cloudflare API.

### D-33 · One page shell: top bar, sticky filters, summary first, detail in tabs (13 Dec 2026)
**Decided:** every page shares one shell (fairtime-server `web/app/templates/_base.html`). A top
bar holds the sections, Overview, Channels, Shows and Admin, showing only those a person's plan and
role allow (Basic: Shows; Admin: admins only), with data freshness and an account menu (who you
are, role and plan, sign out) on the right. Admin sits in the top bar, not in the account menu
(Ross, 13 Dec); until the Admin area exists it opens Needs review, which is now admins only. Under
it, a sticky filter bar holds the page's channel, region and time controls in the same place on
every page. Overview and channel pages open with a sentence and summary tiles; the overview keeps
its two glance charts; everything deeper is a tab, carried in the address as `?tab=`, so each tab
can be linked and only the open one is drawn. An "On this page" index runs down the left (a row of
chips on a phone). Wireframes: https://claude.ai/artifact/Et1Dsiu1Xhp7LoBoMNxvGV; sitemap:
https://claude.ai/artifact/V3ZTbSHoY3iy9rTB9DksSm
**Why:** the explorer did seven jobs on one long page, the channel page had no link to it, and the
nav had two links. Tabs keep each page short without new pages yet, and keep htmx and no JS build
(D-24).
**Ruled out:** an Admin section inside the account menu; showing Pro-only parts locked to Basic
(they're hidden: D-32); a sticky filter bar on phones (it would cover too much).
**Later:** the sitemap's own pages (channel list, show page, programme pages, the Admin area) replace
the tabs that stand in for them; Channels opens BBC One until the channel list exists.

### D-34 · The Overview is an all-channels dashboard; the explorer moves to /explore (13 Dec 2026)
**Decided:** the Overview (`/`) shows headline figures for every TV channel together over the last
7 whole days (UK time, up to yesterday): total hours broadcast; Repeat, Live, New and Status unknown
as shares of those hours (New to TV shown under New, so the five add up to 100%); unique shows; and
unique programmes. It has no channel, region or week picker: one channel in depth is the Channels
page (Ross, 13 Dec). Each programme counts once per network (`count_once`): regional and HD copies
and +1 channels aren't counted again, a regional opt-out is. A show is a title without listings
markers; a programme is one episode of a show, by episode number, else episode title, and a show
with neither (most news) counts as one programme. The old Overview, one channel's week with the day
schedule, biggest shows and Find a show, moves unchanged to `/explore`; an old `/?network=…`
address redirects there, and the Shows and channel pages' show links point there.
**Why:** the Overview was one channel's page under another name, so it duplicated Channels and
gave no picture of everything at once.
**Ruled out:** a rolling 7×24 hours (the figures would change through the day); the region's view
of each channel (that's one viewer's hours, not what was broadcast).
**Later:** `/explore` goes when its parts have homes of their own (the show page, programme pages);
the Overview could add a per-channel table or a trend once Ross wants more than the headline figures.
