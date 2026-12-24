# Rules of this repository

This repository has units in Rattle for programs in Rattle. luci.rt shows each architect and executor the rules by which
it measures every repository, which are in units/ldaemon/src/rules.md of its own one. Below them it shows these, which
only this one has:

- There is no `unsafe`.
- Every public function has a comment that says what it gives.
- A test may start `/bin/sh`, what POSIX has beside it, and `setsid`. It waits for every process that it starts.
- A path that needs an error of Linux may be excluded if a test can't bring that error about. The reason says which.
