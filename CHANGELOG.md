<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Changelog

All notable changes to this crate are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow the `0.0.x` increment policy of the repositories it serves.

## [Unreleased]

### Changed

- CI: `cargo-deny-action` v2.1.1 to v2.1.5 (#9); `uuid` 1.29.0 to
  1.29.3 (#8).

### Added

- `.github/workflows/release.yml`: pushing an annotated `v<version>` tag
  that matches Cargo.toml publishes the crate to crates.io through Trusted
  Publishing (OIDC), so no long-lived registry token is stored or used.
  A version already on crates.io is skipped.

### Security

- Dropped `chrono`, unmaintained with no patched release
  (RUSTSEC-2026-0543): rmcp's floor is now 3.12 with default features
  off, keeping `base64`, `macros` and `server`. `pin-project-lite` moves
  off the yanked 0.2.16 to 0.2.19. The lockfile loses 15 packages and
  gains 8 that rmcp 3.12 requires (jiff, jiff-core, jiff-static,
  portable-atomic, portable-atomic-util, tinyvec, unicode-normalization,
  unicode-general-category), approved by the maintainer on 2026-12-06.
- rmcp 3.12 answers a malformed JSON body with 400 instead of 415.

## [0.0.2] - 2026-11-13

### Added

- Human-readable tool titles, parameter descriptions and length constraints,
  read-only behaviour annotations (`readOnlyHint`, `destructiveHint`,
  `idempotentHint`, `openWorldHint`) and `outputSchema` definitions on
  `examples/greeter` and the shared `echo` test server, plus round-trip unit
  and transport tests covering annotations, schemas and `structuredContent`.

### Changed

- `examples/greeter` now rejects unknown tool names explicitly and requires a
  non-empty `name` string argument, and `tests/support/echo` emits
  `structuredContent` alongside text content on successful calls.

## [0.0.1] - 2026-11-07

### Added

- `serve_main` and `serve_main_with`: the whole of a server's `main`,
  from the command line to the exit status (0, 1 for a transport
  failure, 2 for a usage error).
- `ServerFlags`: a server's own flags, read alongside the shared ones,
  listed in `--help`, and validated before serving. `NAMES` take a value
  (`--flag value`, `--flag=value`); `SWITCHES` take none (`--flag`
  alone, `--flag=value` refused) and go to `set_switch`, which, like
  `SWITCHES`, has a default, so a server without switches adds
  nothing. A shared flag named in either list keeps its shared meaning.
- The shared command line (`--transport`, `--host`, `--port`,
  `--max-sessions`, `--help`, `--version`) as `parse`, `parse_with`,
  `usage` and `usage_with`.
- The stdio transport, each line capped at 16 MiB (`BoundedLines`).
- The streamable HTTP transport (MCP 2025-11-25 and 2026-07-28) and the
  2024-11-05 HTTP+SSE transport, both refusing a foreign `Host` or
  `Origin` and holding at most `--max-sessions` sessions; the legacy
  transport also takes `application/json` posts only.
- `reply`: the tool result carrying text and structured content.
- `run_blocking` and `DEFAULT_CALL_TIMEOUT`: the opt-in time limit for a
  tool that blocks.

Extracted from the transport modules of noyalib-mcp 0.0.58 (`main`),
oxml-mcp 0.0.16 (`feat/v0.0.16`) and rlg-mcp 0.0.18 (`feat/v0.0.18`);
`MIGRATION.md` says what each server drops and which behaviour
differences were resolved, and how.

[Unreleased]: https://github.com/sebastienrousseau/mcp-serve/compare/v0.0.2...HEAD
[0.0.2]: https://github.com/sebastienrousseau/mcp-serve/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/sebastienrousseau/mcp-serve/releases/tag/v0.0.1
