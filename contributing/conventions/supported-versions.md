# Supported versions

- Declare the minimum versions of the runtimes that a published package supports in `engines` of its `package.json` and in its README.
- In `bunlock-dedupe`, use only the APIs of the minimum Node.js version of `engines`, or check that the runtime has a newer one before calling it: tsdown builds for that version and lowers newer syntax but not newer APIs.
  This includes the code of `bunlock-lockfile`, which is bundled into the package.
- Do not test the minimum versions of the runtimes: CI runs the versions of `mise.toml`.
