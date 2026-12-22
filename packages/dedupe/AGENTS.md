# bunlock-dedupe Agent Guide

## Overview

CLI that analyzes, deduplicates, and updates dependencies in `bun.lock` files.

## Scope

- Keep fixture-driven integration cases in `test/fixtures/`.
- Treat CLI flags and documented output as public contracts.

## Architecture

- Before changing `src/`, read how the tool [chooses, checks, and applies rewrites](../../contributing/architecture/dedupe.md).

## Documentation

- Keep README content limited to CLI flags, workflow, and how to read the report.

## Tests

- Prefer a fixture for user-visible report or rewrite regressions; use a unit test only when the behavior is an isolated algorithm that the fixture pipeline does not expose clearly.
- Treat `test/fixtures/<name>/` directories as auto-discovered by `test/fixtures.test.ts`.
- Generate expected fixture files by running the real pipeline and reviewing its output; do not hand-write them.
- When a behavior change trivializes a fixture's output, adapt the fixture so its named scenario stays observable instead of only rewriting the expected report.

## Reproductions

- Treat supplied lockfiles as read-only and run `--fix` only on a copy.
- Save large CLI reports to a temporary file and extract only the relevant package block for inspection.
- In a `used by` line, the path ends at the requester, the group heading names the requested package, and the suffix is the requester's declared range.
