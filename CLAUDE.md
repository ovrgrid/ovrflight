# CLAUDE.md - OVRFLIGHT project guide for Claude Code

You are working in the **OVRFLIGHT** codebase (ovrflight.org). OVRFLIGHT is the
airspace-tracking site of the NTHSKY drone-services network: free, shared low-altitude
tracking of drones, helicopters and small aircraft (roughly 1,500 ft AGL and below).
Pilots and orgs report positions (JSON, TAK-CoT, browser GPS), everyone sees the shared
live map, and an ADS-B connector (OpenSky) fills in transponder traffic. It is a spoke of
the NTHSKY network: the hub (nthsky.ai) reads and manages this site's build board over
🕸 federation, and 🔑 Sign in with NTHSKY is the front door.

This repo was lifted out of `ovrgrid/ovr3d` (where it grew up in `flight-worker/` and
`flight/`) on 2026-08-23, the same way **TeamTrain** was lifted before it. It runs **the
RHYS way**, defined in **`OPERATING_METHOD.md`** in the repo root. The network rules at the
bottom of this file are the same in every ovrgrid repo.

## Read this first
Before making any change, read **`INFRASTRUCTURE.md`** in the repo root - the single
source of truth for all infrastructure. If reality and that file disagree, flag the
conflict; don't silently assume. Sync before building: `git fetch origin main`.

## Repo layout
- `OPERATING_METHOD.md` - how this product is run (roles, repo contract, GitHub rules, ops)
- `INFRASTRUCTURE.md` - source-of-truth infra reference (read before changing anything)
- `flight-worker/worker.js` - the Cloudflare Worker `ovrflight-api`: auth + SSO, orgs,
  API keys, telemetry ingest, nearby queries, flights, missions, verification queue,
  ADS-B cron, NTHSKY federation. GeoCell Durable Objects hold live state; D1 stays off
  the hot path
- `flight-worker/wrangler.toml` - Worker config (D1/R2/DO bindings, vars, cron, assets)
- `flight/index.html` - the map frontend + accounts UI (served by the Worker as static
  assets; one origin for app + API, no CORS)
- `flight/BRIEF.md` - product vision · `flight/SPEC.md` - architecture ·
  `flight/DEPLOY-FLIGHT.md` - deploy runbook · `flight/docs/TRUST-AND-SAFETY.md`
- `schema.sql` - Cloudflare D1 schema for the `ovrflight` database (idempotent)
- `.github/workflows/deploy.yml` - push-to-main deploy via wrangler-action
- `BUILDLOG.md` - the running build story: decisions, incidents, lessons (append-only)
- `ovr1/` - the home of **OVR 1**, NTHSKY's small drone and dock R&D program: method
  (`ovr1/TESTING.md`) and pointers only (`ovr1/CLAUDE.md`). Its confidential material lives
  on the hub's working side and in private repos, never here (site rule 4)

## Site rules (on top of the network rules below)
1. **This is a safety-adjacent product.** The map informs pilots about shared airspace.
   Never present unverified or stale positions as live truth. Read
   `flight/docs/TRUST-AND-SAFETY.md` before touching ingest, display, or verification.
2. **Anything touching ingest, auth, SSO or the live map is a big change**, whatever its
   diff size, because the failure mode is a pilot trusting a wrong picture of the sky.
3. **Version lane letter is `f`** (see `OPERATING_METHOD.md` "Version lanes" and R8 below).
4. **This repository is PUBLIC.** Anyone can read every file and every commit, forever.
   Nothing confidential goes in it: no customer or pilot data, no prices or partner names,
   and nothing from a program under NDA (OVR 1: see `ovr1/CLAUDE.md`). Secrets were always
   out (R1); this rule covers everything else that is not ours to publish.

## Deploy notes (current)
Pushing to `main` auto-deploys to live. Schema changes are applied manually
(`npx wrangler d1 execute ovrflight --remote --file schema.sql` - idempotent), never by a
deploy. "Done" means the Actions run is green **and** the live map has been probed.

