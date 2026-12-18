# Config reference

The **registry** — the list of vaults vaultmem knows about, where they live, and
how it routes between them. This is the *registry* contract; the per-vault
*content* contract (frontmatter, layout, Agent-Index grammar) lives in
[SCHEMA.md](../SCHEMA.md). One file tells vaultmem which vaults exist; the other
tells it what a compliant vault looks like inside.

## Location

```
${XDG_CONFIG_HOME:-~/.config}/vaultmem/config.toml
```

Override the path with `VAULTMEM_CONFIG=<path>` (used for scripting and test
isolation). Scaffold a starter file with `vaultmem init --config`.

## Format: a restricted subset of TOML

The config is parsed by a small awk function, **not** a full TOML library, so it
accepts only a deliberately narrow subset. The restriction is enforced:
`vaultmem doctor` runs a config lint that **hard-errors** on anything outside the
subset, and the Agent-Index surfaces lint the config before reading it — so a
malformed or ambiguous config **fails loudly** instead of silently mis-routing.
That loudness is the point: `groom` moves files between folders, so a config that
quietly parses wrong is the failure mode to design against.

**Accepted:**

- **Headers** — `[defaults]`, `[vault.<id>]`, and `[ext.<name>]` only, where
  `<id>` is the short name you refer to the vault by (`vaultmem -v <id> …`,
  `vaultmem path <id>`) and `<name>` is an extension (see `[ext.<name>]` below).
- **Values** — one of:
  - a **quoted string**: `key = "value"` (always quote strings);
  - a bare **boolean**: `key = true` / `key = false`;
  - a bare **integer**: `key = 123`;
  - a bare **comma list** for the routing keys: `key = "a,b*,c"` (a quoted string
    the tool splits on commas).
- **Comments** — `#` to end of line.

**Rejected — every one of these hard-errors under `doctor`:**

- arrays — `key = ["a", "b"]`
- inline tables — `key = { a = 1 }`
- array-of-tables headers — `[[vault]]`
- nested tables — `[vault.foo.bar]`, `[ext.jev.sub]`; a bare `[ext]` too
- multiline strings — `"""…"""`, and any text after a closing quote
  (`label = "a" junk`)
- escapes inside strings — `"a\"b"` (the parser has no escape handling)
- a `key = value` line before any `[section]` header
- a header with no closing `]`, or with text after it (`[vault.a] junk`)
- the same key twice in one section
- a non-integer value for an integer key (`limit`, `cold_days`, `bloat_lines`,
  `stale_active_days`, `task_stale_days`): `limit = "20"` and `cold_days = true`
  both error
- a `[vault.<id>]` with no `path`, or `path = ""` (such a vault is ignored)
- a `[defaults] vault` that names no `[vault.<id>]` in the file
- unknown keys in `[defaults]` or `[vault.<id>]`
- unquoted string values
- a `[vault.<id>]` `jev` that is not a bare `true` / `false` (`jev = "true"`
  and `jev = 1` both error: egress consent is never inferred from a fuzzy value)
- a `[vault.<id>]` `description` that is not a quoted string (`description = true`,
  `description = 42`, and a bare token all error)

Keep it to `[section]` headers, `key = "string" | true | 123`, comma lists, and
`#` comments. Nothing else.

## `[defaults]`

Applies across all vaults.

| Key              | Type    | Default        | Meaning |
|------------------|---------|----------------|---------|
| `vault`          | string  | first vault    | Fallback vault id when routing finds no signal (see `which`). |
| `limit`          | integer | `20`           | Default result cap for search (overridable per-invocation with `-n`). |
| `cold_days`      | integer | `21`           | A `parked` session untouched this many days is flagged cold by `groom`. |
| `bloat_lines`    | integer | `150`          | An `active`/`parked` session's `_index.md` over this many lines is flagged checkpoint-due by `groom`. |
| `stale_active_days` | integer | `7`         | An `active` session untouched this many days is flagged stale-active by `groom`. |
| `task_stale_days` | integer | `14`          | A `next`/`backlog` task untouched this many days is flagged stale backlog by `groom`. |
| `directive_file` | string  | *(none)*       | Path to a plain-text file whose contents replace the built-in AGENT DIRECTIVE line printed by `sessions`. |

Environment overrides: `VAULTMEM_COLD_DAYS` beats `cold_days`, `VAULTMEM_BLOAT_LINES`
beats `bloat_lines`, `VAULTMEM_STALE_ACTIVE_DAYS` beats `stale_active_days`, and
`VAULTMEM_TASK_STALE_DAYS` beats `task_stale_days`. If `vault` is unset, the first
vault declared in the file is used as the fallback.

`groom` also flags **stale-active** sessions — `status: active` untouched past
`stale_active_days` — as a parallel triage report next to cold-parked, and
**stale backlog** tasks untouched past `task_stale_days`.

## `[vault.<id>]`

One block per vault. Only `path` is required.

