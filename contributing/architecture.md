# Architecture

The repository publishes two independent tools and keeps the code they share in a private package:

- `bunlock-dedupe` in `packages/dedupe/`: analyzes, deduplicates, updates, and repairs one `bun.lock`.
- `bun-nested-workspace` in `packages/nested-workspace/`: keeps the root files of a host workspace in sync with a nested checkout of another workspace.
- `bunlock-lockfile` in `packages/lockfile/`: parses and renders `bun.lock`, and resolves its dependencies and overrides.

## Package boundaries

- The published packages import `bunlock-lockfile` and must not import each other; `bunlock-lockfile` must not import either of them.
- Lockfile parsing, rendering, and dependency lookup must be implemented once, in `bunlock-lockfile`.
- `bunlock-lockfile` must stay independent of dedupe, repair, registry access, and CLI I/O.
- `bunlock-lockfile` and `bunlock-dedupe` must not use Bun-specific APIs, because `bunlock-dedupe` also runs on Node.
  `bun-nested-workspace` runs only on Bun and uses its APIs.

## Bundling

`bunlock-lockfile` is not published, so each published package bundles it.

- A published package must list `bunlock-lockfile` in `devDependencies`, and its published JavaScript and declarations must not import it.
- A published package that bundles `bunlock-lockfile` must declare the runtime imports of `bunlock-lockfile` in its own `dependencies`.

## Topics

A change in `packages/lockfile/src/` affects both tools, so read the topics of the tools that use the changed function too.

- [Lockfile](architecture/lockfile.md), `packages/lockfile/src/`: how `bun.lock` is read and written, how a dependency resolves to an entry, and how overrides change its range.
- [Dedupe](architecture/dedupe.md), `packages/dedupe/src/`: how `bunlock-dedupe` chooses, checks, and applies lockfile rewrites, updates, and repairs.
- [Nested workspace](architecture/nested-workspace.md), `packages/nested-workspace/src/`: how `bun-nested-workspace` merges, installs, and compares the root files.
