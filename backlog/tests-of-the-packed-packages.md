# Tests of the packed packages

The tests run on the sources, and publint and attw of the build check only `package.json` and the resolution of the declarations.
Nothing checks that a packed package works in a project that installs it, for example that its declarations type-check there and that its `dependencies` cover the runtime imports of the bundled `bunlock-lockfile`.

Add a `test:package` script that builds each published package, packs it with `npm pack`, installs it with its dependencies in a temporary project, and there:

- type-checks a module that imports the package, with `skipLibCheck` disabled;
- runs the packed CLI: `bunlock-dedupe` on Node.js and Bun, `bun-nested-workspace` on Bun.

Run the script in the test workflow.

## Open questions

- Which minimum TypeScript version to support and state in the READMEs.
  In a one-off check, the declarations of both packages type-checked with TypeScript 6.0.3 and 7.1.2.
