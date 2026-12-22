# bunlock-tools Workspace Agent Guide

## Overview

Tools that read and rewrite Bun `bun.lock` files.

Read the affected package's README completely before changing its CLI behavior, public API, supported runtimes, output, or user documentation.
Each workspace package's `AGENTS.md` adds the conventions specific to that package.

Before starting a task, find the documents that cover it in the [project documentation](CONTRIBUTING.md#documentation) and read them.

## Scope

- Keep production code in each package's `src/`.
- Keep package `src/index.ts` files limited to explicit public exports.
- Export from `src/index.ts` of a published package every interface that the inferred types of its public values reference, so that the declarations of a consumer module can name them.
- Treat published package `package.json` exports and supported runtimes as public contracts.
- Name a directory of one concept in the singular, such as `repair/`, and a directory of like items in the plural, such as `fixtures/`.

## Tooling

- Build every published package with the same tsdown setup, generating declarations with Oxc.
- Typecheck with `bun check`.
- Declare development tools shared by several packages in the root `workspaces.catalog` and reference them as `catalog:`.
- Keep `dependencies` of published packages as plain ranges: `changeset publish` publishes through npm, which does not rewrite `catalog:` or `workspace:` specifiers.

## Architecture

- Before changing code in a package's `src/`, read the topics that the [architecture](contributing/architecture.md#topics) lists for it.

## Design

- With every change, look for refactorings that reduce the complexity of the code it touches, such as duplicated logic or a concept spread over several modules.
  Make those that ease the change, and propose the others in the final report, listed apart from its fixes.
- Before adding a helper, search for an existing one that does the same, including in `bunlock-lockfile`.
- Give a domain rule or contract a function of its own at its first use, such as how a cache key is built or which values an option accepts, so that the next use finds it; move such a function to a module of its own when several modules use it.
  Do not extract code that only looks alike.
- Split a module when it holds several distinct concepts that read better apart.
- Check a call or a value that types reject against an interface whose only property is named after the reason, such as `NotAKey`, rather than against `never`, so that the error tells the reason.
  Give the property the details that users need to fix the call, such as the accepted keys, or `never` when there are none.
- Do not reshape existing code for an item of the backlog before its work starts.
  When a change introduces a concept that an item of the backlog will extend, such as an option set or an event type, name and shape it for that item too.

## Refactoring

- When moving or splitting code, move its tests to follow it.

## Documentation

- When a change makes a statement in a document false or produces knowledge that would change what its reader decides, update the document that owns it, as the [documentation conventions](contributing/conventions/documentation.md) describe.
  Fix a false statement rather than add an explanation next to it.
- Before changing a README or CLI text, read the [user documentation conventions](contributing/conventions/documentation/user-documentation.md).
- Mention a rejected alternative only as a one-clause reason or in a [decision](contributing/conventions/documentation.md#decisions).
- Before changing a design that a decision records, read the decision and update it in the same change.
- Record deferred work as a [backlog item](contributing/conventions/documentation/backlog.md); when the [backlog](backlog.md) has an item for the task, update the item in the same change.
- Add JSDoc to every exported declaration and to internal helpers whose contract, inputs, output, or failure behavior is not obvious.
- Add inline comments beside every non-obvious invariant, algorithmic choice, safety constraint, and intentionally limited behavior.
- Update nearby JSDoc and inline comments whenever the documented code changes, and remove comments that no longer apply.
- Write README, CLI, and public JSDoc text for users who do not know the implementation.
- Do not narrate self-evident syntax or restate what a name already communicates.
- Describe a default only when readers need it to make a decision or avoid surprising behavior.
- Use One Sentence Per Line for connected prose.
- Keep semantically connected explanations as prose paragraphs, and use lists for separate assertions.
- Link a file of another repository by a tag or a commit, such as of the version you checked, never by a branch such as `main`, whose file changes.
  Link the description of a library as a whole, such as its README, without a version.

## Tests

- Before adding or moving a test, read the [testing conventions](contributing/conventions/testing.md).

## Changesets

- Add changesets as [.changeset/README.md](.changeset/README.md) describes.

## Commits

- Start the subject of a commit that belongs to one package with the package name, a colon, and a lowercase imperative summary, such as `bun-nested-workspace: take the nested root workspace name from its package.json`.
- Write the subject of any other commit as a capitalized imperative sentence without a prefix, such as `Describe the commit subject style in AGENTS.md`.
- Do not start a commit subject with `Release `: the test workflow skips such commits as release commits.

## Checks

- Run package checks from that package's directory or use root scripts to check every workspace package.
- Build and publish each package from its own directory.
- Run `bun dedupe` after changing dependencies: the test workflow fails when `bun.lock` has duplicate versions.
- Run the `types` script when public types, shared interfaces, or TypeScript configuration change.
- Run the `test` script when behavior changes.
- Run the `build` script when package exports, declarations, supported runtimes, or the bundling of `bunlock-lockfile` change.
- Treat `bun run lint` and `bun run check` as mutating commands because they run oxlint and oxfmt with auto-fixes.
