# CLAUDE.md - Imagery Testing Harness

Guidance for Claude when working in this repository. Read at session start, then `README.md`.

## What this is

The **Imagery Testing Harness**: one ncurses screen for testing every application the author works on. Each application
is a **testing suite** (App Builder Testing Suite, Imagery LogicBank Studio Testing Suite or Studio Testing Suite for
short, Service Center Testing Suite, ...). The harness imports an application's test cases, groups them into categories
(Unit, UI, Lint, Database, Integration, End-to-end, Build, Other) and runs them, showing each case's status live.

- The harness is a compiled C++17 program with ncurses (author, 2026-12-06: "the cursor app should be a compiled C++ app
  using the ncurses library"). The tests it runs can be anything: Python, shell, ctest, make, npm.
- It came from Api_Logic_Client (`testing-harness/`, commits fa22d61 and f570357), moved here with its history.
- Applications describe themselves in a `testharness.json` at their top (`suite`, `short`, `cases`, `only`; README).
  Api_Logic_Client's is the example: 19 cases, each `tools/run_tests.sh --only TEXT`.

## Build and test

```bash
cmake -S . -B build && cmake --build build -j
ctest --test-dir build --output-on-failure
```

Needs a C++17 compiler, CMake 3.16+ and ncurses; everything else is in `third_party/` (no download at build time).
Build with both g++ and clang++ before handing over (`CXX=clang++ cmake -S . -B build-clang`); both must be free of
warnings. The tests include the screen driven in a pseudo-terminal and FIGlet output compared with the figlet program's.

## Rules

- **Modular:** only `src/tui/` uses curses; the core library (`testharness_core`: model, categories, importers, runner,
  store, figlet) builds and is tested without it. One concern per file. A new kind of test is a new `Importer`.
- **Colours by role:** drawing code names a `Role` (`src/tui/theme.h`), never a colour. Themes: dark, light, colorful,
  base (no colours). Badges are the same in every coloured theme: PASS white on green, FAIL white on red, untested white
  on black, RUN black on yellow (author's choice).
- **Nothing is written into the applications tested:** everything lives in `~/ImageryTesting` (`$TESTHARNESS_HOME`).
  Importers read files as text and never import or run a project's code to find its tests (ctest -N is the exception).
- **Licence headers:** every source file starts with `// © 2026 Imagery Business Systems, LLC.` and
  `// SPDX-License-Identifier: MIT`. Third-party files keep their own licences (`third_party/`), listed in README.
- **Docs in the same commit:** README (what a user sees or can do, keys, settings, the command line, the code table).
- **Checklist:** any piece of work with more than one step gets the session's task checklist.
- No emojis, no model identifiers in commits or docs. ASCII only on the screen (spinners, frames, banners).

## Git

`main` is the released line (author, 2026-12-06: "make the current working tree main, and create another head for
your changes"). Work on a `claude/<topic>` branch (now `claude/submodule-ready`); the author merges via pull requests.
Applications carry the harness as a submodule pinned to a commit on `main`. Open a pull request only when asked.
`git push -u origin <branch>`; never force-push.
