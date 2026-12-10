# Pipex

> C · POSIX pipes · Process execution

A 42 project that recreates a two-command shell pipeline in C. It connects the output of the first child to the input of the second and handles input and output files.

![Two child processes. The first child writes to the pipe. The second reads from it.](docs/project-diagram.svg)

## How it works

- [`pipex.c`](pipex.c) opens files, creates a pipe, and starts the two child processes.
- [`children.c`](children.c) wires up file descriptors and launches commands.
- [`path.c`](path.c) resolves commands using the environment.

## Build prerequisite

The [Makefile](Makefile) expects a local `libft/` directory with compatible sources and headers. That dependency is absent from this checkout. Provide a compatible copy before running `make` on a POSIX system with an AddressSanitizer-capable C toolchain.

Once built, the following command has the same pipeline shape as `< infile grep hello | wc -l > outfile`.

~~~bash
./pipex infile "grep hello" "wc -l" outfile
~~~
