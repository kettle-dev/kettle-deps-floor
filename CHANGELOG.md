# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [0.1.11] - 2026-12-24

- TAG: [v0.1.11][0.1.11t]
- COVERAGE: 99.22% -- 380/383 lines in 5 files
- BRANCH COVERAGE: 82.42% -- 136/165 branches in 5 files
- 45.00% documented

### Added

- kettle-jem-template-20261214-001 - Templating now adds new template defaults to `patterns` and `license_eye.dependency_licenses` in `.structuredmerge/kettle-jem.yml`, keeps project-added items, and drops only items the template itself removed (tracked under `config_defaults` in `.structuredmerge/kettle-jem.lock`). Empty `.github/FUNDING.yml` platform values (`open_collective`, `ko_fi`, `liberapay`, `buy_me_a_coffee`) are filled from configured funding values; existing values are never overwritten.

### Changed

- [kc] kettle-jem/template: updated 16 project files since the last release:
  - configuration (1)
  - dependencies (12)
  - other (2)
  - workflows (1)

- kettle-jem-template-20261215-001 - Default CI platforms to Linux for projects without a platform selection; macOS and Windows can be enabled in kettle-jem configuration.
- kettle-jem-template-20261216-002 - Duel performance regression guards are now enabled by default for `full`-profile gems (opt out with `workflows.duel: false`), seeding a starter `duel/boot_duel.rb` (`duel_process` using `code:` for Duel 0.4.0+) when no `duel/**/*_duel.rb` benchmarks exist yet; existing projects with custom `duel_process` benchmarks should rename `ruby:` to `code:` for Duel 0.4.0.

### Fixed

- kettle-jem-template-20261216-001 - `README.md` templating removes a stale duplicate `## 🦷 FLOSS Funding` section (with its dangling `OPENCOLLECTIVE-ORGANIZATIONS:END` marker and duplicate `[kettle-readme-backers]` reference) left by kettle-jem 8.0.0, and separates headings glued to a closing HTML tag so they are recognized.
- kettle-jem-template-20261217-001 - Copyright notices (`LICENSE.md` and related files) collapse author name aliases from kettle-jem's packaged defaults even when this project's `.structuredmerge/kettle-jem.yml` predates them, removing duplicate holder lines for the same person.
- kettle-jem-template-20261222-001 - `.gitignore` now ignores `Gemfile.local.lock` unanchored at any depth so local-path Bundler lockfiles in standalone gems and monorepo subgems are not accidentally committed.
- kettle-jem-template-20261223-001 - Ignore Combustion internal application test logs.

## [0.1.10] - 2026-12-15

- TAG: [v0.1.10][0.1.10t]
- COVERAGE: 99.22% -- 380/383 lines in 5 files
- BRANCH COVERAGE: 82.42% -- 136/165 branches in 5 files
- 45.00% documented

### Changed

- [kc] kettle-jem/template: updated 14 project files since the last release:
  - dependencies (8)
  - documentation (2)
  - other (4)

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

### Fixed

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

## [0.1.9] - 2026-12-12

- TAG: [v0.1.9][0.1.9t]
- COVERAGE: 99.22% -- 380/383 lines in 5 files
- BRANCH COVERAGE: 82.42% -- 136/165 branches in 5 files
- 45.00% documented

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

### Changed

- [kc] kettle-jem/template: updated 36 project files since the last release:
  - dependencies (28)
  - documentation (2)
  - other (3)
  - workflows (3)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-001 - Updated `.github/workflows/perf.yml` to pass HEAD's exact version-file Ruby (`steps.baseline.outputs.head_ruby`) to `setup-ruby-flash`, preventing Duel `c.ruby = :version_file` mismatches from floating minor caches or `mise.toml` task lines.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

## [0.1.8] - 2026-12-06

- TAG: [v0.1.8][0.1.8t]
- COVERAGE: 99.22% -- 380/383 lines in 5 files
- BRANCH COVERAGE: 82.42% -- 136/165 branches in 5 files
- 45.00% documented

