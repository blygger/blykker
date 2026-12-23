# Status: blykker

**State:** config stage — a configuration-first mod of blygger-studio (not a client; reframed 2026-11-02). See PLAN.md.

## Active / Open
- Phase 1 backlog in PLAN.md: trigger, manuscript statistics, composition page. The New Nature dashboard prototype (`Publishing/newnature/mods/book-dashboard/`) is the candidate for trigger and composition, to generalize here after testing.
- Planned: *Editions* and *Several books on one blyg* (book projects, hoppers), both in PLAN.md.
- 2026-11-20 — Prototypes on New Nature waiting to generalize here: nav regions (fixed: claim only the rebuild's separator), menu zone, +REF, writing sessions (Writing log hopper). Studio PRs they will build on: #154 editor bars, #156 dictionary, #159 editor marks, #155 spellcheck; design studio#163 (editorial desk) and spec#36 (edit provenance). Session log: `Publishing/newnature/DEVLOG.md` session 6.

## Log
- 2026-11-02 — Created: local repo (GitHub `blygger/blykker`, public), MIT, README, CLAUDE.md. Linked to `Publishing/newnature` (first user) and its blyg at newnature.venkateshrao.com, which runs vanilla blygger-studio 0.50.0 for now.
- 2026-11-02 (later) — Started phase 1 on Venkat's book-blyg brief: PLAN.md (book model, invisible markers, backlog), `tools/blykker.py` (seed, sync: nav, TOC→links sidebar, settings, references, index; tested offline with a fake node, idempotent), `design/book-layout.html` (phase-2 target). Not yet run against the live blyg.
- 2026-11-02 (evening) — Ran against the live New Nature blyg: seeded cover (composed image), title page, Contents, Preface, Chapter 1, References (6 fragments), Index, About; menus (masthead = book links, bottom links = Blykker line), theme. Added notes assembly, image checks, cover Start-reading retarget, 429/network retry, author-text preservation outside nav markers. Bug found live and fixed: the Start-reading regex could span two links. Live dry-run idempotent.
- 2026-11-02 15:15 PST — wrap-up. README rewritten (intent; New Nature as pilot). Tool live-verified against newnature (dry-run clean). Next: phase 1 backlog items in PLAN.md as the book needs them.
- 2026-11-02 — Reframed (Venkat): blykker is a configuration-first mod of blygger-studio, not an independent client; features as mods, missing surfaces proposed as studio PRs; first test case for a mods model. README, PLAN (new *Upstream hooks* table), CLAUDE.md updated.
- 2026-11-02 — `book.template.json`: user starting point (studio release + install links, ordered setup steps, New Nature-style config with CHANGE-ME placeholders). Seed tested end to end on a fake node (publish order, menus, cover link, idempotent re-sync). Tool refuses configs with CHANGE-ME left. README Quick start added.
- 2026-11-02 19:14 PST — Session 1 closed (logged in `Publishing/newnature/DEVLOG.md`). blykker is run from newnature's sessions until it is managed on its own.
- 2026-11-04 — PLAN.md: *Editions* (stable / bleeding edge / older, word-count v2 for pinned versions) and *Several books on one blyg* (shelf, book projects, hoppers, decisions). Word-count extension submitted upstream as blygger-studio PR #117. Sync safety bug found. Logged in `Publishing/newnature/DEVLOG.md` session 2.
- 2026-11-06 — Sync safety bug fixed (`4b6d324`). Build process set: prototype on New Nature first, generalize here later. Logged in `Publishing/newnature/DEVLOG.md` session 3.
- 2026-11-18 — Prototyped on New Nature, to generalize here: chapter nav held out of the full editor (`editorRegions`), Dashboard in menu zone `top`, and reference quick-add (+REF, lookup route with a registry-confirmed TK-model fallback). Decision: LLM calls in the mod run server-side via the studio's `complete()`. Logged in `Publishing/newnature/DEVLOG.md` session 5.
- 2026-11-22 — Prototyped on New Nature, to generalize here: the Book bar (studio editor bars), a per-book dictionary source, and DOCX/EPUB export via pandoc (`mods/book-dashboard/export/`; profiles in `book.json` → `export`, not yet in `book.template.json` since nothing here reads it). Studio PR #173 (picker sources) opened for a References tab. Logged in `Publishing/newnature/DEVLOG.md` session 7.
- 2026-12-22 — New Nature upgraded to studio 0.82.0; the mod ran unchanged and `blykker.py` reads fine after 0.73.0's token-scope change. Logged in `Publishing/newnature/DEVLOG.md` session 9.
