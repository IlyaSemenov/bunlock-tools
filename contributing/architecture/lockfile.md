# Lockfile

`bunlock-lockfile` models the text of `bun.lock` and the rules by which Bun reads it.
Both tools must use it to parse, render, and look up dependencies, so that they agree on what a lockfile means.

Paths are relative to `packages/lockfile/src/`.

## Format

`parse.ts` parses the text into the types of the lockfile and rejects a structure it does not support with `BunLockFormatError`; `render.ts` writes it back in the layout of Bun.

- Package tuple metadata must be read from the object slot and keep its position: registry packages store it third, while git packages store it second.
- Rendering must preserve the order of package keys.

## Dependency lookup

`resolveDependencyLockKey` in `resolve.ts` finds the entry that a dependency resolves to; it needs only the lock keys.

- For a package requester, the lookup order must be the exact `requester/dependency`, the closest ancestor-provided nested entry, then the root `dependency`.
- For a lookup without a requester, the root entry must come first, and a nested entry is accepted only when it is the unique candidate.

## Overrides

An override replaces the declared range of a dependency, for every requester or only for those that its rule selects.
`overrides.ts` finds the rule that applies, `requester.ts` describes the requesting package or workspace to it, and `manifest-overrides.ts` converts the `overrides` of a `package.json` to the form of `bun.lock`.

- The overrides of `bun.lock` must be treated as the effective dependency ranges and applied as Bun 1.4.4 does.
- Every override lookup must receive the requesting package, because a rule can be scoped to a parent.
- `package.json` overrides must be converted to `bun.lock` overrides as Bun 1.4.4 does.
  The conversion must throw on the rules that Bun skips with a warning instead of skipping them.
  Limitation: it does not detect values that Bun cannot parse as a dependency spec.

## Ranges

`ranges.ts` evaluates whether a version satisfies a range and whether a resolved dependency keeps its entry reachable.
`selector-ranges.ts` reads the ranges in override selectors as Bun does where Bun differs from the `semver` package.

- Prerelease compatibility must follow the default semver range semantics: a prerelease satisfies only comparator sets that explicitly opt into a prerelease with the same major, minor, and patch tuple.
- Compatibility of a non-semver range is unknown, and callers must handle it conservatively.
- An optional peer whose resolved entry is known not to satisfy its effective range must not form a reachability edge; with unknown compatibility it does.
