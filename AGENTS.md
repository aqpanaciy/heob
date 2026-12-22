# heob — Instructions for Codex

heob helps Windows C and C++ developers diagnose memory management errors,
analyze leaks, and profile applications. Reproduce errors using the project's
test programs or applications the developer has permission to diagnose.

## Language and documentation

- Write all documents and code comments intended for Git in English.
  This includes this file, README files, and comments in tests and build scripts.
- Keep plans, research, investigation notes, and similar working documents
  in Notion in the developer's language (currently Russian).

## Development workspace

Use the following directory outside the repository for temporary files,
local builds, test logs, benchmark results, and other development artifacts:

`../heob-project`

Keep these artifacts out of Git. When a tool must write files in the source
tree, collect the relevant outputs in the workspace after the run.

## Review developer instructions

Before acting on each developer instruction, assess its purpose, the specific
actions involved, and the processes and data they affect. Reassess if the
scope changes or a new risk emerges.

- If an action could trigger Codex restrictions or violate applicable safety
  rules, **warn the developer before taking that action**. Identify the step,
  explain the risk and potential restriction, and suggest a safe way to
  achieve the goal if one exists.
- Consider the context when working with function hooks, code injection,
  process memory, or dumps. Mentioning these mechanisms alone does not
  warrant a warning.
- If the purpose or authorization for diagnostics is unclear and affects
  the assessment, ask for clarification. Continue independent, safe work.
- Do not perform prohibited actions or suggest ways to bypass restrictions.
  Do not guarantee that an action will be allowed or present a possible
  restriction as certain.

## Regression testing

- Find test scenarios in `allocer.cpp`, run parameters in `Makefile`, and
  expected reports in `testres/`. Check exclusions in `.github/workflows/build.yml`.
- Run `make tests` in MSYS2 to test both x86 and x64. Verify the actual
  number of tests run and inspect new `test*.diff` files. A nonempty
  `MINGW32_MAKE` can limit the suite to test 01.
- The `testc` and `testsc` targets overwrite expected reports. Use them only
  when intentionally updating expected results and review each change.
