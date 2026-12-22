# Contributing to bunlock-tools

This guide covers working on the tools; [README.md](README.md) lists them for their users.

## Setup

Install the tools of `mise.toml` with [mise](https://mise.jdx.dev), then the dependencies, from the repository root:

```sh
mise install
bun install
```

Run a script below with `bun run <script>`.

## Scripts

From the repository root, `build`, `types`, and `test` run in every workspace package that has them; run them in a package directory to check only that package.

- `test`: runs the tests.
- `types`: type-checks the sources and the tests.
- `lint`: lints and formats the code, fixing what it can.
- `lint:check`: checks linting and formatting without changing files.
- `check`: runs `types`, then `lint`.
- `build`: builds the published packages into their `dist/`.

## Documentation

- [Agent instructions](AGENTS.md): rules for code, documentation, and checks that every change follows.
  Each package adds its own rules:
  - [bunlock-dedupe](packages/dedupe/AGENTS.md): public contracts, fixture tests, and reproductions from supplied lockfiles.
  - [bun-nested-workspace](packages/nested-workspace/AGENTS.md): public contracts.
  - [bunlock-lockfile](packages/lockfile/AGENTS.md): changes to the code that both tools share.
- [Architecture](contributing/architecture.md): how the packages depend on each other, how each of them works, and what to preserve when changing it.
- Conventions:
  - [Documentation](contributing/conventions/documentation.md): where to record knowledge, and how to write each kind of document.
  - [User documentation](contributing/conventions/documentation/user-documentation.md): how to write the READMEs and CLI text for users.
  - [Testing](contributing/conventions/testing.md): where to place tests and how to write them.
  - [Supported versions](contributing/conventions/supported-versions.md): how to change the supported versions of Node.js and Bun.
- [Decisions](contributing/decisions.md): trade-offs between designs, to weigh before proposing another design.
- [Backlog](backlog.md): work to do, ideas, and questions to research.
- [Changesets](.changeset/README.md): how to describe a user-visible change for its release.
