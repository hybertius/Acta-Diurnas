# Acta Diurna

A quiet place in the day, and a front door to the L.O.R.E. Cairns. Land on a
short excerpt from the archive, fetch another, keep it privately, or write a
stone of your own. Planning, Paths onward, and a Campfire sit alongside it.
English is the default interface, with Swedish one click away. The forest-and-paper
palette stays; source excerpts and personal words are never rewritten or translated.

It is one of four public surfaces — this app, the Cairns archive, its wiki, and the
gallery — and a static, build-free site: plain HTML, CSS and ES modules, with no
framework, no dependencies and no server. Everything a visitor keeps stays in that
browser's `localStorage`; nothing is sent anywhere. "Four surfaces" counts the
destinations a visitor is routed between; this copy and `Acta-Three` are published
siblings of the app, each with its own storage prefix, not new surfaces.

Keeping a stone saves it in this browser. The public log composer keeps a
separate draft. If you choose to offer an entry, you send it for review through
your own mail app — and opening the mail app leaves the draft here until you
clear it.

*Re-based 2026-12-26. The previous front door is retired to
[docs/Readme Iterations/README-2026-12-26.md](docs/Readme%20Iterations/README-2026-12-26.md),
which keeps every dated turn exactly as it was written, including the answers
that were later superseded. This file is the current answer only.*

## This instance · Acta-Diurnas

