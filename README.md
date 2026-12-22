# rattle-pty

Terminals for programs in Rattle: a terminal's screen as a program would see it, a pseudo-terminal with a program
in it, and rules that tell from the screen what that program is waiting for.

Every path through the code is taken by a test, every function is proved, and every requirement in
`spec/requirements.txt` has a test that a judge found to test it. The repository is kept by luci.rt, which measures
all this before it accepts a change. `docs/reference.md` lists the requirements and `docs/rules.md` the rules.

The compiler is a fork of [Rattle](https://github.com/anthropics/rattle) with path dumps.
