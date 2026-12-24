# rattle-pty

Terminals for programs in Rattle: a terminal's screen as a program would see it, a pseudo-terminal with a program
in it, and rules that tell from the screen what that program is waiting for.

The units `turn` and `agent` hold a whole session with a coding agent's command line, and the program `pty_agent` is such a session. `pty_agent SETTINGS PROMPT ANSWER FOLDER` gives the agent the question in the file PROMPT and puts its answer into the file ANSWER. If the agent has written no answer there, the rows of its last screen are printed. A session that fails ends with code 1 and the error. `docs/settings.md` has the settings, with those for three agents.

Every path through the code is taken by a test or excluded for a reason, every function is proved, and every requirement in
`spec/requirements.txt` has a test that a judge found to test it. The repository is kept by luci.rt, which measures
all this before it accepts a change. `docs/reference.md` lists the requirements and `docs/rules.md` the rules.

The compiler is a fork of [Rattle](https://github.com/anthropics/rattle) with path dumps. The units `terminal` and `agent` stand on `linux` and `process` of [rattle-std](../../../rattle-std), so whoever uses them needs the patch for Linux's calls that lies there, too. `screen`, `rules` and `turn` need none.
