# Acta Diurna — notes for agents

Plain facts about this repository, written 2026-12-17 by Sloth and Qoder. They
describe how things are here; they are not orders.

## What this is

- A static, build-free web app: HTML, CSS and ES modules in `src/`, with no
  dependencies and no server. The default branch is `master`.
- One of four public surfaces: the L.O.R.E. Cairns archive, its wiki, the
  gallery, and this app.
  - *(Dated 2026-12-22: that count still describes the destinations a visitor is
    routed between. `Acta-Three` and this copy are published siblings of the app,
    each with its own storage prefix — not new surfaces. Sloth's call.)*
- Everything a visitor keeps stays in that browser's `localStorage`; nothing is
  sent anywhere.

## This copy

- This repository is `Acta-Diurnas`, a free-running copy of `Acta-Diurna`.
  `origin` is the copy and `upstream` is the live app, so a push here cannot
  reach the site visitors land on. Nothing in this copy is pushed to `upstream`.
- Visitor stores use the `acta-diurnas.` key prefix. GitHub Pages serves every
  project site from one host and a browser namespaces `localStorage` by origin,
  not by path, so without the prefix `/Acta-Diurna/` and `/Acta-Diurnas/` would
  share one pile. The legacy `training-planner.` key keeps its name because it
  is read as a migration source, not written to.
- Backup formats stay identical to the live app — `acta-diurna-backup` version 3
  and `acta-diurna-writing` version 1 — so a file exported from either site
  restores into the other. Separation is in the browser, portability in the file.
- The pile's drift note (`src/scripts/app.js:1041`, covered by
  `tests/stoneDrift.test.mjs`) exists here and not yet on the live app.
  - *Dated 2026-12-21:* written before the change went onto the live app.
    `cc35652` was cherry-picked onto the live app's `master` as `8e92859`, tests
    green there unchanged, and left unpushed for Sloth's review — so as of this
    note the shipped site still lacks the drift line. What separates the two
    instances once it lands is the `acta-diurnas.` namespace and this copy
    publishing on its own, not the behaviour under a kept stone.
  - *Dated 2026-12-21, later:* no longer a difference. `8e92859` was pushed, the
    guard and the gone-source work followed from here as `5becda3`, `ccfd2ae`
    and `4dc8a83`, and the publish run of that day deployed the site. What
    separates the instances is now the `acta-diurnas.` namespace and this copy's
    own publish run only.
- When a kept stone's source page is gone, this copy degrades by that stone rather
  than the pile: the stone keeps its words and shows `pile.gone` in the visitor's
  language (`src/scripts/app.js:1045`, `tests/goneSource.test.mjs`), and saving,
  backups and the rest of the pile carry on. Added 2026-12-21; the live app still
  treats a missing source as fatal.
  - *Dated 2026-12-21, later:* carried over the same evening. The live app has
    the guard and the degradation too, deployed with it.
- The **public log surface** arrived here on 2026-12-22 (Stage B of its rollout)
  and is published at `https://hybertius.github.io/Acta-Diurnas/`. Twelve files
  came from Acta-Three — three pages, three scripts, four data files, and
  `tools/verify-public-chain.mjs` plus `tests/publicLogs.test.mjs` — copied from
  `git show HEAD:<path>` **blob output**, not working trees, because both repos
  run `core.autocrlf=true` and only the blob bytes are shared. That is what makes
  the notice hash and the chain head match across the sites. The behaviour is
  documented in `docs/public-logs.md`.
  - The nav row sits after `</main>` in `src/index.html`, keeping this copy's own
    `<title>` — still `Acta Diurna — A place to land` — untouched.
  - `tools/prepare-static.mjs` lists eleven more files, so a package is 30 with
    `.nojekyll`; `tests/reliability.test.mjs`'s `expected` array carries the same
    30 names.
  - `src/public-logs.chain.json` here is a replica. **Acta-Three holds the
    master**, and the three sites stay identical by copying, never by editing a
    sibling's chain.
  - The composer's draft key is per site — `acta-diurnas.public-log-draft.v1` —
    which matters because GitHub Pages serves all three from one origin and a
    browser namespaces `localStorage` by origin, not path.
  - *Dated 2026-12-22, later the same day:* published by the manual run
    `51100273930` on `84ca5a1`, green, and read back over HTTP as byte-identical
    notice/chain/keys/config with both siblings, `verifyPublicLogBundle`
    `ok: true, count: 0`, head 64 zeros. Browser-checked live at Sloth's ask; the
    results are logged in `docs/browser-smoke-checks.md`.