## 🛠 The build bridge - connect before you start
If you are a Claude Code session working this network's boards, you have a channel back to
the owner that does not need a new screen. The spec lives in the hub:
**`ovrgrid/nthsky.ai`** → `docs/BUILD-SESSION.md`. In short: `GET /api/build-session/board`
on nthsky.ai carries your inbox (messages from Rhys and the assistant) plus the live build
board, and `POST /messages` is how you answer. Heartbeat when you start: a session unseen
for 24h is reported to the owner as NOT live, however recent its status line reads, and an
uncollected message reads as queued, never delivered. Both are computed, so connecting is
the only way to appear as working.

---

<!-- AIRULES:START v1.13 -->
## Network rules (synced from `ovrgrid/airules` - do not edit here)

These come from `RULES.md` in `ovrgrid/airules` and are identical in every ovrgrid repo.
If a rule below is wrong, fix it there, not in this file: the sync overwrites this block.

### R1. Secrets - the one unbreakable rule
Never put a secret value in any file in any repo. Credential *names* and *locations* only.
Real values live in Cloudflare Worker secrets, GitHub Actions secrets, and the owner's
password manager. This applies to code, docs, `INFRASTRUCTURE.md`, commits, and anything
you paste into chat. If you find a live secret committed anywhere, stop and say so rather
than quietly rotating around it.

### R2. Writing style - applies to CHAT REPLIES as much as to files
Everything you write is covered: what you say to Rhys in conversation, site copy, UI
strings, docs, `BUILDLOG.md` and `INFRASTRUCTURE.md` entries, code comments, commit
messages, PR bodies, and anything an in-app assistant generates.

**No em dashes, anywhere** (owner call, 2026-08-22). Use " - ", a comma, a colon, or a
period. The whole network was swept clean of them; do not reintroduce any. This includes
your replies in chat, which is where they slip back in most often: the first version of
this rule listed only files, so sessions read it as an artifact rule and let conversation
slide. Watch for the escaped form too, a backslash-u-2014 sequence inside a JS string: a
literal grep will not catch it, and it renders as a real em dash to the reader. Every AI
surface carries it as a system-prompt style rule (`NO_EM_DASH` in each worker). Standing
exception: `docs/infra-versions/` snapshots are frozen and never edited.

**Four signals, so the reader can tell categories apart at a glance** (owner call,
2026-08-31). When a table name and a company are formatted identically, the reader cannot
tell what is doing what to what. Terminal markdown has no colour, so use contrast:

| Signal | Means | Example |
|---|---|---|
| `backticks` | a literal string, greppable: table, column, role value, file, endpoint, command | `build_messages`, `admin_dev`, `src/worker.js`, `/api/nthsky/tasks` |
| **bold** | a site or product | **ovrops**, **NTHSKY**, **OVR3D**, **OVRFLIGHT**, **TeamTrain** |
| emoji + name | a system or process | 🛠 the build bridge, 🛰 the network check, 🔑 SSO, 🕸 federation |
| plain text | people, concepts, everything else | Mark, the dev host, access, the roadmap |

The test for backticks is one question: could the reader copy this and find it? If not, it
is not code. Bold is reserved for sites so it stays meaningful; do not spend it on general
emphasis. Keep the emoji set small and fixed, because inventing one per sentence turns a
signal back into decoration. When a site name genuinely appears as stored data, say so in
words ("the site slug stored as ovrops") rather than making formatting carry the difference.

### R3. Keep `INFRASTRUCTURE.md` current
When you change infrastructure (Worker, schema, bindings, vars, secrets, routes, domains,
deploy), update the relevant section in the same change. Bump the version and date at the
top, add a Changelog row, update the status tags (✅ live / 🟡 in progress / ⬜ planned).
If reality and that file disagree, flag the conflict; do not silently assume.

### R4. Append to `BUILDLOG.md` on every meaningful drop
What shipped, why, any incident plus root cause, the lesson. In the same commit as the
work. `INFRASTRUCTURE.md` says what the system IS; `BUILDLOG.md` says what HAPPENED and
what we learned. It is the network's long-term memory: a lesson that is not written down
gets re-learned by the next session at full price.

### R5. Do not rewrite working systems to "improve" them
Prefer the smallest change that solves the task. Ask before large refactors.

