# Changesets

This folder is managed by `@changesets/cli` and stores release notes for pending version changes.
See the [Changesets documentation](https://github.com/changesets/changesets) for the workflow and file format.

## Adding a changeset

- Add one `.changeset/*.md` file for each independently releasable user-visible change.
- Include every affected published package and its SemVer bump in the changeset frontmatter; a change in `bunlock-lockfile` affects every published package whose behavior it changes.
- Do not add changesets for internal refactors, maintenance, tests, or documentation changes that do not require a package release.
- Choose the SemVer bump from the public contract: `patch` for backward-compatible fixes, `minor` for backward-compatible functionality, and `major` for breaking changes.
- For a package before 1.0, use `minor` for breaking changes instead of `major`.
- Create `.changeset/<unique-name>.md` with this format, adding a frontmatter entry for every affected published package:

  ```markdown
  ---
  "<package-name>": patch
  ---

  Describe the user-visible change.
  ```

- Write one or two concise sentences for users describing the observable change or new capability.
  Avoid implementation details and rationale.
- For a fix, describe the problem users saw, not how the fix works:
  - Avoid: "Hold back a dedupe rewrite that would leave a dependency of the rewritten package resolving to a version outside its range."
  - Prefer: "Report a duplicate as held back when deduping it would break other dependencies, instead of breaking them with `--fix`."
- Do not edit package versions or `CHANGELOG.md` files by hand, and do not run `changeset version`, `changeset publish`, or the `release` script; the maintainer releases pending changesets.