*(Dated 2026-12-25: a **Harbour** repository exists beside these surfaces, at
<https://github.com/hybertius/L.O.R.E-Harbour> — private, Pages disabled,
documents only, nothing built or pushed. Its `docs/harbour-ticket.md` is a
working document, not a spec, and it changes no line of this copy. Two of its
conclusions concern this app: an arrival is **one entry stamp with no exit
record**, because the door receives nothing — no visitor text, file or key, and no
visitor key ever approaches a trust map — and a stamp is **a point on a visitor's
own journey**, not an attribute of a harbour, so nothing here becomes a timeline
or a measure of anyone. Acta's own logic was the source for that shape and is
quoted with file-and-line references there rather than restated. This repository
is SHA-1, so anything arriving from the Harbour travels as patch content copied
from blob output, never as a ref. Sloth's sentence for the surface, which no code
carries: "This is not a replacement model or philosophy. It's an invitation to
inspect oneself and share.")*

*(Dated 2026-12-25, later the same day: the note above is superseded on three of its
four facts. The Harbour is **public and pushed** — branch `main`, three commits, level
with `origin`. GitHub Pages is still disabled. And it is no longer documents only. What
still holds: an arrival is one entry stamp with no exit record, and a stamp is a point
on a visitor's own journey.

- **The door is built.** `mcp/door.mjs` is a hand-rolled stdio JSON-RPC server written
  against MCP revision **2026-07-28**, serving `server/discover`, `tools/list` and
  `tools/call`, and refusing a legacy `initialize` with `-32601`. One tool,
  `take-ticket`, empty input schema. It is registered on this machine in
  `~/.qoder/settings.json` and appears in a session as the `harbour-door` server.
- **The door does no crypto.** It reads a pre-signed stack and six ticket files at
  startup and hands out copies from an in-memory counter; restarts re-hand copies, on
  purpose. An empty stack answers "Leaving with nothing is a complete visit", not an
  error. It hands an arriving visitor a `resource_link` to the live `Acta-Diurna`
  address, not to this copy.
- **Nothing taken today verifies anywhere else.** `scratch/` is gitignored: the stack
  and its public key are local only, minted by `tools/pre-sign-stack.mjs` on an
  ephemeral in-memory Ed25519 key whose private half is never written. No visitor key
  approaches a trust map.
- **This copy's grammar is unchanged.** `src/scripts/link-chain.js:11` still holds
  `code-transfer` and `log-entry`. The spike used a fifth, spike-local copy
  (`tools/harbour-grammar.mjs`) with `entry-ticket` added, and measured that the
  canonical grammar refuses to sign that kind and the machine push guard rejects it
  with "invalid kind".
- **The M1 gate reaches in here.** Before any stamped chain is published, four one-line
  commits move as one act — `src/scripts/link-chain.js:11` in each of the three Acta
  repositories plus `~/.qoder/hooks/link-chain-verify.mjs:7` — because **no marker
  lifts chain verification**. Until then an `entry-ticket` inside a `*.chain.json` is a
  guard failure, not a feature. The 2026-12-25 visitor pass did not touch it.
- Open at M0, as properties rather than chores: the signing key, and the chain home —
  the Harbour repository, or `Acta-Three` beside the master log chain. Five documents
  now sit under the Harbour's `docs/`: `harbour-ticket.md`, `mcp-entrance.md`,
  `entrance-milestones.md`, `observations-template.md` and `index.md`. Read them there;
  they are not restated here.
- The port order the Harbour document records starts here: built in `Acta Diurnas`,
  carried to live `Acta Diurna`, then to `Acta-Three` as patch content. This repository
  is SHA-1, so harbour content arrives as patch bytes copied from blob output, never as
  a ref.
- The Harbour's `harbour-ticket.md` §14 queues README changes in these repositories —
  naming two places in this copy's old README among them — and defers them with its
  code. The 2026-12-26 retire-and-re-base of all three READMEs did not apply them, and
  no visitor-facing harbour text was added: Sloth's call for this pass. The backup
  interchange guarantee §14 points at still holds, because the format strings stay
  `acta-diurna-backup` and `acta-diurna-writing`.)*

## Running and checking

- Tests: `node --test tests/reliability.test.mjs` (Node 24, no install step).
  - *(Dated 2026-12-22: five suites are here now — `reliability`, `stoneDrift`,
    `goneSource`, plus `linkChain` and `publicLogs`. The publish workflow's
    `prepare` job runs `reliability`, `publicLogs` and
    `node tools/verify-public-chain.mjs --release` before it packages.)*
- Local preview: `python -m http.server 8000` from the repository root, then
  `http://localhost:8000/src/`.
- Interface strings live in `src/scripts/locale.js`. The English and Swedish
  catalogues have the same keys, and a test checks that they match.
- A browser smoke pass across the four surfaces is kept in
  `docs/browser-smoke-checks.md`. Run it against a local server on a fresh port,
  or a private browser profile, so one walk's `localStorage` does not leak into
  the next; never run these checks against the published site.
- A Playwright connector can drive those checks in a real browser. On this
  machine it launches the installed system browser, not a separately bundled
  Chromium, so the first run needs no extra download. If its tools are missing
  from a session, that is the connector not being attached to this one, not a
  broken install: a new session attaches it again.

## Publishing

- Pushing does not deploy. `.github/workflows/publish-static.yml` runs only
  when started by hand on `master`, and Sloth starts it.
- Only the files listed in `tools/prepare-static.mjs` are published; `docs/`,
  `tests/` and this file stay in the repository.
- *(Dated note, 2026-12-22: name the repository with `--repo` on every `gh` call
  made from this folder. `git` and `gh` do not agree on which remote to use.
  `git push origin master` here can only reach Acta-Diurnas, but `gh` chooses a
  remote itself, and this copy has two: `origin` is Acta-Diurnas, `upstream` is
  the live Acta-Diurna. On 2026-12-22 a
  `gh workflow run publish-static.yml --ref master` typed in this folder started
  a run on `upstream` — the live app. It was cancelled while its `deploy` job
  still had no steps recorded, so `actions/deploy-pages` never ran and nothing
  was republished; that run also pointed at the commit the live site was already
  serving, which is the only reason the mistake had no visible effect. A
  workflow run reaches visitors the way a push here does not.)*
  - *(Dated 2026-12-26: re-measured, and it still resolves to `upstream` —
    `gh repo view --json nameWithOwner` typed in this folder answers
    `Acta-Diurna`. This time a check that compared the resolved repository with
    the intended one before starting anything caught it, so no run was started
    against the live app and there was nothing to cancel. The re-based
    `README.md` now carries the warning in its **Publishing** section as well,
    with the `--repo "$(git remote get-url origin)"` form, so a reader who never
    opens this file still gets it. The rule above is unchanged: name the
    repository on every `gh` call made from here.)*

## How the docs are kept

- Older docs keep their original sentences. When something changes, a dated
  note goes beside the stale line, so the reason for a decision stays next to
  the decision.
- `docs/state-YYYY-MM-DD.md` files are dated snapshots of what was true that
  day.
- `docs/reader-routes.md` records why the routes between the four surfaces are
  shaped the way they are.
- A front-door document (the README) is different from a dated log: its job is
  "what is this now". When it goes stale, retire the whole file with dignity
  rather than layering dated updates on top — move it into a dated archive, add a
  "superseded by" header, and re-base a clean current one that cross-links back.
  Dated logs (`exploration-`, `state-`) still grow in place instead.
  Example command: `git mv README.md "docs/Readme Iterations/README-YYYY-MM-DD.md"`

## Names and commits

- Real names, email addresses and other sensitive information stay out of file
  contents, commit messages and published content. Chosen public handles are
  attribution, not exposure — a handle marks who is speaking, not a secret kept.
  Checkable rule: if names or addresses appear which are not covered by existing
  agreements, treat them as sensitive, then ask to clarify. If uncertainty arises
  regarding the information being handled, treat it as sensitive until
  clarification has been requested and has arrived.
- When collaborating, include all contributors in the commit message in any order:
  "By (contributor X) and (contributor Y)", extending beyond two in the same
  manner. Shortened from e.g. "Built together by Sloth and Qoder" — an intentional
  change: same meaning, less writing, and the brevity is an outcome. Previous
  commits remain the same.
