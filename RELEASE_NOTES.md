# tinyscript 0.1.0-dev.20261205.1142.ga07f633

A development build of tinyscript/ at a07f633db3413b87d46eabdc5c4097163e1c3b37 in
tinyactors-dev/tinyactors: not a release, and no section of CHANGELOG.md.
The compiler is being rebuilt: programs outside what it lowers
today are refused with "not lowered yet".
The CLI's smoke test runs `help`, `disassemble` and `run` on a
committed image, and compiles and runs examples/cli, on this machine only (no Docker: the Linux container smoke tests did not run);
the macOS builds are checked by their symbols and architecture, not run.
