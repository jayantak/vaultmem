# Changelog

All notable changes to this project are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project is 0.x — see [Semantic Versioning §4](https://semver.org/spec/v2.0.0.html#spec-item-4)
for what that implies about stability: the CLI surface and config schema can
still change between 0.MINOR releases.

## [0.3.0](https://github.com/jayantak/vaultmem/compare/v0.2.0...v0.3.0) (2026-12-18)


### ⚠ BREAKING CHANGES

* every `judge` surface is renamed to `jev`. The old names are accepted until the next breaking release, each printing one deprecation line to stderr naming its replacement; hook paths leave stdout untouched, and `doctor` reports a deprecated config key as a WARN without moving its exit code.
* **search:** a multi-word query is ANDed rather than matched as one adjacent phrase. Quote the phrase to restore the old behavior.
* the bundled skills go from three to four. `obsidian-vault` and `remember-project` are removed; `vault-recall`, `vault-capture`, and `vault-curate` join the unchanged `session`. Plugin users pick up the new names on the next marketplace update; symlink users should re-run `./install.sh --skills <dir>` and delete the two dangling links. No CLI or config change.

### Features

* **cat:** token-frugal sectioned note read + did-you-mean on misses (R9) ([#13](https://github.com/jayantak/vaultmem/issues/13)) ([70a7eb2](https://github.com/jayantak/vaultmem/commit/70a7eb25058566a8a5b95ae9ef06db0decec996a))
* **config:** task_stale_days and stale_active_days config keys ([750dde6](https://github.com/jayantak/vaultmem/commit/750dde6d3c495e92d84e42fee3f5ef1fba1361af))
* **doctor:** --judge prints informational DRIFT rows via the index-drift judge (Phase 5, core) ([ae38cdc](https://github.com/jayantak/vaultmem/commit/ae38cdc0e93b0953cbca8bced42598a956bb96a6))
* **doctor:** add a vault-growth watch line (R6) ([#12](https://github.com/jayantak/vaultmem/issues/12)) ([655d8b9](https://github.com/jayantak/vaultmem/commit/655d8b94a4490058bf5b73272359b6e3496c6826))
* **judge:** --caller consent for non-vault callers and --questions override ([#27](https://github.com/jayantak/vaultmem/issues/27)) ([27e8159](https://github.com/jayantak/vaultmem/commit/27e81599515eae269e306c92713b5935332efb8b))
* **judge:** add the judge extension core shim and extension (Phase 1) ([#24](https://github.com/jayantak/vaultmem/issues/24)) ([ac4cc87](https://github.com/jayantak/vaultmem/commit/ac4cc874015d944877db130594ad4192704db97a))
* **judge:** groom --judge triage, feedback, and calibration (Phase 2) ([#25](https://github.com/jayantak/vaultmem/issues/25)) ([4a2852c](https://github.com/jayantak/vaultmem/commit/4a2852cb293b888d17b2c8ba24d04a5339d48cb2))
* **judge:** index-drift judge and the prompt hook gate (Phase 5, extension side) ([79e1693](https://github.com/jayantak/vaultmem/commit/79e16930ec3adc6536e3d15629beb1e3f0f8910a))
* **judge:** nudge --judge, route, dupes, and the vault description key (Phase 3) ([#26](https://github.com/jayantak/vaultmem/issues/26)) ([f3db4aa](https://github.com/jayantak/vaultmem/commit/f3db4aaf709758307749263d180fa41f9eeff4b7))
* **judge:** rerank primitive and bench (Phase 4, extension side) ([23e5542](https://github.com/jayantak/vaultmem/commit/23e55429022ba935aaea43ebfea052610abd0db0))
* rename judge to jev and name features by effect ([#29](https://github.com/jayantak/vaultmem/issues/29)) ([453146d](https://github.com/jayantak/vaultmem/commit/453146d523e3982bb259f5564745db927811cb68))
* **search:** --rerank, --no-rerank, and --min-score via the judge extension (Phase 4, core) ([af291f2](https://github.com/jayantak/vaultmem/commit/af291f2d292ae60cbb1bd874f76c66bf3c44c588))
* **search:** add --exclude for note-body exclusion (R10) ([#16](https://github.com/jayantak/vaultmem/issues/16)) ([00c301d](https://github.com/jayantak/vaultmem/commit/00c301d1711cb49543fc0d7cab4f138f4e1aecf5))
* **search:** add --format cli|json|files for machine-readable output (R2) ([#14](https://github.com/jayantak/vaultmem/issues/14)) ([0929165](https://github.com/jayantak/vaultmem/commit/09291657bbcf48b2fbf79f7611813b3de3bb51a9))
* **search:** AND multi-word queries at file level, quote for phrase ([1910e60](https://github.com/jayantak/vaultmem/commit/1910e60ffd9da5e5c2c7fe991eaa4990515a8f7a))
* split the skills by agent job, giving the recall reflex its own trigger ([#21](https://github.com/jayantak/vaultmem/issues/21)) ([ef729e3](https://github.com/jayantak/vaultmem/commit/ef729e33e649adae8bc6ea771900c333e16d224b))
* **task,worktrees:** add --promote --apply and a worktree index query ([9aa5028](https://github.com/jayantak/vaultmem/commit/9aa50283bfac257458dba1acdeeafdad6ea9e7e7))
* **tasks:** add the backlog tier — planned work before a session ([7078e87](https://github.com/jayantak/vaultmem/commit/7078e87223c2926c0b33499eccc6b8c1f9076fc9))


### Bug Fixes

* **cli:** reject a bad -n, name an invalid search regex, and search the words after -- ([d145f97](https://github.com/jayantak/vaultmem/commit/d145f970a046da69d0e814e6479ffd01e7755b96))
* **config:** expand ~ and $VAR in every comma-list item; which checks owners across all vaults before paths ([491ef03](https://github.com/jayantak/vaultmem/commit/491ef03edd33669ad58e74ced354a0631422bf95))
* **config:** stop empty registry columns shifting, and lint what the docs reject ([4d600c1](https://github.com/jayantak/vaultmem/commit/4d600c198562d224d0a8cb8c07eaaaba5a304330))
* **frontier:** drop a trailing slash from vault paths and keep double spaces in note names ([9304ad8](https://github.com/jayantak/vaultmem/commit/9304ad802837442dafbb5c093d711c8062d7edb1))
* **frontier:** resolve links via a per-invocation cache, not per link ([#8](https://github.com/jayantak/vaultmem/issues/8)) ([0755b91](https://github.com/jayantak/vaultmem/commit/0755b91f98b6205d1c1dceae70e0d46fa2e8f4a9))
* **graph:** backlinks match names literally, read inline aliases, and accept the table-escaped [[X\|alias]] ([91fcb8f](https://github.com/jayantak/vaultmem/commit/91fcb8f6caffacd03805fefe211b93a130b91235))
* **groom:** --dry-run previews a done project whose last session the same run archives ([f53f604](https://github.com/jayantak/vaultmem/commit/f53f6045a1a2a512776301ed2f91efe100d67349))
* **groom:** flip only the ## Sessions row's last status token, and match [[thread|alias]] rows ([a477581](https://github.com/jayantak/vaultmem/commit/a47758196a7bc0e8f305cd67d4cec9c22a0f0c38))
* **hooks:** status/sessions/nudge/verify stay silent without rg or a mounted vault; nudge no longer needs Home.md ([08a8d23](https://github.com/jayantak/vaultmem/commit/08a8d23bc691edcec714064924060db1e219133e))
* **index:** cap rows by character, not byte, so mawk never splits a UTF-8 character ([3466b0c](https://github.com/jayantak/vaultmem/commit/3466b0cc38b0efb8146761bdc33adaf23ad8d31d))
* **init:** session template carries aliases and the Bookmark spine so new sessions pass doctor ([b69c2cd](https://github.com/jayantak/vaultmem/commit/b69c2cde654568b3ee731569859e5d61beda861a))
* **jev:** keep the prompt hook's verbose stderr intact on Linux ([8f0b8b0](https://github.com/jayantak/vaultmem/commit/8f0b8b0f957bce04b2f22a245810cf039f892ebb))
* let a vault named personal be selected; reject unknown -v ids ([1045e85](https://github.com/jayantak/vaultmem/commit/1045e85473636c413b45f5cb1b6a560a6d3e338a))
* **lifecycle:** honor each vault's sessions folder instead of hard-coding Sessions/ ([8e59e69](https://github.com/jayantak/vaultmem/commit/8e59e69bf969862f1f009b75183ffba334bc1c00))
* match glyph-named notes exactly instead of with a wildcard glob ([cace005](https://github.com/jayantak/vaultmem/commit/cace005fbfbfb7f5fb86bed45cb16bdd9ce44357))
* read frontmatter in CRLF notes ([9cec63d](https://github.com/jayantak/vaultmem/commit/9cec63d1f4699643c88dec3363efacf40113bc8e))
* read status: case-insensitively across sessions, next, groom, and project ([ccd6a06](https://github.com/jayantak/vaultmem/commit/ccd6a060212ec34ce4dffcc328ba8a6b8301ded4))
* **read:** skip code fences when finding headings, and frontmatter comments when finding the H1 ([09453a5](https://github.com/jayantak/vaultmem/commit/09453a5add6776042243e772a99605084cb099f2))
* **resolve:** respect [[Folder/Note]], literal glob chars, and stable picks ([f90bd1c](https://github.com/jayantak/vaultmem/commit/f90bd1c6f8d407c676be258c6f87f647cb0e9d1a))
* **search:** --format json escapes every control character and no longer splits paths on ':' ([fa9eac8](https://github.com/jayantak/vaultmem/commit/fa9eac8d894be08c40c19bb54323816322002e21))
* **search:** curated rows follow -v, filter with rg's regex dialect, and keep the MOC: prefix for a lone MOC ([fe645b7](https://github.com/jayantak/vaultmem/commit/fe645b79a1f8afbe824b4baaba85ed98525b7247))
* **search:** rank content hits by match count so results are stable ([#31](https://github.com/jayantak/vaultmem/issues/31)) ([a0ee6c7](https://github.com/jayantak/vaultmem/commit/a0ee6c731cb0277d9797f31ae2cbfcc9ee7a05a1))
* skip Templates/ in search, backlinks, dangling, and doctor --deep from any cwd ([2fc19f7](https://github.com/jayantak/vaultmem/commit/2fc19f76460cfb0bf4941f1034d0382950df769a))
* **status:** exit 0 on a healthy vault with nothing to groom ([76a1dc4](https://github.com/jayantak/vaultmem/commit/76a1dc49ce0ce260815d85d668c0db1e91a0dad6))
* stop the flag parser hanging on a trailing flag and eating query tokens ([35bd185](https://github.com/jayantak/vaultmem/commit/35bd1852a4462c7265aa1ac61670b9578316452c)), closes [#4](https://github.com/jayantak/vaultmem/issues/4)
* **task:** promote only backlog/next tasks into this vault's Projects/; project &lt;name&gt; skips aliases ([bf52971](https://github.com/jayantak/vaultmem/commit/bf5297145d3c9c20878721caa11c4e1e05ef8651))
* **tests:** remove conflict markers left in vaultmem.bats by the R2 squash-merge ([#15](https://github.com/jayantak/vaultmem/issues/15)) ([40f7fae](https://github.com/jayantak/vaultmem/commit/40f7fae8475fdbc8fa59d4555c7424aec2a4cc1b))


### Performance Improvements

* **skills:** cut always-on context in the three vault-* descriptions ([#22](https://github.com/jayantak/vaultmem/issues/22)) ([6063466](https://github.com/jayantak/vaultmem/commit/606346614da409950d0dfe270f48e1245a6383e2))


### Reverts

* **judge:** drop --caller consent and --questions override ([#28](https://github.com/jayantak/vaultmem/issues/28)) ([dae4c2a](https://github.com/jayantak/vaultmem/commit/dae4c2a131b5baefaa499766c35365c30b5c09a1))

## [0.3.0] - 2026-07-24

### Changed
- **BREAKING (skills):** the bundled skills are restructured from three into
  four, split by the **agent job** rather than by artifact type. `obsidian-vault`
  and `remember-project` are removed; `vault-recall`, `vault-capture`, and
  `vault-curate` join the unchanged `session`. Plugin users get the new names on
  the next marketplace update; symlink users should re-run
  `./install.sh --skills <dir>` and delete the two dangling links. No CLI or
  config change. See [docs/plugin.md § The 0.3.0 rename](docs/plugin.md).

### Added
- `vault-recall` — the recall reflex gets a skill and a trigger of its own:
  "before re-deriving a past decision, root cause, incident, or why-is-it-built-
  this-way, check here first (~60ms, ~700 tokens)". It was previously clause
  `(1b)` inside `obsidian-vault`'s "reference or update your vaults" framing, so
  it only fired once the agent had already thought about the vault. Owns search,
  the Agent Index, graph traversal, and frugal reads.
- `vault-capture` — the write side: note placement, the Agent-Index update as
  definition-of-done, Linking Rules, frontmatter, and the `resolve`/`dangling`
  verification that catches the fabricated-note failure mode. Absorbs
  `remember-project` as § Workflow D: Repo onboarding, drift anchor and both
  `references/` files intact.
- `vault-curate` — new job nothing taught before: what to write next and whether
  the vault is rotting. `doctor`, `doctor --deep`, `dangling --by-target`,
  `frontier`, `groom`.

## [0.2.0] - 2026-07-23

### Added
- `doctor` now lints vault schema alongside Agent-Index drift, with six new
  classes: `NOALIAS`, `GLYPH-DESYNC`, `GLYPHED-FOLDER`, `NO-UPDATED`,
  `MISSING-FM`, `EMPTY-BOOKMARK`. See [SCHEMA.md](SCHEMA.md).
- `doctor --deep` — vault-wide reachability scan reporting `ORPHAN` (no
  inbound wikilinks) and `UNINDEXED` (absent from the Agent Index and every
  MOC). Kept behind a flag so base `doctor` stays fast.
- `INDEX-DRIFT` lint: a Project's `## Sessions` row whose status token
  disagrees with the session's own frontmatter.
- `verify <file>` — single-file lint (dangling wikilinks + schema lints) for
  a `PostToolUse` Write|Edit hook. Fail-quiet outside a vault.
- `nudge` — fail-quiet `Stop`-hook check for vault edits made without
  touching the session note.
- `bookmark <thread>` — print only `## Bookmark` + `## Pinned` from a
  session, the resumable state, without reading the whole file.
- `frontier` — rank notes by `(outbound - inbound) * exp(-days/30)` to
  surface where the knowledge graph is actively growing.
- `dangling --by-target` — aggregate broken links by target with counts,
  ranking the most-wanted missing notes.
- `groom --dry-run` — preview archives and index flips without writing.
- `groom` flags active/parked sessions past `bloat_lines` (default 150,
  configurable) as checkpoint-due.
- `groom` archives `done` Projects and reports stale-active sessions.
- Hook recipes for `PostToolUse`, `Stop`, and `PostCompact` in
  [docs/hooks.md](docs/hooks.md); paste-able agent routing block in the README.

### Changed
- `doctor` exit codes are now distinct and composable: `0` clean, `1` config
  errors, `2` drift/lint findings, `3` both. It previously exited `0` even
  while reporting drift.
- `dangling` is documented in `vaultmem -h` (it was dispatched but absent
  from the usage block).

## [0.1.0] - 2026-07-14
### Added
- Initial public release: search/index over an Obsidian vault, wikilink
  graph commands (`resolve`/`links`/`backlinks`/`neighbors`/`dangling`), the
  Projects→Sessions lifecycle tier, `doctor`/`groom` hygiene, three Claude
  Code agent skills (`obsidian-vault`, `session`, `remember-project`), and a
  Claude Code plugin marketplace manifest.
