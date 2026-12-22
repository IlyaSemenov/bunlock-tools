# Testing

## Placing tests

- Keep focused module tests beside their source: `foo.test.ts` and `foo.type-test.ts` test `foo.ts`.
- Test each behavior at the lowest level that can check it: a helper directly, a module that combines helpers by its own unit tests.
- Keep a test of how several modules work together beside the module that combines them, or beside the modules it covers until such a module exists.
- Keep in `tests/` of a package the tests of behavior that no module owns, such as a scenario of the CLI, and package-boundary tests, importing the package by name: they see only the public API.
  `paths` of `tests/tsconfig.json` resolves the name to `src/`, so the tests need no build.
- The fixture tests of `bunlock-dedupe` are an exception: they are in `test/` and run the pipeline through its internal modules.
- Give each kind of test a file suffix that tells which script runs it:
  - `*.test.ts`: runtime tests, which the `test` script runs.
  - `*.type-test.ts`: compile-only type tests, which only the `types` script checks.

## Writing tests

- Keep tests deterministic so a failure repeats on every run.
  Generate random inputs from an explicit seed and print the seed in failure messages so the failing input can be replayed.
- Order the tests of a file and of each `describe` block as the chapters of a description of the contract: the main case first, then its variations, errors, and edge cases.
  Add a new test at its place in this order rather than at the end of its file or block.
- Add a `describe` block where the file gives a reason for it: several APIs or behaviors in one file, or a fixture that belongs to some cases but not all.
  Name such a block after what it covers and keep its fixtures inside it.
- Distinguish several same-kind values by role rather than by order.
  When values differ only by order, number them with digits instead of ordinal words.
