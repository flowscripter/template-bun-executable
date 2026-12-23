# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Project template for a cross-platform Bun executable with ffi native library and Bun library dependencies (`@flowscripter/template-bun-executable`). Demonstrates a minimal Bun executable that calls into both a Bun library and a Rust FFI library.

## TypeDoc

`bunx typedoc --readme none index.ts` generates docs with no warnings. Entry point is `index.ts`.

## Git Remote

Remote uses SSH: `git@github.com:flowscripter/template-bun-executable`

## tsconfig.json notes

Has `"types": ["bun", "node"]` under `compilerOptions`.

## Commands

Requires Bun 1.4.6 or newer (`bun fmt` and `bun lint` are built in).

```bash
# Install
bun install

# Run directly
bun run index.ts

# Test (Bun built-in runner)
bun test

# Format (auto-fixes in place)
bun fmt

# Format check
bun fmt --check

# Lint (warnings fail the check)
bun lint --max-warnings=0 index.ts src/ tests/

# Compile to standalone executable
bun build index.ts --compile --outfile /tmp/template-bun-executable
```

Functional tests use Python Behave + pexpect against the compiled executable -- see `functional_tests/README.md`.

## Architecture

- `index.ts` -- entry point, calls `hello()` and re-exports from `src/hello.ts`
- `src/hello.ts` -- core logic; `hello()` logs greetings via `@flowscripter/template-bun-library` and `@flowscripter/template-bun-rust-library`
- `tests/hello_test.ts` -- unit test for `hello()`
- `functional_tests/` -- Python Behave + pexpect tests against the compiled binary

## Coverage and Badges

Coverage is reported and gated in-house by the org's shared `check` job (no Codecov). This repo sets no thresholds, so it uses the org default (80% total and patch); repos created from this template inherit that. Unit test line coverage is 100%. The version, coverage and license badges are SVGs the release workflow writes to the orphan `badges` branch; the build badge is GitHub's own workflow badge.
