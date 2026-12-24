# CLAUDE.md — stakk

## Project Overview

**stakk** is a Rust CLI tool that bridges Jujutsu (`jj`) bookmarks to GitHub or Forgejo stacked pull requests.
It complements jj by turning local bookmark state into coherent PRs with correct stacking order.

## Current Status

All core features are complete: stack detection, three-phase submission, interactive TUI selection,
fully explicit non-interactive selection via `--keep`/`--new*`, offline `stakk graph`
(pretty graph + versioned JSON in sparse and full projections),
six stack-placement modes, native GitHub stacked-PR registration (`--native-stacks`), stack comment templating,
layered config (CLI > env > repo/user TOML), bundled documentation via `stakk docs`, and comprehensive error handling.

The CLI surface: `stakk` and `stakk submit` both open the TUI,
every PR boundary of a non-interactive submission is named with a selection flag, and there is no positional bookmark,
no `--keep-all`, no `--draft`, and no `stakk auth`.
Which parts of that surface are semver-guarded is stated in [`docs/stability.md`](docs/stability.md)
(`stakk docs stability`); the README keeps a one-paragraph summary that links to it.
That document declares its own *wording* unstable, like every doc topic, while what it describes is the contract —
say so explicitly if you reword it, because the self-reference is the whole reason the note is there.

Versions are managed by release-plz from conventional-commit messages.
Never edit `CHANGELOG.md` or the `version` field by hand, and do not pin a version number here — release-plz owns it.
Breaking changes deferred to the next major are marked `NEXT-MAJOR:` where they apply;
`grep -rn NEXT-MAJOR` before cutting one, and add a marker rather than a separate list when deferring another.

## Testing

- **Unit/integration tests**: `cargo nextest run --all-targets`.
- **Final pre-commit check**: `mise run ci` — run this after implementing plans and before committing.
- **Per-target CI**: `ci` is `fmt:check`, `md:check`, `deps:check` and `ci:target` (clippy, tests, debug build).
  GitHub CI runs all of `ci` on x86_64 Linux and only `ci:target` on the other release targets,
  in the `ci-target` matrix in [`ci.yml`](.github/workflows/ci.yml), on the same runners `dist` builds them on.
  The matrix mirrors `targets` in `dist-workspace.toml`: change one, change the other.
  Keep `ci:target`'s tasks plain commands — on Windows mise runs them through `cmd`, not `sh`.
  That job installs only the tools in its `install_args` and sets `MISE_TASK_RUN_AUTO_INSTALL=false`,
  because the cargo-backend tools without a prebuilt binary compile from source on each job;
  a tool `ci:target` starts using goes into `install_args` too.
  It also sets `NEXTEST_PROFILE=ci`, the default test set with `fail-fast = false`,
  so one run reports every test that fails on a platform.
