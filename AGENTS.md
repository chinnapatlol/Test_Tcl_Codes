# AGENTS.md

## Cursor Cloud specific instructions

This repository is a minimal Tcl scratch repo. The only artifact is `try-1`, a one-line
script (`puts "Hello world"`).

### Runtime
- Language: Tcl (interpreter `tclsh`, installed via the `tcl` apt package). The repo name
  `Test_Tcl_Codes` and `puts` syntax confirm Tcl.
- Run the script: `tclsh try-1` (prints `Hello world`).

### Lint / Test / Build
- There is no build step, no test suite, and no linter configured (no manifests, no CI).
- Validate the script by running it directly: `tclsh try-1`.

### Notes
- No package managers or dependency manifests exist, so there is nothing to install beyond
  the `tclsh` interpreter itself, which the startup update script ensures is present.