This repository is a free-running copy of
[Acta Diurna](https://github.com/hybertius/Acta-Diurna), published at its own
address: <https://hybertius.github.io/Acta-Diurnas/>. It exists so the app can be
changed in public without touching the site visitors land on from the Cairns. The
live repository is the `upstream` remote here, and `origin` is this one.

Two things make it a separate instance rather than a mirror.

**Its own storage.** GitHub Pages serves every project site from one host, and a
browser namespaces `localStorage` by origin rather than by path — so
`/Acta-Diurna/` and `/Acta-Diurnas/` would otherwise read one shared pile. Every
store here carries the `acta-diurnas.` prefix. The legacy
`training-planner.scheduled-activities.v1` key keeps its name because it is a
migration source rather than a place to write. A visitor arrives with an empty
pile on each site, and neither site can overwrite the other.

**Backups still cross over.** The file format is untouched: `acta-diurna-backup`
version 3 and `acta-diurna-writing` version 1 are what all three copies write and
accept, so a pile exported from one restores into the others. Portability lives
in the file; separation lives in the browser.

Nothing about a kept stone differs between this copy and the live app any more.
The drift note, the attribution guard and the gone-source degradation were built
here first and carried to the live app in 2026-12-21; the retired README records
those commits and the dated turns. What stays this copy's own is the
`acta-diurnas.` storage prefix and its separate publish address.

## The three copies

| Local folder | Published path | Pile key prefix | Role |
| --- | --- | --- | --- |
| `Acta-Diurna` | `/Acta-Diurna/` | `acta-diurna.` | Where the Gallery and the Wiki invite a reader to keep stones |
| `Acta Diurnas` | `/Acta-Diurnas/` | `acta-diurnas.` | This copy — independently published, with the primary app as upstream |
| `Acta-Three` | `/Acta-Three/` | `acta-three.` | Independently published copy holding the master public log chain |

The prefixes keep three piles separate on one shared Pages origin. A visitor who
wants to carry stones across downloads a backup where they kept them, opens it in
the other version, and chooses what to restore.

## The five paths

- **Home / Dagen** — a small landing: three attributed Cairns excerpts, manual
  browsing (**Find another**), and **Keep in my pile** to save one privately. A
  local selection, not a live connection to the archive.
- **My pile / Min hög** — your saved excerpts and personal notes. Deletion asks in
  place. Two ways out: **Download a text copy** for reading, and **Backup and
  return** for a restorable file (below).
- **Planning / Planera** — your own title, date, optional time and notes; a week
  view and upcoming/earlier lists. **Saved activities** are reusable templates:
  **Keep** stores name and notes only, **Use** fills the form without touching the
  date/time, **Remove** never edits plans already made from it. Plans are
  independent copies, not live links.
- **Paths / Stigarna** — onward links to the archive, the wiki guide and the
  gallery, plus a note on a possible future shared "mountain" that is not connected
  here.
- **Campfire / Bålet** — a meeting place with no same-hour required. Leave a log in
  answer to three open questions; each log hangs for a set number of days, then
  cools and clears from this browser. Nothing is sent and no author is recorded.

There is no account, publishing flow, notification service or live feed. Keeping a
stone never submits it anywhere.

Beside those five private screens sit three public log pages — a read-only viewer,
a composer with its consent gate, and the notice a writer consents to. They are
linked from a static footer under the app, they never touch a pile key, and
[docs/public-logs.md](docs/public-logs.md) describes them. This copy carries a
byte-identical **copy** of the master chain held by `Acta-Three`, so all three
published sites report one head; an edit to a chain belongs to the master, and
this copy never amends its own.

## What a kept stone tells you

A kept stone remembers the words you saw that day. `text` on a saved stone is
written once, at keep time, and never rewritten, so the copy *is* the wording of
that day. The app compares those saved words against the excerpts bundled into
**this copy** — three local landings, not a live connection to the archive — and
the note you see follows from that comparison:

- **The page has changed since you kept this** means this copy carries different
  words for the same excerpt. A keeper may have reworded the archive page while
  this copy still carries yesterday's excerpt; the excerpt may also simply have
  rotated out and back in with new wording. Your words stay as you kept them.
- **The page this came from is no longer in the archive** means this copy no
  longer carries that landing at all. The stone keeps its words and shows the note
  beside them; the rest of the pile, saving and backups carry on.

Only a stone whose stored shape is broken stops the pile from reading. Stones kept
before these notes existed gained them on a later visit — nothing was migrated and
nothing was rewritten. `tests/stoneDrift.test.mjs` and `tests/goneSource.test.mjs`
cover both cases in both languages.

## Temporally adjacent, not a daily obligation

Acta Diurna is not a daily obligation. Landings have no designed expiry tied to the
day, and returning does not create a backlog. There are no participation rewards,
streaks or contribution-based standing — the journey is its own reward. Planning is
an optional neighbour to the encounter, not its measure. Day-oriented labels do not
establish a required cadence; the reasoning is in
[Acta Diurna — a front for the Cairns](<docs/Acta Diurna - Cairns front.md>).

## Everything stays in your browser

Each collection lives under its own `localStorage` key: `acta-diurnas.stones.v1`,
`.plans.v1`, `.activities.v1`, `.draft.v1`, `.fire.v1`, `.locale.v1`. Clearing
browser data removes them. Uncheckpointed writing survives navigation and language
changes inside the open app, but not a reload — **Save plan** and **Keep draft for
later** are the explicit keeping actions. A kept draft checkpoint restores when you
reopen the app; saving a stone clears its unchanged checkpoint, and a newer
checkpoint from another tab is left alone.

Fire logs and the public log draft stay outside the backup file.

## Backup and return

In **My pile** (and from Planning), **Download backup** writes a versioned UTF-8
JSON file — `acta-diurna-backup`, version 3 — holding your stones (with original
IDs, dates and source references), the kept draft checkpoint, saved plans and saved
activities. Unfinished forms, preferences, interface language and fire logs are not
included.

**Choose a backup** to preview it, then restore **stones**, **checkpoint**, **plans**
and **activities** separately, each under its own storage lock. Matching IDs are
skipped when their contents match; different words under the same ID stop that part
without overwriting what is here. A different existing checkpoint is never replaced,
and unfinished words in the current tab stay intact. Invalid files or unreadable
storage are left untouched.

The download is a plain file, so it carries between browsers and into a fresh
session — the browser's own storage does not, but the file does. Earlier files still
import: a version 1 writing-only backup restores stones and the checkpoint and leaves
plans and activities unchanged; a version 2 general backup does the same for
activities. Files are unencrypted and should be kept private; nothing is uploaded,
and hashing is left to your own tools and choice.

## Interface language

Choose **English** or **Svenska** in the shared header. English is the default; the
choice is saved in `acta-diurnas.locale.v1`. Other open tabs keep their language until
you change it there or reload. Changing language preserves the route, valid choices,
draft and stored collections. Excerpts, titles, authors, source links and personal
words are never translated. Export headings follow the locale; the exported words and
attribution stay original, with ISO saved timestamps. Dates use `en-GB` or `sv-SE`,
times stay 24-hour, and weeks start Monday. Interface copy lives in
`src/scripts/locale.js`; the English and Swedish catalogues share keys, and a test
enforces it. Simplified Chinese remains a future pass, not an available locale yet.

## Run locally

From the repository root: `python -m http.server 8000`, then open
`http://localhost:8000/src/`. Plain HTML, CSS and JavaScript — no build step. A
background server dies with its session, so start a fresh one, and use a port you
have not used before (or a private browser profile) so one visitor's `localStorage`
does not leak into the next. Available times and activities are sample data.

Give each copy its own port when you compare them. The public log composer derives
its draft key from the first path segment of the URL
(`src/scripts/public-log-compose.js`), so two copies served in turn at the same host
and port under `/src/` both write to `src.public-log-draft.v1` and would share one
draft. On the published sites the segment is the repository name, so each address
keeps its own.

## Prepare a shareable static package

`node tools/prepare-static.mjs` writes `dist/` with a root `index.html`, the modules,
styles and an explicit list of the app's images; only application files and an empty
`.nojekyll` marker are included — no docs, debriefs, local tooling, credentials or
browser writing. The destination must not already exist, so a prepare cannot
overwrite a folder or carry stale files in; for another build, pass a fresh path
under the ignored `build/`, for example
`node tools/prepare-static.mjs build/static-next`. Preview with
`python -m http.server 8770 --bind 127.0.0.1 --directory dist`. A changed host or
port is a different storage origin — bring existing writing over deliberately through
a backup rather than expecting it to appear.

## Publishing

Pushing does not deploy. `.github/workflows/publish-static.yml` runs only when
started by hand on `master`, and Sloth starts it. It checks the tests, prepares the
app-only package and uploads only `dist/`; it does not run on pushes or pull
requests. Only the files listed in `tools/prepare-static.mjs` are published —
`docs/`, `tests/` and `AGENTS.md` stay in the repository. GitHub Pages takes its
source from GitHub Actions, not from a branch.

Do **not** start this copy's run from inside the checkout. This repository has
both `origin` and `upstream`, and `gh` resolves such a checkout to the upstream
parent — measured 2026-12-26, when `gh repo view` in here answered
`Acta-Diurna`. A bare `gh workflow run publish-static.yml --ref master` run from
this checkout would therefore publish the live app that visitors land on, not
this copy.

Start it from this repository's own Actions tab,
<https://github.com/hybertius/Acta-Diurnas/actions>, or point `gh` at this
checkout's own remote explicitly:

```
gh workflow run publish-static.yml --ref master --repo "$(git remote get-url origin)"
```

Either way the destination is <https://hybertius.github.io/Acta-Diurnas/>. The
two copies sit one path apart on a shared origin, which is exactly why the
`acta-diurnas.` storage prefix exists — and why a run started against the wrong
one is easy to make and hard to notice.

The Gallery and the Wiki deploy on pushes to `main`. Each Acta release is a
hand-started run on `master`.

## Reliability checks

Five suites, Node 24, no dependency install. Run them for the live count rather
than trusting a number written here:

```
node --test tests/reliability.test.mjs
node --test tests/stoneDrift.test.mjs
node --test tests/goneSource.test.mjs
node --test tests/linkChain.test.mjs
node --test tests/publicLogs.test.mjs
```

The reliability suite runs the application logic in isolated browser-like contexts
sharing storage and a lock queue: storage and backup round-trips, locale catalogue
parity, draft and selection preservation, and the publish guard. Private writes
happen under same-origin Web Locks; if locking is unavailable, saves stop with a
warning rather than risk overwriting another tab.

The publish workflow runs only the reliability and public-logs suites plus
`node tools/verify-public-chain.mjs --release` before it packages anything — a
narrower gate than the full local run above. A standing cross-surface browser pass
lives in [docs/browser-smoke-checks.md](docs/browser-smoke-checks.md); run it
against a local server on a fresh port or in a private profile.

## Project structure

- `src/` — markup, styles and ES-module scripts
- `assets/` — images, icons and other static assets
- `tools/` — local-only build helpers (not published)
- `tests/` — the five Node suites
- `docs/` — product and design decisions, dated snapshots and retired documents
- `Older Builds/` — runnable preserved snapshots, each with its own notes, plus
  `Older Docs/` for guides the current app retired

## Where the reasoning lives

- [Acta Diurna — a front for the Cairns](<docs/Acta Diurna - Cairns front.md>) —
  this iteration's intent, implemented behaviour and localisation direction.
- [docs/public-logs.md](docs/public-logs.md) — the public log surface: pages, data
  files, bundle rules, withdrawal, key scoping and the release gate.
- Dated snapshots: [2026-12-16](docs/state-2026-12-16.md) and
  [2026-12-17](docs/state-2026-12-17.md), kept beside the earlier notes.
- [exploration-2026-12-19.md](docs/exploration-2026-12-19.md) — decisions through the
  planner and backup work.
- [reader-routes.md](docs/reader-routes.md) — why the routes between the four
  surfaces are shaped the way they are.
- [campfire-draft.md](docs/campfire-draft.md) and
  [user-feedback.md](docs/user-feedback.md).
- **Retired READMEs** live in `docs/Readme Iterations/`, the most recent being
  [README-2026-12-26.md](<docs/Readme Iterations/README-2026-12-26.md>). This README
  supersedes it; the archive is kept as a record of how the reasoning evolved —
  something to see, not something to measure value against.
- **Superseded guides** from the training planner live in
  `Older Builds/Older Docs/`, where
  [that folder's notes](<Older Builds/Older Docs/README.md>) say what each file
  recorded and which current document replaces it.

`AGENTS.md` at the repository root carries the plain facts an agent needs at
session start, including the dated notes on this copy's role, the public log
surface and the Harbour repository beside these surfaces.

Milestone 1 intentionally excludes reminders, real calendar integration, accounts,
analytics and machine-learning recommendations.