### Changed

- [kc] kettle-jem/template: updated 20 project files since the last release:
  - dependencies (10)
  - other (3)
  - workflows (7)

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

## [0.1.7] - 2026-12-04

- TAG: [v0.1.7][0.1.7t]
- COVERAGE: 99.22% -- 380/383 lines in 5 files
- BRANCH COVERAGE: 82.42% -- 136/165 branches in 5 files
- 45.00% documented

### Changed

- [kc] kettle-jem/template: updated 12 project files since the last release:
  - dependencies (9)
  - other (3)

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

## [0.1.6] - 2026-12-04

- TAG: [v0.1.6][0.1.6t]
- COVERAGE: 99.22% -- 380/383 lines in 5 files
- BRANCH COVERAGE: 82.42% -- 136/165 branches in 5 files
- 45.00% documented

### Fixed

- Allow `--upgrade major` registry updates in `Kettle::Deps::Floor::Updater` to cross existing pessimistic (`~>`) bounds that `apply_changes` rewrites (e.g., `"~> 1.0", ">= 1.0.0"` → `"~> 2.0", ">= 2.0.2"`), while still enforcing explicit hard upper bounds (like `< 4.0`) and selecting the highest compatible registry version instead of dropping the update when a higher incompatible major exists.

## [0.1.5] - 2026-12-04

- TAG: [v0.1.5][0.1.5t]
- COVERAGE: 99.21% -- 377/380 lines in 5 files
- BRANCH COVERAGE: 82.21% -- 134/163 branches in 5 files
- 45.00% documented

### Added

- kettle-jem-template-20261025-001 - Duel performance regression guards: the
  Perf workflow compares each pull request, each push to main, and, on a
  schedule, the last release, and `rake duel` compares local changes, with
  the benchmarks in `duel/`.

### Changed

- [kc] kettle-jem/template: updated 32 project files since the last release:
  - code and tests (1)
  - configuration (1)
  - dependencies (11)
  - documentation (3)
  - other (10)
  - workflows (6)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.

- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false`) so macOS runner starvation does not turn the Current MRI badge red.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

## [0.1.4] - 2026-11-28

- TAG: [v0.1.4][0.1.4t]
- COVERAGE: 99.21% -- 377/380 lines in 5 files
- BRANCH COVERAGE: 82.21% -- 134/163 branches in 5 files
- 45.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 11 project files since the last release:
  - dependencies (11)

- [kc] kettle-jem/template: updated 8 project files since the last release:
  - code and tests (1)
  - dependencies (3)
  - other (2)
  - workflows (2)

## [0.1.3] - 2026-11-16

- TAG: [v0.1.3][0.1.3t]
- COVERAGE: 99.21% -- 377/380 lines in 5 files
- BRANCH COVERAGE: 82.21% -- 134/163 branches in 5 files
- 45.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 20 project files:
  - dependencies (20)
- [kc] kettle-jem/template: updated 23 project files:
  - dependencies (4)
  - documentation (2)
  - other (4)
  - workflows (13)

### Fixed

- [kc] ruby-minimum-alignment: Align the minimum supported Ruby version with kettle-changelog’s Ruby 4.0 requirement, correcting the previously declared Ruby 3.2 floor.

- kettle-jem-template-20260720-004 - MRI-only projects now omit JRuby and
  TruffleRuby workflow jobs.

- [kc] mri-only-engines: Limit supported Ruby engines to MRI; the required tree-sitter language pack cannot be installed on TruffleRuby.

## [0.1.2] - 2026-10-28

- TAG: [v0.1.2][0.1.2t]
- COVERAGE: 99.46% -- 368/370 lines in 5 files
- BRANCH COVERAGE: 80.98% -- 132/163 branches in 5 files
- 46.15% documented

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - configuration (1)
  - dependencies (9)

- [kc] kettle-jem/template: updated 8 project files:
  - dependencies (3)
  - documentation (2)
  - other (2)
  - workflows (1)

## [0.1.1] - 2026-10-25

- TAG: [v0.1.1][0.1.1t]
- COVERAGE: 99.46% -- 368/370 lines in 5 files
- BRANCH COVERAGE: 80.98% -- 132/163 branches in 5 files
- 46.15% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - dependencies (8)

- [kc] kettle-jem/template: updated 1 project file:
  - other (1)

## [0.1.0] - 2026-10-24

- TAG: [v0.1.0][0.1.0t]
- COVERAGE: 99.46% -- 368/370 lines in 5 files
- BRANCH COVERAGE: 80.98% -- 132/163 branches in 5 files
- 46.15% documented

### Added

- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.
- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.
- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

- [kc] generic-dependency-floor-manager: Add a reusable Prism-based dependency-floor updater with configurable Ruby source globs, explicit family target versions, bounded RubyGems upgrades, holds, dry-run/check/write modes, and safe changelog/commit orchestration.

- [kc] ndjson-event-stream: Add --events output using kettle-ndjson for versioned run_start, command_step, and summary records; keep human output on stderr and JSON reports mutually exclusive with event mode.

- [kc] template-placeholder-tolerance: Add a placeholder_pattern option (CLI flag and config key) that treats matched template tokens as opaque equal-length constants during Prism parsing, so template sources like kettle-jem's {KJ|...} files remain floor-managed; records whose floors or names sit inside placeholder spans are never planned or edited.

### Changed

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.
- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.
- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- [kc] kettle-jem/template: updated 120 project files:
  - code and tests (7)
  - configuration (3)
  - dependencies (44)
  - documentation (3)
  - other (42)
  - workflows (21)

- Relicense to AGPL-3.0-only (matching kettle-dev, whose runtime API this gem uses) before first release; the SkyWalking Eyes workflow and .licenserc.yaml are removed, as license-eye only supports permissive main licenses.

- [kc] kettle-jem/prepare: updated 3 project files:
  - dependencies (3)

### Fixed

- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.
- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.
- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.
- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

- Lower the kettle-dev gemspec floor to the released 3.1.24; 3.1.25 is not yet published, which made the gem unresolvable from a clean bundle.

- Declare the prism runtime dependency; the AST-based floor parsing needs it and it is only a default gem on Ruby 3.3+, so older Rubies could not load the tool.

- Scan embedded template text with a position loop over explicit MatchData; Regexp.last_match inside to_enum(:scan) blocks is unreliable on TruffleRuby.

- Whitelist the gem itself for license-eye (it is unresolvable from the registry before first release) and commit a release-mode Gemfile.lock with checksums and no local path remotes.

[Unreleased]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.11...HEAD
[0.1.11]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.10...v0.1.11
[0.1.11t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.11
[0.1.10]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.9...v0.1.10
[0.1.10t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.10
[0.1.9]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.8...v0.1.9
[0.1.9t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.9
[0.1.8]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.7...v0.1.8
[0.1.8t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.8
[0.1.7]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.6...v0.1.7
[0.1.7t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.7
[0.1.6]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.5...v0.1.6
[0.1.6t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.6
[0.1.5]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.4...v0.1.5
[0.1.5t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.5
[0.1.4]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.3...v0.1.4
[0.1.4t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.4
[0.1.3]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.2...v0.1.3
[0.1.3t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.3
[0.1.2]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.1...v0.1.2
[0.1.2t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.2
[0.1.1]: https://github.com/kettle-dev/kettle-deps-floor/compare/v0.1.0...v0.1.1
[0.1.1t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.1
[0.1.0]: https://github.com/kettle-dev/kettle-deps-floor/compare/93a58879cd306c9011fb0e1bc6f0bce548101117...v0.1.0
[0.1.0t]: https://github.com/kettle-dev/kettle-deps-floor/releases/tag/v0.1.0
