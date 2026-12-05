# tinyscript 0.1.0-dev.20261205.1101.g9f683a5

A development build of tinyscript/ at 9f683a5ed08c5c95d297707ba3dd8f2ef4f3afea in
tinyactors-dev/tinyactors: not a release, and no section of CHANGELOG.md.
The compiler is being rebuilt: programs outside what it lowers
today are refused with "not lowered yet".
The CLI's smoke test runs `help`, `disassemble` and `run` on a
committed image, and compiles and runs examples/cli, on this machine only (no Docker: the Linux container smoke tests did not run);
the macOS builds are checked by their symbols and architecture, not run.