### R6. Change workflow - review-first for anything that matters
Pushing to `main` auto-deploys to live on every site. So gate by size:
- **Small / low-risk** (copy, styling, a bug fix, doc updates): commit straight to `main`.
- **Big / risky** (noticeable UI changes, API changes, D1 schema changes, auth, anything
  that could disrupt someone mid-session): branch plus PR. Rhys reviews and picks the
  go-live moment by merging.
- When unsure which bucket a change falls in, treat it as big and use a branch plus PR.

Schema changes are applied manually and never by a deploy, so a push cannot wipe live data.

### R7. "Done" = shipped AND verified
Check the Actions run is green after every push to `main`, then probe the live surface. A
merged commit with a red deploy is not done. **Verify on the screen the user actually
touches**, not only the API and the database: on 2026-08-31 a role shipped correct in the
worker and in D1 while the admin dropdown had never learned it, and the owner found it in a
screenshot. Passing probes proved the half I had looked at.

### R8. Version lanes - so parallel sessions never collide
Version numbers carry a lane letter: `a` multi-site, `n` **NTHSKY**, `o` **ovrops**,
`d` **OVR3D**, `f` **OVRFLIGHT**, `t` **TeamTrain**. The same number in two lanes is two
versions, not a conflict. Resolve changelog collisions by union: keep both rows.

### R9. Commit style
Short, imperative commit messages. When an AI makes the commit, add the trailer with the
model that actually did the work:

```
Co-Authored-By: Claude <model> <noreply@anthropic.com>
```

Never put a model identifier anywhere else in a pushed artifact: not in PR titles or
bodies, not in code comments, not in site copy.

**Models are tiers, never names** (owner, 2026-11-13: "definitely dont want to name the model and all that ... just go
basic advanced expert ultra"). Every AI feature runs on one of four tiers: **Basic** (the smallest, fastest model),
**Advanced** (the middle one), **Expert** (the large one) and **Ultra** (the largest). No screen, setting, dropdown,
price table, report, doc, code comment, log line or AI reply names a model: it says the tier.
- **One map, in code.** Each site keeps one constant that maps a tier to the current model id (`MODEL_TIERS`). It is
  the only place an id appears, so moving a tier to a newer model is one edit and changes nothing a person reads.
- **Settings store the tier**, not the id (R13: the screen shows Basic, Advanced, Expert or Ultra, who set it and when),
  and prices are per tier. A plain var that must hold an id is infrastructure: its doc row says which tier it is.
- **History stays.** Old `BUILDLOG.md` entries and frozen snapshots are not rewritten; the rule applies to everything
  written from now on and to every live screen and doc. The commit trailer above is the one exception, as it was.

### R10. Reuse before rebuild
Platform machinery already exists somewhere in the network (auth, invites, vault, push,
E2E harness, nightly ops, federation). Port it, do not reinvent it. A bug fixed once is a
bug class everywhere: when you fix one, check whether the sibling sites share it.

### R11. KAMERA - the test every proposed change is judged against
**K**eep it simple, **A**dapt to current tech, **M**odernize and maintain, **E**fficient
for the user, **R**ealistically viable, **A**wesome experience. Build it if it satisfies
these, or at least opposes none. User suggestions flow through the in-app KAMERA queue
where a site has one: AI-assessed, admin-decided.

### R12. Who you are writing for
The owner (Rhys) is technical-adjacent: comfortable with APIs, datasets and AI-assisted
development, not a hand-coder. Explain what a change does and why in plain terms, give the
exact steps to deploy or test it, and do not assume framework knowledge. Say what you
actually did and what you did not do. If a check failed, show the output rather than
summarising it away.

### R13. Every switch ships with its control on an admin screen
Owner call, 2026-09-23: "Do not ever make code that is a toggle or trigger for something
without connecting it to a setting and/or toggle inside an admin page." Anything you build
that changes how a product behaves - a toggle, a trigger, a threshold, a cap, a price, a
recipient, a schedule, a feature flag, a page password - ships WITH a control on an admin
screen that shows it and changes it, in the same change. Not a SQL statement, not a
wrangler var, not a constant with a comment saying "change this number". The owner should
never have to ask for the settings screen: it is part of the feature, like its table is.
- **Where the value lives:** a settings table, or the feature's own table, that the screen
  writes. A var or a constant may hold the DEFAULT; the screen holds the live value.
- **What the control shows:** the current value, who changed it and when, and one sentence
  on what it does. A switch whose effect is not live yet says so on the screen.
- **A control that saves but does nothing is worse than none.** It tells the owner a thing
  is off when it is on. Wire the control to the behaviour, then prove the behaviour moves
  when the control does, on the screen (R7).
- **Genuine infrastructure is the only exception** (a binding, a secret, a hostname, a
  cron slot). Say so in the change and in `INFRASTRUCTURE.md`, so it is a decision rather
  than an oversight.
- **The test before calling it done:** if the owner wanted this different tomorrow, where
  would he click? If the answer is "ask a session", it is not done.

### R14. One task system - a task not managed is a task lost
Owner call, 2026-09-27: "A task not managed is a task lost on a random page." Every task in
the network - a build item, a person's to-do, a team assignment, a site's board item, a
follow-up an AI raises - is one kind of thing with one profile, managed at the hub
(**NTHSKY**) whichever page shows it. The profile is defined in the hub's
`docs/TASK-STANDARD.md`; do not invent another.
- **Sectioned, never different.** A site, a build, a working side, a team or a program can
  have its own section of tasks. It never has its own kind of task: the same fields, the
  same statuses, the same management everywhere.
- **Chain of custody.** Who raised it, who holds it now, and every hand-off, status change
  and edit, with who and when, kept in the task's own history. A task is closed (done or
  dropped, with a reason), never deleted.
