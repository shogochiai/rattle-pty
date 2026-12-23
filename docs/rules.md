# Rules of this repository

This repository has units in Rattle for programs in Rattle. A change is accepted only if every path is taken by a test
or excluded for a reason, every function is proved, and every requirement has a test that a judge agrees with.

## Files

- `UNITS`: a unit on each line, `KIND NAME [DEPENDENCY...]`, below the units that it needs. `lib` and `bin` are in
  `units/NAME/`, and their paths and theorems count. `test` and `kit` are in `tests/NAME/`. A `kit` is a library that
  only tests use. The root module is `src/lib.rt` for a `lib` or `kit`, and `src/main.rt` for a `bin` or `test`.
- `spec/requirements.txt`: `[REQ_...]`, `title:`, `text:` and `tests: UNIT::FUNCTION, ...`. A line that starts with
  spaces goes on with the one above. Every test unit is named by a requirement, and every requirement has tests.
- `spec/exclusions.txt`: `exact PATH :: REASON` or `prefix PATH :: REASON`. Only for a path that no input takes, or that
  needs a second thread or the machine itself, which the interpreter doesn't have. The reason says which, and why.
  A path that is only hard to reach needs a test, and code that nothing needs is removed.
- `docs/reference.md` is computed. Never write it. Every requirement is cited there.

## Code

- Every file is in Rattle's Rust dialect: `#![targets("x86_64-linux")]` and `#![dialect(Rust)]` in the root module, and
  nothing else to prove by hand. There is no `unsafe`, and no crate but Rattle's own library and the units above.
- `a + b` has a path that panics if it overflows. Use `saturating_add` and the like, or `checked_add` where it matters.
- `v[i]` has a path that panics. Use `get`, or an iterator.
- A `const` of a number counts as a function that is never called. Use a `fn`.
- A value that is moved in only one arm gives paths that no input takes. Borrow, or clone, instead.
- Derived `PartialEq`, `Clone` and `Debug` have a path for each variant. Derive only what is used.
- A match's arm, an `if`, each `&&` and `||`, and a `?` are choices. A closure is a function of its own. A loop has a path
  from its start, and one from each round. Short functions have few paths; join two choices only if they are one thought.
- A table, as a `match` over many keys or a list that is searched, is better than a chain of choices.
- Comments say why, in plain sentences. Names are whole words. Every public function has a comment that says what it gives.

## Tests

- A test is a function with no arguments at the top level of a `test` unit, `fn NAME() {`, closed by a lone `}`, and
  called by `main`. It uses `assert!`. It gets no arguments, and it uses no files and no network.
  A bound test that `main` doesn't call shows nothing, and the gate says so.
- The judge sees a requirement's text, the bodies of its bound tests, and the functions of the test unit and its kits that
  these use, and nothing else. So the body shows the inputs and what is expected of them, and the text says no more than
  the tests show. A changed helper is judged again with every test that uses it, so helpers are short.
- A test or kit defines no macro, and imports nothing as `assert`, `assert_eq`, `assert_ne` or `panic`.

## Measuring

`LUCI_TOOLS=/opt/luci/tool/4dbc5063f0b1 python3 /home/user/luci-rt/host/step4.py --root FOLDER --missed` measures all
units of the folder, and names the paths that no test takes. A path reads `function start [block:arm, ...] end`.