- **Line endings are LF everywhere**: `.gitattributes` sets `* text=auto eol=lf`.
  Git for Windows checks text out as CRLF by default, and the Windows release is built from such a checkout,
  so without it `include_str!`ed payload — the default stack-comment template, `docs/` — ships with CRLF
  (v3.0.4's Windows binary posted stack comments with `\r\n` line endings).
- **`mise install` works on every release target.**
  A tool with no build for some platform carries an `os` list in `mise.toml`
  (asciinema: `unix`),
  and a tool whose default registry entry is missing a platform its releases cover uses the `github:` backend instead
  (`github:mitsuhiko/insta`).
  Check a new or bumped tool with `mise lock --platform linux-x64,linux-arm64,macos-x64,macos-arm64,windows-x64` in a
  scratch copy of `mise.toml`: a platform missing from a tool's entries in the resulting `mise.lock` is one it cannot
  install on.
- **End-to-end suite** (`tests/e2e/`, nextest binary `e2e`):
  black-box runs of the `stakk` binary against real jj and a real forge — a throwaway Forgejo container —
  covering forge-agnostic submission (`--keep`/`--new*`, stack comments and body fences, placement migration,
  content sync, dry run, `--native-stacks auto`), forge detection
  (the harness names no forge, so every default run reaches the instance through the network probe;
  `STAKK_HOSTS` and `STAKK_FORGE` each get a scenario that proves they skip it) and `stakk graph` on real jj output
  (schema, sparse-subset, stack order).
  Not covered: the TUI, failure and rollback paths, anything GitHub-specific.
  - Needs podman or docker; not part of `mise run ci`.
    `mise run e2e` starts the instance if needed and runs the suite; `mise run e2e -- -E 'test(/s01/)'` runs one;
    `eval "$(scripts/e2e-forgejo.py env)"` then `cargo nextest run --profile e2e` iterates without the script;
    `mise run e2e:down` discards the instance.
    `.config/nextest.toml` keeps the default and `ci` profiles from running the `e2e` binary
    and the `e2e` profile from running anything else.
  - The crate imports nothing from `src/`:
    its Forgejo client and serde structs are an independent second implementation,
    so the assertions cannot share a bug with the forge under test.
  - Every `stakk` run gets `STAKK_CONFIG` pointing at a harness-written file containing `inherit = false` —
    the only way to keep the developer's user config out, since `--config` alone still merges it —
    and an environment scrubbed of `STAKK_*`, `GH_*`,
    `GITHUB_*` and `FORGEJO_TOKEN` before the harness's own go in. jj gets a harness-written `JJ_CONFIG`
    and `GIT_TERMINAL_PROMPT=0`; `HOME` is untouched.
  - After the first push into a fresh repository Forgejo keeps reporting it `empty` for a while,
    so `JjRepo::new` polls `GET /repos/{o}/{r}` until `empty == false` (60 s timeout) before returning.
    Later pushes of new branches are visible immediately.

## Nix packaging

`flake.nix` (outputs) and `nix/package.nix` (the derivation) package stakk for nix.
One input, `nixpkgs` — no flake-utils, crane or rust-overlay,
because a single-crate build gains nothing from them and every input is another lock entry to keep current.

- **CI is the only verification.**
  The `nix` job in [`ci.yml`](.github/workflows/ci.yml) is the feedback loop: `nix flake check -L`, a build,
  and a run of the binary.
  The job passes `--no-update-lock-file`, so a missing or stale `flake.lock` fails instead of being locked for the run —
  CI must not prove a lock the repository does not have.
  Renovate keeps the committed lock current, and a *new* input needs its lock generated and committed with it.
- **The nix job is the slow one** — around five minutes, against one for `ci` and `e2e`,
  because `buildRustPackage` compiles the dependencies and stakk in a single derivation keyed on the source,
  so every `src/` change is a full rebuild with no equivalent of `Swatinem/rust-cache`'s incremental target directory.
  `cache-nix-action` caches the store,
  which removes the nixpkgs fetch and makes a change that does not touch the derivation a complete hit,
  but it cannot shorten the compile.
  Splitting dependencies into their own derivation (crane) is what would,
  at the cost of an input and a second way to build the same crate.
- **The version comes from `Cargo.toml`** (`lib.importTOML`) because release-plz owns it.
  Never write a version into the derivation.
- **`cargoLock.lockFile`, not `cargoHash`.**
  Renovate runs lock file maintenance on `Cargo.lock`;
  a fixed-output hash would need re-pinning by hand on every one of those pull requests.
- **The `lib.fileset` source set is load-bearing.**
  `build.rs` reads `docs/`, and the unit tests read `src/**/snapshots`,
  `src/markdown/unwrap/test_corpus` and `docs/` back through `CARGO_MANIFEST_DIR` —
  a file left out of the set fails in the check phase, not at compile time.
- **`cargoTestFlags = [ "--bins" ]`** keeps `tests/e2e` out of the check phase: it needs a Forgejo container,
  which a nix build cannot reach.
  `.config/` is still in the source set
  so a check phase moved to nextest would inherit the same exclusion from `.config/nextest.toml` rather than reaching
  for an instance that is not there.
- **The check phase needs `SSL_CERT_FILE`.** reqwest resolves its TLS verifier when the client is built,
  and rustls-platform-verifier rejects an empty root store —
  so in a sandbox with no system trust store the two `forge::forgejo::transport` tests
  that build a client fail with `No CA certificates were loaded from the system`.
  `preCheck` points `SSL_CERT_FILE` at `cacert`, which rustls-native-certs reads.
  Skipping those two tests instead would drop the only check that the shipped TLS setup builds a client,
  which is the whole reason they exist.
- **The derivation needs `aws-lc` and `pkg-config`.** nixpkgs' cargo setup hook exports `AWS_LC_SYS_USE_SYSTEM=1`
  for every Rust build, so `aws-lc-sys` links nixpkgs' `aws-lc` instead of compiling its bundled copy,
  and its build script panics without one.
- Shell completions are generated by running the binary that was just built;
  `stakk completions` needs neither jj nor a repository.
- The package does **not** wrap the binary with jj on `PATH`. jj is a runtime requirement the user supplies,
  and stakk's own version check reports a missing or too-old one.

## Development Principles

### 1. Never call git directly

All git operations go through `jj` commands (`jj git push`, `jj git remote list`, `jj git fetch`, etc.).
No `git` CLI calls, no `git2`, no `gix`.

### 2. Shell out to jj, don't link jj-lib

The `jj` CLI is the stable interface.
Shell out and parse JSON/structured output with serde.
Always pass `--config 'ui.paginate=never'`.

### 3. Forge trait

All forge interaction goes through a `Forge` trait.
The core submission logic must never import GitHub-specific types directly.

### 4. Idempotent operations

Re-running any command must be safe.
`submit` updates existing PRs rather than creating duplicates.
Stack comments are found by the `STAKK_STACK` marker on their metadata line, then rewritten wholesale.

### 5. Boring solutions over clever abstractions

Prefer simple, obvious code.
Three similar lines are better than a premature abstraction.

### 6. Test with fixtures

Capture real `jj` and GitHub API output as test fixtures.
Tests should run without a live jj repo or GitHub access.

### 7. No jj-stack compatibility

stakk uses its own comment metadata format
(`STAKK_STACK` prefix), its own serde field naming (snake_case), and its own comment footer.

### 8. CLI args, env vars, and config travel together

Every user-facing `submit` arg has four touchpoints that must stay in sync.
When adding, renaming, or changing the default of one, update all of them in the same change:

1. **`src/cli/submit.rs`** — the clap field with `#[arg(long, env = "STAKK_…", default_value = …)]`
   and a `verbatim_doc_comment` doc.

2. **`src/config/mod.rs`** — add `Option<T>` field on `Config`, default to `None`, and merge in `Config::merge`.

3. **`src/cli/mod.rs`** — wire it into `apply_submit_defaults`
   (or `apply_revset_defaults`)
   via `set_default(...)`, and add tests mirroring the `sync_pr_content_*` set: `default`, `config_*`,
   `cli_overrides_config`.
   Extend `toml_deserialize_full`.
   A `global = true` arg on `Cli` (like `--config`, `--forge` and `--host`) is defined on the *root* command only,
   so its default goes through `apply_global_defaults`, not `apply_submit_defaults` —
   `mut_arg` on a subcommand would panic with "Argument is undefined".
   `hosts` is the one config key that bypasses `set_default` altogether:
   a clap default is replaced wholesale by the first typed `--host`,
   so `main::run` layers the config table under the parsed `--host` list per host instead (`HostRules::layered`),
   and there is no `hosts_from_config` clap test to mirror.

4. **`docs/config.md`** — two places:
   - the annotated `stakk.toml` example block (the exhaustive one; document the default in the comment),
   - the **Environment variables** table.

   `README.md` deliberately carries *no* flag or env-var reference tables — `stakk --help`,
   `stakk <subcommand> --help` and `docs/config.md` are the reference.
   Only touch the README when the option changes something it describes in prose: the four-key `stakk.toml` sample,
   the **GitHub native stacks** and **Stack info placement** summaries, **GitHub Enterprise Server**, **Forgejo**,
   **Non-interactive selection**, **PR titles and bodies**, **Custom bookmark names**, or **Immutable commits**.
   Deeper reference material for those lives in `docs/template.md`, `docs/agents.md` and `docs/graph.md`,
   which each README section links to alongside its `stakk docs <topic>` command.

A change that lands in only some of these will silently drop config-file support, fail to appear in `--help` defaults,
or stay invisible in the docs.

The README describes only encouraged flows.
`submit` takes no positional bookmark: `stakk` and `stakk submit` both mean the TUI,
and non-interactive submission is spelled with the `--keep`/`--new*` selection flags.

## Architecture

```text
build.rs             # Generates DocTopic + docs::source from the docs/ directory
flake.nix            # Nix flake outputs (package, overlay, checks, devShell)
nix/package.nix      # The buildRustPackage derivation — see "Nix packaging"
src/
├── main.rs          # CLI entry point (clap)
├── auth.rs          # Per-host token resolution: GitHub (gh CLI, env vars), Forgejo (FORGEJO_TOKEN)
├── cli/             # clap subcommand definitions (Cli, SubmitArgs, GraphArgs, RevsetArgs)
├── config/          # TOML config discovery, merging, and clap-default injection
├── docs/            # `stakk docs` — includes the generated topics, renders them, generates the index
├── markdown/        # Markdown transforms shared by submit/ and docs/
│   ├── unwrap/      # unwrap_markdown: hard-wrapped prose → soft-wrapped paragraphs
│   └── wrap.rs      # wrap_markdown: prose → folded to a target width
├── jj/              # jj CLI interface — all VCS ops go here
│   ├── mod.rs       # Jj<R: JjRunner> — every jj invocation
│   ├── runner.rs    # JjRunner trait + real/mock runners
│   ├── types.rs     # serde structs for jj template output
│   ├── remote.rs    # Remote URL parsing (RemoteRepo, parse_remote_url, the two API base URIs)
│   └── version.rs   # jj version parsing + minimum supported version
├── forge/           # Forge trait + GitHub (octocrab) and Forgejo (reqwest) implementations
│   ├── mod.rs       # Forge trait, ForgeKind, forge-agnostic types, ForgeError
│   ├── detect.rs    # Which forge a host runs: HostRules (--host/hosts/GH_HOST), classify, DetectError
│   ├── github/
│   │   ├── mod.rs   # GitHubForge implementation
│   │   └── stacks.rs # Hand-rolled transport for the native-stacks preview
│   │                # endpoints — exists to be deleted once octocrab ships
│   │                # typed support (XAMPPRocky/octocrab#934)
│   ├── forgejo/
│   │   ├── mod.rs   # ForgejoForge<T: Transport> against the Gitea REST API (/api/v1)
│   │   ├── transport.rs # Transport trait (the JjRunner-style seam) + ReqwestTransport
│   │   ├── types.rs # Non-serde-defaulted wire structs for the fields stakk reads
│   │   └── fixtures/ # Byte-identical captures from a real Forgejo instance
│   ├── comment.rs   # Stack comment formatting, parsing, and template context
│   └── default_comment.md.jinja  # Default minijinja template for stack comments
├── graph/           # Change graph construction (ChangeGraph, BookmarkSegment, BranchStack)
│   ├── types.rs     # Graph data types shared by select/, submit/, and graph/output.rs
│   ├── layout.rs    # Convert ChangeGraph → jj-log-style row list (commit tree + display rows)
│   └── output.rs    # `stakk graph` rendering: pretty graph + schema-versioned JSON in two
│                    # projections, sparse (`--format=json`) and full (`--format=json-full`)
│                    # (offline, pure jj)
├── select/          # Interactive TUI selection (ratatui inline viewport)
│   ├── mod.rs       # Public API: resolve_bookmark_interactively(), SelectionResult
│   ├── app.rs       # App state machine, event loop, terminal init
│   ├── graph_widget.rs  # Screen 1: jj-log-style graph widget (leaf selection, collapsing, scrolling)
│   ├── bookmark_widget.rs # Screen 2: bookmark toggle/assignment widget
│   ├── explicit.rs  # Non-interactive selection via --keep/--new/--new-auto/--new-command
│   ├── bookmark_gen.rs # Bookmark validation and external command execution
│   ├── tfidf.rs     # TF-IDF algorithm for auto-generated bookmark names
│   └── event.rs     # crossterm key event mapping to app actions
├── submit/          # Three-phase submission (analyze → plan → execute)
└── error.rs         # Error types (thiserror)
```

There is intentionally no `git/` module.

## Conventions

### Rust

- Edition 2024.
- Use `cargo nextest run` for testing, not `cargo test`.
- Find built binaries with:
  `cargo build --release --message-format json | jq -r 'select(.executable | . == null | not) | .executable'`
- **Never use `#[allow(...)]`**.
  Use `#[expect(..., reason = "...")]` instead,
  which requires a reason and warns when the expectation becomes unnecessary.

### Formatting

- `rustfmt.toml` uses nightly-only options
  (`format_strings`, `group_imports`, `imports_granularity`, `wrap_comments`, `doc_comment_code_block_width`).
- Run `mise run fmt:nightly` (or `cargo +nightly fmt --all`) for full formatting locally.
- **Always run `cargo +nightly fmt --all` before committing.**

### Markdown

- **Always run `mise run md` (`rumdl fmt .`) after modifying any Markdown file**, then re-read what it changed —
  it rewrites line breaks.
- [`.rumdl.toml`](.rumdl.toml) is the authority on settings and scope: 120-column lines, semantic line breaks
  (one clause per line), and an `exclude` list.
- Nothing under `src/` is formatted.
  Markdown there is payload, not prose — `forge/default_comment.md.jinja` and Markdown test fixtures —
  and reflowing it would change what stakk writes to GitHub or what the tests assert.
  `CHANGELOG.md` is excluded too; release-plz owns it.
- `mise run md` formats, `mise run md:check` reports, and `md:check` is part of `mise run ci` —
  unformatted Markdown fails the build.
- `rumdl` is version-pinned in `mise.toml` because it gates CI; bump it deliberately,
  and run `mise run md` in the same change so the reformat does not land as unrelated churn.
- Semantic line breaks mean prose edits should stay on their own line rather than re-wrapping a paragraph;
  it keeps docs diffs readable.
- `docs/*.md` *is* rumdl-formatted, unlike `src/`, even though it is `include_str!`ed into the binary.
  Semantic line breaks are harmless there because `stakk docs` re-flows prose at runtime for a terminal
  (see the `stakk docs` entry under Patterns & Gotchas).

### Version Control

- Commit types drive release-plz versioning, so `feat` is reserved for changes in what stakk can do.
  A purely presentational change — help-output layout, display formatting, wording — is `style`
  (or `docs` when it only touches documentation), not `feat`.

### Error Handling

- Use `thiserror` + `miette::Diagnostic` for defining error enums everywhere.
- Concrete error types all the way up; `miette::Report` only at the `main()` boundary for rendering.
- No `anyhow` — every error is a concrete type with `Diagnostic` metadata.
- Use `#[diagnostic(help(...))]` for actionable advice on all variants.
  Use `#[diagnostic(code(stakk::...))]` for machine-readable error identifiers.
  Exception: a variant that is *always* wrapped as the `#[source]` of another diagnostic carries no help of its own —
  miette renders only the outermost help, so the advice lives once, on the wrapper
  (see the `ForgeError` stack variants gotcha).

### jj Interface

- Always run jj with `--config 'ui.paginate=never'`.
- Use `--template` for structured/JSON output where available.
- Define serde structs for every piece of jj output we consume.
- Paginate large output (100 items at a time) to avoid memory issues.

## Selection TUI (select/)

Two-screen inline viewport TUI for choosing a branch path and assigning bookmarks to commits.

### Screens

1. **GraphView** — Select a leaf node (branch tip) from a jj-log-style graph: one row per commit,
   `│ `-cell edge gutter on the left, `├─╯` connector rows where a sibling subtree merges into its parent's column.
   Every row permanently carries its change id
   (jj-log style: shortest unique prefix bright magenta, the rest of the id dimmed, 8 characters total),
   its bookmark names and `"description"`; navigation only re-colors the selected trunk→leaf path.
   Glyphs: `●` selected path (cyan; the leaf is bold with a trailing `◀`), `○` other commits
   (dark gray), `◆` trunk, `⋯ n commits` collapsed runs.
   Sibling subtrees are ordered newest-first by committer timestamp
   (jiff-parsed, offset-aware; tiebreak on the subtree root's change_id), so leaf 1 is the most recent stack.
   Runs of consecutive unselected commits that carry no bookmark and are neither leaves
   nor trunk collapse into `⋯ n commits`; the selected path is always fully expanded.
   When the (collapsed) graph exceeds the viewport, it scrolls to anchor the selected leaf at the top.
   The title row shows a right-aligned `leaf i/n` indicator;
   the viewport is sized to the max collapsed height over all leaves so leaf switches never resize it.
   Navigate leaves with `←`/`→` (`h`/`l`) or `↑`/`↓` (`k`/`j`), wrapping; confirm with Enter.
   Help line: `←→↑↓/hjkl leaf  Enter select  q/Esc quit`

2. **BookmarkAssignment** — Assign bookmark names to each commit in the selected path.
   Navigate rows with `↑`/`↓` (`j`/`k`).
   Rows are displayed in reverse order (leaf at top, trunk at bottom), and the cursor starts on the leaf row.
   Confirm with Enter, cancel back to GraphView with Esc/`q`.

### Bookmark Row State Cycle

Each non-trunk row cycles through state *types* via Space (forward) / `b` (reverse).
Each type is a single stop — Space never cycles within a type:

```text
[x]use → [~]auto → [>]type → [+]new → [*]custom → [ ]skip
```

(`[*]custom` only present when `--bookmark-command` is configured.)

| Checkbox | State            | Color        | Description                                                 |
|----------|------------------|--------------|-------------------------------------------------------------|
| `[x]`    | UseExisting(idx) | green, bold  | Use an existing bookmark; `r`/`R` cycles when >1            |
| `[~]`    | UseTfidf         | blue, bold   | TF-IDF name from commit description + files                 |
| `[>]`    | UserInput        | lt-yellow    | Manual entry — press `i` to edit, validates live            |
| `[+]`    | UseGenerated     | yellow, bold | Auto `stakk-<change_id[:12]>`                               |
| `[*]`    | UseCustom        | cyan, bold   | External `--bookmark-command` with async spinner            |
| `[ ]`    | Unchecked        | dark gray    | No PR of its own; the commit is included in the PR above it |

States are **skipped** when they would produce no name or a name that is already taken — by another state on the row,
or by *any* local bookmark in the repo (the reserved set; see Patterns & Gotchas).
UseTfidf, UseGenerated and UseCustom all follow this rule.
Confirming re-checks it: a new name in the reserved set fails with `Bookmark already exists: <name>`,
and a typed name renders red while it collides.

### Locked Rows (immutable commits)

A row is **locked** when `is_immutable && existing_bookmarks.is_empty()` (`BookmarkRow::is_locked()`):
its commit is jj-immutable and carries no bookmark known to the graph,
so a bookmark created there would be filtered out by the default bookmarks revset
(`~ immutable()`) on every subsequent run — stakk would create a PR it can never see or manage again.
Locked rows are permanently `[ ]` Unchecked
(dark gray)
and render a hint — `(immutable — bookmark <names> excluded by --bookmarks-revset)`
when the commit carries filtered-out bookmarks (`excluded_bookmarks`), else `(immutable)`.
All mutating keys (Space, `b`, `r`, `R`, `i`) no-op; the row stays focusable so the hint is discoverable,
and the help line shows `immutable — locked` instead of the cycle keys.
Immutable rows that *are* segment boundaries (possible under custom revsets without `~ immutable()`) are not locked.
Accepted limitation: locking keys on commit immutability, not revset semantics —
under a custom revset that includes immutable commits, a bare immutable row stays locked;
create the bookmark outside the TUI and the row unlocks as a boundary.

### Variation (`r`/`R`)

`r`/`R` cycles *within* the current state type:

- **UseExisting**: cycles through existing bookmarks (only when >1 exist).
- **UseTfidf**: cycles through up to 6 name variations.
- **UseCustom**: clears the cache and re-fires the external command.

### Dynamic TF-IDF Recomputation

The "dynamic segment" for a row = all included (toggled-on) commits from trunk up to that row.
Toggling a row recomputes UseTfidf names for all subsequent rows in the stack.
A row whose recomputed name is empty *or already taken* falls back to `[ ]` Unchecked —
the same skip rule the state cycle applies,
so a toggle can never park a row on a name `jj bookmark create` would reject.

### Edit Mode

Pressing `i` on a UserInput row enters edit mode (insert chars, Backspace to delete, Esc/Enter to finish).
Invalid names render in red.
The help line changes to: `Type name  Backspace delete  Esc/Enter done`.

### Context-Aware Help Line

The bookmark screen help line updates based on the currently selected row's state, adding relevant keys
(e.g., `r/R cycle` on UseExisting rows with >1 bookmark, `i edit` on UserInput rows, `r/R vary` on UseTfidf rows,
`r/R regenerate` on UseCustom rows).

### Validation on Confirm

Enter in BookmarkAssignment runs `build_result()` which validates git ref rules,
checks for duplicate names across included rows, and ensures no bookmark is still loading.
Errors display in the subtitle bar (red, bold).

### Async Bookmark Commands

UseCustom spawns a background task per row.
Uses `BookmarkNameCache` (keyed by commit IDs) with `Computing`/`Computed` entries.
Computing entries time out after 60s.
The event loop polls at 80ms while commands are in-flight to animate the spinner (10-frame animation).

## Demo recording (scripts/record-demo.py)

`mise run record-demo` regenerates the README's `media/stakk.gif`
(and `media/stakk.asciinema`):
it resets the playground repo (closes PRs, deletes branches, reseeds a demo graph),
records a scripted TUI session via asciinema-in-tmux, and converts with agg.

**The script is coupled to the user interface.**
Its choreography sends raw keys and polls for literal screen strings.
If you change any of the following, update `scripts/record-demo.py` in the same change:

- shortcut keys or navigation directions (Space/`b` cycle, `r`/`R`, `i`, `j`/`k`, arrow keys, Enter/Esc semantics),
- the state-cycle order or which states get skipped,
- screen titles / final output strings
  (`" Select branch stack"`, `" Assign bookmarks to commits"`, `"Submitted {n} bookmark(s)."`),
- initial row states, cursor start position, or leaf ordering on screen 1.

## Patterns & Gotchas

- `#[cfg_attr(not(test), expect(dead_code, reason = "..."))]` for fields the tests read but production does not —
  satisfies both `--all-targets` clippy and `-D warnings`.
  It is legitimate in exactly two situations, and everything else is dead code to delete:
  1. A test reads the item as an *observable for logic that runs in production*.
     `AuthToken::source` (which token env var wins per host), `ChangeGraph`'s four construction maps
     (stacking, leaves, segment grouping, merge taint) and `Bookmark::change_id` are the surviving cases.
     `Bookmark::change_id` is what `parse_bookmarks_single` reads to pin production's `jj bookmark list` parse:
     it comes from the nested `CommitData` in `BookmarkEntryRaw::target`
     (`BOOKMARK_TEMPLATE` emits only `name` and `target`, so there is no change-ID field to take it from).
     A stack-roots set is *not* on this list: roots are the changes absent from `adjacency_list`,
     so a field recording them is a second copy of a fact production already derives,
     and nothing but its own tests read it.
  2. The field is a serde field with *no* `#[serde(default)]`,
     so deleting it would relax the parse from "fail loudly on a template/parser mismatch" to "accept anything" —
     `CommitRefData::target` is the only one.
     (`LogEntryRaw::immutable` follows the same rule but is read in production, so it needs no suppression.)
     A serde field that *does* carry `#[serde(default)]` is already optional;
     deleting it changes no parsing and it should go.

  The `reason` must name the behaviour the test pins,
  not say "used in tests" or claim a diagnostic consumer that does not exist.
  A test that only exercises the suppressed item itself
  (a parallel implementation of production logic, a parse for a value nothing writes) justifies nothing — delete both.
  `#[expect]` warns once a suppression becomes unnecessary, so `mise run ci` catches stale ones —
  find the current set with `grep -rn dead_code src/`.

- **Every file in `docs/` is a `stakk docs` topic, and adding one is a single edit — the file.**
  A Markdown file there is not "documentation in the repo" — it is payload compiled into the binary,
  so a file that cannot become a topic would ship as a document nobody can print and nobody can find in the index.
  `build.rs` reads the directory and generates `DocTopic` and `docs::source` from it,
  so there is no variant and no match arm to keep in sync,
  and a file it cannot turn into a topic fails the build by name rather than shipping unreachable.
  Each file carries a preamble — an HTML comment, so GitHub drops it when rendering and `rumdl` leaves it alone:

  ```markdown
  <!--- stakk-docs
  summary: Config files, precedence, and environment variables.
  --->
  ```

  It is `key: value` lines and nothing else — *not* YAML, despite the shape; the value is the rest of the line,
  verbatim, so a summary may contain a colon and needs no quoting.
  `summary` is the only key and is required; anything else is a build error,
  which is what stops the format growing by accident.
  Keep the trailing period: clap strips it when rendering help, and the summaries read as sentences in the source.
  What `stakk docs <topic>` prints is the file *below* its preamble;
  `build.rs` writes that part to `OUT_DIR` and the generated `source` `include_str!`s it from there.
  Topics are listed alphabetically because `read_dir` order is whatever the filesystem says —
  `topics_are_listed_alphabetically` pins the sort,
  and `the_topics_are_the_docs_directory` re-reads the directory at test time to catch a stale `OUT_DIR` or a filter
  that quietly drops a document.
  Anything that genuinely is not a topic (a README for the directory, say) does not belong in `docs/`.

- The generated variant doc comments are load-bearing:
  clap prints them as possible-value help *and* `docs::index` reads them back,
  which is why the summary lives in the preamble rather than being written twice.
  `docs::tests::index_output` and `docs_help_output` snapshot both renderings,
  so a change to how topics are derived has to show its effect on what the user sees.
  `DocTopic` has no `Default` on purpose — `None` means "print the index", not "print a default topic".
  `stakk docs` is exempt from the four-touchpoint rule (§8): no env var, no config key,
  so README is the only other touchpoint.
  Add it to the `runs_jj` false-arm in `main.rs` alongside `Completions`,
  or the `_ => true` fallthrough makes it shell out to jj for a version check it does not need.

- `stakk docs` output depends on where it goes: a TTY gets prose re-flowed to the terminal width,
  a redirect gets the source verbatim.
  The verbatim path is what makes `stakk docs agents >> AGENTS.md` reproduce the file byte for byte below its preamble,
  and it is asserted by a test — do not "improve" it by always rendering.
  Width resolution checks `COLUMNS` before `console`, which reads the terminal over ioctl and never consults it;
  without that there is no way to exercise a narrow terminal.
  Fenced blocks pass through the wrapper unwrapped
  (a folded shell command is a broken one),
  so a test caps fenced lines in `docs/*.md` at 76 chars — rumdl formats at 120 and will not catch it.

- `Cli` has no flattened `SubmitArgs`: every submit flag lives on the `submit` subcommand only,
  so flags before a subcommand fail with clap's stock "unexpected argument".
  Bare `stakk` still means `stakk submit`: the `None` arm calls `cli::default_submit_args`,
  which takes the `Config` and parses the synthetic argv `["stakk", "submit"]` through a `Command` it config-applies
  itself — the signature is what stops a caller from handing it an unprepared `Command`.
  That clap parse is what makes `STAKK_*` env vars and config-injected defaults apply to the bare form —
  `SubmitArgs` deliberately has no `Default` impl, because hand-building one silently drops both
  (the bug 90718ef5cf97 fixed; `bare_stakk_submit_args_come_from_a_config_applied_clap_parse` pins the mechanism).
  Only `global = true` args (`--config`, `--forge`, `--host`) are accepted on either side of the subcommand.

- Subcommand aliases are part of the stable contract (`docs/stability.md`),
  so they are added deliberately and removed only in a major.
  `submit`, `graph` and `docs` carry their initial letter as a visible alias; `completions` deliberately does not.
  Those letters are the only aliases: the former `show` alias of `graph` was removed in 3.0.0.
  `DocTopic` has *no* aliases: topic names are explicitly not stable, so a renamed topic is renamed outright.
  `apply_config_defaults` reaches a subcommand with `mut_subcommand("graph", …)`, which matches the *canonical* name —
  an alias resolves to the same command, so config defaults follow it,
  but renaming a subcommand without updating that string silently drops config-file defaults with no compile error.
  `one_letter_aliases_still_get_config_defaults` is the guard.

- Remote host handling: `jj::remote::parse_remote_url` parses `<host>/<owner>/<repo>` for *any* host
  and records the URL's scheme (SSH remotes record `https`); there is no per-forge URL gate.
  Which forge a host runs is `forge::detect::classify`'s answer, in this order: an explicit `--forge`
  (`STAKK_FORGE`, `forge` in `stakk.toml`);
  then the built-in hosts — `GITHUB_COM`, `CODEBERG_ORG`,
  and `bitbucket.org`/`gitlab.com` as recognised-but-unsupported — which no rule can override,
  so a typo in `hosts` cannot re-label github.com; then the host table `HostRules`, layered lowest-first from `GH_HOST`
  (an implicit GitHub entry),
  `hosts` in the config file, and `--host`/`STAKK_HOSTS`
  (`HostRules::layered`, built once in `run()`; later layers and later entries win per host, keys are lowercased).
  A host none of that names is `Classification::Unknown`,
  and `submit_bookmark` then runs `detect::probe` through `ReqwestTransport::probing()`
  (no redirect following, `PROBE_TIMEOUT`):
  three concurrent unauthenticated `GET`s,
  judged by `evaluate` with tells verified against the live services and pinned by the test matrix —
  any `3xx` is negative first; GitHub is an `X-GitHub-Request-Id` header on `https://<host>/api/v3/meta` at any status
  (github.com 404s there and still sends it; a private-mode GHES 401s and still sends it);
  Forgejo/Gitea is `<scheme>://<host>/api/v1/version` answering `200` `application/json` with a string `version`,
  or `403` with the fixed body `Only signed in user is allowed to call APIs.` (`REQUIRE_SIGNIN_VIEW`);
  GitLab is an `X-Gitlab-Meta` header on `/api/v4/version` and yields `Unsupported`.
  One supported positive decides, two are `Ambiguous`, none is `Unknown`,
  each carrying a `ProbeReport` the error prints; a transport failure is a negative with its message as the summary.
  After a successful probe the hint naming the `hosts` entry is printed with `pb.suspend(|| eprintln!(..))`,
  not `pb.println`: indicatif drops `println` output while the draw target is hidden
  (stderr not a TTY), which is exactly when a scripted run would want it.
  `graph` never probes.
  The URL is the source of truth for the host — a rule only says what a host runs,
  so a repo with both a github.com and an Enterprise remote still works.
  `stakk graph` never classifies: it reports hosts, not forges.
  SSH ports are dropped (they say nothing about the API) and HTTP(S) ports are kept (they are the API port).
  `RemoteRepo::github_api_base_uri()` returns `None` for github.com,
  so octocrab keeps its own `https://api.github.com` default, and `https://<host>/api/v3` otherwise —
  the two are not one template.
  Always `https`, even for an `http://` remote.
  `RemoteRepo::forgejo_api_base_uri()` is always a value, `{scheme}://{host}/api/v1`,
  and keeps the recorded scheme and port: a plain-`http` instance on `localhost:3000` is a supported setup,
  and no client default exists to fall back on, not even for codeberg.org.

- The remote must be resolved *before* the forge, and the forge before the token:
  `auth::resolve_token(host)` picks `GH_TOKEN`/`GITHUB_TOKEN` for github.com
  and `GH_ENTERPRISE_TOKEN`/`GITHUB_ENTERPRISE_TOKEN` otherwise, and passes `--hostname` to `gh auth token`.
  Both pairs are in the order `gh help environment` documents,
  so stakk's fallback and gh's own answer agree on which variable wins.
  Without `--hostname`, gh answers for whatever `GH_HOST` names, which need not be this repo's host.
  `auth::resolve_forgejo_token(host)` reads `FORGEJO_TOKEN` and nothing else — no `gh`, none of the GitHub variables,
  no per-host split; `host` only names the instance in `AuthError::NoForgejoToken`.
  `env_sources`/`token_from_env`/`resolve_forgejo_token_with` take the lookup as a closure
  so tests never mutate the process environment.

- `ForgejoForge`'s four stack methods answer `ForgeError::StacksUnavailable` without sending a request, by design:
  Forgejo has no native stacked PRs, and the reconcile's own outcome is stakk's availability probe
  (see the native-stacks gotcha below),
  so that one answer makes `--native-stacks auto` resolve the auto placements to writing, `none` stay silent,
  and `on` fail naming the cause instead of a 404 that never happened.
  `SubmitError::StacksUnavailable`'s help names Forgejo alongside GHES for the same reason.

- aws-lc-rs is the one rustls crypto provider, for octocrab (`rustls-aws-lc-rs`) and reqwest (`rustls`) alike.
  Nothing installs a process-level `CryptoProvider`:
  each crate uses an installed default if there is one and otherwise the provider its own features name.
  A second provider would therefore be linked and never used, so `mise run deps:check`
  (part of `ci`) fails if `ring` or `openssl-sys` enters the tree for any target.
  The ring provider is not an alternative:
  rustls 0.23.48 deprecated `rustls::crypto::ring::default_provider()` because ring has no post-quantum key exchange.
  The `octocrab` dependency is built with `default-features = false` to leave out its `jwt*` features
  (GitHub App auth, never used).
  `aws-lc-sys` needs no NASM or CMake on the release targets:
  it builds with `cc` and ships prebuilt NASM objects for Windows.
  A dependency bump that turns on a new default feature has to keep passing `deps:check`.

- jj JSON output uses NDJSON (one JSON object per line).
  Parse with `lines()` plus a per-line `serde_json::from_str`.

- `jj git remote list` outputs plain text, not JSON.
  Parse with string splitting.

- `trunk()` remote bookmarks include an internal `@git` entry — filter it out.

- The default branch is the bookmark `trunk()` *names*, not just any bookmark on its commit:
  other remote bookmarks can share that commit, and jj lists them by name.
  `Jj::get_default_branch` reads the alias with `jj config get 'revset-aliases."trunk()"'`,
  and `pick_default_branch` takes a lone `<name>@<remote>` alias first
  (what `jj git clone` writes when the remote's HEAD is known),
  then jj's built-in `main`/`master`/`trunk` × `origin`/`upstream` order, then the first candidate.

- Unsynced bookmarks produce duplicate entries in `jj bookmark list` —
  deduplicate by keeping only the first entry per name.

- Graph traversal uses `"trunk()"` as the revset base, not a branch name.

- octocrab treats PR comments as issue comments — use `issues().list_comments()`.

- octocrab `pulls().create()` borrows the handler — bind to a variable first.

- The four stack methods on `Forge` go through `forge/github/stacks.rs`,
  which builds `http::Request`s by hand
  and sends them through the public `Octocrab::execute` instead of octocrab's typed helpers.
  Two octocrab defects force this (verified against octocrab 0.54.1 source):
  `build_request` stamps a baked-in `X-GitHub-Api-Version: 2022-11-28` on every request it builds
  and `add_header` *appends* rather than replaces,
  so the `2026-03-10` the stack routes require would go on the wire doubled and GitHub 400s it;
  and octocrab's `map_github_error` chokes on error bodies whose `errors` field is a string
  (GitHub's version-rejection body is one), degrading real status codes to serde errors.
  `execute` keeps octocrab's service layers — auth, base URI (GHES), `User-Agent` —
  because they run below `build_request`; only the header stamping is skipped.
  The module doc says all of this; the module is deleted wholesale
  when octocrab ships typed stacks support (XAMPPRocky/octocrab#934).

- Native-stack availability is *not probed* — there is no `supports_native_stacks`.
  The reconcile step runs before the text-placement step, and its own outcome is the answer:
  success → a native stack is in effect, `ForgeError::StacksUnavailable`
  (a 404 on a stacks route, the reading GitHub's own `gh stack` client applies)
  → definitively not offered here, anything else → unknown.
  Under `--native-stacks auto`, unknown resolves the auto placements to *writing* (comment/body), never to ignore:
  a redundant stack overview self-heals on the next successful run, while a skipped update leaves a stale one standing.
  Only a definitive native stack triggers the destructive direction (cleanup).
  On GitHub the unavailable case today means GHES — the preview rolled out to all github.com repositories.

- Stacks reported closed (`"open": false` on the wire) still appear in list responses;
  `stacks.rs` filters them out before conversion so the reconcile never tries to unstack history.
  `StackDto` is deliberately not serde-defaulted (same rule as `LogEntryRaw`).

- Body sync is one pass, not part of the interleaved per-bookmark loop:
  it runs after the native reconcile and `resolve_placement`, and is skipped only when the body-splice phase covers it
  (`EffectivePlacement::Body` with more than one PR folds each sync into its own body write).
  The interleaving rule (#35) covers pushes and base updates only, so batching bodies is safe.
  `single_pr_body_placement_still_syncs_the_body` pins the single-PR case,
  `deferred_body_sync_applies_when_auto_body_resolves_to_cleanup` the cleanup-resolved one.

- A reconcile failure under `--native-stacks on` fails the submit,
  but the error is *held* and returned after body syncs and the text placement ran
  (which resolve as on an unknown native state)
  — the help text's promise that PRs were created/updated normally must be true by the time it renders.
  `native_on_reconcile_failure_still_syncs_bodies_and_writes_comments` pins this.

- `ForgeError::StacksUnavailable` and `ForgeError::StackConflict` carry no `#[diagnostic(help)]` on purpose:
  every stack call is wrapped by `submit::wrap_stack_err` into a `SubmitError`,
  and miette renders only the outermost diagnostic's help
  (`#[source]` chains messages, not diagnostics) — a help there would be dead prose drifting from the copy that renders.
  `ForgeError::BaseLockedByStack` follows the same rule: it is only ever the source of `SubmitError::BaseUpdateFailed`.
  This is the one sanctioned exception to the "help on all variants" rule.

- `SubmitError::BaseUpdateFailed` carries its help as a `#[help]` field,
  built by `SubmitError::base_update_failed` from the `ForgeError`: only `AuthFailed` points at the token,
  `BaseLockedByStack` points at `--native-stacks`, and anything else points at the forge's own message,
  which renders above the help.
  The GitHub forge maps a 422 on the base update whose `errors` say "part of a stack" to `BaseLockedByStack`
  (`map_base_update_error`), so `submit/` classifies on a variant rather than on GitHub's wording.

- A 404 from the stacks API is route-dependent
  (`NotFound` in `stacks.rs`):
  on the collection routes it means the feature is not offered (`StacksUnavailable`),
  on `/stacks/{n}/add` it means the stack vanished since the lookup
  (`StackConflict`, converged by rebuilding),
  and on `/stacks/{n}/unstack` a vanished stack *is* the goal state, so the 404 counts as success.

- The reconcile leaves a server stack standing
  when the submission is its *bottom prefix* (`open_pr_numbers.starts_with(desired)`):
  the chain above is intact and rebuilding would evict those PRs from merge-time retargeting.
  Only a bottom prefix is safe — a slice higher up means the bottom submitted PR was retargeted past open members
  and the stack is genuinely stale.
  Every catch-all dissolve warns with the PR numbers that lose native stacking (`evicted_pr_numbers`).

- Commit-derived PR body is only set on creation, not on update — avoids overwriting manually-edited PR bodies.
  Body-mode stack placement updates only the fenced section.

- `markdown::unwrap::unwrap_markdown` reflows hard-wrapped description prose into soft-wrapped paragraphs
  (structural Markdown passes through verbatim).
  It runs on *both* sides of the body-sync comparison — the generated body and the existing PR body —
  so a body GitHub stores unchanged does not look different just because of line breaks.
  Changing the reflow rules changes change-detection; the round-trip must stay idempotent.
  It is shared with `stakk docs`, which uses it as the join pass
  before `markdown::wrap::wrap_markdown` folds prose to the terminal width —
  so a change here moves rendered docs as well as PR bodies.

- Stack comment metadata line (`<!--- STAKK_STACK: ... --->`) is always prepended programmatically —
  not part of the minijinja template.
  Warning/repo-URL preambles are added per-placement-mode: comment mode uses `with_comment_preamble()`,
  body mode adds `BODY_WARNING` inside the fence.
  `format_stack_comment` itself is placement-neutral (no warning lines).
  `STAKK_REPO_URL` is the single source of truth for the repo URL.

- The base64 payload on that line is **write-only**: nothing reads it back.
  `find_stack_comment` locates stakk's comment with a substring test for `COMMENT_DATA_PREFIX`,
  and the comment is then regenerated from freshly computed state rather than diffed against what it said before —
  so `StackCommentData` derives `Serialize` only.
  The payload is kept because comments already on GitHub carry it, which is what a future reader
  (detecting merged PRs, say)
  would need and cannot retrofit; writing that reader means deriving `Deserialize` again and parsing the line,
  not changing the format.

- `format_stack_comment` returns `Result` because user templates can fail.

- `StackCommentContext.stack` is ordered trunk-first
  (`position` is 1 nearest the trunk);
  the default template reverses it in jinja
  (`stack | reverse`) so the rendered graph reads leaf-at-top like `stakk graph` and the TUI.
  Reversing in Rust instead would silently flip iteration for every user template —
  keep the order change in the template.

- The default template renders each stack entry as a **Markdown list item holding nothing but the bare PR URL**
  (`- <url>`), plus `👈 **this PR**` on the current one, and a final `` - `<default_branch>` `` row for the trunk.
  **The list is load-bearing, not styling.**
  GitHub's comment JS upgrades a bare PR link into a reference carrying the PR's live title and merge state *only*
  when the link sits inside a list item.
  Bullet, numbered and task lists all work, and a glyph may precede the link inside the item.
  A link in a plain paragraph, a table cell or a blockquote stays a bare `#N`,
  and that holds even for a lone link alone in its own paragraph.
  So a template that lays entries out with `<br>` line breaks instead of a list silently downgrades every entry.
  Verified empirically on a real comment; `gh api /markdown` *cannot* show it,
  because the server returns the same `js-issue-link` anchor either way and the upgrade happens in the page.
  Two other dead ends found the same way: inline `style`
  (`list-style: none`)
  is stripped by GitHub's sanitizer, so the bullet cannot be hidden,
  and an explicit `<a href>` keeps the hovercard but loses the title expansion.
  The comment therefore carries no `●`/`○`/`◆` glyphs, unlike `graph/layout.rs` and the TUI:
  GitHub's own bullet is the node marker, since a glyph next to a bullet reads as two markers.
  Only the leaf-first *ordering* is shared with `stakk graph`.
  GitHub renders comments in a proportional font, so nothing may depend on horizontal alignment: no `│` gutter,
  no indentation, and no code fence (fenced links are dead).

- Entry `title` is the *commit-derived* title,
  which can differ from the PR's live title on GitHub when `--sync-pr-content` does not include titles.
  The default template deliberately shows the bare `pr_url` and no link text of its own,
  so the comment cannot contradict the PR page: GitHub's reference carries the PR's live title and state,
  while a Markdown link with our own text would replace that with a caption stakk has to keep correct.
  The bookmark name is not written next to it either — the reference is the whole label.

- Body-mode fences (`STAKK_BODY_START`/`STAKK_BODY_END`) are HTML comments, invisible on GitHub.
  Migration between placement modes is automatic.

- `StackPlacement` (6 CLI modes) resolves to `EffectivePlacement`
  (4 behaviors)
  in `resolve_placement(placement, native_state)`: `comment` → `Comment`, `body` → `Body`, `none` → `Cleanup`,
  `ignore` → `Ignore`, and `auto-comment`/`auto-body` → `Cleanup` on a definitive native stack,
  `Comment`/`Body` otherwise (including on an unknown native state — see the native-stacks gotcha above).
  Keep the two enums distinct — `Cleanup` is also reached by single-bookmark submissions,
  which have no CLI mode of their own.

- `--stack-placement none` writes no stack info and instead runs `cleanup_stack_artifacts` on every PR,
  deleting the stack comment and stripping the body fence.
  Single-bookmark submissions take the same cleanup path
  (one PR is not a stack),
  so the two share one branch that runs *before* the template and context setup that only `comment`/`body` need.
  PRs created in the same run are skipped — they cannot yet carry a stack comment.
  In `none` mode the custom `--template-path` is never read or compiled,
  so a broken template does not fail a submission that will not render it.

- `--stack-placement ignore` writes nothing *and* cleans up nothing:
  the `EffectivePlacement::Ignore` arm short-circuits before the cleanup branch,
  so it also wins over the single-bookmark cleanup rule.
  Like `none`, it never reads or compiles `--template-path`.
  The auto placements *always* load the template — they may resolve to rendering.

- ratatui inline viewport: `enable_raw_mode()` before, `disable_raw_mode()` after.

- The inline viewport is sized per screen
  (graph vs bookmark rows).
  ratatui cannot resize an inline viewport in place,
  so screen transitions erase the viewport and recreate the `Terminal` anchored at the same top row
  (`replace_viewport` in `select/app.rs`).
  On exit the viewport is collapsed (cursor to viewport top, erase down)
  and a one-line summary is printed in its place — no blank region is left behind.

- Graph layout deduplicates shared segments by `commit_id` (not `change_id`).

- Auto-generated bookmark names: `stakk-<first 12 chars of change_id>`.

- `LOG_TEMPLATE` emits an `immutable` field;
  `LogEntryRaw` is deliberately *not* serde-defaulted so a template/parser mismatch fails loudly
  as a `ParseError` instead of silently parsing `immutable: false`.

- `SegmentCommit::local_bookmark_names` carries the *unfiltered* local bookmark names from jj log —
  unlike `BookmarkSegment::bookmark_names`, it includes bookmarks the bookmarks revset excluded
  (e.g. on immutable commits).
  Feeds `excluded_bookmarks` in the graph layout, which labels locked TUI rows.

- One phase-1 constructor: every submission — the TUI and the explicit flags via `select::explicit` alike —
  goes through `analysis_from_selection(path, assignments, ...)`.
  Boundaries are matched by change ID on the selected trunk→tip path,
  so new bookmarks need not exist yet and no graph rebuild happens;
  commits between boundaries fold into the boundary above.
  Marking every boundary reproduces the no-fold shape (issue #184): each segment keeps exactly its own commit.
  Commits *above* the topmost mark are dropped from the submission entirely:
  `pending` is never flushed past the last boundary, so an unbookmarked head is not submitted unless it is marked.

- Explicit selection (`select/explicit.rs`):
  `--keep`/`--new REV[=NAME]`/`--new-auto REV`/`--new-command REV` marks fully determine the PR set —
  every PR boundary is named on the command line, nothing is implicit and there is no bulk flag.
  A REV is a jj revset: every one goes to `jj log -r` verbatim (`Jj::resolve_revset`)
  and must select exactly one commit, which is then found on the graph by exact `commit_id`
  (shared segments cloned into several stacks are one commit in several stacks)
  — there is deliberately no id-prefix matcher in stakk, so ambiguity,
  unknown symbols and syntax errors are jj's verdict, surfaced as `stakk::selection::rev_unresolvable` with jj's stderr.
  An off-graph commit is `rev_not_on_stack`,
  whose help points at `@-` because the default heads revset excludes the empty `@` the usual jj workflow leaves on top.
  `--keep` takes a bookmark name *or* a REV, name first (`resolve_keep`):
  an exact bookmark name on the graph never reaches jj,
  so every existing name keeps its meaning even where jj would parse it differently as a revset
  (`a+b`, `foo@origin`) — that ordering is what keeps the widening semver-compatible.
  A local bookmark in the reserved set but off the graph is `keep_not_found` rather than a revset,
  because its commit may carry some other bookmark `--keep` would silently use.
  Otherwise the REV's commit must carry exactly one graph bookmark (`keep_no_bookmark` / `keep_ambiguous`).
  `--keep` deliberately skips `rev_immutable`: an already-bookmarked boundary stays visible to later runs.
  Marks keeping the same bookmark dedupe silently however they are spelled.
  `--new REV=NAME` splits at the first `=` outside parentheses and quotes (`split_rev_name`),
  so keyword arguments like `remote_bookmarks(main, remote=origin)` stay in the REV. Colinearity is validated by
  intersecting per-mark containing-stack sets; the topmost mark is the tip.
  `resolve_bookmarks_explicitly` requires at least one mark —
  an empty `SelectionSpec` means the TUI and `main.rs` routes it there,
  so the intersection `reduce` `expect`s a non-empty mark list.
  Errors are `stakk::selection::*` diagnostics pointing at `stakk graph`.
  "Submit my whole stack" emits one `--keep=` per *segment* — `bookmarks[0].name`, not one per `bookmarks[]` entry.
  A commit can carry several bookmarks,
  and two `--keep`s on one commit are two marks on one boundary (`stakk::selection::duplicate_mark`).
  `docs/scripting.md` works this through in Python; the `jq` one-liner is there too, marked as the shortcut it is.

- `stakk graph`'s JSON is one schema in two projections: `--format=json` is sparse, `--format=json-full` is everything.
  Sparse must stay a *strict subset* of full — same names, types, values and emitted order.
  That is enforced by construction: full-only fields
  (`commit_id`, `description`, `author`, `files`)
  are `Option`s on the single `CommitReport` with `skip_serializing_if = "Option::is_none"`,
  so they are *omitted* rather than nulled and there is no second serializer path to drift.
  `sparse_is_a_strict_subset_of_full` pins values, `sparse_omits_full_only_fields` pins the field set on every commit
  (omitted, never nulled),
  and `sparse_field_order_matches_full` pins the emitted order per commit object — the last one reads the rendered text,
  because a parsed `serde_json::Value` sorts its keys,
  and it scans each commit object separately
  because a document-wide cursor scan accepts a permutation inside one commit by matching the later keys in the commits
  that follow.
  `graph::output::json_projection` maps `--format` to the projection
  so the wiring is testable rather than inline in `main`.
  `title` is the first line of `description`; `description` stays the full message.
  Both projections report the same `SCHEMA_VERSION` (currently 3).
  `remotes[].host` and `remotes[].repo` come from the forge-agnostic `parse_remote_url`
  (`parsed_remote`, shared with the pretty `Remote:` line),
  so every `<host>/<owner>/<repo>` URL is reported whichever forge it is on;
  the document has no `forge` field because the graph never selects one — that is `stakk submit`'s decision.
  `committer_timestamp` is in *both* projections on purpose: stack order is derived from the committer timestamp
  (`group_segments_into_stacks`), not the author one, so without it in sparse a consumer cannot reproduce or override
  the order it is being handed.

- Each segment reports `bookmarks: [{name}]` — objects, not bare names,
  so a per-bookmark field can be added later without renaming the list.
  The document carries no push state: `stakk graph` takes no `--remote`, so it could only say "on *some* remote",
  and what a push would do is `stakk submit --dry-run`'s answer.

- `excluded_bookmarks` (names) and `excluded_heads`
  (change ids)
  are separate lists because a single counter
  once conflated bookmarks excluded by merge taint with unbookmarked *heads* excluded the same way.
  A head has no bookmark to name it, so it is reported by `change_id` and `short_change_id`,
  which is what `jj log -r` and the selection flags take.

- Reserved bookmark names: `Jj::get_local_bookmark_names`
  (`jj bookmark list` with *no* `-r`) is the single source of truth for "this name is taken".
  The change graph is not — it cannot see trunk's own bookmark
  (`~ trunk()` plus the `trunk()..to` traversal range),
  other people's (`mine()`), bookmarks on off-stack immutable commits,
  or anything a custom `--bookmarks-revset` filtered out.
  `main.rs` fetches the set once per selection-based `submit` and hands it to both `resolve_bookmarks_explicitly`
  and `resolve_bookmark_interactively`; both reject new names in it
  (`stakk::selection::name_exists` / `SelectionError::NameExists`)
  and skip TF-IDF/generated/custom states that would produce one.
  Kept bookmarks are exempt — reusing them is the point.
  The names-only template is parsed by `parse_bookmark_names`, not `parse_bookmarks`, which drops conflicted bookmarks
  (`target: null`) whose names are still taken.
  Deleted-but-tracked bookmarks are included for the same reason: `jj bookmark create` rejects them too.
  Untracked remote-only bookmarks (`foo@origin`, no local `foo`) do *not* block creation,
  so the query deliberately omits `--all-remotes`.

- New bookmarks are created by `execute_submission_plan`
  (`SubmissionPlan::bookmark_creations`, before the push loop),
  not at selection time — so `--dry-run` never mutates the repo
  and the plan prints `Create bookmark <name> at <short_change_id>` lines instead.
  Execute re-queries the reserved names and fails with `stakk::submit::bookmark_names_taken` *before* creating anything,
  so a name that appeared between selection and execution cannot leave a half-applied plan.
  The query is skipped when there is nothing to create.
  Bookmark creation and the push loop share one fallible scope: when anything in it fails,
  the bookmarks created in that run but *not yet pushed* are deleted again
  (`roll_back_unpushed_bookmarks`, best effort — a failed delete is a printed warning, never the returned error),
  so a run jj or the forge rejected leaves no stray bookmark for the next run to present as pre-existing.
  Pushed bookmarks stay: their remote branch, and possibly a PR, exist.
  The rule keys on "created and unpushed", not on which step failed —
  a PR-creation failure on the first bookmark still deletes the unpushed one above it.
  Undescribed commits are additionally caught in the analyze phase (`stakk::submit::undescribed_commits`),
  since stakk needs the description for the PR title anyway; jj's other push refusals
  (conflicts, a placeholder author)
  are deliberately *not* pre-checked —
  the rollback covers them and the reworded `push_failed` help points at jj's own message.
  Accepted limitation: nothing checks a new bookmark's name against the bookmarks revset (only against existing names).
  Under a custom `--bookmarks-revset` that excludes the new name,
  the submission succeeds but subsequent runs will not see or manage that bookmark's PR.

- Stack reorder safety: bookmarks must be pushed one-at-a-time with immediate base/PR updates.
  If all bookmarks are pushed before bases are updated, a PR whose head moved down the stack will have an empty diff
  (head is ancestor of stale base), triggering GitHub auto-close.

## Key Decisions

- **No jj-stack compatibility** — own `STAKK_STACK` prefix, snake_case serde.
- **No anyhow** — concrete error types with `Diagnostic` all the way up.
- **PR title/body on creation by default; opt-in sync** — commit-derived title and body are set on PR creation.
  `--sync-pr-content` (`none`/`title`/`body`/`all`) enables updating existing PRs.
  Change detection avoids redundant API calls.
  In `--stack-placement body` mode, body sync skips the per-bookmark API call
  and lets the fence-splicing phase handle it in one update.
- **`--stack-placement none` also removes** —
  disabling stack info retires the existing artifacts rather than leaving them stale,
  so the feature can be turned off cleanly.
  Deletion is not previewed by `--dry-run`, which returns before the execute phase.
- **`ignore` exists because `none` deletes** — turning stack info off and leaving other tooling's
  (or your own) comments and body fences alone are two different wishes.
  `none` serves the first, `ignore` the second; neither is a safe default for the other.
- **`--native-stacks` is orthogonal to `--stack-placement`** —
  registering the server-side stack and placing stakk's stack-info text are separate decisions
  (native + comment is valid while GitHub's stack map is not rendered everywhere: mobile, notification emails,
  third-party UIs).
  The `auto-comment`/`auto-body` placements resolve the redundancy per run instead of forbidding it,
  and an explicit `comment`/`body` choice is never overridden.
  `stack_placement` already defaults to `auto-comment` —
  extensionally identical to `comment` while `native_stacks` is `ignore`
  (its default),
  so the flip is not a behavior change and not a semver break —
  and the intended GA change is a single default flip of `native_stacks` to `auto`: native rendering where enabled,
  stack comments everywhere else, never both.
  `docs/stability.md` exempts this one default from the semver guard, so the flip can land in a minor release,
  and the `--native-stacks` help, `docs/config.md`, `docs/template.md` and the README all say so —
  keep those five in step when the default moves.
- **`--native-stacks` reuses the placement vocabulary** — its members are `on`/`auto`/`none`/`ignore`,
  where `none` and `ignore` follow the same rule as their `--stack-placement` namesakes:
  `none` registers nothing *and* dissolves the server-side stacks containing submitted PRs
  (`dissolve_stacks_holding`, before the push loop — covers single-PR submissions too, and never fails the submit:
  `StacksUnavailable` means nothing is standing, anything else is an advisory warning),
  while `ignore` never touches the stack API.
  There is deliberately no `off`: next to `none` it would invite "what's the difference?".
- **Native stacks layer on, not replace** — GitHub's native stack sits on top of chained base branches
  (`POST /stacks` rejects PR lists that do not chain base→head),
  so the execute phase (interleaved push → base update → create) runs unchanged and remains the thing
  that produces what the stack API requires.
  The one thing that runs ahead of it is a dissolve: GitHub refuses to change the base of a stack member
  (`Cannot change the base branch because the pull request is part of a stack`),
  so under `on`/`auto` every stack holding a PR with `needs_base_update` is unstacked (`dissolve_stacks_holding`)
  before the loop, and the reconcile after it builds the desired stack from scratch.
  Stacks holding no retargeted PR are left for the reconcile to judge.
  `ignore` skips the dissolve, so there a restructured native stack fails with `base_update_failed`.
  The mock forge refuses base updates on members of an undissolved stack, which is what pins the ordering.
  GitHub takes over *merge-time* sequencing
  (retarget + cascade rebase);
  stakk keeps *submit-time* sequencing, since auto-retargeting fires on merge, not on force-push.
- **Reconcile before placement, no probe** —
  the native reconcile step precedes the text-placement step
  so the auto placements resolve on what actually happened on the server rather than on a prediction;
  the probe endpoint's 404 semantics were never observable on github.com
  (the preview rolled out everywhere), and the reconcile's first call answers the same question for free.
- **Single-PR submissions skip the stack registration** — one PR is not a stack, mirroring the stack comment rule;
  a stale server-side stack containing that PR is left alone.
  Exception: the `none` retirement runs for single-PR submissions too —
  that stale stack is exactly what it exists to remove, mirroring how placement `none` cleans up single PRs.
- **`--dry-run` not in env vars** — one-off decision, surprising as a default.
- **Selection flags not in env vars/config** — `--keep`, `--new`, `--new-auto`,
  `--new-command` are per-invocation decisions like `--dry-run`;
  a persisted default would silently change what gets submitted.
  CLI + README touchpoints only (deliberate exception to the four-touchpoint rule).
- **Generic `Jj<R: JjRunner>`** — zero-cost dispatch, edition 2024 async traits.
- **Three-phase submission** — analyze → plan (queries forge) → execute.
  All repo mutations (bookmark creation, pushes) live in execute, so `--dry-run` —
  which returns after printing the plan — writes nothing.
  Analyze is not side-effect-free: a configured `--bookmark-command` runs during selection, under `--dry-run` too.
- **ratatui over inquire** — visual graph rendering, bookmark assignment TUI.
- **minijinja for stack comments** — customizable templates, metadata outside template.
- **Interleaved push+update** — `execute_submission_plan` processes each bookmark sequentially
  (push, update base, create PR) trunk-to-leaf to prevent GitHub from auto-closing PRs during stack reorders.
  Pipelining is not safe.
