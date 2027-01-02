# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.16](https://github.com/glennib/stakk/compare/v3.0.15...v3.0.16) - 2027-01-02

### Other

- *(deps)* update rust crate thiserror to v2.0.32 ([#471](https://github.com/glennib/stakk/pull/471))
- upgrade rumdl

## [3.0.15](https://github.com/glennib/stakk/compare/v3.0.14...v3.0.15) - 2027-01-01

### Fixed

- keep commands in rendered errors on one line
- *(jj)* include shell-quoted commands in parse diagnostics

### Other

- *(deps)* update rust crate thiserror to v2.0.31 ([#469](https://github.com/glennib/stakk/pull/469))
- *(deps)* update rust crate jiff to v1.2.0 ([#468](https://github.com/glennib/stakk/pull/468))
- *(deps)* update rust crate thiserror to v2.0.30 ([#467](https://github.com/glennib/stakk/pull/467))
- *(deps)* update rust crate thiserror to v2.0.28 ([#466](https://github.com/glennib/stakk/pull/466))
- *(deps)* update rust crate serde_json to v1.0.158 ([#465](https://github.com/glennib/stakk/pull/465))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.155 ([#464](https://github.com/glennib/stakk/pull/464))
- *(deps)* update rust crate reqwest to v0.13.6 ([#463](https://github.com/glennib/stakk/pull/463))
- *(deps)* update rust crate octocrab to v0.55.7 ([#462](https://github.com/glennib/stakk/pull/462))
- *(deps)* update rust crate thiserror to v2.0.27 ([#461](https://github.com/glennib/stakk/pull/461))
- *(deps)* update rust crate tokio to v1.55.1 ([#460](https://github.com/glennib/stakk/pull/460))
- *(deps)* update dependency cargo:release-plz to v0.5.1 ([#459](https://github.com/glennib/stakk/pull/459))
- *(deps)* update rust crate thiserror to v2.0.24 ([#457](https://github.com/glennib/stakk/pull/457))
- *(deps)* update rust crate thiserror to v2.0.22 ([#456](https://github.com/glennib/stakk/pull/456))
- *(deps)* update rust crate tokio to v1.55.0 ([#455](https://github.com/glennib/stakk/pull/455))
- *(deps)* update dependency cargo-binstall to v1.31.0 ([#454](https://github.com/glennib/stakk/pull/454))
- *(deps)* update rust crate octocrab to v0.55.6 ([#452](https://github.com/glennib/stakk/pull/452))
- *(deps)* update dependency uv to v0.14.0 ([#451](https://github.com/glennib/stakk/pull/451))
- *(deps)* update dependency uv to v0.13.17 ([#448](https://github.com/glennib/stakk/pull/448))
- *(deps)* update dependency uv to v0.13.16 ([#446](https://github.com/glennib/stakk/pull/446))

## [3.0.14](https://github.com/glennib/stakk/compare/v3.0.13...v3.0.14) - 2026-12-15

### Fixed

- *(deps)* switch the rustls crypto provider from ring to aws-lc-rs

### Other

- *(deps)* lock file maintenance ([#442](https://github.com/glennib/stakk/pull/442))

## [3.0.13](https://github.com/glennib/stakk/compare/v3.0.12...v3.0.13) - 2026-12-15

### Fixed

- *(deps)* update rust crate octocrab to 0.55.0 ([#434](https://github.com/glennib/stakk/pull/434))

### Other

- *(deps)* update dependency cargo:cargo-nextest to v0.9.154 ([#443](https://github.com/glennib/stakk/pull/443))
- *(deps)* update dependency cargo-binstall to v1.30.0 ([#441](https://github.com/glennib/stakk/pull/441))
- *(deps)* update dependency uv to v0.13.15 ([#440](https://github.com/glennib/stakk/pull/440))
- *(deps)* update rust crate tokio to v1.54.2 ([#439](https://github.com/glennib/stakk/pull/439))
- *(deps)* update dependency rumdl to v0.4.2 ([#438](https://github.com/glennib/stakk/pull/438))
- *(deps)* update dependency uv to v0.13.14 ([#437](https://github.com/glennib/stakk/pull/437))
- *(deps)* update rust crate octocrab to v0.55.5 ([#435](https://github.com/glennib/stakk/pull/435))
- *(deps)* update rust crate jiff to v1.1.1 ([#433](https://github.com/glennib/stakk/pull/433))
- *(deps)* update rust crate serde to v1.0.230 ([#432](https://github.com/glennib/stakk/pull/432))
- *(deps)* update dependency rumdl to v0.4.1 ([#431](https://github.com/glennib/stakk/pull/431))

## [3.0.12](https://github.com/glennib/stakk/compare/v3.0.11...v3.0.12) - 2026-12-08

### Other

- *(deps)* update dependency rumdl to v0.4.0 ([#427](https://github.com/glennib/stakk/pull/427))
- *(deps)* update dependency jj to v0.48.0 ([#426](https://github.com/glennib/stakk/pull/426))
- *(deps)* update rust crate serde_json to v1.0.157 ([#424](https://github.com/glennib/stakk/pull/424))
- *(deps)* update dependency cargo:release-plz to v0.5.0 ([#425](https://github.com/glennib/stakk/pull/425))

## [3.0.11](https://github.com/glennib/stakk/compare/v3.0.10...v3.0.11) - 2026-12-07

### Fixed

- read every page of a GitHub PR's comments
- retire a leftover body fence whenever the stack comment exists
- skip the old-comment lookup on PRs created in the same run
- report old stack comments removed in body mode
- serialize Forgejo writes and skip unchanged stack overviews

### Other

- *(deps)* update dependency rumdl to v0.3.11 ([#419](https://github.com/glennib/stakk/pull/419))
- *(deps)* update dependency uv to v0.13.13 ([#420](https://github.com/glennib/stakk/pull/420))
- pluralise the body-mode stack summary with PR(s)
- apply nightly rustfmt to the old-comment warning
- *(deps)* lock file maintenance ([#417](https://github.com/glennib/stakk/pull/417))
- *(deps)* update dependency rumdl to v0.3.10 ([#416](https://github.com/glennib/stakk/pull/416))
- *(deps)* update dependency cargo-binstall to v1.29.0 ([#415](https://github.com/glennib/stakk/pull/415))
- *(deps)* update dependency rumdl to v0.3.9 ([#414](https://github.com/glennib/stakk/pull/414))
- *(deps)* update dependency rumdl to v0.3.7 ([#413](https://github.com/glennib/stakk/pull/413))
- *(deps)* update rust crate toml to v1.2.3 ([#407](https://github.com/glennib/stakk/pull/407))
- *(deps)* update rust crate clap to v4.6.10 ([#403](https://github.com/glennib/stakk/pull/403))
- *(deps)* update dependency rumdl to v0.3.6 ([#399](https://github.com/glennib/stakk/pull/399))
- *(deps)* update dependency uv to v0.13.10 ([#412](https://github.com/glennib/stakk/pull/412))
- *(deps)* update rust crate jiff to v1.0.3 ([#411](https://github.com/glennib/stakk/pull/411))
- *(deps)* lock file maintenance ([#409](https://github.com/glennib/stakk/pull/409))

## [3.0.10](https://github.com/glennib/stakk/compare/v3.0.9...v3.0.10) - 2026-11-22

### Fixed

- *(deps)* update rust crate jiff to v1

### Other

- *(deps)* update dependency uv to v0.13.8 ([#398](https://github.com/glennib/stakk/pull/398))
- *(deps)* update dependency cargo-binstall to v1.28.0 ([#408](https://github.com/glennib/stakk/pull/408))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.152 ([#400](https://github.com/glennib/stakk/pull/400))
- rumdl upgrade
- cargo update
- fix clippy lints
- *(deps)* update rust crate jiff to v0.2.43 ([#397](https://github.com/glennib/stakk/pull/397))
- *(deps)* update dependency cargo-binstall to v1.27.0 ([#396](https://github.com/glennib/stakk/pull/396))
- *(deps)* update dependency rumdl to v0.3.3 ([#369](https://github.com/glennib/stakk/pull/369))
- *(deps)* update rust crate jiff to v0.2.42 ([#395](https://github.com/glennib/stakk/pull/395))
- *(deps)* lock file maintenance ([#394](https://github.com/glennib/stakk/pull/394))

## [3.0.9](https://github.com/glennib/stakk/compare/v3.0.8...v3.0.9) - 2026-11-07

### Other

- *(deps)* update rust crate jiff to v0.2.40 ([#391](https://github.com/glennib/stakk/pull/391))
- move aarch64-apple-darwin off the retired macos-14 runner
- *(deps)* update rust crate minijinja to v3.1.0 ([#390](https://github.com/glennib/stakk/pull/390))
- *(deps)* update rust crate toml to v1.2.1 ([#389](https://github.com/glennib/stakk/pull/389))
- *(deps)* update dependency jj to v0.47.1 ([#388](https://github.com/glennib/stakk/pull/388))
- upgrade rumdl and fmt docs

## [3.0.8](https://github.com/glennib/stakk/compare/v3.0.7...v3.0.8) - 2026-11-04

### Fixed

- *(jj)* take the default branch from the bookmark trunk() names

### Other

- *(deps)* hold jj at 0.46.0
- *(deps)* update dependency jj to v0.47.0 ([#385](https://github.com/glennib/stakk/pull/385))
- *(deps)* update rust crate toml to v1.2.0 ([#384](https://github.com/glennib/stakk/pull/384))
- *(deps)* update dependency uv to v0.13.7 ([#383](https://github.com/glennib/stakk/pull/383))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.151 ([#381](https://github.com/glennib/stakk/pull/381))

## [3.0.7](https://github.com/glennib/stakk/compare/v3.0.6...v3.0.7) - 2026-11-02

### Other

- *(deps)* update rust crate jiff to v0.2.39 ([#380](https://github.com/glennib/stakk/pull/380))
- *(deps)* update dependency cargo:release-plz to v0.4.3 ([#379](https://github.com/glennib/stakk/pull/379))
- *(deps)* update dependency cargo:cargo-dist to v0.34.0 ([#378](https://github.com/glennib/stakk/pull/378))
- *(deps)* update dependency cargo:cargo-dist to v0.33.1 ([#377](https://github.com/glennib/stakk/pull/377))
- *(deps)* lock file maintenance ([#376](https://github.com/glennib/stakk/pull/376))
- *(deps)* update rust crate octocrab to v0.54.9 ([#375](https://github.com/glennib/stakk/pull/375))
- *(deps)* update rust crate octocrab to v0.54.8 ([#374](https://github.com/glennib/stakk/pull/374))
- *(deps)* update dependency cargo-binstall to v1.26.2 ([#373](https://github.com/glennib/stakk/pull/373))
- *(deps)* update rust crate minijinja to v3.0.5 ([#372](https://github.com/glennib/stakk/pull/372))
- *(deps)* update rust crate octocrab to v0.54.7 ([#371](https://github.com/glennib/stakk/pull/371))
- *(deps)* update rust crate octocrab to v0.54.6 ([#370](https://github.com/glennib/stakk/pull/370))
- *(deps)* update dependency cargo:release-plz to v0.4.2 ([#368](https://github.com/glennib/stakk/pull/368))
- *(deps)* update rust crate minijinja to v3.0.4 ([#367](https://github.com/glennib/stakk/pull/367))
- *(deps)* update dependency uv to v0.13.6 ([#366](https://github.com/glennib/stakk/pull/366))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.150 ([#365](https://github.com/glennib/stakk/pull/365))
- *(deps)* lock file maintenance ([#363](https://github.com/glennib/stakk/pull/363))
- *(deps)* update dependency cargo:release-plz to v0.4.1 ([#362](https://github.com/glennib/stakk/pull/362))
- *(deps)* update dependency cargo-binstall to v1.26.1 ([#361](https://github.com/glennib/stakk/pull/361))
- *(deps)* update rust crate minijinja to v3.0.3 ([#360](https://github.com/glennib/stakk/pull/360))
- *(deps)* update dependency cargo:release-plz to v0.4.0 ([#358](https://github.com/glennib/stakk/pull/358))
- *(deps)* update rust crate minijinja to v3.0.2 ([#357](https://github.com/glennib/stakk/pull/357))
- *(deps)* update dependency uv to v0.13.5 ([#356](https://github.com/glennib/stakk/pull/356))
- *(deps)* update rust crate tokio to v1.54.1 ([#355](https://github.com/glennib/stakk/pull/355))
- *(deps)* update dependency cargo:cargo-edit to v0.13.14 ([#354](https://github.com/glennib/stakk/pull/354))
- *(deps)* update dependency cargo:release-plz to v0.3.174 ([#353](https://github.com/glennib/stakk/pull/353))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.149 ([#352](https://github.com/glennib/stakk/pull/352))
- *(deps)* update dependency uv to v0.13.4 ([#351](https://github.com/glennib/stakk/pull/351))
- *(deps)* update rust crate tokio to v1.54.0 ([#350](https://github.com/glennib/stakk/pull/350))
- *(deps)* update dependency uv to v0.13.3 ([#349](https://github.com/glennib/stakk/pull/349))
- *(deps)* update dependency cargo:release-plz to v0.3.173 ([#348](https://github.com/glennib/stakk/pull/348))
- *(deps)* lock file maintenance ([#347](https://github.com/glennib/stakk/pull/347))
- *(deps)* update dependency cargo-binstall to v1.26.0 ([#346](https://github.com/glennib/stakk/pull/346))
- *(deps)* update dependency rumdl to v0.3.0 ([#345](https://github.com/glennib/stakk/pull/345))
- *(deps)* update rust crate octocrab to v0.54.5 ([#344](https://github.com/glennib/stakk/pull/344))
- *(deps)* update rust crate minijinja to v3.0.1 ([#342](https://github.com/glennib/stakk/pull/342))
- *(deps)* update rust crate rustls to v0.23.46 ([#341](https://github.com/glennib/stakk/pull/341))
- *(deps)* update dependency uv to v0.13.1 ([#340](https://github.com/glennib/stakk/pull/340))
- *(deps)* update rust crate tokio to v1.53.3 ([#339](https://github.com/glennib/stakk/pull/339))
- *(deps)* update rust crate octocrab to v0.54.4 ([#338](https://github.com/glennib/stakk/pull/338))
- *(deps)* update dependency cargo:release-plz to v0.3.172 ([#337](https://github.com/glennib/stakk/pull/337))
- *(deps)* lock file maintenance ([#334](https://github.com/glennib/stakk/pull/334))
- *(deps)* update rust crate serde_json to v1.0.154 ([#333](https://github.com/glennib/stakk/pull/333))
- *(deps)* update rust crate serde_json to v1.0.152 ([#332](https://github.com/glennib/stakk/pull/332))
- *(deps)* update dependency cargo-binstall to v1.25.3 ([#331](https://github.com/glennib/stakk/pull/331))
- *(deps)* update dependency cargo:release-plz to v0.3.171 ([#330](https://github.com/glennib/stakk/pull/330))
- *(deps)* update dependency uv to v0.13.0 ([#329](https://github.com/glennib/stakk/pull/329))
- *(deps)* update dependency rumdl to v0.2.79 ([#327](https://github.com/glennib/stakk/pull/327))

## [3.0.6](https://github.com/glennib/stakk/compare/v3.0.5...v3.0.6) - 2026-10-09

3.0.5 was published to crates.io, but its release failed before building any binaries,
so this is the first release with prebuilt binaries since 3.0.4.
If you install those, the [3.0.5 notes](https://github.com/glennib/stakk/releases/tag/v3.0.5) apply to this upgrade too:
stack comments are rendered with minijinja 3, which can change how a custom `--template-path` template renders.

On Windows, stakk now writes stack comments with LF line endings, like on every other platform.
Earlier Windows binaries were built from a CRLF checkout and wrote `\r\n` into them.

### Fixed

- check text files out with LF on every platform
- *(deps)* drop octocrab's aws-lc-rs JWT backend to fix the Windows release

### Other

- make `mise install` work on every release target
- print empty output with `printf`, not `echo -n`
- run lints, tests and build on every release target

## [3.0.5](https://github.com/glennib/stakk/compare/v3.0.4...v3.0.5) - 2026-10-09

Stack comments are now rendered with minijinja 3.
The built-in template renders exactly as before,
but a custom `--template-path` template may not, because minijinja 3 brings several operators and filters closer to Jinja2:

- printing a whole object (`{{ entry }}`, `{{ stack }}`) uses Python-style single quotes;
- `tojson` puts a space after commas and colons;
- `title` only starts a word after whitespace or one of `-([{<`, so `"don't" | title` is `Don't`, not `Don'T`;
- booleans count as numbers, `round` rounds half to even, `//` and `%` floor like Python,
  and division by zero is an error.

The full list is in minijinja's [3.0.0 changelog](https://github.com/mitsuhiko/minijinja/blob/main/CHANGELOG.md#300).
`docs/stability.md` now lists the template language as not stable:
it follows the minijinja version stakk is built with, so a release that updates minijinja may change how a template renders.
The render context stays under the contract.

### Fixed

- *(deps)* update minijinja to v3

### Other

- *(deps)* update rust crate toml to v1.1.8 ([#325](https://github.com/glennib/stakk/pull/325))
- *(deps)* update dependency uv to v0.12.24 ([#324](https://github.com/glennib/stakk/pull/324))

## [3.0.4](https://github.com/glennib/stakk/compare/v3.0.3...v3.0.4) - 2026-10-08

### Other

- *(deps)* update dependency cargo:cargo-nextest to v0.9.148 ([#320](https://github.com/glennib/stakk/pull/320))
- *(deps)* update rust crate toml to v1.1.7 ([#319](https://github.com/glennib/stakk/pull/319))
- *(deps)* update dependency cargo:release-plz to v0.3.170 ([#317](https://github.com/glennib/stakk/pull/317))
- *(deps)* update dependency jj to v0.46.0 ([#318](https://github.com/glennib/stakk/pull/318))
- *(deps)* update rust crate jiff to v0.2.38 ([#316](https://github.com/glennib/stakk/pull/316))
- *(deps)* update dependency cargo-binstall to v1.25.2 ([#315](https://github.com/glennib/stakk/pull/315))
- *(deps)* lock file maintenance ([#313](https://github.com/glennib/stakk/pull/313))
- *(deps)* update dependency uv to v0.12.23 ([#312](https://github.com/glennib/stakk/pull/312))
- *(deps)* update dependency cargo-binstall to v1.25.1 ([#311](https://github.com/glennib/stakk/pull/311))
- *(deps)* update rust crate tokio to v1.53.2 ([#310](https://github.com/glennib/stakk/pull/310))
- *(deps)* update rust crate insta to v1.49.0 ([#309](https://github.com/glennib/stakk/pull/309))
- *(deps)* update dependency cargo-binstall to v1.25.0 ([#308](https://github.com/glennib/stakk/pull/308))
- *(deps)* update dependency uv to v0.12.22 ([#307](https://github.com/glennib/stakk/pull/307))
- *(clippy)* allow `assert_is_empty`

## [3.0.3](https://github.com/glennib/stakk/compare/v3.0.2...v3.0.3) - 2026-10-01

### Fixed

- *(select)* try every TF-IDF variation before `--new-auto` falls back

### Other

- *(deps)* update dependency uv to v0.12.21 ([#305](https://github.com/glennib/stakk/pull/305))
- *(deps)* update dependency rumdl to v0.2.78 ([#304](https://github.com/glennib/stakk/pull/304))
- *(deps)* update dependency uv to v0.12.20 ([#302](https://github.com/glennib/stakk/pull/302))

## [3.0.2](https://github.com/glennib/stakk/compare/v3.0.1...v3.0.2) - 2026-09-28

### Fixed

- *(submit)* name the real cause in the base_update_failed help
- *(submit)* dissolve native stacks before retargeting their members

### Other

- mark the short_change_id schema rework for the next major
- *(agents)* warn that short_change_id is jj's shortest prefix
- *(deps)* lock file maintenance ([#298](https://github.com/glennib/stakk/pull/298))
- *(deps)* update dependency cargo-binstall to v1.24.0 ([#297](https://github.com/glennib/stakk/pull/297))
- *(deps)* update dependency uv to v0.12.19 ([#296](https://github.com/glennib/stakk/pull/296))
- *(deps)* update rust crate thiserror to v2.0.21 ([#295](https://github.com/glennib/stakk/pull/295))
- *(deps)* update dependency rumdl to v0.2.77 ([#294](https://github.com/glennib/stakk/pull/294))
- *(deps)* update dependency uv to v0.12.18 ([#293](https://github.com/glennib/stakk/pull/293))
- *(deps)* update dependency rumdl to v0.2.76 ([#292](https://github.com/glennib/stakk/pull/292))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.146 ([#290](https://github.com/glennib/stakk/pull/290))

## [3.0.1](https://github.com/glennib/stakk/compare/v3.0.0...v3.0.1) - 2026-09-21

### Other

- *(nix)* package stakk as a flake, built in CI
- *(deps)* lock file maintenance ([#288](https://github.com/glennib/stakk/pull/288))
- *(deps)* update dependency rumdl to v0.2.75 ([#287](https://github.com/glennib/stakk/pull/287))
- *(deps)* update dependency cargo:release-plz to v0.3.169 ([#286](https://github.com/glennib/stakk/pull/286))
- *(deps)* update dependency uv to v0.12.17 ([#285](https://github.com/glennib/stakk/pull/285))
- *(deps)* update dependency rumdl to v0.2.74 ([#284](https://github.com/glennib/stakk/pull/284))
- *(deps)* update dependency uv to v0.12.16 ([#283](https://github.com/glennib/stakk/pull/283))
- *(deps)* update dependency cargo:release-plz to v0.3.168 ([#282](https://github.com/glennib/stakk/pull/282))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.145 ([#280](https://github.com/glennib/stakk/pull/280))
- *(config)* date the `STAKK_GITHUB_HOST` entry to v3.0.0

## [3.0.0](https://github.com/glennib/stakk/compare/v2.6.0...v3.0.0) - 2026-09-16

stakk submits to Forgejo — codeberg.org or a self-hosted instance — as well as to GitHub,
and decides which forge a remote is on from its host instead of assuming GitHub.
Everything `submit` does on GitHub works on Forgejo except native stacks, which Forgejo does not have.
`FORGEJO_TOKEN` is the only token source there.

The forge is decided in this order: `--forge` (`STAKK_FORGE`, `forge` in `stakk.toml`);
the built-in hosts, where github.com is GitHub, codeberg.org is Forgejo,
and bitbucket.org and gitlab.com are refused by name;
the host table `--host HOST=FORGE`, `STAKK_HOSTS`, `hosts` in `stakk.toml` and `GH_HOST`;
then an unauthenticated probe for a host none of that names, which prints the `hosts` entry that skips it next time.
`stakk graph` never probes.

The breaks follow from that: `--github-host` named a host and assumed a forge, so it becomes the `hosts` table,
and the graph JSON can no longer have a field called `github`.
Two unrelated removals are collected here because a major was open —
the `show` alias of `stakk graph`, and the two graph JSON fields that reported more than an offline document knows.

### Migrating from v2

| v2                                     | v3                                                                         |
| -------------------------------------- | -------------------------------------------------------------------------- |
| `stakk` / `stakk submit`               | unchanged — TUI                                                            |
| `stakk show` (any flags)               | `stakk graph`, or `stakk g` — flags and output unchanged                   |
| `--github-host HOST`                   | `--host HOST=github` (repeatable, global)                                  |
| `STAKK_GITHUB_HOST=HOST`               | `STAKK_HOSTS=HOST=github` (comma-separated for several)                    |
| `github_host = "HOST"`                 | `hosts = { "HOST" = "github" }`                                            |
| `GH_HOST`                              | unchanged — read as an implicit GitHub entry below the rest                |
| `.remotes[].github`                    | `.remotes[].repo`, for any forge, with `.remotes[].host` beside it         |
| `.segments[].bookmarks[].remote_state` | removed — `stakk submit --dry-run` answers it against the real remote      |
| `.excluded_head_count`                 | `.excluded_heads[]` of `{change_id, short_change_id}`; count is its length |
| `schema_version: 2`                    | `schema_version: 3`                                                        |

A stale `STAKK_GITHUB_HOST` warns on stderr and names its replacement; a stale `github_host` key fails loudly,
since `Config` denies unknown fields.
The 1.x warnings for `STAKK_DRAFT` and `STAKK_TEMPLATE` are gone; the table keeps an entry for two majors at most.

Diagnostic codes are not stable surface, and these changed because their names said "GitHub"
where the check is now forge-neutral:
`stakk::remote::not_github` is `stakk::remote::not_a_repo_url`;
`stakk::remote::no_github` and `stakk::remote::host_not_configured` are replaced by `stakk::detect::unknown_forge`,
`stakk::detect::ambiguous_forge` and `stakk::detect::unsupported_forge`;
`stakk::auth::no_forgejo_token` is new.

`docs/stability.md` now exempts the `native_stacks` default from the semver guard,
so it may change from `ignore` to `auto` in a minor release once GitHub's stacked pull requests leave public preview.
It also puts the stack-comment template's render context under the contract:
names may be added in any release, but renaming, removing or reordering them needs a major.

### Added

- *(graph)* [**breaking**] remove `remote_state` from the graph document
- *(graph)* [**breaking**] report excluded heads by change id
- *(cli)* [**breaking**] remove the `show` alias of `stakk graph`
- *(forge)* [**breaking**] add Forgejo support

### Other

- *(deps)* update rust crate rustls to v0.23.45 ([#278](https://github.com/glennib/stakk/pull/278))
- name Forgejo in the crate description
- *(stability)* put the template render context under the contract
- *(config)* drop the 1.x removed-variable warnings
- *(stability)* let the `native_stacks` default flip in a minor
- *(e2e)* black-box suite against a throwaway Forgejo
- *(deps)* update rust crate clap_complete to v4.6.11 ([#274](https://github.com/glennib/stakk/pull/274))
- *(deps)* update dependency uv to v0.12.15 ([#273](https://github.com/glennib/stakk/pull/273))
- *(deps)* update dependency uv to v0.12.14 ([#272](https://github.com/glennib/stakk/pull/272))
- *(deps)* update rust crate clap to v4.6.7 ([#270](https://github.com/glennib/stakk/pull/270))
- *(deps)* update rust crate clap_complete to v4.6.10 ([#271](https://github.com/glennib/stakk/pull/271))
- *(deps)* update rust crate octocrab to v0.54.2 ([#269](https://github.com/glennib/stakk/pull/269))
- *(deps)* lock file maintenance ([#268](https://github.com/glennib/stakk/pull/268))
- *(deps)* update rust crate textwrap to v0.16.4 ([#267](https://github.com/glennib/stakk/pull/267))
- *(deps)* update dependency cargo:release-plz to v0.3.167 ([#266](https://github.com/glennib/stakk/pull/266))
- *(deps)* update dependency cargo:release-plz to v0.3.166 ([#265](https://github.com/glennib/stakk/pull/265))
- *(cli)* replace declaration-echo tests with clap's self-check
- *(deps)* update rust crate jiff to v0.2.37 ([#264](https://github.com/glennib/stakk/pull/264))
- *(deps)* update dependency rumdl to v0.2.73 ([#263](https://github.com/glennib/stakk/pull/263))
- *(deps)* update dependency rumdl to v0.2.72 ([#262](https://github.com/glennib/stakk/pull/262))
- *(deps)* update rust crate toml to v1.1.6 ([#261](https://github.com/glennib/stakk/pull/261))
- *(deps)* update dependency uv to v0.12.13 ([#260](https://github.com/glennib/stakk/pull/260))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.144 ([#259](https://github.com/glennib/stakk/pull/259))
- *(deps)* update dependency rumdl to v0.2.71 ([#258](https://github.com/glennib/stakk/pull/258))
- *(deps)* update dependency cargo:release-plz to v0.3.165 ([#257](https://github.com/glennib/stakk/pull/257))
- *(deps)* update rust crate console to v0.16.6 ([#256](https://github.com/glennib/stakk/pull/256))
- *(deps)* update dependency rumdl to v0.2.70 ([#255](https://github.com/glennib/stakk/pull/255))
- *(deps)* update rust crate textwrap to v0.16.3 ([#253](https://github.com/glennib/stakk/pull/253))
- *(deps)* update dependency uv to v0.12.12 ([#252](https://github.com/glennib/stakk/pull/252))

## [2.6.0](https://github.com/glennib/stakk/compare/v2.5.1...v2.6.0) - 2026-09-09

### Added

- *(submit)* add short forms for the selection flags
- *(submit)* refuse undescribed commits before touching the repo

### Fixed

- *(submit)* roll back unpushed bookmarks when a run fails

### Other

- *(deps)* update dependency cargo:release-plz to v0.3.164 ([#251](https://github.com/glennib/stakk/pull/251))
- *(deps)* update dependency rumdl to v0.2.69 ([#250](https://github.com/glennib/stakk/pull/250))
- *(deps)* update dependency cargo:release-plz to v0.3.163 ([#249](https://github.com/glennib/stakk/pull/249))
- *(deps)* update dependency uv to v0.12.11 ([#248](https://github.com/glennib/stakk/pull/248))
- *(deps)* update dependency rumdl to v0.2.68 ([#246](https://github.com/glennib/stakk/pull/246))

## [2.5.1](https://github.com/glennib/stakk/compare/v2.5.0...v2.5.1) - 2026-09-07

### Other

- compress the README and every docs/ topic for their readers
- *(deps)* update dependency rumdl to v0.2.64 ([#240](https://github.com/glennib/stakk/pull/240))
- *(deps)* lock file maintenance ([#244](https://github.com/glennib/stakk/pull/244))
- *(deps)* update dependency cargo:release-plz to v0.3.162 ([#243](https://github.com/glennib/stakk/pull/243))
- *(deps)* update dependency cargo-binstall to v1.23.0 ([#242](https://github.com/glennib/stakk/pull/242))
- *(deps)* update dependency uv to v0.12.10 ([#241](https://github.com/glennib/stakk/pull/241))
- *(deps)* update dependency cargo:release-plz to v0.3.161 ([#239](https://github.com/glennib/stakk/pull/239))

## [2.5.0](https://github.com/glennib/stakk/compare/v2.4.1...v2.5.0) - 2026-09-02

### Added

- *(select)* resolve REV as a jj revset

### Other

- *(deps)* update dependency rumdl to v0.2.63 ([#236](https://github.com/glennib/stakk/pull/236))
- *(stability)* let diagnostic codes change in minor releases
- *(deps)* update dependency uv to v0.12.9 ([#234](https://github.com/glennib/stakk/pull/234))

## [2.4.1](https://github.com/glennib/stakk/compare/v2.4.0...v2.4.1) - 2026-09-01

### Other

- *(cli)* group flags under help headings

## [2.4.0](https://github.com/glennib/stakk/compare/v2.3.0...v2.4.0) - 2026-09-01

### Added

- *(cli)* default `--stack-placement` to `auto-comment`
- *(forge)* integrate GitHub's native stacked pull requests (`--native-stacks`)

### Other

- update gif
- *(deps)* update dependency uv to v0.12.8 ([#230](https://github.com/glennib/stakk/pull/230))

## [2.3.0](https://github.com/glennib/stakk/compare/v2.2.1...v2.3.0) - 2026-08-31

### Added

- *(select)* show short change ids in the graph screen

### Other

- *(deps)* lock file maintenance ([#229](https://github.com/glennib/stakk/pull/229))
- *(deps)* update dependency uv to v0.12.7 ([#228](https://github.com/glennib/stakk/pull/228))
- *(deps)* update dependency rumdl to v0.2.62 ([#227](https://github.com/glennib/stakk/pull/227))
- *(deps)* update dependency rumdl to v0.2.61 ([#226](https://github.com/glennib/stakk/pull/226))
- *(deps)* lock file maintenance ([#223](https://github.com/glennib/stakk/pull/223))
- *(deps)* update dependency uv to v0.12.6 ([#224](https://github.com/glennib/stakk/pull/224))

## [2.2.1](https://github.com/glennib/stakk/compare/v2.2.0...v2.2.1) - 2026-08-24

### Fixed

- cargo upgrade
- *(lint)* satisfy clippy 1.98 unused_async_trait_impl in mock runners

### Other

- *(deps)* update dependency cargo-binstall to v1.22.0 ([#221](https://github.com/glennib/stakk/pull/221))
- *(deps)* update dependency rumdl to v0.2.60 ([#220](https://github.com/glennib/stakk/pull/220))
- *(deps)* update dependency rumdl to v0.2.58 ([#219](https://github.com/glennib/stakk/pull/219))
- *(deps)* update dependency rumdl to v0.2.57 ([#218](https://github.com/glennib/stakk/pull/218))
- *(deps)* update dependency rumdl to v0.2.56 ([#216](https://github.com/glennib/stakk/pull/216))

## [2.2.0](https://github.com/glennib/stakk/compare/v2.1.3...v2.2.0) - 2026-08-17

### Added

- *(comment)* mark the top of the stack in the default template

### Other

- *(deps)* lock file maintenance ([#215](https://github.com/glennib/stakk/pull/215))
- upgrade dist

## [2.1.3](https://github.com/glennib/stakk/compare/v2.1.2...v2.1.3) - 2026-08-14

### Fixed

- *(docs)* parse the topic preamble with either line ending

### Other

- *(deps)* update dependency uv to v0.12.5 ([#213](https://github.com/glennib/stakk/pull/213))

## [2.1.2](https://github.com/glennib/stakk/compare/v2.1.1...v2.1.2) - 2026-08-14

### Other

- *(docs)* generate the `stakk docs` topics from the docs/ directory
- *(docs)* snapshot the `stakk docs` index and help output

## [2.1.1](https://github.com/glennib/stakk/compare/v2.1.0...v2.1.1) - 2026-08-14

### Fixed

- *(comment)* render stack entries as list items so GitHub expands the PR links

## [2.1.0](https://github.com/glennib/stakk/compare/v2.0.0...v2.1.0) - 2026-08-14

### Added

- *(cli)* add one-letter aliases for submit, graph and docs
- *(cli)* rename `stakk show` to `stakk graph`

### Other

- *(cli)* rename GraphArgs to RevsetArgs
- move the stability contract into a `stakk docs` topic
- improve README
- *(media)* update gif

## [2.0.0](https://github.com/glennib/stakk/compare/v1.25.0...v2.0.0) - 2026-08-13

v2 is a surface release.
Nothing about how stakk talks to jj or to GitHub changed;
what changed is what you are allowed to type, what the JSON says, and what any of it promises.

Three things drove it.
Issue [#202](https://github.com/glennib/stakk/issues/202) showed that the top-level flatten made subcommand names
shadow bookmark names and let `stakk --draft show` silently open real pull requests.
The `--format=json` document had grown into something an agent pays for on every discovery call.
And the project had never said, out loud, which parts of its surface a script may rely on.

Every worthwhile break was collected into this one release, and the result is smaller than v1 in every direction:
one parse path, one phase-1 constructor, one draft knob, one selection language in which **every PR boundary is named
on the command line**.

`stakk` and `stakk submit` still mean the TUI. If that is how you use it, nothing below applies to you.

### Migrating from v1

| v1                                            | v2                                                                                     |
| --------------------------------------------- | -------------------------------------------------------------------------------------- |
| `stakk`                                       | unchanged — TUI                                                                        |
| `stakk submit`                                | unchanged — TUI                                                                        |
| `stakk <bookmark>` / `stakk -- <bookmark>`    | `stakk submit --keep <b1> … --keep <bookmark>`                                          |
| `stakk submit <bookmark>`                     | same as above                                                                          |
| `stakk submit --keep-all`                     | enumerate the boundaries; `stakk docs scripting` has a jq idiom that generates them     |
| `stakk --dry-run …` (flags before subcommand) | `stakk submit --dry-run …`                                                             |
| `--draft` / `STAKK_DRAFT`                     | `--pr-mode draft` / `STAKK_PR_MODE=draft` / `pr_mode = "draft"`                          |
| `--template` / `STAKK_TEMPLATE` / `template`  | `--template-path` / `STAKK_TEMPLATE_PATH` / `template_path`                              |
| `stakk show --format=json` (full document)    | `stakk show --format=json-full` — sparse is the new `json`                               |
| `.segments[].bookmark_names[]`                | `.segments[].bookmarks[].name`, now with a `remote_state` beside it                      |
| `.excluded_bookmark_count`                    | `.excluded_bookmarks[]` and `.excluded_head_count`                                       |
| `GITHUB_TOKEN` beats `GH_TOKEN` (no gh)       | `GH_TOKEN` beats `GITHUB_TOKEN`, matching the GitHub CLI                                 |
| `stakk auth setup`                            | `stakk docs auth`                                                                       |
| `stakk auth test`                             | `gh auth status --hostname <host>`, or `stakk submit --dry-run` *with selection flags*   |

A stale `stakk.toml` key fails loudly — `Config` denies unknown fields.
A stale `STAKK_DRAFT` or `STAKK_TEMPLATE` in your shell profile now warns on stderr and names its replacement;
see **Added** below for why that one was worth building.

Removed diagnostic codes, for anything matching on them:
`stakk::submit::bookmark_not_found`, `stakk::selection::keep_all_ambiguous`, `stakk::selection::no_marks`.

### Breaking

- **The positional bookmark is gone.**
  No `stakk <bookmark>`, no `stakk submit <bookmark>`, no `stakk -- <bookmark>`.
  Every submission goes through selection: no flags means the TUI, and `--keep`/`--new`/`--new-auto`/`--new-command`
  spell a non-interactive one explicitly.
  Replace `stakk submit BM` with `stakk submit --keep b1 … --keep BM`, naming every bookmarked boundary from trunk
  through `BM` — the same PR set, with colinearity validated instead of the positional's silent first-stack pick.
  This ends the subcommand-shadowing constraint: subcommand and alias names are no longer a compatibility surface,
  because there is no bare form left for a bookmark name to collide with.
- **Submit flags no longer parse before a subcommand.**
  `Cli` no longer flattens `SubmitArgs` at the top level, and `args_conflicts_with_subcommands` went with it.
  `stakk --dry-run` and `stakk --dry-run show` now fail with clap's stock "unexpected argument";
  spell them `stakk submit --dry-run`.
  All three defects in #202 are gone by construction rather than by guard.
  Bare `stakk` is unchanged and still picks up `STAKK_*` variables and config-injected defaults, because its arguments
  come from a real clap parse of the synthetic argv `stakk submit` rather than a hand-built struct.
  The global flags gained placement freedom as a side effect: `--config` and `--github-host` now parse on either side of
  the subcommand, so `stakk --github-host X show` works where it used to hit the conflict error.
- **`--keep-all` is removed.**
  It was the last implicit construct in the selection language and carried the most spec debt: the bare-form ambiguity
  rule, two diagnostics that existed only to report it, and the explicit-beats-bulk skip rule.
  Submitting a whole stack non-interactively is now a `stakk show --format=json` plus `jq` idiom, documented in
  `stakk docs scripting` — one mark per *segment*, not per bookmark name.
  Removal is the safe direction for a major release: re-adding a bulk flag later, this shape or a better one, is free.
- **`--draft` and `STAKK_DRAFT` are removed.**
  The flag duplicated `--pr-mode=draft` with a special override rule — draft-ness won from whichever source set it, even
  over an explicit `--pr-mode regular` — which made `STAKK_DRAFT` impossible to override, only to unset.
  One knob remains, with ordinary CLI > env > config precedence.
- **`--template` is now `--template-path`**, `STAKK_TEMPLATE` is `STAKK_TEMPLATE_PATH`, and the `template` TOML key is
  `template_path`.
  The option takes a path; the old name read as inline template content.
  The rename frees `template` for a possible future inline-template option.
- **`stakk auth` is removed** — `auth setup` was a static wall of `println!`s and `auth test` was a connectivity probe.
  `stakk docs auth` takes over the prose and gains formatting, runtime reflow and a place in the docs index for free.
  To check a token: `gh auth status --hostname <host>`, which resolves it the same way stakk does, or
  `stakk submit --dry-run` *with selection flags* for the whole remote → token → API chain read-only.
  Token *resolution* is untouched; only the subcommand went.
- **`stakk show --format=json` is now a sparse projection**, and `--format=json-full` is the previous document.
  Commit bodies, author blocks and `files[]` dominated the document, and none of them are needed to pinpoint a segment
  and feed `stakk submit`: measured on this repository when the change landed, the full document was 30,665 bytes
  against 5,082 for the sparse projection of the same graph.
  Sparse omits `commit_id`, `description`, `author` and `files[]` per commit; it omits them rather than nulling them.
  Sparse is a strict subset of full *by construction* — one struct whose full-only fields are `Option` with
  `skip_serializing_if`, so there is no second serializer that could drift — and three tests pin the subset, the exact
  key set and the field order.
  `schema_version` is now `2` in both projections.
- **github.com token precedence follows the GitHub CLI.**
  `gh help environment` documents `GH_TOKEN` before `GITHUB_TOKEN`; stakk followed that for Enterprise hosts but
  inverted it for github.com.
  With both variables exported, `gh auth token` returned one and stakk's fallback returned the other, so the same
  environment resolved to two different tokens depending on whether gh happened to be installed.
  The change is visible only when both variables are set *and* gh is absent or unauthenticated for the host; where gh
  answers, its answer already decided.

### Added

- **A stability contract**, in the README rather than a doc topic — because doc-topic text is exactly what it declares
  unstable.
  Semver-guarded: subcommand names and flags, `STAKK_` variables, config keys and their defaults, the `stakk show` JSON
  under its `schema_version`, the `--bookmark-command` payload under its own, diagnostic codes, and exit codes.
  Not guarded: rendered `docs`/`--help` text, pretty output, TUI layout and keybindings, advisory warnings, error
  *wording* (the codes are the contract), and the order of `stacks[]`.
  Raising `MIN_SUPPORTED_JJ_VERSION` is explicitly *not* breaking — the check is warn-only — so a bump can land in the
  release that actually adopts a newer jj. It stays at 0.39.0 here; v2 changes no jj invocation.
- **A warning when a removed `STAKK_` variable is still set.**
  The two halves of a removal fail very differently: a stale TOML key errors and lists the valid ones, while a stale
  variable is simply not read.
  That is worst where it costs most — someone with `STAKK_DRAFT=1` in a shell profile upgrades and opens
  ready-for-review PRs instead of drafts, notifying reviewers, with nothing to undo.
  A warning rather than an error, because stakk cannot know a `STAKK_` variable is still meant for stakk.
  Gated to the paths that submit, so `show`, `docs` and `completions` pay nothing and their stdout stays byte-clean.
- **`stakk show` reports push state.**
  Each segment now carries `bookmarks: [{name, remote_state}]`, where `remote_state` is `unpushed`, `diverged` or
  `synced`, derived offline.
  jj's `synced()` alone cannot carry this — it is false only when a *tracked* remote disagrees, so a never-pushed
  bookmark looks identical to an up-to-date one; the tiebreaker is whether a remote bookmark of the same name sits on
  the segment's boundary commit.
  It describes what a push would do, on *some* remote, and says nothing about pull requests.
- **`committer_timestamp` on every commit, in both projections** — stack order is derived from it, and the document
  previously carried only the *author* timestamp, and only in the full projection, asking consumers to trust an order
  they had no field to reproduce or override.
- **`excluded_bookmarks[]` and `excluded_head_count`** replace `excluded_bookmark_count`, which summed two different
  things: bookmarks excluded by merge taint, and unbookmarked *heads* excluded the same way.
  Heads have no name to report, so a consumer reading the count could not say which bookmarks it had lost.
- **`title` on every commit** — the first line of the message, in both projections. `description` still carries the
  whole message.
- **A `stakk docs auth` topic**, documenting token resolution as what it actually is: delegation-first.
  stakk asks gh; its own environment read is the fallback for when gh is absent or unauthenticated, not a
  lower-priority alternative.
- The non-interactive documentation is split into three topics — `stakk docs agents`, `scripting` and `show` — with a
  worked Python example alongside the jq shortcut.

### Fixed

- **Stacks are ordered by instant, not by timestamp string.**
  `stacks[]` was sorted by lexicographic comparison of RFC 3339 committer timestamps, which carry a UTC offset, so
  `2026-01-01T09:00:00+02:00` and `2026-01-01T08:00:00+01:00` are the same instant and compare unequal — and a later
  instant can sort earlier.
  Any repository with mixed offsets was affected: a laptop that travelled, a CI box in UTC beside local commits,
  collaborators in different zones.
  The TUI already parsed these correctly, which is why only the JSON was wrong.
- **`--format=pretty` no longer hides the exclusion footers when no stack survives.**
  `render_pretty` returned early on an empty `stacks`, so in the one state where the footer *is* the answer — every
  bookmark's history contains a merge — it printed "No bookmark stacks found." and never said why.
- `--format`'s help omitted `committer_timestamp` from the sparse field list, in the first place an agent looks.
- `--keep`'s help and the selection module doc stated only the fold half of the selection rule; commits *above* the
  topmost mark are dropped from the submission, not folded into it.
- `docs/scripting.md`'s Python example printed its own lines after stakk's whenever stdout was a pipe.

### Other

- Documentation says how stack comments are actually identified, that a repo-supplied `stakk.toml` runs with your
  privileges, and what a submission includes, along with ordering and exit codes.
- Internal planning documents and other repo-only files are kept out of the published crate.
- Dead code deleted, and the rule for when a dead-code suppression is legitimate is now written down.
- *(deps)* update dependency uv to v0.12.4 ([#208](https://github.com/glennib/stakk/pull/208))

## [1.25.0](https://github.com/glennib/stakk/compare/v1.24.0...v1.25.0) - 2026-08-13

### Added

- *(remote)* support GitHub Enterprise Server hosts

### Fixed

- point bookmark_not_found at `stakk show`, document subcommand shadowing

### Other

- prune README redundancies and fix docs/ inaccuracies

## [1.24.0](https://github.com/glennib/stakk/compare/v1.23.0...v1.24.0) - 2026-08-13

### Added

- add `stakk docs` subcommand

### Other

- cache cargo artifacts and trim debug info

## [1.23.0](https://github.com/glennib/stakk/compare/v1.22.0...v1.23.0) - 2026-08-13

### Added

- *(comment)* draw the stack graph leaf-first in the default template
- *(cli)* non-interactive stack selection via --keep/--new flags
- *(submit)* make `--dry-run` fully inert by creating bookmarks in execute

### Fixed

- *(select)* check new bookmark names against every local bookmark

### Other

- *(deps)* update dependency rumdl to v0.2.55 ([#197](https://github.com/glennib/stakk/pull/197))
- update
- *(cli)* tighten `--help` text without losing facts
- gate Markdown formatting with rumdl
- document `ignore` placement, missing flags, and rumdl workflow
- use rumdl for formatting
- *(ci)* run ci regardless of base branch
- *(media)* update gif
- *(submit)* drop `analyze_submission`'s test-only folding arm

## [1.22.0](https://github.com/glennib/stakk/compare/v1.21.0...v1.22.0) - 2026-08-12

### Added

- *(show)* jj-log-style graph output and `--format=pretty|json`

### Other

- move graph layout out of select/ into graph/layout

## [1.21.0](https://github.com/glennib/stakk/compare/v1.20.0...v1.21.0) - 2026-08-12

### Added

- *(submit)* add `ignore` stack placement

### Fixed

- submit all bookmarked ancestors when a bookmark is passed explicitly

### Other

- *(deps)* update rust crate minijinja to v2.24.0 ([#187](https://github.com/glennib/stakk/pull/187))
- update gif

## [1.20.0](https://github.com/glennib/stakk/compare/v1.19.0...v1.20.0) - 2026-08-12

### Added

- *(select)* redesign branch-stack screen as jj-log-style single graph

### Fixed

- *(deps)* cargo update

### Other

- *(media)* remove the blank gap and clear-flash from the demo gif
- *(media)* automate README demo-gif recording

## [1.19.0](https://github.com/glennib/stakk/compare/v1.18.0...v1.19.0) - 2026-08-11

### Added

- *(submit)* separate execution output from the plan and persist stack-info status
- *(select)* collapse the TUI viewport on exit and size it per screen

## [1.18.0](https://github.com/glennib/stakk/compare/v1.17.2...v1.18.0) - 2026-08-08

### Added

- allow disabling comments
- *(select)* start bookmark cursor on the leaf row

### Fixed

- *(select)* clarify unchecked commit behavior in bookmark TUI

### Other

- *(deps)* upgrade octocrab to 0.54.1
- *(submit)* tighten the --stack-placement none cleanup path
- *(claude)* realign bookmark row state table
- *(deps)* update rust crate thiserror to v2.0.20 ([#170](https://github.com/glennib/stakk/pull/170))
- *(deps)* update rust crate clap to v4.6.6 ([#167](https://github.com/glennib/stakk/pull/167))
- *(deps)* update rust crate minijinja to v2.23.0 ([#169](https://github.com/glennib/stakk/pull/169))
- *(deps)* update rust crate clap_complete to v4.6.9 ([#168](https://github.com/glennib/stakk/pull/168))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.143 ([#166](https://github.com/glennib/stakk/pull/166))
- *(deps)* update rust crate base64 to v0.23.1 ([#165](https://github.com/glennib/stakk/pull/165))
- *(deps)* update rust crate minijinja to v2.22.0 ([#164](https://github.com/glennib/stakk/pull/164))
- *(deps)* lock file maintenance ([#163](https://github.com/glennib/stakk/pull/163))
- *(deps)* update rust crate clap to v4.6.5 ([#161](https://github.com/glennib/stakk/pull/161))
- *(deps)* update dependency cargo:release-plz to v0.3.160 ([#160](https://github.com/glennib/stakk/pull/160))
- *(deps)* update dependency cargo:cargo-edit to v0.13.13 ([#158](https://github.com/glennib/stakk/pull/158))
- *(deps)* update dependency cargo:cargo-nextest to v0.9.140 ([#159](https://github.com/glennib/stakk/pull/159))

## [1.17.2](https://github.com/glennib/stakk/compare/v1.17.1...v1.17.2) - 2026-07-28

### Fixed

- *(deps)* update rust crate base64 to 0.23.0 ([#152](https://github.com/glennib/stakk/pull/152))

### Other

- *(deps)* update rust crate toml to v1.1.4 ([#155](https://github.com/glennib/stakk/pull/155))
- *(deps)* update rust crate clap_complete to v4.6.8 ([#154](https://github.com/glennib/stakk/pull/154))
- *(deps)* lock file maintenance ([#153](https://github.com/glennib/stakk/pull/153))
- *(deps)* update dependency cargo-binstall to v1.21.1 ([#151](https://github.com/glennib/stakk/pull/151))
- *(deps)* update rust crate tokio to v1.53.1 ([#150](https://github.com/glennib/stakk/pull/150))
- *(deps)* update rust crate serde_json to v1.0.151 ([#149](https://github.com/glennib/stakk/pull/149))
- *(deps)* update rust crate clap to v4.6.3 ([#148](https://github.com/glennib/stakk/pull/148))
- *(deps)* update rust crate thiserror to v2.0.19 ([#147](https://github.com/glennib/stakk/pull/147))
- *(deps)* update rust crate serde to v1.0.229 ([#146](https://github.com/glennib/stakk/pull/146))
- *(deps)* update rust crate futures to v0.3.33 ([#145](https://github.com/glennib/stakk/pull/145))
- *(deps)* update rust crate tokio to v1.53.0 ([#144](https://github.com/glennib/stakk/pull/144))
- *(deps)* update rust crate tokio to v1.52.4 ([#143](https://github.com/glennib/stakk/pull/143))
- *(deps)* update rust crate clap to v4.6.2 ([#142](https://github.com/glennib/stakk/pull/142))
- *(deps)* update dependency cargo-binstall to v1.21.0 ([#141](https://github.com/glennib/stakk/pull/141))

## [1.17.1](https://github.com/glennib/stakk/compare/v1.17.0...v1.17.1) - 2026-06-29

### Other

- *(deps)* lock file maintenance ([#130](https://github.com/glennib/stakk/pull/130))
- *(deps)* update actions/checkout action to v7
- *(deps)* update actions/cache action to v6

## [1.17.0](https://github.com/glennib/stakk/compare/v1.16.3...v1.17.0) - 2026-06-25

### Added

- *(tfidf)* order auto bookmark name terms by occurrence

## [1.16.3](https://github.com/glennib/stakk/compare/v1.16.2...v1.16.3) - 2026-06-22

### Fixed

- stop silently dropping selected bookmarks on jj-immutable revs

### Other

- *(deps)* lock file maintenance ([#126](https://github.com/glennib/stakk/pull/126))
- *(deps)* update dependency cargo-binstall to v1.20.1 ([#125](https://github.com/glennib/stakk/pull/125))
- *(deps)* update rust crate ratatui to v0.30.2 ([#124](https://github.com/glennib/stakk/pull/124))
- *(deps)* update rust crate minijinja to v2.21.0 ([#122](https://github.com/glennib/stakk/pull/122))
- *(deps)* lock file maintenance ([#121](https://github.com/glennib/stakk/pull/121))

## [1.16.2](https://github.com/glennib/stakk/compare/v1.16.1...v1.16.2) - 2026-06-10

### Fixed

- *(submit)* identify the segment in the missing-bookmark error
- *(errors)* add actionable help to auth and jj parse errors
- *(deps)* update rust crate octocrab to 0.53.0 ([#93](https://github.com/glennib/stakk/pull/93))

### Other

- remove remaining future-milestone dead code
- remove dead code and clarify expect() reasons
- *(deps)* update dependency cargo-binstall to v1.20.0 ([#115](https://github.com/glennib/stakk/pull/115))

## [1.16.1](https://github.com/glennib/stakk/compare/v1.16.0...v1.16.1) - 2026-06-08

### Fixed

- standardize capitalization of diagnostic help messages
- *(jj)* drop removed `--allow-new` flag from `jj git push`

## [1.16.0](https://github.com/glennib/stakk/compare/v1.15.0...v1.16.0) - 2026-06-08

### Added

- *(jj)* warn on startup when jj is older than the minimum supported version

## [1.15.0](https://github.com/glennib/stakk/compare/v1.14.1...v1.15.0) - 2026-06-06

### Added

- *(jj)* echo the failing command in jj error messages

## [1.14.1](https://github.com/glennib/stakk/compare/v1.14.0...v1.14.1) - 2026-05-25

### Other

- *(deps)* update rust crate http to v1.4.1 ([#104](https://github.com/glennib/stakk/pull/104))
- *(deps)* lock file maintenance ([#103](https://github.com/glennib/stakk/pull/103))
- *(deps)* update dependency cargo:cargo-dist to 0.32.0 ([#102](https://github.com/glennib/stakk/pull/102))
- *(deps)* update rust crate serde_json to v1.0.150 ([#101](https://github.com/glennib/stakk/pull/101))
- *(deps)* update rust crate minijinja to v2.20.0 ([#100](https://github.com/glennib/stakk/pull/100))
- *(deps)* lock file maintenance ([#99](https://github.com/glennib/stakk/pull/99))
- *(deps)* update rust crate clap_complete to v4.6.5 ([#98](https://github.com/glennib/stakk/pull/98))
- *(deps)* lock file maintenance ([#97](https://github.com/glennib/stakk/pull/97))
- *(deps)* update rust crate clap_complete to v4.6.4 ([#96](https://github.com/glennib/stakk/pull/96))
- *(deps)* update rust crate tokio to v1.52.3 ([#95](https://github.com/glennib/stakk/pull/95))
- *(deps)* update dependency cargo-binstall to v1.19.1 ([#94](https://github.com/glennib/stakk/pull/94))
- *(deps)* update rust crate tokio to v1.52.2 ([#92](https://github.com/glennib/stakk/pull/92))
- *(deps)* lock file maintenance ([#91](https://github.com/glennib/stakk/pull/91))
- *(deps)* update dependency cargo-binstall to v1.19.0 ([#90](https://github.com/glennib/stakk/pull/90))
- *(deps)* update dependency cargo-binstall to v1.18.1 ([#87](https://github.com/glennib/stakk/pull/87))

## [1.14.0](https://github.com/glennib/stakk/compare/v1.13.1...v1.14.0) - 2026-04-28

### Added

- *(submit)* `--trailers <keep|strip>` flag, `STAKK_TRAILERS` env var, and
  `trailers` config field for controlling whether git commit trailers
  (Signed-off-by, Co-authored-by, Refs, etc.) are kept in PR bodies or
  stripped before posting. Closes [#79](https://github.com/glennib/stakk/issues/79).

### Changed

- **Default trailer handling flipped from strip to keep.** v1.13.x stripped
  trailers from PR bodies unconditionally; v1.14 keeps them by default so
  squash-and-merge workflows that derive the merge message from the PR
  description preserve trailers in the merge commit. Set `--trailers strip`
  or `STAKK_TRAILERS=strip` (or `trailers = "strip"` in `stakk.toml`) to
  restore the previous behavior.

### Fixed

- *(submit)* multi-line trailer blocks are no longer mashed into a single
  line by markdown reflow when present in PR bodies.

## [1.13.1](https://github.com/glennib/stakk/compare/v1.13.0...v1.13.1) - 2026-04-28

### Other

- *(deps)* update rust crate tokio to v1.52.1 ([#80](https://github.com/glennib/stakk/pull/80))
- *(renovate)* enable automerge for low-risk updates
- Merge pull request #81 from glennib/renovate/octocrab-0.x-lockfile
- Merge pull request #82 from glennib/renovate/clap_complete-4.x-lockfile
- *(deps)* update rust crate clap_complete to v4.6.3
- fix clippy pedantic warnings

## [1.13.0](https://github.com/glennib/stakk/compare/v1.12.0...v1.13.0) - 2026-04-15

### Added

- strip git commit trailers from PR bodies

### Other

- Merge pull request #76 from glennib/renovate/tokio-1.x-lockfile

## [1.12.0](https://github.com/glennib/stakk/compare/v1.11.0...v1.12.0) - 2026-04-02

### Added

- add --sync-pr-content CLI flag, env var, and config field
- add update_pr_title to Forge trait and implementations

### Other

- add missing diagnostic help messages and sync display test

## [1.11.0](https://github.com/glennib/stakk/compare/v1.10.4...v1.11.0) - 2026-03-23

### Added

- *(cli)* rename --experimental-bookmark-command to --bookmark-command
- *(select)* add schema_version to bookmark command JSON protocol

### Fixed

- *(select)* add command-level timeout, timeout error, and multiline detection for bookmark commands

### Other

- polish help text and docs
- *(cli)* add example command to bookmark command help text
- *(select)* add toggle cycle and skip-logic tests for custom bookmark command

## [1.10.4](https://github.com/glennib/stakk/compare/v1.10.3...v1.10.4) - 2026-03-22

### Other

- upgrade windows-sys
- cargo update incompatible
- cargo update
- pin mise tools
- upgrade dist
- *(deps)* update actions/checkout action to v6
- ignore auto-generated release workflow in renovate config

## [1.10.3](https://github.com/glennib/stakk/compare/v1.10.2...v1.10.3) - 2026-03-22

### Other

- show repository URL in --help output

## [1.10.2](https://github.com/glennib/stakk/compare/v1.10.1...v1.10.2) - 2026-03-22

### Fixed

- interleave push and base-update to prevent GitHub auto-close ([#35](https://github.com/glennib/stakk/pull/35))

## [1.10.1](https://github.com/glennib/stakk/compare/v1.10.0...v1.10.1) - 2026-03-22

### Fixed

- *(select)* bust BookmarkNameCache on r/R for UseCustom rows

### Other

- update gif
- update gif

## [1.10.0](https://github.com/glennib/stakk/compare/v1.9.0...v1.10.0) - 2026-03-22

### Added

- *(config)* add TOML config file support with layered precedence
- *(submit)* add --pr-mode flag with regular/draft variants

### Other

- Merge pull request #52 from glennib/gb-config-clap-addition

## [1.9.0](https://github.com/glennib/stakk/compare/v1.8.0...v1.9.0) - 2026-03-22

### Added

- r/R cycles within bookmark states, Space skips between state types

### Other

- update claude.md

## [1.8.0](https://github.com/glennib/stakk/compare/v1.7.0...v1.8.0) - 2026-03-22

### Added

- make bookmark help line context-aware
- add UserInput bookmark name mode with vim-like modal editing
- add reverse cycling (b) and reverse regenerate (R) in bookmark widget

### Fixed

- preserve tfidf variation index when cycling through bookmark states
- order stacks by most-recent committer timestamp

### Other

- use debug build instead of release in CI task

## [1.7.0](https://github.com/glennib/stakk/compare/v1.6.1...v1.7.0) - 2026-03-22

### Added

- add native auto bookmark naming with TF-IDF scoring

## [1.6.1](https://github.com/glennib/stakk/compare/v1.6.0...v1.6.1) - 2026-03-20

### Fixed

- fold unselected segments' commits into next retained segment
- filter unselected bookmarks from submission analysis

### Other

- clippy fix

## [1.6.0](https://github.com/glennib/stakk/compare/v1.5.0...v1.6.0) - 2026-03-18

### Added

- *(submit)* skip stack info for single-bookmark submissions

## [1.5.0](https://github.com/glennib/stakk/compare/v1.4.1...v1.5.0) - 2026-03-18

### Added

- *(comment)* add warning preamble and STAKK_REPO_URL constant
- *(submit)* add --stack-placement body mode for stack info in PR body

### Fixed

- *(select)* surface bookmark command errors in TUI subtitle

## [1.4.1](https://github.com/glennib/stakk/compare/v1.4.0...v1.4.1) - 2026-03-16

### Fixed

- ignore BrokenPipe on stdin write in bookmark command
- resolve clippy warnings from CacheEntry and CustomNameState refactor
- *(select)* add [*]custom to bookmark help line legend when bookmark command is configured

### Other

- replace UseCustom(String) with CacheEntry enum and CustomNameState

## [1.4.0](https://github.com/glennib/stakk/compare/v1.3.0...v1.4.0) - 2026-03-16

### Added

- *(select)* experimental custom bookmark name generation via external command

## [1.3.0](https://github.com/glennib/stakk/compare/v1.2.0...v1.3.0) - 2026-03-16

### Added

- *(select)* support multiple bookmarks per change in TUI selection

## [1.2.0](https://github.com/glennib/stakk/compare/v1.1.0...v1.2.0) - 2026-03-13

### Added

- show short change ID prefix in TUI selection screens

### Other

- Merge pull request #41 from glennib/renovate/clap-4.x-lockfile
- *(deps)* update rust crate clap_complete to v4.6.0
- remove jack-test from claude.md

## [1.1.0](https://github.com/glennib/stakk/compare/v1.0.0...v1.1.0) - 2026-03-12

### Added

- make graph-discovery revsets configurable via CLI and env vars

### Fixed

- exclude immutable changes from graph discovery

## [1.0.0](https://github.com/glennib/stakk/compare/v0.2.9...v1.0.0) - 2026-03-09

### Highlights at 1.0

- Automatic stack detection from jj change graph
- Three-phase submission pipeline (analyze → plan → execute)
- Interactive ratatui TUI for branch selection and bookmark assignment
- Works without pre-existing bookmarks — creates them on-the-fly
- Stack-awareness comments on every PR with customizable minijinja templates
- Idempotent — re-running is always safe, existing PRs are updated
- Dry-run mode to preview without touching GitHub
- Draft PR support
- PR titles and bodies from jj change descriptions
- Environment variable configuration (`STAKK_REMOTE`, `STAKK_DRAFT`, `STAKK_TEMPLATE`)
- Shell completions (bash, zsh, fish, elvish, powershell)
- All VCS operations through jj — no direct git usage

### Other

- address clippy pedantic lints
- add license texts (MIT, Apache-2.0)
- add crates.io metadata (keywords, categories)
- remove stale development documents

## [0.2.9](https://github.com/glennib/stakk/compare/v0.2.8...v0.2.9) - 2026-03-09

### Added

- unwrap hard-wrapped markdown in PR bodies

### Fixed

- respect env vars when running without subcommand

### Other

- move gif
- update gif

## [0.2.8](https://github.com/glennib/stakk/compare/v0.2.7...v0.2.8) - 2026-03-09

### Added

- discover unbookmarked heads in change graph

## [0.2.7](https://github.com/glennib/stakk/compare/v0.2.6...v0.2.7) - 2026-03-07

### Fixed

- clippy

### Other

- use miette diagnostic features fully
- update gif

## [0.2.6](https://github.com/glennib/stakk/compare/v0.2.5...v0.2.6) - 2026-03-04

### Other

- add template docs in help text

## [0.2.5](https://github.com/glennib/stakk/compare/v0.2.4...v0.2.5) - 2026-03-04

### Added

- *(cli)* add STAKK_REMOTE and STAKK_DRAFT env var support
- *(comment)* minijinja-based stack comment templating

### Other

- document env vars and stack comment templating

## [0.2.4](https://github.com/glennib/stakk/compare/v0.2.3...v0.2.4) - 2026-03-02

### Fixed

- *(deps)* update rust crate rand to 0.10

### Other

- Merge pull request #23 from glennib/renovate/rand-0.x

## [0.2.3](https://github.com/glennib/stakk/compare/v0.2.2...v0.2.3) - 2026-03-02

### Added

- *(select)* replace inquire with ratatui TUI selector

## [0.2.2](https://github.com/glennib/stakk/compare/v0.2.1...v0.2.2) - 2026-02-25

### Fixed

- handle null elements in tracking_target arrays from jj

## [0.2.1](https://github.com/glennib/stakk/compare/v0.2.0...v0.2.1) - 2026-02-20

### Added

- add shell completions subcommand and version output
- enable vim mode (j/k navigation) and disable filtering in interactive selection
- add help message to stage 1 of interactive bookmark selection
- support canonical SSH URLs (ssh://git@github.com/...) in remote parsing

### Other

- move gif to right after Features section for better visibility
- improve README layout — move gif to Quick Start, replace textual comment example with screenshot
- add interactive gif and PR comment screenshot to README
- update README to reflect submit as default command

## [0.2.0](https://github.com/glennib/stakk/compare/v0.1.1...v0.2.0) - 2026-02-20

### Added

- [**breaking**] default command is now interactive submit instead of show
- default command is now interactive submit instead of show
- confirm before submitting when a single bookmark is auto-selected
- two-stage inquire-based interactive bookmark selection
- add `stakk show` subcommand

### Other

- research report and roadmap for interactive selector viewport
- interactive bookmark selection for `stakk submit`
- add features to readme
- *(deps)* update rust crate clap to v4.5.60
- Add renovate.json

## [0.1.1](https://github.com/glennib/stakk/compare/v0.1.0...v0.1.1) - 2026-02-19

### Other

- add installation methods to README

## [0.1.0](https://github.com/glennib/stakk/compare/v0.0.1...v0.1.0) - 2026-02-19

### Added

- replace anyhow with concrete error types and miette rendering
- implement milestone 6 polish and quality of life
- implement three-phase submission pipeline (Milestone 5)
- implement GitHub auth and Forge trait (Milestones 3 & 4)
- implement change graph construction (Milestone 2)
- implement jj interface layer with typed output parsing
- add project skeleton with CLI, error types, and CI

### Fixed

- *(ci)* add pat for workflow trigger capability
- only show first line of commit description in status output
- deduplicate unsynced bookmarks from jj output

### Other

- rename crate from jack to stakk
- add cargo-dist and release-plz distribution pipeline
- fmt
- add colorized stack output to milestone 7 roadmap
- add README with project overview, usage, and stacking guide
- update roadmap
- add workflow conventions to CLAUDE.md
- add version control conventions and integration test sidequest
- add CLAUDE.md
- add jj-stack analysis and development roadmap
