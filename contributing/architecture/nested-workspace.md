# Nested workspace

`bun-nested-workspace` makes the workspaces of a nested checkout part of a host workspace.
It syncs the root `package.json` and `bun.lock` of the host with those of the checkout, so that the nested packages keep the dependency versions of their own [lockfile](lockfile.md), and the host packages keep theirs.

Paths are relative to `packages/nested-workspace/src/`.

## Modules

- `cli.ts`: parses the arguments, calls the sync or the check, and formats their results.
- `workspace.ts`: loads the files of both sides and runs the sync and the check.
- `manifest.ts`: reads the config, and merges and compares the synced fields of `package.json`.
- `lockfile.ts`: relocates the nested lockfile to its directory in the host and merges it into the host lockfile.
- `check.ts`: compares lockfiles.

`manifest.ts`, `lockfile.ts`, and `check.ts` must not write files or run `bun install`: only `workspace.ts` does, so that it can restore the host files.

## Sync

`syncNestedWorkspace` runs these steps:

1. Load both sides, and check that the host `workspaces` patterns include every nested workspace.
2. Merge the synced fields into the host `package.json`.
3. Check that the lockfiles record the overrides of their `package.json`.
   The host side is always checked, and the nested side when `overrides` are synced; a side whose `package.json` has no `overrides` field is skipped.
4. Merge the lockfiles.
5. Write `package.json` and the merged `bun.lock`, and run `bun install`, which rewrites the lockfile.
6. Load the result, and compare it with the nested checkout and with the original resolutions of the host.

- Every check and merge that can reject the input must run before the first write.
- When `bun install` fails or the result differs, both files must be restored, so that the next sync starts from the original host resolutions.

`checkNestedWorkspace` makes the comparison with the nested checkout without writing files or running `bun install`; the sync uses it for its result.

## Synced fields

- The `synced` lists in the config record which host entries came from the nested repository, so that a sync can remove those that the nested repository dropped; the sync must keep them up to date.
- A nested entry replaces a host entry with the same key, and the sync must report the replacement.

## Merging lockfiles

- `bun.lock` must be parsed with `parseLockfile`, which accepts only `supportedLockfileVersions`; add a version only after checking its format.
- The merged lockfile must record the synced root fields, because `bun install` resolves again the dependencies whose catalog entry, override, or patch differs.
- Nested entries win over host entries.
  A host dependency that the nested entry does not satisfy gets its previous resolution back as `mergeLockfiles` describes.
- The merged lockfile must have the higher `lockfileVersion` of the two, or 1 when `needsLockfileVersion1` holds for one of its entries.
- The merged lockfile must be written with `renderBunLock`.

## Comparing lockfiles

- Resolutions must be compared through dependency edges, not lockfile keys: `bun install` may hoist the same versions differently.
- Package entries must be compared by their string elements, because the metadata object differs between Bun versions.

## Ranges

Ranges must be evaluated with `Bun.semver`, as `bun install` does, except for override selection, which goes through `bunlock-lockfile`.