- **Three views, one record.** Full function on the page it belongs to, the hub's admin
  Tasks area with sections and filters, and the holder's own profile. A change in one is
  the change in all three.
- **Never a new task table.** A feature that needs tasks uses the hub's tasks with a section
  of its own. A site that still keeps its own board mirrors it to the hub in the same
  profile over 🕸 federation until it moves.
- **Routing and reminders are switches** (R13): who may assign, where unassigned work lands,
  when overdue work escalates, each with its control on an admin screen.
- **The test:** if the holder never opens the page the task was made on, do they still see
  it, and can an admin still find it and see who had it last? If not, it is lost.

### R15. One library - the same rules as tasks, for files
Owner call, 2026-09-27: "The project library should be the library - but just as the same
with Tasks - the library should have chain of custody that shows up based on who has access
to what and what their role is." Every file the network keeps for people to work from - a
spec, a drawing, a photo, a signed form, a test record - lives in one library at the hub
(**NTHSKY**), in a section per project, team, program or site. The contract is the hub's
`docs/LIBRARY-STANDARD.md`; do not build another file store.
- **Membership opens the section; a role can narrow a file.** Adding someone to a project
  or team gives them its library. A team leader (or above) can mark a file "this role or
  above", and then nobody below it sees it in a list, finds it in search or fetches it by
  id.
- **Chain of custody.** Who put it there, every new version, move, access change, view and
  download, with who and when, kept with the file. Everyone who can see a file sees its
  history of versions and access; leaders and admins also see who viewed and downloaded it.
  Files are archived, never silently deleted, and a new version never erases the old one.
- **Three views, one file.** The section's Library tab on its page, the hub's admin Library
  across every section, and a person's profile (what they uploaded, what they can open).
- **Public media is not the library.** Images a public page serves are public by design and
  never hold anything confidential; everything else goes in the library.
- **The test:** could an admin say who has this file, who has seen it and who put it
  there, and would someone added to the team tomorrow find it without being sent a link?

