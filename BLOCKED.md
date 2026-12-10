# BLOCKED: nothing to test yet

Job: fun-memory-cards-c6912a7b (test coverage)

## What the task asks for

Raise coverage on the modules named in `SPEC.md`. The spec (`stack: static`)
names one target: the JS **game module**, covered by `node --test` for shuffle
determinism with a seeded RNG, match logic and win detection, with the DOM glue
kept in `index.html`.

## What I found

- `origin/main` and this branch contain only the Python scaffold:
  `src/fun_memory_cards/__init__.py` (`greet`), `src/fun_memory_cards/cli.py`,
  and `tests/test_smoke.py`.
- There is no game module, no `index.html`, no `package.json`, and no JS test
  file anywhere in the tree (checked with `find` for `*.js`, `*.mjs`, `*.html`,
  `package.json`).
- `node --test` runs 0 tests; `python -m pytest` runs the 4 scaffold tests and
  passes.

## Why I stopped instead of writing tests

The target module does not exist. Writing the `node --test` suite the spec asks
for would require first implementing the game module (shuffle, match logic, win
detection), which is feature work. This job explicitly says it is not shipping
features and must not change production behavior. Adding Python tests for the
`greet`/CLI scaffold would not be tests for anything named in the spec and
would not satisfy its acceptance criteria.

## What a human must decide

1. Queue the implementation job (game module + `index.html`) first, then
   re-queue this test job against it, or
2. Re-scope this job to the existing Python scaffold and say so explicitly.

No production code or tests were changed. `SPEC.md` was already modified in the
working tree by the coordinator before this job started; it is untouched by me.