| Key            | Required | Default      | Meaning |
|----------------|----------|--------------|---------|
| `path`         | **yes**  | —            | Vault root on disk. `~` and `$VAR` are expanded. |
| `label`        | no       | the id       | Display name shown in pickers, the index summary, and nudges. |
| `sessions`     | no       | `Sessions`   | Session-tier root folder, relative to `path`. |
| `home`         | no       | `Home.md`    | The Agent-Index note. **Its presence gates the index surfaces** — see below. |
| `mocs`         | no       | `MOCs`       | Maps-of-Content folder, relative to `path`. |
| `match_owners` | no       | *(none)*     | Comma list of git-remote **owner** globs that route a repo to this vault. |
| `match_paths`  | no       | *(none)*     | Comma list of **directory** globs that route a path to this vault. |
| `jev`          | no       | `false`      | Bare boolean. Egress consent for the optional `jev` extension: only a vault with `jev = true` may have its content sent to the remote model. See [jev.md](jev.md). |
| `description`  | no       | *(empty)*    | Quoted string, one line. What belongs in this vault, in prose (`"Personal: dotfiles, homelab, side projects; never work"`). Core only parses and lints it; `vaultmem jev route` uses it, with `label`, as the routing criteria for a capture with no repo context. |

`path`, `directive_file`, and `match_paths` all undergo `~`/`$VAR` expansion, so
`path = "~/Obsidian/Personal"` and `match_paths = "~/src/github.com/myorg/**"`
resolve against the running user's home.

## `[ext.<name>]`

One block per extension. Core ships none; the optional `jev` extension reads
`[ext.jev]`. An extension owns its key names, so core's lint checks these
blocks for **shape only**: every value must still be a quoted string, a bare
boolean, or a bare integer, and arrays, inline tables, and unquoted strings
hard-error as they do anywhere else. An unknown key inside `[ext.jev]` is not
a core error; `vaultmem jev doctor` validates the names.

An `[ext.<name>]` block never registers a vault and never affects routing.

```toml
[ext.jev]
enabled = true            # default false; the master switch

[vault.personal]
path = "~/Obsidian/Personal"
jev = true              # default false; egress consent, per vault
```

`vaultmem jev config` prints what core parsed, with defaults filled in, as
`ext.jev.<key>=<value>` lines followed by one `vault.<id>.jev=true|false`
line per vault, then a `vault.<id>.label=` and a `vault.<id>.description=` line
per vault (label defaults to the id, description to empty). Only vaults with a
`path` appear. Core answers it with or without the extension installed, and
with or without a config file, so it is also the quickest way to check what the
extension will see. The `[ext.jev]` keys and their defaults are documented in
[jev.md](jev.md).

## `which` routing

`vaultmem which [dir]` guesses which vault a directory belongs to and prints its
id on stdout. A relative `dir` is made absolute first. The algorithm makes two
passes over the vaults, each **in config order**, and returns the first match:

1. If `dir` is a git repo, take its `origin` remote owner (the `github.com/<owner>`
   segment). The first vault whose `match_owners` glob matches that owner wins,
   even if an earlier vault's `match_paths` would also match `dir`.
2. Otherwise, or if no owner matched, the first vault whose `match_paths` glob
   matches `dir` wins.
3. No match → the `[defaults].vault` fallback, with a `low-confidence guess`
   note on **stderr** (stdout still carries a usable id, so scripts keep working).

A single-vault config never exercises routing — everything resolves to that one
vault. Add `match_owners` / `match_paths` only when you keep more than one vault
and want work in different repos to route automatically.

## Per-vault Agent-Index gating

The Agent-Index surfaces — `status`, `index`, `doctor`, `mocs`, and curated
search — read the vault's `home` note (default `Home.md`) with its
`AGENT-INDEX:START` / `:END` markers. A vault gets these surfaces **only when its
`home` note exists**; a vault without one silently skips them (the same
fail-quiet contract the SessionStart hook relies on — see [hooks.md](hooks.md)).

This means a lightweight vault can carry sessions and MOCs without a curated
index: leave `Home.md` out and the session/MOC/graph subcommands still work,
while the index-specific surfaces simply have nothing to show. Run
`vaultmem init` to scaffold a compliant `Home.md` (and the rest of the layout)
when you're ready to curate one.

## Example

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

[vault.work]
label = "Work"
path = "~/Obsidian/Work"
sessions = "Sessions"                       # optional, default "Sessions"
home = "Home.md"                            # optional, default; gates index/doctor/status
mocs = "MOCs"                               # optional, default "MOCs"
match_owners = "myorg,my*"                  # git-remote owner globs that route here
match_paths = "~/src/github.com/myorg/**"   # cwd globs that route here
```

With no config file at all, the legacy `OBS_FLO` / `OBS_JAY` environment
variables synthesize a two-vault registry (kept for backward compatibility;
prefer the config file).

## See also

- [SCHEMA.md](../SCHEMA.md) — the vault *content* contract: frontmatter fields,
  folder layout, status vocabulary, and the Agent-Index row grammar. `config.md`
  says which vaults exist; SCHEMA.md says what a compliant one looks like inside.
- [hooks.md](hooks.md) — wiring `status` / `sessions` into your agent's
  SessionStart, and pointing `directive_file` at custom picker text.
