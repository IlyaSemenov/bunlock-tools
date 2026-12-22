# User documentation

## Content

- Describe what each tool does and how to read its output, not how it computes it.
- Write user documentation as a guide to using the API in plain terms: what to call and what it does, not how it is typed or implemented.
- Start each section from what users want to achieve in their application, such as retrying failed requests, rather than from a description of the package or its concepts.
  Name only a task that users really have; when none fits, state plainly what the API does instead of inventing a task for a "To …" opening.
- Open each section with a short statement of the common case and its example, and put details, alternatives, and edge cases after the example.
- Write a rule that users must follow as an instruction, such as to call `close` before the process exits, rather than as the check or error that enforces it.
- State a limitation, something that users cannot do, as a description, such as "A streamed request cannot be retried", rather than as an instruction to avoid it, unless the description loses clarity.
- Other things being equal, write the happy path as an instruction of what to do, such as "Pass the options to `connect`", rather than as a description of the API, such as "`connect` takes options".
  This is a preference, not a rule: keep a description wherever it reads more clearly.
- Do not restate in prose what users see in their editor's types or learn from a TypeScript or runtime error.
- Document every guarantee that users' applications rely on, such as the order in which callbacks run or what a failed request leaves unchanged.
  Mention another edge case only when it helps users prepare or act, not merely because rare code must change for it or when it only repeats what the CLI output or the existing text already says; record other edge cases in the [architecture](architecture.md) and cover them with tests.
