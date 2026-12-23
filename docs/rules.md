# Rules of this repository

This repository has units in Rattle for programs in Rattle. luci.rt shows each architect and executor the rules by which
it measures every repository, which are in units/ldaemon/src/rules.md of its own one. Below them it shows these, which
only this one has:

- There is no `unsafe`.
- Every public function has a comment that says what it gives.
- `LUCI_TOOLS=/opt/luci/tool/4dbc5063f0b1 python3 /opt/luci/hand/native/step4.py --root FOLDER --missed` compiles,
  proves and runs all units, and names the paths that no test takes. Measure with it.
