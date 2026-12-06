<div align="center">

<img src="verma-logo.png" alt="Verma logo" width="120">

# Verma Issue Tracker

**Report bugs and suggest improvements for the Verma programming language and its tools.**

[![NPM](https://img.shields.io/npm/v/@nawrasse/verma?color=9EB17C&label=NPM)](https://www.npmjs.com/package/@nawrasse/verma)
[![VS Code Extension](https://img.shields.io/badge/VS%20Code%20Extension-Verma%20Language%20Support-9EB17C)](https://marketplace.visualstudio.com/items?itemName=nawrasse.verma-language)

[Report a bug](../../issues/new/choose) | [Suggest a feature](#suggesting-a-feature) | [Before you report](#before-you-report) | [Security and licensing](#security-and-licensing)

</div>

This repository is the public place to report problems with **Verma** (`.vrm` files) and to ask for
improvements. It contains no source code, only the issue forms and the conversation around them.

## What belongs here

You can open an issue about any of these:

| Area | Examples |
|---|---|
| **The language** | A program that behaves differently from what you expect, a wrong or confusing error message, a type checker mistake. |
| **The command line tool** | A problem with `verma run`, `check`, `test`, `fmt`, `build`, `repl`, or the package manager (`init`, `add`, `install`). |
| **The standard library** | A function in `std/strings`, `std/arrays`, `std/json` and the others that returns the wrong result. |
| **The VS Code extension** | Missing or wrong highlighting, completion, diagnostics, formatting, running or debugging. |
| **Documentation** | Something that is missing, unclear or wrong. |

## Before you report

A few quick checks make a report much easier to act on:

1. **Update to the latest version** and see if the problem is still there:
   ```
   npm install -g @nawrasse/verma@latest
   ```
2. **Search the existing issues**, open and closed. Your problem may already be reported or fixed. If so, add
   a comment or a reaction there instead of opening a new issue.
3. **Reduce it.** If you can, cut your program down to the smallest piece of code that still goes wrong.

## Reporting a bug

[Open a new issue](../../issues/new/choose) and choose **Bug report**. Please fill in the form and include:

- **Your Verma version**: run `verma --version`.
- **Your Node.js version and operating system**: run `node --version`.
- **The code that goes wrong**, as text in a code block, not a screenshot.
- **What you expected to happen** and **what happened instead**, including the full error message.
- For editor problems, the version of the **Verma Language Support** extension and any text from the
  **Verma** output panel in VS Code.

A good report looks like this:

````markdown
**Version:** verma 2.0.0, Node 22, Windows 11

**Code:**
```verma
const xs = [1, 2, 3]
print(xs[3])
```

**Expected:** an error, because index 3 does not exist
**Actual:** prints `null`
````

## Suggesting a feature

Open a new issue and describe:

- **The problem you are trying to solve**, in plain words. What are you doing that is hard or impossible today?
- **How you would like it to work**, ideally with a small example of the code you wish you could write.
- **What you do now instead**, if there is a workaround.

Describing the problem first, not only the solution, helps a lot in finding the right design. Not every idea can
be accepted, because Verma aims to stay small.

## What to expect

Issues are read and sorted by the maintainer. A report that has a version number, a small example and the exact
error message can be reproduced quickly. If something cannot be reproduced, you may be asked for more detail, and
an issue that stays without enough information may be closed. You can always reopen it with new details.

Please be kind and stay on topic. Everyone here is trying to make Verma better.

## Security and licensing

- **Security problems:** please **do not** post these in a public issue. Email
  [nawrasseandaloussi@gmail.com](mailto:nawrasseandaloussi@gmail.com) with the details, and give some time to fix the
  problem before sharing it.
- **Licensing questions and commercial licenses:** email the same address. Verma is distributed under the
  Verma Proprietary Software License (VPSL), so licensing questions are handled by email, not in issues.

## Links

- Verma on GitHub: <https://github.com/verma-lang>
- NPM Package: <https://www.npmjs.com/package/@nawrasse/verma>
- VS Code Extension: <https://marketplace.visualstudio.com/items?itemName=nawrasse.verma-language>
