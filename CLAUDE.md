# blykker — Project Instructions

> **Environment rules, keys & safety policies:** see [`Code/CLAUDE.md`](../../CLAUDE.md) and the `devops/` warnings files.
> **The protocol lives elsewhere:** [`../blygger-spec/`](../blygger-spec/). blykker is a mod of the studio, not where protocol decisions get made.

blykker is a **configuration-first mod of [`../blygger-studio/`](../blygger-studio/) for book-like
blygs, not an independent client** (reframed by Venkat 2026-11-02). It starts as a config file
(`book.json`) plus a tool that sets up and maintains a vanilla studio blyg as a book. Features come
later as mods on studio surfaces, and missing surfaces are proposed upstream as PRs to
blygger-studio, so blykker never forks. It is the first test case for a studio mods model. Created
2026-11-02. Public repo `blygger/blykker` (branch `main`, MIT).

## State: phase 1 — config + editorial assistant (started 2026-11-02)

Venkat started blykker on 2026-11-02 with a book-blyg design. **Read [`PLAN.md`](PLAN.md) first**:
the book model, the invisible-marker conventions, and the phased backlog. Phase 1 adds **no studio
code**. blykker is a config format (`book.json`, instance in `Publishing/newnature/`) plus
`tools/blykker.py`, which edits threads and settings through the owner API as an editor would.

| Path | What |
|---|---|
| `book.template.json` | **Starting point for users**: where to get the studio, setup steps, and the book config modelled on New Nature (CHANGE-ME placeholders; the tool refuses to run until they are filled). Keep it in step with `Publishing/newnature/book.json` when the format changes. |
| `PLAN.md` | Book model, conventions, backlog (phases 1–3), open questions |
| `tools/blykker.py` | `seed` (create sections, reference fragments, cover image) and `sync` (Contents → nav, menus, settings, notes, references, index, cover link; `--dry-run`) |
| `design/book-layout.html` | Phase-2 target layout for public pages (cover, contents, chapter, references, index) |

Run against a book: `tools/blykker.py ../../Publishing/newnature/book.json sync --dry-run`.
`sync` publishes threads that were already published and changed. **That is outward-facing**, so
run it without `--dry-run` only when Venkat says so.

## First user and requirements source: the New Nature book

| Thing | Where |
|---|---|
| Book project | `Code/Publishing/newnature/` (repo `vgururao/newnature`, private) |
| Live blyg (vanilla studio for now) | https://newnature.venkateshrao.com/ — deployment in `Publishing/newnature/blyg.md` |
| Requirements log | `Publishing/newnature/blykker-notes.md` — friction and ideas gathered while writing |

The pilot blyg stays on stock blygger-studio, deployed from the studio repo's private config. When a
mod needs code, it is a studio extension compiled in via the studio's gitignored
`extensions.local.json`, and its source lives here. When the studio has no surface for it, write
up the hook in PLAN.md → *Upstream hooks* and propose it as a blygger-studio PR. Do not fork.

## Rules inherited from the studio (apply once mod code exists)

- **Model routing applies.** Anything touching protocol semantics, cross-client invariants,
  security/crypto or API-surface design is ⚠️ FABLE (see `../blygger-spec/CLAUDE.md`). Book
  features are mods, never protocol changes. An upstream hook PR that widens the studio's
  extension surface or `/api` is API-surface design: flag it as FABLE.
- **The generator stays `blygger-studio/x.y.z`.** A mod doesn't rename the client. Mod identity, if
  needed, goes in the studio's extension metadata.
- **Extension rules apply** (`../blygger-studio/docs/extensions.md`): own directory, prefixed CSS,
  imports only from the extension surface, reads-only server routes.
- Node, npm and Dropbox `node_modules` policy: `Code/devops/warnings-node.md`.

## Session rituals

**Governance** (Venkat, 2026-11-03): blykker is not a management point of the `blygger-protocol/`
folder. It is co-managed by the New Nature book project and the blygger program initially, and may
now evolve semi-independently: the program ruled the mechanism for studio mods the same day
(decision #89 in `../blygger-spec/CLAUDE.md`, reasoning `../blygger-spec/docs/v0.4-plan.md` §17.1;
principles to come as `../blygger-studio/docs/mods.md`). The ruling's consequences for
`PLAN.md` § Upstream hooks: public-page presentation, the custom links label and per-thread hiding
of feed apparatus are accepted in their general forms (an owner stylesheet or page-template
setting; a setting; presentation); the `feed.xml` filter is **refused** (§7: one event per published
item) — keep notes and references off the home page through the feed-order slot instead, and leave
burying to readers (§13.7); the server hook on publish is **refused** — rebuild from a tool on a
scoped token polling the resources (conditional GETs; `/api/changes` is deprecated
from studio 0.65.0 and removed in 0.67.0, decision #111), which is what `tools/blykker.py` already is.

**Run from `Publishing/newnature/` for now** (Venkat, 2026-11-02). blykker is controlled from its pilot
book's sessions, which run the full base ritual for both repos and keep one devlog
(`Publishing/newnature/DEVLOG.md`). When blykker is managed on its own, give it its own snippet,
devlog and session numbering.

**Base:** [`Code/devops/rituals.md`](../../devops/rituals.md) — v1.1.

**Ritual config**
- **Log:** `Publishing/newnature/DEVLOG.md` (session entries); `status.md` here gets one-line state notes.
- **Overrides:** S1–W7: run from `Publishing/newnature`'s sessions, not here, because blykker has no
  independent sessions yet and one log avoids two half-logs. W4: the dated entry goes in newnature's
  DEVLOG, with a one-line note in `status.md` here.

## Carry-overs (raise at session start; delete when done)

- **Python environment check (added 2026-12-10 by devops).** On 2026-12-05 Homebrew's `python3` moved from 3.14 to 3.15 and left its installed packages behind. Check whether anything here (scripts, launchd jobs, builds) would break on a Homebrew Python update; if so, give this project its own controlled environment. How: `Code/devops/warnings.md` → *Python: Homebrew updates break shared packages*. Delete this item when done.
