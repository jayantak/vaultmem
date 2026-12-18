# ROADMAP

Working notes for whoever picks this repo up next (human or agent). Keep it
current: tick items as they land, add what you find. Newest status first.

## Status (2026-12-18)

- `main` is green locally: shellcheck, shfmt, bash32-lint, subcommand-lint,
  `tests/vaultmem.bats`, `tests/jev.bats`.
- Bash 3.2 was **not** run locally (the cloud box could not download bash
  3.2.57). The macOS `bash32` CI job is the only real 3.2 check; watch it after
  every push, and run `./tests/bash32-lint.sh` before committing.
- Big pending design: [docs/design/facts-only.md](docs/design/facts-only.md)
  (replace Sessions/Projects/Tasks with distilled facts). It waits on Jay's
  answers to its § 8 open questions. Do not start phases 1+ without them; the
  bug fixes below are worth landing either way, since phase 0 keeps the
  current tiers alive through a deprecation release.
- Open PR #34 (skills: route synthesis to a general-purpose reader) is Jay's;
  left alone.
- The bug backlog below (B1–B28) is cleared, each fix with a bats regression
  test. GitHub Actions did not run on these pushes (account billing hold), so
  the macOS `test` and `bash32` jobs have not seen them yet: re-run CI once
  Actions works and fix anything bash 3.2 trips on.
- Commits are authored as Jay, with no Claude author or co-author trailer
  (Jay's rule). Some earlier Dec 2026 commits still carry Claude as author;
  rewriting them needs a force-push, which waits on Jay.

## How to check before a push

```bash
shellcheck vaultmem install.sh tests/subcommand-lint.sh tests/bash32-lint.sh ext/jev/vaultmem-jev
shfmt --diff vaultmem install.sh tests/subcommand-lint.sh tests/bash32-lint.sh ext/jev/vaultmem-jev
./tests/bash32-lint.sh && ./tests/subcommand-lint.sh
bats -j 8 tests/vaultmem.bats && bats -j 8 tests/jev.bats   # -j needs GNU parallel
```

## Done (Dec 2026)

- fix(jev): `prompt` hook with `VAULTMEM_VERBOSE=1` wrote `2>/dev/stderr`,
  which on Linux truncates the file behind fd 2; the child's message was lost.
- fix(status): `vaultmem status` exited 1 on a healthy vault with no groom
  nudge (trailing `&&`), breaking the SessionStart fail-quiet contract.
- fix: `rg --glob '!Templates/**'` is anchored to the **cwd**, not the path
  argument, so Templates/ leaked into search, backlinks, dangling and
  `doctor --deep` unless run from the vault root. New `_drop_templates` helper.
  Never use a relative `--glob` to exclude vault folders.

## Bug backlog (found by a sandbox bug hunt, Dec 2026)

Each was reproduced against `main` at 8f7ccb9. Tick when fixed (with a bats
regression test). Rough priority order.

### Selection, routing, config
- [x] B1. Hardcoded aliases `personal→jay`, `flosports→flo` (arg loop after
  parsing, and `cmd_path`). A vault really named `personal` (the starter
  config's own id) cannot be selected; `-v personal groom` acts on **every**
  vault. An unknown `-v` id silently falls back to all vaults; it should die.
- [x] B2. `init --vault <id>` scaffolds the default vault: the global flag
  loop eats `--vault`.
- [x] B3. Registry reads use `IFS=$'\t' read`, which collapses empty columns:
  `path = ""` makes `path x` print the label; empty `match_owners` shifts
  `match_paths` into it in `vaults`. `_which_confident` already uses `\037`.
- [x] B4. `_expand_path` only expands a leading `~`; docs/config.md promises
  `$VAR` expansion and comma-lists (`match_paths = "~/a/**,~/b/**"`) only get
  the first `~`.
- [x] B5. `_lint_config` accepts what docs/config.md says must hard-error:
  `"""` strings, text after a closing quote, keys before any section,
  unterminated headers, duplicate keys, non-integer values for integer keys
  (`limit`, `cold_days`, `bloat_lines`, `stale_active_days`,
  `task_stale_days`), `\"` escapes, `[defaults] vault` naming no vault.
- [x] B6. `which`: relative dir arg is not made absolute; owner matches should
  win across all vaults before path matches (docs/config.md), but rules are
  checked per vault in config order.
- [x] B7. `status`/`sessions`/`nudge` exit 1 when `rg` is missing (the rg
  check runs before dispatch). `sessions` with no config / unmounted vault
  prints the picker instead of nothing.
- [x] B8. The `sessions = "…"` config key is parsed but every lifecycle
  command hard-codes `Sessions/`.

### Graph and search
- [x] B9. Whole-vault `dangling` never prints the source note: `_resolve_path`
  reads into an undeclared `f`, clobbering the caller's loop variable.
- [x] B10. `backlinks` builds its regex from the raw note name (parentheses,
  `+` etc. break it); misses inline `aliases: [A, B]` and `[[X\|alias]]`.
- [x] B11. `_resolve_path`: `find -iname "$base.md" | head -1` ignores the
  folder part of `[[A/Note]]` and treats `[`, `*`, `?` in names as globs.
- [x] B12. `--format json`: control characters are not escaped, and a `:` in
  a file path breaks the file/line split.
- [x] B13. Curated (Agent Index) filter uses `grep -i` (BRE) while content
  search uses rg, so `'AD-4[0-9]{2}'` drops index rows; the curated block
  ignores `-v`; with one MOC file rg omits the filename prefix.
- [x] B14. `frontier`: a trailing `/` on a vault path zeroes inbound counts;
  double spaces in file names are squeezed.
- [x] B15. `cat --section` stops at a `#` line inside a fenced code block.
- [x] B16. `index` row cap cuts UTF-8 mid-character under mawk.
- [x] B17. `-n abc` is not validated; an invalid regex silently returns no
  matches; `vaultmem -- index` still runs the subcommand.

### Lifecycle
- [x] B18. `task --promote --apply` resolves `project:` with `_resolve_path`,
  so it can append the `## Sessions` row to a session note or another vault;
  it rejects glyph-named Projects. `project <name>` shares the root cause.
- [x] B19. `--promote --apply` does not check the task's status (re-promotes
  `active`/`done` tasks, overwriting `session:`).
- [x] B20. `_first_glob "$v/Projects/"*" $proj.md"` matches `🟢 Big Proj.md`
  for `Proj` (groom, doctor, INDEX-DRIFT).
- [x] B21. `groom --dry-run` says a done project is NOT archived because its
  done session has not moved yet; the real run archives it.
- [x] B22. `_flip_project_status` edits lines outside `## Sessions` and the
  first status-like token rather than the row's trailing one.
- [x] B23. Capitalized statuses (`Done`, `Active`, `Next`) vanish from
  `sessions`/`next`/`groom` while `doctor` lowercases and reports clean.
- [x] B24. CRLF notes: frontmatter fence `---\r` never matches, so every
  field reads empty.
- [x] B25. A `# comment` line inside frontmatter is read as the H1
  (`_h1_glyph`, task titles).
- [x] B26. `init`'s `Templates/Session _index.md` fails `doctor` (NOALIAS,
  EMPTY-BOOKMARK).
- [x] B27. `nudge` is gated on `Home.md`, which docs/config.md does not list.
- [x] B28. SCHEMA § Promotion lists the write order differently from the code
  and usage text.

## Next steps after the backlog

- Decide the facts-only design (docs/design/facts-only.md § 8) with Jay.
- A release: release-please PR #11 tracks the next version; merging it
  publishes, so that is Jay's call.
