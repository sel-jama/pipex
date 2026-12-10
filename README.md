# Pipex

Two child processes, one pipe, and two files. These commands express the same data flow:

~~~sh
< infile grep hello | wc -l > outfile
./pipex infile "grep hello" "wc -l" outfile
~~~

The first child reads `infile` and writes matching lines into the pipe. The second reads those lines, counts them, and writes to `outfile`. The parent closes its copies of the pipe ends and waits for the children.

**Read the implementation in execution order** · [Process creation](pipex.c) → [child file descriptors](children.c) → [command lookup](path.c)

### Build dependency

Supply a compatible `libft/` directory before running `make`. The checkout omits that dependency. The [Makefile](Makefile) also links AddressSanitizer, so use a POSIX system with a compatible C toolchain.
