# vaultmem

[![CI](https://github.com/jayantak/vaultmem/actions/workflows/ci.yml/badge.svg)](https://github.com/jayantak/vaultmem/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/tag/jayantak/vaultmem)](https://github.com/jayantak/vaultmem/releases)

**Agent memory over an Obsidian vault — bash + ripgrep, no database.**

Your notes are already the memory. `vaultmem` is the fast read/route path over a
plain-markdown [Obsidian](https://obsidian.md) vault: a curated Agent Index, a
wikilink graph, and a session/project tier — all `rg` over `.md` files. Clone it,
read it, it's one bash script. No daemon, no index to rebuild, no vector store to
keep in sync.

## Why not a vector DB

Semantic search over a few hundred personal notes is a solution to a problem you
don't have: ripgrep answers in sub-milliseconds, and the highest-signal entry
points are the summaries **you** curate in `Home.md`, not embeddings. A vector
store adds a daemon, an ingestion step, and an index that silently drifts from
the notes. `vaultmem` keeps the notes as the single source of truth. The script
is long, but it is one plain Bash file. You can read it end to end to see exactly
what it does to your notes. If plain ripgrep ever demonstrably hurts, add an FTS
cache then — not before.

| | vaultmem | typical vector-DB memory (mem0, cognee, basic-memory) |
|---|---|---|
| Daemon/background process | No | Usually yes |
| External DB required | No | Yes (vector store, often + SQLite) |
| Embeddings/LLM calls to write memory | No | Usually yes |
| Works with the Obsidian app closed | Yes | N/A — most aren't Obsidian-native |
| Readable end to end | Yes (one plain Bash file) | No |
| Semantic recall (vocabulary-mismatch queries) | No — lexical/wikilink only | Yes |

## Install

**curl:**

```bash
curl -fsSL https://raw.githubusercontent.com/jayantak/vaultmem/main/install.sh | bash
```

**clone (it's one file):**

```bash
git clone https://github.com/jayantak/vaultmem
cd vaultmem && ./install.sh
```

Either way you get `vaultmem` in `~/.local/bin`. The one runtime dependency is
[ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) — `brew install ripgrep`
or `apt install ripgrep`. `install.sh --skills <dir>` also symlinks the bundled
agent skills into a harness skills directory (see [Agent skills](#agent-skills)).

## Quickstart

The five-minute path — install → configure → scaffold → search → wire the hook:

```bash
vaultmem init --config          # writes ~/.config/vaultmem/config.toml
$EDITOR ~/.config/vaultmem/config.toml   # set your vault's path
vaultmem init                   # scaffold Home.md + MOCs/Projects/Sessions/Tasks/Templates
vaultmem "search term"          # search the vault; curated index hits first
```

Then wire the SessionStart hook so your agent greets you with the index shape and
the session picker (Claude Code example):

```jsonc
// ~/.claude/settings.json → "hooks"
"SessionStart": [
  { "matcher": "startup",
    "hooks": [
      { "type": "command", "command": "command -v vaultmem >/dev/null && vaultmem status" },
      { "type": "command", "command": "command -v vaultmem >/dev/null && vaultmem sessions" }
    ] }
]
```

`status`/`sessions` are **fail-quiet**: if the vault isn't mounted they print
nothing and exit 0, so the hook can never break a session start. The Codex
equivalent and directive customization are in [docs/hooks.md](docs/hooks.md),
which also covers wiring `vaultmem verify` to a PostToolUse `Write|Edit` hook
for verify-on-write.

## Concepts

- **Registry** — a restricted-TOML config (`config.toml`) declaring your vaults:
  each vault's path, display label, and optional routing globs. `vaultmem which`
  guesses which vault a directory belongs to from its git remote owner or path;
  everything else consumes the registry so nothing is hardcoded. See
  [Config reference](#config-reference).
- **Agent Index** — the curated hub in `Home.md`, between `AGENT-INDEX` markers:
  one terse row per note (`| [[Note]] | one-line summary |`), grouped in
  sections. It's a triage pointer ("which note?"), the highest-signal thing to
  read first. `index` shows the shape; `index <section>` drills in; `doctor`
  flags rows that have rotted, plus structural corruption in Sessions/Projects
  themselves (see [doctor](#doctor) below). See [SCHEMA.md](SCHEMA.md).
- **MOCs** — Maps of Content (`MOCs/MOC - <Topic>.md`), one hub note per domain,
  the top of the wikilink graph you fan out from.
- **Projects → Sessions** — two lifecycle tiers. A **Project** (`Projects/<name>.md`,
  `type: project`) is an epic; a **Session** (`Sessions/<thread>/_index.md`) is one
  unit of work under it, with a `status` (`active`/`parked`/`done`) and an
  `updated:` stamp. `projects` / `project <name>` roll them up; `sessions`
  renders the picker.
- **Tasks** — the tier *before* a session: planned work that has not started
  (`Tasks/<slug>.md`, `type: task`, status `backlog`/`next`/`active`/`done`). A
  session is created when work *starts*, so intent that predates it had nowhere
  to live but checkboxes and prose bullets — invisible to every listing surface.
  A task is a **spec**: enough context and acceptance criteria that an agent can
  start cold. `next` is the ready queue; `task <slug> --promote` converts one
  into a session (a conversion, not a copy — one unit of work keeps one
  identity). `linear:` on a task is an **outbound pointer only**, never synced
  back, so a personal backlog sits alongside Linear/Jira without the two
  fighting over truth. See [SCHEMA.md](SCHEMA.md#tasks).
- **Grooming** — `groom` archives `done` sessions into `Sessions/_archive/`,
  `done` Projects into `Projects/_archive/` (skipping a project still blocked by
  a live session, with a warning), and `done` tasks into `Tasks/_archive/`. It
  flags `parked` sessions gone cold (untouched past `cold_days`), `active`
  sessions gone stale (untouched past `stale_active_days`, default 7),
  `active`/`parked` sessions whose `_index.md` has grown past `bloat_lines`
  (default 150) as checkpoint-due, and unblocked `backlog`/`next` tasks
  untouched past `task_stale_days` (default 14). Hygiene, on demand.
  `groom --dry-run` previews the exact would-move / would-flip list with no
  `mv` and no writes.
- **Verify-on-write** — `verify <file>` is `doctor`'s schema lints plus a
  dangling-wikilink check, scoped to one note, fast enough for a PostToolUse
  hook. Fail-quiet outside a configured vault, so an agent editing an ordinary
  repo never trips it. See [docs/hooks.md](docs/hooks.md).
- **Knowledge frontier** — `frontier` ranks notes by
  `(outbound - inbound links) * exp(-days_since_updated / 30)`: a note that
  points at much, is pointed at little, and was touched recently sits on the
  active edge of the graph — usually the best place to write next. `-n` caps
  the ranking; `Home.md`, `MOCs/`, `Templates/`, and `_archive/` are excluded
  as hubs/scaffolding/retired, not candidate write targets.

## Command reference

**search · index**
```
vaultmem <query>            search all vaults; curated index hits first
vaultmem a b                AND: notes containing every term, anywhere in the note
vaultmem '"a b"'            phrase: inner double quotes match adjacent words
vaultmem -v <id> <query>    restrict to one vault
vaultmem -n <N> <query>     cap results (default 20)
vaultmem index [section|all]  browse the Agent Index (shape → section → full dump)
vaultmem mocs               list Maps of Content
```

Multiple terms are **ANDed at file level**: a note matches when every term
appears somewhere in it, in any order and not necessarily on the same line —
the convention Google, GitHub code search, SQLite FTS5, and Obsidian's own
search box all use. Terms stay regex, so `vaultmem 'AD-4[0-9]{2}'` works.

For a phrase, wrap the words in double quotes *inside* the shell quotes, so
the quotes survive to vaultmem:

```bash
vaultmem herdr monitor        # AND — both terms, anywhere in the note
vaultmem '"quick brown"'      # phrase — adjacent words only
vaultmem stag '"dry run"'     # AND of a bare term and a phrase
```

**graph**
```
vaultmem resolve <name>     resolve a [[wikilink]] to a file path (or DANGLING)
vaultmem links <note>       outbound links, each resolved or flagged dangling
vaultmem backlinks <note>   notes that link TO this one (alias-aware)
vaultmem neighbors <note>   outbound + backlinks together (one-hop view)
vaultmem dangling [note]    broken [[links]] — one note, or the whole vault
vaultmem dangling --by-target  same scan, aggregated by missing target + inbound count
vaultmem frontier           rank notes by knowledge-frontier score (best place to write next)
```

**verify-on-write**
```
vaultmem verify <file>      single-file lint: dangling links + doctor's schema
                             lints, scoped to that note. Fail-quiet outside a
                             configured vault. For a PostToolUse Write|Edit hook.
```

**router**
```
vaultmem vaults             the registry: id, path, sessions root, home, routing
vaultmem path <id>          bare vault root (for V="$(vaultmem path <id>)")
vaultmem which [dir]        guess which vault a dir belongs to; id on stdout
```

**sessions**
```
vaultmem sessions           the grouped picker (for the SessionStart hook)
vaultmem projects           Project notes + active/total session counts
vaultmem project <name>     one project: repos, linear, MOC, sessions by status
vaultmem status             one-line index summary + groom-nudge count (fail-quiet)
vaultmem bookmark <thread>  print only ## Bookmark + ## Pinned from a session's _index.md
vaultmem nudge              Stop-hook check: notes changed but the session's _index.md wasn't (fail-quiet);
                            with `nudge` in [ext.jev] hooks, also asks Jev whether the transcript holds a durable decision
```

**backlog**
```
vaultmem next               ready tasks, most-ready first (`next` before `backlog`,
                             then longest-waiting); blocked tasks listed separately
vaultmem next -n <N>        cap the ready rows
vaultmem task <slug>        one task: its facts + the body brief
vaultmem task <slug> --promote
                             print the task→session conversion recipe (read-only)
```

**hygiene · setup**
```
vaultmem groom              archive done sessions/projects/tasks; report cold-parked + stale-active + checkpoint-due + stale-backlog
vaultmem groom --dry-run    preview groom: would-move list + would-flip project lines; no writes
vaultmem groom --triage [--format json]
                            annotate cold-parked/stale-active rows with a `groom-triage` judgment
                            (advisory; needs the Jev extension and per-vault consent)
vaultmem doctor             lint the config + flag drifted index rows + vault schema lints
vaultmem doctor --deep      + vault-wide orphan/unindexed scan (slower; not run by base doctor/groom)
vaultmem doctor --drift     + DRIFT rows (index row no longer describes its note); never changes the exit code
vaultmem init [--vault <id>]  scaffold a compliant vault skeleton
vaultmem init --config      write a starter config.toml
```

## doctor

`vaultmem doctor` runs three checks and reports all of them in one pass:

1. **Config lint** — the registry TOML is checked against the accepted subset
   (see [Config reference](#config-reference) below).
2. **Index drift** — Agent Index rows in the primary vault's `Home.md` that
   have rotted: `BROKEN` (the row's `[[wikilink]]` resolves to a missing or
   0-byte note) and `STALE` (the note's `status:` says it's dead but the row
   summary still reads live).
3. **Schema lints** — every configured vault's `Sessions/`, `Projects/`, and
   `Tasks/` notes, checked directly (not via the Agent Index), for structural
   corruption:

   | Class | Fires on | Why it matters |
   |---|---|---|
   | `NOALIAS` | a session `_index.md` without `aliases: [<thread>]` naming its own thread | the file is `_index.md`, not `<thread>.md`, so a Project's `[[<thread>]]` back-link only resolves through this alias |
   | `GLYPH-DESYNC` | the status glyph (H1 for a session; filename **and** H1 for a project) disagrees with `status:`, including a missing glyph | the sidebar/picker glyph is presentation, not identity — a stale one is a lie the UI tells |
   | `GLYPHED-FOLDER` | a **session folder** name carries a leading status glyph | vaultmem keys a session by folder basename == `thread:`; a glyphed folder desyncs the picker and `groom` |
   | `NO-UPDATED` | a session `_index.md` with missing/unparseable `updated:` | staleness/cold-parked math falls back to file mtime, which cloud-drive re-sync rewrites |
   | `MISSING-FM` | required frontmatter absent — session: `thread`, `status`, `updated`; project: `type`, `status`; task: `status`, `updated` | downstream commands read these fields directly and treat absence as silently-empty |
   | `EMPTY-BOOKMARK` | an **active** session whose `## Bookmark` section has no content | only `Bookmark` is linted (and only when active) — every other template heading (`Pinned`/`Work log`/`Decisions`/`Git state`) ships intentionally empty on a fresh session |
   | `INDEX-DRIFT` | a Project's `## Sessions` row status token (`(status: active)`, `(PROJ-123, active)`, or bare `(active)`) disagrees with the linked session's own `status:` frontmatter | the row is a human/agent-maintained summary of the session, not a live read — it rots the same way the Agent Index does. Rows reading `archived` are never flagged: that word marks the session's location (`Sessions/_archive/`), not a live status. Read-only — `doctor` never rewrites the Project file. |
   | `TASK-STATUS` | a task `status:` outside `backlog`/`next`/`active`/`done` | the task vocabulary is its own (no `parked`); a typo silently drops the task out of `next`, so it is planned work that can never be picked up |
   | `TASK-BLOCKED-DANGLING` | `blocked_by:` names a task that exists in neither `Tasks/` nor `Tasks/_archive/` | the task is hidden behind a dependency nothing can ever satisfy — it will never surface in `next` |
   | `TASK-NO-SESSION` | a task with `status: active` and no `session:` field | `active` means promoted, so the session owns live state; without the backlink the conversion left no trail between the two tiers |

   Schema lints are O(sessions + tasks), a couple of `awk` passes per note —
   fast enough to run on every `doctor` call (including the one `groom` makes
   internally); no vault-wide full-text scan.

### `doctor --deep`

An opt-in fourth check, off by default: a vault-wide scan for notes with no
inbound links or no index membership. **Never runs as part of base `doctor`**
(or the `doctor`-adjacent scan `groom` makes internally) — it walks every note
in the vault with an `rg` pass each, so it does not hold to the "couple of
`awk` passes per note" budget the other lints do.

| Class | Fires on | Why it matters |
|---|---|---|
| `ORPHAN` | a note with zero inbound `[[wikilinks]]` from anywhere else in the vault | nothing in the graph leads here — it's unreachable by `links`/`backlinks`/`neighbors` traversal |
| `UNINDEXED` | a note absent from **both** the Agent Index and every MOC's outbound links | it has no curated entry point — an agent can only find it via full-text search, never via the triage surfaces |

`Home.md`, `MOCs/`, `Templates/`, `Sessions/`, `Projects/`, and anything
under `_archive/` are skipped as candidates (hubs, retired notes, and
templates are meant to be unlinked/unindexed; flagging them would be a false
positive). Sessions and Projects are excluded for the same reason: they're
discovered through the lifecycle tier (`sessions`/`projects`/`project
<name>`), not the wikilink graph or the Agent Index/MOC system, so
`--deep` would otherwise flag every schema-legal Session and Project note.
`UNINDEXED`'s Agent-Index check only applies to the primary vault's
`Home.md` (the vault `doctor` also checks for `BROKEN`/`STALE`); MOC
membership is checked per-vault.

**Exit codes** (bitwise, so they compose):

| Code | Meaning |
|---|---|
| `0` | clean — no config errors, no drift, no schema lint findings |
| `1` | config errors only |
| `2` | drift and/or schema lint findings only |
| `3` | both config errors and drift/lint findings (`1 \| 2`) |

## Config reference

The vault registry lives at
`${XDG_CONFIG_HOME:-~/.config}/vaultmem/config.toml` (override with
`VAULTMEM_CONFIG=<path>`; scaffold with `vaultmem init --config`). It is a
**strict subset of TOML** parsed by a small awk function — **the subset is
enforced, and `vaultmem doctor` hard-errors on anything outside it** so a bad
config fails loudly instead of mis-routing silently (`groom` moves files —
silent mis-routing is the failure mode to avoid).

Accepted: `[defaults]` and `[vault.<id>]` headers; values are a quoted string
`"..."`, a bare `true`/`false`, a bare integer, or a bare comma list; `#`
comments. **Quote every string value.** **Rejected** (all hard-error under
`doctor`): arrays, inline tables, array-of-tables (`[[…]]`), nested tables,
multiline strings, unknown keys, and unquoted strings.

```toml
[defaults]
vault = "personal"        # fallback vault when routing finds no signal
limit = 20                # default result cap
cold_days = 21            # a parked session untouched this long is grooming-due
bloat_lines = 150         # an active/parked _index.md over this many lines is checkpoint-due
stale_active_days = 7     # an active session untouched this long is stale
task_stale_days = 14      # an unstarted task untouched this long is stale backlog
directive_file = ""       # optional: path to custom AGENT DIRECTIVE text

[vault.personal]
label = "Personal"
path = "~/Obsidian/Personal"
# match_owners = "myorg,my*"                  # git-remote owner globs that route here
# match_paths = "~/src/github.com/myorg/**"   # cwd globs that route here
```

Every vault field, the `which` routing algorithm, and the per-vault Agent-Index
gating are documented in the **[Config reference](docs/config.md)**. Env
overrides: `VAULTMEM_COLD_DAYS` beats `cold_days`, `VAULTMEM_BLOAT_LINES` beats
`bloat_lines`, `VAULTMEM_STALE_ACTIVE_DAYS` beats `stale_active_days` (default 7,
stale-active sessions), and `VAULTMEM_TASK_STALE_DAYS` beats `task_stale_days`
(default 14, stale backlog).

## Jev extension (optional)

`vaultmem jev` asks a remote evaluation model typed questions about vault
content: yes/no, one-of-N, and rubric scores. It is an extension, not part of
the script: `./vaultmem` opens no socket and gains no dependency, and all HTTP
lives in `ext/jev/` (which needs `curl` and `jq`). It is off until you set
`[ext.jev] enabled = true`, and a vault's content leaves the machine only when
that vault sets `jev = true`. Absent, disabled, or offline, every command
behaves as it does without it.

```bash
./install.sh --ext jev     # link ext/jev/ into ${XDG_DATA_HOME:-~/.local/share}/vaultmem/ext/
vaultmem jev config        # what core parsed: [ext.jev] keys + per-vault consent
```

Setup, the egress rules, set files, and exit codes:
**[docs/jev.md](docs/jev.md)**. Config keys: [docs/config.md](docs/config.md).

`vaultmem --rerank <query>` reorders content hits by a Jev relevance score; whether it earns `rerank = true` as your default is what [`jev bench`](docs/jev.md#bench) measures on your own notes.

## Agent skills

vaultmem bundles four agent skills in `skills/`, split by the **job the agent is
about to do** — because a skill only fires if its description matches that job:

- **`vault-recall`** — *check before you re-derive.* The reflex skill: before
  reconstructing a past decision, a root cause, an incident, or "why is it built
  this way," search the vault first (~60ms, ~700 tokens — cheaper than reading
  two files). Owns search, the Agent Index, graph traversal
  (`links`/`backlinks`/`neighbors`/`resolve`), and frugal note reads.
- **`session`** — the resume/park/skip picker. Reads `vaultmem sessions`,
  routes work to the right vault, and rolls durable insights up into Project
  notes and MOCs at stopping points.
- **`vault-capture`** — *something worth documenting happened.* Note placement,
  the Agent-Index update that makes a capture complete, the wikilink rules, and
  the `resolve`/`dangling` verification. Includes the repo-onboarding workflow
  (interview → pointer-based MOC + drift anchor) so future sessions route to
  where truth lives instead of re-deriving it.
- **`vault-curate`** — *what should I write next, and is the vault rotting?*
  `doctor`, `doctor --deep`, `dangling --by-target` (the most-wanted list),
  `frontier`, and `groom`.

> **Breaking rename in 0.3.0.** The former `obsidian-vault` and
> `remember-project` skills are gone; their content lives in `vault-recall`,
> `vault-capture`, and `vault-curate`. If you symlinked the old directories,
> re-run `./install.sh --skills <dir>` and delete the two stale links. The split
> exists so the recall reflex has a trigger of its own — buried inside a
> "reference or update your vaults" description, it only fired once the agent had
> already thought about the vault, which is backwards.

The skills reference `vaultmem` subcommands and [SCHEMA.md](SCHEMA.md) rather
than restating the contract, and CI lints that every subcommand a skill names
actually exists in the tool — so the skills stay version-locked to the binary
they document.

**Claude Code** — add the repo as a plugin marketplace, then enable the plugin;
the skills appear namespaced (e.g. `vaultmem:session`):

```
/plugin marketplace add jayantak/vaultmem
```

**Codex / others** — no marketplace, so symlink the skills into your harness's
skills directory. The installer automates it:

```bash
./install.sh --skills ~/.codex/skills   # symlinks skills/<name> into the target
```

> **The `session` skill assumes the SessionStart hook is wired** — it acts on the
> picker that `vaultmem sessions` prints at session start. Install the skill and
> the hook together; see [docs/hooks.md](docs/hooks.md). Skill install and hook
> install are one step, not two.

How `skills/` becomes an installable plugin (the `.claude-plugin/` manifests,
skill discovery, the skills↔CLI drift lint) is documented in
[docs/plugin.md](docs/plugin.md).

## Cross-project routing snippet

Any repo that wants its agents to consult the vault — not just this one — can
paste the block below into its own `CLAUDE.md`/`AGENTS.md`. It teaches the
reflex (check before you re-derive), the cost anchor (a miss is nearly free),
and the negative trigger (current code lives in the repo, never in memory):

```markdown
## Agent memory: the vault is the default

- **Reflex — check before you re-derive.** Before investigating a past
  decision, root cause, or incident, or explaining "why is it built this
  way," run `vaultmem <query>` first. It costs ~60ms and ~700 tokens —
  cheaper than reading two files — so a miss is nearly free and the default
  is to check, not to skip. Grepping the repo tells you *what* the code
  does; the vault tells you *why*, and the history the code can't show.
  Don't trust "I already sort of know this" for a past decision — that is
  how a stale or invented answer ships.
- **Current code or behavior? Read the repo, not the vault.** Never trust
  memory for live code — it goes stale the moment the code changes. `rg`
  and direct file reads are the source of truth for *what the code does
  right now*.
- **Prior decision, root cause, or project/people context? The vault.**
  `vaultmem <query>` to search, `vaultmem index` to see the shape, the
  `vault-recall` / `vault-capture` skills (if installed) to read or capture
  a note.
- Capture durable knowledge back into the vault at logical stopping
  points — decisions, root causes, and generalizable patterns — so the
  next session gets the ~60ms answer instead of re-deriving it.
```

This is intentionally generic (no vault id, no skill assumed installed) so it
drops into any repo's memory file as-is; adjust the skill name or add a
`vaultmem which`/`vaultmem vaults` pointer if the repo has a specific vault it
should route to.

## Design notes

- **Fail-quiet where it counts.** `status`/`sessions` never break a session
  start: an unmounted vault exits 0 silently.
- **Frugality caps.** Results are bounded (`-n`, default 20); the index is
  tiered (shape → section → dump) and rows are width-capped, so output stays a
  triage pointer instead of dumping whole notes into context.
- **Why bash.** The tool's value is that you can read it end to end and
  audit exactly what it does to your notes. A compiled rewrite trades
  that away for performance nobody needs at this scale. The one bash pain —
  config parsing — is handled by the restricted TOML subset, zero new deps.

## Versioning

0.x, following [Semantic Versioning](https://semver.org/spec/v2.0.0.html#spec-item-4):
a 0.MINOR bump may break the CLI surface, config schema, or vault schema; a
0.MINOR.PATCH bump will not. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).
