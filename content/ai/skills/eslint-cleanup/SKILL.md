---
name: eslint-cleanup
description: "Remove eslint-disable comments (especially file-wide /* eslint-disable */ headers) from WebHare module code and fix the lint issues they hid, with one commit per kind of issue so the change is easy to review. Use when asked to clean up, remove or reduce eslint-disables, fix the ESLint issues in a module or directory, or make legacy TypeScript/JavaScript lint-clean."
---

# ESLint cleanup

Older WebHare code often starts with a file-wide `/* eslint-disable */`, eg. because `wh devkit:es2ts` added it
when converting a file with lint errors it couldn't fix. This skill removes those disables and fixes what they hid, in a series of small commits a
reviewer can check one rule at a time.

## Scope

- Fix only what ESLint reports. Don't fix TypeScript errors, and keep `// @ts-nocheck` headers, unless a lint fix
  can't be done without it. Type cleanup is a separate job.
- Keep behaviour the same. A lint fix that would change what the code does at runtime (eg. adding an `await`) isn't
  a lint fix: leave the runtime behaviour as it is, or ask the user first.
- When you're done, the files must have no file-wide `eslint-disable`. Use `// eslint-disable-next-line <rule> --
  <reason>` only for single lines that really can't be fixed, and always give a reason.

## Running ESLint

`wh validate <file>...` lints the files you pass with WebHare's ESLint configuration and prints each problem with
its rule, eg. `mod::mymodule/js/foo.ts:1:5: 'x' is never reassigned. Use 'const' instead. (eslint rule:
prefer-const)`. It exits non-zero when it finds problems. See the
[typescript-development](../typescript-development/SKILL.md) skill for `wh devkit:lintchanged` and `wh checkmodule`.

- `wh validate` only accepts files inside the WebHare installation (eg. the module's directory under
  `installedmodules`), not a copy of the module elsewhere, such as a separate git worktree.
- It honours `eslint-disable` comments, so it doesn't show what a disable hides. Remove the disable to see it.

## Steps

1. Start a new branch for the cleanup, so it can be reviewed as a whole.
1. List the disables: `git grep -n "eslint-disable" -- <directory>`.
1. For each file with a file-wide `/* eslint-disable */`, remove the comment, run `wh validate` on the file and note
   which rules it reports.
1. First commit: replace every file-wide `/* eslint-disable */` with a list of the rules the file actually breaks,
   eg. `/* eslint-disable @stylistic/brace-style, no-alert -- TODO fix these */`. The directory now lints clean with
   only those rules disabled, so the next commits can remove them one by one.
1. For each kind of issue, in turn:
   1. Fix every occurrence of that rule in the files you're cleaning up.
   1. Remove the rule from the file's header, or remove the header when it was the last rule.
   1. Run `wh validate` on all files in the directory. It must report nothing.
   1. Commit, with a message naming what was fixed (eg. `Fix brace-style and comma-style lint issues`). Explain
      anything a reviewer wouldn't expect in the commit body, eg. dead code you removed along the way.
1. Finish with `git grep -n "eslint-disable" -- <directory>`: only `eslint-disable-next-line` lines with a reason
   may remain.
1. Run the tests that cover the code (see [running-tests](../running-tests/SKILL.md)), or tell the user which
   tests you couldn't run.

Group rules that go together and are checked the same way, such as several `@stylistic/*` rules, or
`no-floating-promises` with `no-misused-promises`. Keep everything else in separate commits.

Line numbers you noted go stale when you edit a file, eg. after adding the header in the first commit. Run
`wh validate` again before applying fixes by line number.

## Common fixes

| Rule | Fix |
| --- | --- |
| `@stylistic/brace-style` | Usually `if (x) //comment` with the `{` on the next line: move the `{` before the comment, `if (x) { //comment`. |
| `@stylistic/comma-style` | Move leading commas to the end of the previous line. |
| `@typescript-eslint/no-floating-promises` | `void promise` keeps the current behaviour. Don't add `await`: that changes timing and error handling. `Promise.resolve().then(fn)` can become `queueMicrotask(fn)`. |
| `@typescript-eslint/no-misused-promises` | Async event handlers: `el.addEventListener("x", ev => void this.onX(ev))` instead of `this.onX.bind(this)`. A promise in a condition (`if (promise)`) is always true: remove the check and the dead branch, and say so in the commit message. |
| `@typescript-eslint/restrict-plus-operands` | Convert explicitly, eg. `"Failed: " + String(e)`. |
| `@typescript-eslint/no-unused-vars` | Remove the variable or import. Unused imports may name exports that no longer exist. |
| `@typescript-eslint/no-require-imports` | Use an `import`. Remove side-effect `require()`s of modules that are already imported. |
| `import/no-named-as-default`, `import/no-named-as-default-member` | Import the named export (`import { X } from`) instead of the default, or instead of `Default.X`. |
| `prefer-const` | Split mixed declarations such as `let a = '', b = x;` into a `let` and a `const`. |
| `no-alert` | `prompt()`/`confirm()` without a non-blocking alternative: `// eslint-disable-next-line no-alert -- <reason>`. |
