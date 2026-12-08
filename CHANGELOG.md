# Changelog

All notable changes to mydevkit are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Under each version, commits are listed newest first with their commit date, time and hash.

## [0.3.2] - 2026-12-08 12:19

### 2026-12-08 12:19 `e26dfef` Update dependencies, bump to 0.3.2

- Updated dependencies to their latest versions: commander 15.0.0 to 15.1.0, @biomejs/biome 2.5.15 to 2.6.10,
  @types/node 26.6.5 to 26.6.11, vitest 5.0.3 to 5.1.2. `pnpm audit` reports no known vulnerabilities.
- `pnpm-workspace.yaml` sets `allowBuilds: esbuild: false`, because pnpm 12 stops the install on the
  build script of esbuild until a decision is made.
- The schema address in `biome.json` points to Biome 2.6.10.

## [0.3.1] - 2026-10-11 18:34

### 2026-10-11 18:34 `b198c3e` Add example JSON files, bump to 0.3.1

- Added `examples/sample.json` and `examples/broken.json` for trying the `json` command.
- README documents the examples.

## [0.3.0] - 2026-10-11 17:14

### 2026-10-11 17:14 `fae35b2` Add JSON support: --json flag, json and jwt commands (0.3.0)

- Added the `json` command: format, minify or validate JSON from a file or stdin, with line and column for errors.
- Added the `jwt` command: decode a JWT locally and show its header, payload and readable expiry times.
- Added the `--json` flag to every command, for scripts and agents.
- Added tests for the new commands and the JSON output.

## [0.1.1] - 2026-10-11 17:05

### 2026-10-11 17:05 `dd25a74` Bump version to 0.1.1 (0.1.0 was used by an earlier owner of the npm name)

- Version bumped from 0.1.0 to 0.1.1, because 0.1.0 of the npm name had been used by an earlier owner.

### 2026-10-11 17:02 `6ed903e` Rename npm package to mydevkit, command stays mydk

- The npm package is named `mydevkit`. The command stays `mydk`.

## [0.1.0] - 2026-10-11 16:47

### 2026-10-11 16:47 `fc0986a` Initial release: mydk 0.1.0

- First version: `pass`, `token`, `uuid`, `hash` and `config` commands, with defaults in a JSON config file.
