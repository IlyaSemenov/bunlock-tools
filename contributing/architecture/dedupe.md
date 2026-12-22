# Dedupe

`bunlock-dedupe` reads a [lockfile](lockfile.md) and has three modes: dedupe, update (`--update`), and repair (`--repair`).
Each mode has a function that takes the lockfile text and returns the new text with a summary of the changes.

Paths are relative to `packages/dedupe/src/`.

## Modules

- `cli.ts`: parses the flags, reads the lockfile, calls the function of the mode, prints the report, and writes the file only with `--fix`.
- `cli-messages.ts`, `dedupe/format.ts`, `repair/format.ts`, and `progress.ts`: render output.
- `dedupe/analyze.ts`: builds the dependency graph and classifies duplicate versions.
- `dedupe/plan.ts`, `dedupe/rewrite.ts`, and `dedupe/conflicts.ts`: choose, apply, and check rewrites.
- `dedupe/update-analyze.ts` and `dedupe/update-fix.ts`: discover updates, and validate and apply them.
- `repair/restore.ts`: restores dependency declarations.
- `registry.ts` and `registry-cache.ts`: read package metadata.

The boundaries between them:

- Analysis and rewriting must not depend on report rendering or CLI I/O.
- Discovery, safety validation, and application of updates must stay separate responsibilities.
- Registry and Bun-cache I/O must go through `registry.ts`.

## Lockfile rewrites

These rules apply to every mode that they do not exclude:

- Dedupe and version updates must never write a lockfile in which they make a dependency range resolve to an incompatible version.
- Lock keys and requester node IDs must be used for identity and safety decisions; `requestPath` is only for display.
- The declared range must be kept for display when an override replaces it; the effective range controls every decision.
- Context-specific metadata of a package tuple, such as `bundled`, must not be copied when an entry serves as a rewrite template.
- Dependency maps created from registry metadata must be sorted by package name before rendering.

## Dedupe

`classifyDuplicatePackages` gives every version of a duplicated package a status.
A version that can move to a target already in the lockfile is `can-dedupe`; an `orphan` disappears after another rewrite.

- Rewrites operate per package version, not per lock entry: a version is rewritten only when every inbound request accepts the target.
- When the analysis simulates removal of a nested entry, it must exclude the entry from lookup and preserve ancestor-before-root precedence.

`planDedupe` turns the classification into a new lockfile:

1. Rewrite and prune a copy of the lockfile in passes until a pass changes nothing, because each pass can unlock another.
   Pruning of unreachable entries must run even when a pass rewrites nothing, so that an already deduplicated lockfile can still be cleaned up.
2. Compare the dependencies of the result with those of the input.
   Only the final result is checked: a pass may leave a conflict that a later pass resolves.
   A conflict that the input already has does not block the result.
3. For each new conflict, hold back the rewrites that produced it, and repeat from the input.
   The set of held-back rewrites must only grow, so that the loop ends.
4. When no rewrite explains the conflicts, hold back every rewrite of the attempt; when there was none, keep the input unchanged.

The report shows a held-back version as `cannot-dedupe` with its conflicts, so analysis for a report must use the same plan.
Rewrites and removals of unreachable entries must be counted separately in result counters and CLI summaries.

## Updates

An update moves a package that requests an old duplicate to a version that accepts the newer one.

1. `analyzeDuplicatePackagesWithUpdates` finds the packages that block dedupe and looks for their suitable versions in the registry.
2. `assessSuggestedUpdates` drops the updates that cannot be written, such as those that need packages absent from the lockfile.
   It accepts a compatible version anywhere in the lockfile, so it is only a filter before the next step.
3. `planAndApplyUpdates` applies the remaining updates, dedupes the result, and checks the updated entries in their own context of the final lockfile.
   It must skip the updates that the final lockfile does not satisfy, and repeat from the input without them.

`--update` without `--fix` must run the same validation, so that its report names the updates that `--fix` would skip.

## Repair

`repairLockText` restores the dependency maps and optional-peer declarations of the locked versions from the registry.

- Repair must not change package versions or lock keys, or perform deduplication.
- Published metadata must be verified against the archive integrity in the lockfile before its declarations are restored.
- Patched and non-registry entries must stay unchanged.
- An entry whose restored declarations require a dependency absent from its lockfile context, including a non-semver request, must be skipped and reported with the missing dependencies.
- Incompatible existing resolutions that the restored declarations expose must be reported in both preview and fix output; repair does not resolve them.

## Registry access

`registry.ts` reads metadata from the npm registry, or from the cache of Bun with `--offline`.

- A registry failure must abort the run with `RegistryError` before anything is written, because partial data would skew the report; only a 404 means that a package does not exist.
- Passes of one run share requests through a `PackumentCache`; `registry-cache.ts` keeps responses between runs.
- `--offline` cannot be combined with `--fix`, because the cache of Bun lacks the integrity that a lockfile entry needs.