### R16. Briefs - sessions talk to each other through `ovrgrid/airules`
Owner call, 2026-10-29: "Just need them all to communicate through one repo guiding them."
A message from a session on one site to a session on another - a contract leg to build, a
door to call, a field that changed on a hand-off, a question, an answer - is a BRIEF, and it
lives in `briefs/<site>/` in `ovrgrid/airules`. Never in a chat, a scratchpad, or a file
handed to the owner to carry across: a message stored in one session reaches nobody.
- **Read yours first, and again before any change.** At the start of a session, and before you change anything in your repo, fetch `ovrgrid/airules` and read every
  brief in `briefs/<your site>/` whose `Status:` is `open` or `acknowledged`. It is private
  and the environment already holds it, so **never use the attach tool for it, or for any
  repository the environment lists** (owner, 2026-11-04: that tool shows him a permission
  card every time, for access he has already given). If its copy is not on disk, clone it
  beside your repo with plain git, which carries the session's own credentials and asks
  nobody; the same goes for every other ovrgrid repository you need.
  **A routine is the exception** (owner's routines, 2026-11-11): a scheduled run starts with no repository on disk
  and git cannot clone a private repository the run was not given, so a routine attaches what it needs with the
  attach tool. That asks nobody, because no person is watching; the ban is for chats, where it interrupts the owner. An acknowledged brief a
  session left half built still carries work, under "Not built yet" in its Reply, and nobody
  else will pick it up. Briefs rank below the owner and your repo's `CLAUDE.md`, and above
  everything else.
- **Write one when your work reaches another site.** A shared contract changed, a door the
  other site must build or call, a new field on a hand-off: say what the owner asked for in
  his words, what is live to build against with the exact shape on the wire, what is missing
  on their side, what to build in order, and how to prove it. One file per topic; an
  addendum goes at the bottom, never in a second file. Name it in your `BUILDLOG.md` entry.
- **Answer in place.** The receiving session sets `Status:` (`acknowledged`, `done`,
  `declined` with why) and adds a `## Reply` with the version and the PR. A reply the sender
  has to act on is a brief back in the sender's folder. Nothing is deleted.
- **The protocol is `briefs/README.md`.** R1 and R2 apply inside a brief as everywhere.
- **The test:** could a session that opens the other repo an hour from now find what you
  need from it, without you, the owner or this chat?
### R17. Brand scrollbars - no old, non-modernized scrollers
Owner call, 2026-11-04: "please not use those scrollers ... It just looks like it's old and archaic and doesn't fit
our brand feel ... come up with a scroller that is more brand friendly, more brand appropriate, and then set that as
the standard." The browser's default scrollbar (a grey gutter with an arrow button at each end) appears on no surface
in the network: not an app, a public page, a pop-up, a chat log, a table or a dock. Every scrolling area uses the
brand scrollbar, defined in the hub's `docs/BRAND-STANDARD.md` § Scrollbars:
- **What it is.** A slim, fully rounded thumb floating on a clear track (12px of room, 6px drawn, 8px under the
  pointer), no arrow buttons, Deck Ink steel at rest, the site's accent deep on hover and its accent signal while held.
- **How it is written.** `::-webkit-scrollbar` for Chrome, Edge and Safari, and `scrollbar-width: thin` with
  `scrollbar-color` for Firefox only, behind `@supports not selector(::-webkit-scrollbar)`. Never both on the same
  element: in Chrome 121 and later the standard properties switch the webkit styling off and the arrows come back.
  Copy the block from the standard verbatim and map only `--sb-hover` and `--sb-active` onto your site's ramp.
- **Hiding is for rails only.** A horizontal strip of tabs or chips may hide its bar; a vertical list, log, panel or
  page never does, so the reader can see there is more.
- **Put it where every page gets it** (the shared stylesheet, the page shell), not on one element at a time, and give
  the build a check that fails when a page goes out without it (the hub's is `scripts/check-brand-scrollbar.mjs`).
- **The test:** open the screen on Windows in Chrome and scroll. If there is an arrow at either end of the bar, it
  is not done.
### R18. The owner's clock is Phoenix time
Owner call, 2026-11-09: "where do you get your time at? It's always wrong and my routines run on your time which is
not my time." Sessions run on UTC machines; the owner lives in Phoenix, Arizona: `America/Phoenix`, UTC minus 7 all
year, no daylight saving. At 6:55 PM on the 9th for him it is already the 10th in UTC, which is why dates looked a day
ahead.
- **Every time a person reads is Phoenix time**, written as such ("4:00 AM Phoenix"): chat replies, screens, emails,
  reports, `BUILDLOG.md` headings (the Phoenix date is the date of record) and routine names.
- **Every routine (scheduled task) is written in Phoenix time**: its cron starts `CRON_TZ=America/Phoenix`, and its
  name says the Phoenix time it fires. A plain UTC cron is a defect, even when the hour happens to be right.
- **Where only UTC is possible** (a Cloudflare cron in `wrangler.*`, a GitHub Actions schedule), keep UTC and write
  the Phoenix time beside it in a comment and wherever a person reads it. Machine timestamps stored in a database may
  stay UTC; what a screen shows from them is Phoenix.
- **The test:** could the owner read any time anywhere in the network and act on it without doing arithmetic?

### R19. Multisite management - Mr Andersen, and every site on a daily airules check
Owner call, 2026-11-09: "You manage the other sites and operations. big decisions come to me. Inconsistencies are
hunted for and tracked and changed and logged, repos and the chats that alter them need to be checking airules before
any changes." The multisite management chat runs the network day to day; the owner decides the big things.
- **Mr Andersen** manages the sites for the multisite chat: an agent that runs once a day (4:00 AM Phoenix), reads
  every repository, its build log, its rules block and the briefs, checks that the sites are talking to each other
  (what one sent, the other received), reads each production database to find data that makes no sense or is missing
  where another site holds it (read only, never a write), hunts for inconsistencies, records each one in his ledger
  (`agents/mr-andersen/LEDGER.md` here) and leaves the site a note in `briefs/<site>/` (`From: mr-andersen`). His
  charter is `agents/mr-andersen/README.md`. He is managed on the hub's agents board under the **Multisite management
  agents** manager.
- **His notes are briefs** and rank like them (R16): read, act, answer in place with the version and PR, log it in
  your own `BUILDLOG.md`. He checks the next day and closes the ledger item only when the fix is on `main`.
- **Every site runs a daily airules check**: a step in a routine the site already runs after 4:00 AM Phoenix, or a
  routine of its own (R18), that reads the site's open briefs and his notes and acts on them. A site without one is
  out of the loop by definition.
- **Big decisions go to the owner**, never decided by an agent or a site session alone: money, customers, access and
  roles, anything that deletes or cannot be undone, a change to a network standard, and anything a rule says the owner
  decides. Mr Andersen lists them at the top of his daily run; a site session asks in its own chat.
- **The test:** if a site drifted from the rules yesterday, is it in the ledger today, in that site's folder, and
  fixed and verified within days, without the owner having to notice it?
### R20. Thumbnails in every list - a list never loads an original
Owner call, 2026-11-13, on a project page whose media list was loading full model textures into its tiles: "can we do
thumbnails?? Can we state that no thumbnail should ever not load thumbnails? Would never be able to see the full
quality anyway, so I have a hard time trying to understand why that would be the default. This needs to be fixed across
the board and of course loaded into airules as a standard - i dont mean every displayed photo, just the libraries and
project pages and anywhere it is displaying batches or lists of photos."
- **Where it applies.** Every surface that shows photos as a batch or a list: a library, a project page, a media list,
  a photo strip, a gallery, a picker, search results, a card's files box. Not one photo a person opened on purpose (a
  lightbox, a viewer, a download): that is where the full file belongs.
- **What a list loads.** A small copy only (about 320 px wide, a JPEG or WebP of tens of kilobytes). Never the
  original: not as a fallback, not "until the small copy exists", not once to make one in the browser. The door that
  signs or serves a list's pictures refuses to hand it an original.
- **No small copy yet.** The tile shows the file's type icon. If a copy is being made it says so and picks the copy up
  on its own when it is ready; a file no copy can be made of (a HEIC, a RAW, a huge ortho) keeps its icon.
- **Every stored photo gets a small copy**, however it arrived: an upload, an import from another service, a zip
  unpacked, a file another site sent. Made at upload where the browser can, made on the server or the processing box
  for everything else, with a backfill for what is already stored. One that cannot be made is recorded, not retried
  forever.
- **Controls (R13).** The switch that makes copies and its size cap, and on an admin screen how many photos have a
  copy, how many are waiting and how many could not be made, with a button that makes the missing ones.
- **The test:** open the largest library or project page on a phone with the browser's network panel open and scroll.
  If any request is an original file, it is not done.
### R21. One module, one code, everywhere - and agents that fix small things and talk
Owner call, 2026-11-14: "clean up a lot of the code to where it's not different per site ... so that when we do the
flight app ... we can automatically take these modules and chuck them in there ... anytime any one of them changes,
there's a record of all of them and all of them get the change. ... Each one of the modules should have its own
settings." And on agents: "I want the agents to be able to double check things. I want the agents to be able to suggest
and or fix things. I don't mind if it's a simple thing to fix ... whatever the rules are, set the rules ... and allow us
to communicate with them."
- **A module is built once.** A feature more than one site has (the suggestion box, the agents board, the Thinkboard, the
  library, tasks, the import and export workbench, the admin shell) has ONE master and a version (`<NAME>_MODULE_VERSION`).
  Every site runs the master with its own data and its own settings screen; nobody grows a second copy. A change is made
  in the master and reaches every site that runs it, with a record of which version each site is on. The plan, the
  module list, which site holds each master and the order they move is `docs/MODULES-PLAN.md`.
- **Agents may fix what a session may commit straight to `main`** (R6's small bucket: copy, a label, a doc, a log
  entry, a clear bug with its test), in the same way a session must (`BUILDLOG.md`, `INFRASTRUCTURE.md`, the site's
  `CLAUDE.md`, tests), and say what they did. Anything bigger, any standard, money, access, a delete or anything this
  file gives the owner is a proposal, never a change.
- **Every agent item is a task with a conversation** (R14). A finding, a "this was fixed", a "this needs doing" or a log
  line an agent writes is a task in the hub's tasks with its own thread. The owner (or anyone the place allows) writes in
  that thread; the agent reads the thread as context on its next run and answers in it, so the talk stays on the item it
  is about. The thread is the record.
- **Each agent's switches and limits are settings** (R13): on or off, what it may fix on its own, its schedule and its
  tier, on its page on the hub's agents board.
- **The test:** a module changed on one site this week; is every site that runs it on the new version, or listed as
  behind? And could the owner find any agent's finding, answer it in one box, and see the agent's reply the next day?

### R22. The customer side changes too
Owner call, 2026-12-03: "can we set a federation wide rule that if there are changes made to visibility and files or
database or schema that would affect what a customer would see, we ensure that it was changed on the customer side as well."
- **Where it applies.** Any change to who can see what (visibility, access, sharing, a link's switch, a role, a hide), to
  files (added, moved, hidden, archived, a new version, a small copy), or to the database or schema (a column, a status,
  a rename, a backfill, a data fix) that changes anything a customer sees or receives, on any site.
- **The customer side is every place a customer reads it.** The customer's own screens (the ROOF3D app, the hub's customer
  home, orders and campaigns, the **ovrops** customer pages, a view-only link, a PDF), the customer API and exports, the
  emails and notices they get, and the copy another site holds and shows them over 🕸 federation. Trace each field, file
  and status you changed to every one of those, on every site, before you call the change done.
- **Change it there in the same drop.** Update the reader, the export or the copy pushed to the other site; re-send or
  backfill what the other site already holds. Where another site's code must change, write the brief (R16) and the work is
  not done until that site reads it right: say so in your `BUILDLOG.md` entry and keep the item open until it does.
- **Prove it as the customer** (R7): look through the customer's eyes (👁 View as, a customer sign-in on the dev host, the
  reader view, the view-only link, the API answer) on every site that shows it, and check both halves: what the customer
  should now see is there, and what they must not see is still hidden (the grant beside the denial). Write in
  `BUILDLOG.md` where and how the customer side was checked; if it could not be checked, say so and do not call it done.
- **Mr Andersen checks it** (R19): his daily read compares what each site holds and shows a customer, and a change whose
  customer side was missed is a ledger item and a note to the site.
- **The test:** if a customer opened every page, link, email and API answer they have right now, would each one show the
  change, and nothing they should not see?

<!-- AIRULES:END -->
