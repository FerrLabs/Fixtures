# Changelog

All notable changes to `fixtures` will be documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [1.4.3] - 2026-12-26

### Bug Fixes

- fix(deps): update rust crate git2 to 0.22 [security] (#310)

## [1.4.2] - 2026-10-31

### Bug Fixes

- fix(action): build the generator from the pinned action ref (#272)

## [1.4.1] - 2026-10-25

### Bug Fixes

- fix(validate): reject directory traversal in packages[].path (#263)

## [1.4.0] - 2026-10-17

### Features

- feat(action): validate definitions before generating (#252)

## [1.3.0] - 2026-10-16

### Features

- feat(generator): support versioned_files on package definitions (#253)

## [1.2.2] - 2026-09-05

### Bug Fixes

- fix(generate): clear the inherited git environment before packing (#213)

## [1.2.1] - 2026-07-23

### Bug Fixes

- fix(ci): repair renovate-rebase.yml truncated by the pin sweep (#151)

## [1.2.0] - 2026-07-17

### Features

- feat(generator): repack and write the commit-graph after generation (#144)
- feat(ci): dispatch Renovate when the rebase box is ticked (#142)

## [1.0.2] - 2026-04-23

### Bug Fixes

- fix(deps): update rust crate toml to 0.9 (#90)

## [1.0.1] - 2026-04-21

### Bug Fixes

- fix(ci): rebrand GHCR + GitHub URLs from ferrflow-org to ferrlabs (#87)

## [1.0.0] - 2026-04-15

### Breaking Changes

- chore!: switch license from MIT to MPL-2.0 (#83)

## [0.16.2] - 2026-04-08

### Bug Fixes

- fix(rng): reject seed=0 in bulk generation (#82)

## [0.16.1] - 2026-04-08

## [0.16.0] - 2026-04-08

### Features

- feat: add fixture examples for remaining versioning strategies (#79)

## [0.15.3] - 2026-04-08

### Bug Fixes

- fix: validate duplicate package names and paths (#78)

## [0.15.2] - 2026-04-08

### Bug Fixes

- fix: validate hook and file paths for directory traversal (#77)

## [0.15.1] - 2026-04-08

### Bug Fixes

- fix: correct invalid config values in fixture examples (#76)

## [0.15.0] - 2026-04-08

### Features

- feat: add fixture examples for missing FerrFlow features (#68)

## [0.14.0] - 2026-04-08

### Features

- feat: add JSON schema for fixture definitions (#66)

## [0.13.0] - 2026-04-08

### Features

- feat: add --verbose flag for detailed generation output (#65)

## [0.12.0] - 2026-04-08

### Features

- feat: add --validate flag for definition validation (#64)

## [0.11.2] - 2026-04-08

### Bug Fixes

- fix: replace panic!() in tree.rs with proper error propagation (#62)

## [0.11.1] - 2026-04-08

## [0.11.0] - 2026-04-08

### Features

- feat: add --help and --version CLI flags (#49)
- feat: add config format fixture definitions (#47)

## [0.10.0] - 2026-04-08

### Features

- feat: add release commit mode fixture definitions (#48)
- feat: add edge case fixture definitions (#46)

## [0.9.0] - 2026-04-08

### Features

- feat: add hook execution fixture definitions (#45)
- feat: add changelog generation fixture definitions (#44)
- feat: add floating tags fixture definitions (#43)
- feat: add tag template fixture definitions (#42)
- feat: add pre-release channel fixture definitions (#41)

## [0.8.1] - 2026-04-08

### Bug Fixes

- fix(ci): detect zero-fixture generation as failure (#40)

## [0.8.0] - 2026-04-05

### Features

- feat: support multiple branches in fixture definitions (#30)

## [0.7.0] - 2026-04-05

### Features

- feat: add default_branch support and head branch detection fixtures (#29)

## [0.6.0] - 2026-04-04

### Features

- feat: ignore unknown fields in definitions and disable skipCi (#27)

## [0.5.0] - 2026-04-04

### Features

- feat: make config field optional for tool-agnostic fixture generation (#26)

## [0.4.0] - 2026-04-04

### Features

- feat: migrate fixture definitions from TOML to JSON (#24)

## [0.3.0] - 2026-04-04

### Features

- feat: add bulk generation mode for benchmarks and stress tests (#20)

## [0.2.3] - 2026-04-04

## [0.2.2] - 2026-04-04

### Bug Fixes

- fix: resolve ferrflow binary to absolute path before cd into fixtures (#18)

## [0.2.1] - 2026-04-04

### Bug Fixes

- fix: add workspace marker to prevent parent workspace detection (#17)

## [0.2.0] - 2026-04-04

### Features

- feat: reusable GitHub Action for fixture generation and testing (#14)
- feat: extend generator with tags, hooks, config formats, and merge commits (#13)
- feat: initial test infrastructure with fixture generator, runner, and 9 scenarios

### Bug Fixes

- fix(ci): use FERRFLOW_TOKEN for release push authentication (#15)
