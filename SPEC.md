## §D — Description

nix-lefthook is a Nix flake that provides a pinned build of [lefthook](https://github.com/evilmartians/lefthook) (v2.1.8) as a single source of truth for git hooks management across multiple repositories. It targets Nix-based development environments on Linux and macOS (arm64/amd64), ships pre-wrapped lefthook checker scripts (shellcheck, statix, deadnix, nixfmt, typos, yamllint, gitleaks, and many more) as Nix packages, and exposes a devShell that auto-installs lefthook hooks via direnv. The project is aimed at developers who want reproducible, version-locked lefthook tooling without depending on the nixpkgs release cycle.

## §V — Invariants

1. The flake must build successfully on all four supported systems: `aarch64-darwin`, `x86_64-darwin`, `x86_64-linux`, `aarch64-linux`.
2. The built `lefthook` binary must report version `2.1.8` (tested in `tests/unit/lefthook.bats`).
3. `lefthook.yml` must configure `output: [failure]` — only failures are shown (tested in `tests/unit/lefthook_yml.bats`).
4. `dev.sh` must set `BATS_LIB_PATH` and conditionally run `lefthook install` only when `.git/hooks/pre-commit` is missing (tested in `tests/unit/dev.bats`).
5. All shell scripts must pass shellcheck and shfmt.
6. All nix files must pass statix, deadnix, and nixfmt.
7. All YAML files must pass yamllint.
8. All markdown files must pass markdownlint (with MD013 and MD024 disabled).
9. All files must have a final newline, no trailing whitespace, and LF line endings (editorconfig-checker).
10. No embedded shell in nix files — shell logic lives in external `.sh` scripts.
11. No shell functions — separate scripts with inline invocations instead.
12. Every lefthook check must run in both `pre-commit` and `pre-push` hooks.
13. CI runs on both Ubuntu (always) and macOS (push/dispatch only) via GitHub Actions.
14. Lefthook remotes fetch their `lefthook-remote.yml` configs from individual `nix-lefthook-*` repos on the `main` branch.
15. Pre-commit and pre-push hooks run in parallel (`parallel: true`).

## §I — Interfaces

### Flake outputs

| Output | Description |
|--------|-------------|
| `packages.<system>.default` | Lefthook binary (v2.1.8) |
| `packages.<system>.lefthook-*` | ~30 wrapped checker scripts (e.g. `lefthook-shellcheck`, `lefthook-statix`) |
| `overlays.default` | Nixpkgs overlay adding `pkgs.lefthook` |
| `devShells.<system>.default` | Full dev shell (CI tools + gh + nodejs + shellHook) |
| `devShells.<system>.ci` | CI-only shell (linters + bats, no shellHook) |
| `checks.<system>.wrappers` | Verify all wrapper scripts are buildable and syntactically valid |

### Config files

| File | Format | Purpose |
|------|--------|---------|
| `flake.nix` | Nix | Flake definition; version, hashes, packages, devShells |
| `lefthook.yml` | YAML | Hook configuration; remotes + output settings |
| `.envrc` | Shell | Direnv integration (`use flake`) |
| `dev.sh` | Shell | Dev shell hook; sets BATS_LIB_PATH, installs lefthook |
| `.editorconfig` | INI | Editor formatting rules |
| `.markdownlint.yml` | YAML | Markdownlint config (MD013/MD024 disabled) |
| `.yamllint.yml` | YAML | Yamllint config (truthy keys unchecked, no line-length) |
| `.gitleaks.toml` | TOML | Gitleaks config (allowlists `tests/` directory) |

### Environment variables

| Variable | Source | Purpose |
|----------|--------|---------|
| `BATS_LIB_PATH` | `dev.sh` / `devShell` | Path to bats helper libraries |

### CLI usage

```bash
nix build                    # Build lefthook binary
nix develop                  # Enter dev shell
bats tests/unit/             # Run all unit tests
lefthook run pre-commit      # Manually trigger pre-commit hooks
```

## §T — Tasks

| status | id | goal |
|--------|----|------|
| `x` | T10 | Extract `lefthookFor` builder into `nix/lefthook-for.nix`, import it in `flake.nix`, add `watch_file nix/lefthook-for.nix` to `.envrc` (§V10, §B5) |
| `x` | T11 | Extract `batsWithLibsFor` builder into `nix/bats-with-libs-for.nix`, import it in `flake.nix`, add `watch_file nix/bats-with-libs-for.nix` to `.envrc` (§V10, §B5) |
| `x` | T12 | Extract `lefthookWrappersFor` function into `nix/lefthook-wrappers-for.nix`, import it in `flake.nix`, add `watch_file nix/lefthook-wrappers-for.nix` to `.envrc` (§V10, §B5, depends T10+T11) |
| `x` | T1 | Add bats tests for each wrapped `lefthook-*` script (currently only `lefthook`, `dev`, and `lefthook_yml` have tests) |
| `x` | T2 | Add `watch_file` entries to `.envrc` for `dev.sh` and nix modules per the direnv skill requirement |
| `x` | T3 | Add a `CHANGELOG.md` to track version bumps and wrapper additions |
| `x` | T4 | Extract the `lefthookFor` and `batsWithLibsFor` builders into separate nix files under `nix/` for modularity |
| `x` | T5 | Add a `nix flake check` integration that exercises wrapper scripts on all supported systems |
| `x` | T6 | Add a version-bump script that automates updating `version`, `hash`, and `vendorHash` in `flake.nix` |
| `x` | T7 | Pin the `nix-lefthook-ci-action` in CI to a tagged release rather than a commit SHA for readability |
| `x` | T8 | Add `pre-commit` and `pre-push` local command blocks to `lefthook.yml` (currently only remotes are configured) |
| `x` | T9 | Add TOML linter coverage test to verify `taplo` is exercised on `.gitleaks.toml` and `.rtk/filters.toml` |

## §B — Bugs / Known Issues

1. **`.envrc` does not watch dependent files.** The direnv skill requires `watch_file` entries for `flake.nix`, `flake.lock`, `dev.sh`, and nix modules, but `.envrc` contains only `use flake`. Environment changes require manual `direnv reload`.
2. **No local lefthook commands defined.** `lefthook.yml` only configures `remotes` and `parallel: true` for pre-commit/pre-push — all actual checks come from remote repos. If a remote is unreachable, hooks silently pass (no local fallback).
3. **Shallow test coverage.** Only 3 bats test files exist covering `dev.sh`, the built binary, and `lefthook.yml` output config. The ~30 wrapped checker scripts have no local tests.
4. **`doCheck = false` in the lefthook build.** Upstream Go tests are skipped; if a patch introduces a regression, it won't be caught at build time.
5. **flake.nix modularity.** The single `flake.nix` is 542 lines long with all wrapper definitions inline, violating the nix modularity skill's guidance to extract common parts.
6. **CI action pinned to bare commit SHA** (`fc0c391`) with no version tag comment, making it hard to audit which version is in use.
7. **CI fails with `fatal: $HOME not set` after T5 added `checks` output.** `nix develop --ignore-environment` strips `$HOME` even when set in the derivation. The CI action's `lefthook install` step runs without `--keep HOME`, causing git to fail. Fixed by adding `shellHook` to the `ci` devShell that sets `HOME` to `/tmp` as fallback when not provided by the outer environment. The previous attempt (`keep-home: "true"`) only affected pre-commit/pre-push steps, not the install step.
8. **shellcheck SC2016 in `checks_wrappers.bats`.** The grep pattern `'mkdir.*\$out'` intentionally matches the literal `$out` string, but shellcheck flags `\$` inside single quotes as unexpanded. Fixed with `# shellcheck disable=SC2016`.
9. **bats-parse timeout under parallel execution.** With `parallel: true`, all lefthook hooks run simultaneously. The default 30-second bats-parse timeout is insufficient when competing for CPU with shellcheck (~23s). Fixed by setting `LEFTHOOK_BATS_PARSE_TIMEOUT=120` in the `ci` devShell's `shellHook`.
10. **CI pinned to nonexistent `@v1` tag.** T7 switched `nix-lefthook-ci-action` from a commit SHA to `@v1`, but the action repo has no tags or releases. CI failed with `unable to find version v1`. Fixed by pinning to the latest commit SHA (`ce9a118`) on the action's `main` branch.
11. **`lefthook.yml` references unbuilt `lefthook-markdownlint` wrapper.** The refresh added a `markdownlint` hook running `lefthook-markdownlint`, but only `lefthook-markdownlint-agentic` was wired into the flake. `command -v lefthook-markdownlint` failed and CI `build-linux` aborted with `timeout: failed to run command 'lefthook-markdownlint': No such file or directory` (`exit status 127`). Fixed by adding the `nix-lefthook-markdownlint` flake input and its wrapper (plus the `is-markdown-agentic` helper it depends on) in `nix/lefthook-wrappers-for.nix`, with a 1-to-1 bats test.
12. **`lefthook.yml` `exclude` used regex strings that lefthook 2.x silently ignores.** The `markdownlint`/`markdownlint-agentic` hooks used string-regex excludes (`exclude: "^(README|CHANGELOG|SPEC|CONTRIBUTING)\.md$"`). lefthook 2.x only honours a *list of globs* for `exclude`; a bare regex string is accepted but never applied, so `SPEC.md` (and README/CHANGELOG) leaked into `markdownlint-agentic` and failed `MD013/line-length` (Actual 631 > Expected 300), aborting CI `build-linux` with `exit status 1`. Fixed by rewriting both excludes as glob lists (`- "SPEC.md"`, `- ".claude/skills/**"`, …), restoring the intended exclusion, with a regression test in `tests/unit/lefthook_yml.bats`.
13. **Guardrail fidelity failed after migration to `set-and-setting`.** `flake.nix` declared only the `base` and `nix` lefthook fragments and `.gitignore` excluded the materialized `lefthook.yml`, while repository detection required `base nix shell ascii markdown yaml`. Fixed by declaring all detected fragments and tracking the canonical materialized `lefthook.yml`.
14. **Guardrail coherence ran without fragment wrappers on `PATH`.** The `confirm` app invoked the coherence check with only generic Unix tools in its runtime closure, even though `lefthook.yml` referenced commands supplied by the selected fragments. Fixed by adding the materialization's fragment packages to the app's `runtimeInputs`, matching the dev shell environment.
15. **The migrated repository omitted the file-size policy.** The pinned `file-size-check` runs hermetically and requires the repository-specific `config/lefthook/file_size_limits.yml`, but migration left the seed file absent, so `nix flake check` failed after confirmation. Fixed by committing the standard per-extension limits used by the selected base fragment.
16. **The migrated `confirm` app embedded its launcher shell in `flake.nix`.** Once the full pinned checks ran, `nix-no-embedded-shell` rejected the inline environment setup. Fixed by extracting the launcher to `scripts/confirm.sh` and using placeholder substitution for Nix store paths.
17. **`set-and-setting` flake update removed `lib` output.** `nix flake update` pinned `set-and-setting` to a version (d2fa92cc) that no longer exposes a top-level `lib` attribute; `flake.nix` referenced `set-and-setting.lib.mkSetting`, `set-and-setting.lib.materializationFor`, etc., causing `error: attribute 'lib' missing` during `nix flake check`. Fixed by resolving `lib` through `set-and-setting.inputs.set-and-setting`, the inner pinned version that still exports the API.
18. **The guardrail manifest check rejected the inline outputs implementation.** The `flake-manifest` guardrail requires `flake.nix` to delegate `outputs` to a separate module, but `flake.nix` defined a large `let` body inline, causing `outputs body must not be a let expression`. Fixed by moving the outputs implementation to `nix/outputs.nix` and retaining the flake as a thin delegating manifest.
19. **Guardrail fidelity failed because the materialization omitted the detected `actions` fragment and ignored the generated `lefthook.yml`.** The guardrail expected `base actions nix shell ascii markdown yaml`, but the flake declared only the other six fragments and `.gitignore` excluded the materialized file. Fixed by adding the `actions` fragment and tracking the canonical generated `lefthook.yml`.
20. **The extracted outputs module was not formatted with the repository's pinned `nixfmt`.** The guardrails' `nixfmt` check rejected the long `actionlint` wrapper expression in `nix/outputs.nix`. Fixed by applying nixfmt's required multiline wrapping.
21. **Guardrail rejected scalar `glob` values in `lefthook.yml`.** The migrated guardrail schema requires glob matchers to be lists, but all local commands used scalar strings (including brace-expanded workflow globs), causing `expected a list but found a string`. Fixed by converting every `glob` to a list and expanding the workflow patterns into separate YAML and YAML-with-extension entries.
22. **Pinned `set-and-setting` actionlint check passed a scalar regex to nixpkgs source filtering.** Enabling the `actions` fragment made `nix flake check` fail with `expected a list but found a string: "^.github/workflows/.*"`. Fixed by retaining the actions check but supplying the workflow regex as a list in the repository's compatibility check until the dependency updates its API call.
23. **The linter-coverage guardrail required an exemption ledger.** The refreshed `set-and-setting` checks failed with `linter-coverage: missing config/linter-coverage-exemptions.yml` because the newly required ledger was not present in the repository source. Fixed by adding the required ledger for intentionally exempt file classes with tracked ticket IDs.
24. **The generated dev shell omitted the repository's `lefthook` executable.** It passed only materialized fragment packages to `mkDevShells`, so CI's isolated hook-install/run step ended with `lefthook: command not found` (`exit 127`). Fixed by adding the pinned `lefthook` package to the dev shell's base packages.
25. **The pinned `nix-lefthook-bats-failures-only` wrapper failed its upstream Bats validation.** The guardrails check used the stale `bf0eb2d` source revision, whose package check produced multiple `teardown_file failed` errors. Fixed by updating only that flake input to the upstream pin-refresh revision `1a5d442`.
26. **The pinned CI action requested a missing `devShells.<system>.ci` output.** The flake exposed only the shells generated by `mkDevShells`, so `nix develop .#ci` failed before any checks ran. Fixed by adding a dedicated CI shell containing the materialized tools, pinned `lefthook`, and CI environment defaults.
27. **The isolated CI dev shell omitted the `nix` executable.** The pinned CI action runs lefthook with `nix develop --ignore-environment`; the `nix flake check` hook then could not find `nix` on the inner shell's `PATH` and exited 127. Fixed by adding `pkgs.nix` to the dev shell package set.
28. **The refreshed `nix-lefthook-bats-failures-only` wrapper regressed in guardrails.** Its `1a5d442` pin produced four `teardown_file failed` errors during the package validation. Fixed by updating only that flake input to upstream revision `ae4facb`.
29. **Lock-security tests cleared `HOME` entirely.** CI's Nix version emitted environment-dependent output for an empty home, causing exact-output assertions to fail even though the lock checks were correct. Fixed by assigning each test an isolated temporary home directory.
30. **Lock-security tests still inherited CI Nix state outside `HOME`.** The runner's XDG config/cache or `NIX_PATH`/`NIXPKGS_CONFIG` could alter flake resolution, making the lock-follow and brotli assertions fail only in CI. Fixed by isolating XDG directories and clearing those Nix environment overrides in the test setup.
