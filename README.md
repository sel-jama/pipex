# Pipex

[Process and descriptor design](#process-and-descriptor-design) · [Build and usage contract](#build-and-usage-contract)

Two child processes, one pipe, and two files. These commands express the same data flow:

~~~sh
< infile grep hello | wc -l > outfile
./pipex infile "grep hello" "wc -l" outfile
~~~

The first child reads `infile` and writes matching lines into the pipe. The second reads those lines, counts them, and writes to `outfile`. The parent closes its copies of the pipe ends and waits for the children.

**Read the implementation in execution order** · [Process creation](pipex.c) → [child file descriptors](children.c) → [command lookup](path.c)

### Build dependency

Supply a compatible `libft/` directory before running `make`. The checkout omits that dependency. The [Makefile](Makefile) also links AddressSanitizer, so use a POSIX system with a compatible C toolchain.

## Process and descriptor design

~~~mermaid
flowchart TD
    I["Input file"] --> A["First child / command 1"]
    A --> P["Pipe write end"]
    P --> R["Pipe read end"]
    R --> B["Second child / command 2"]
    B --> O["Output file"]
    M["Parent process"] -->|"fork and wait"| A
    M -->|"fork and wait"| B
~~~

The main function accepts four arguments after the executable name, opens the files, creates one pipe, and forks twice. Child code redirects input and output with `dup2` before `execve` replaces the child process image. The parent closes its pipe descriptors and waits twice.

Command lookup extracts `PATH` from the environment and tests candidate executable paths. Command text is split into argument words by project helpers. Shell-level quoting and expansion should therefore be evaluated separately from how the calling shell quotes each command argument.

## Build and usage contract

| Input | Purpose |
| --- | --- |
| `infile` | Readable source file |
| `"grep hello"` | First executable and arguments |
| `"wc -l"` | Second executable and arguments |
| `outfile` | Destination file |

With a compatible Libft installed in `libft/`, build using `make` on a POSIX system. The library must match [pipex.h](pipex.h) and the source’s utility calls. The checkout does not carry that directory.

Create a file containing two lines, one including `hello`, and run the example above. A successful command pair writes `1` with the platform’s `wc` spacing to `outfile`. Argument errors, missing executables, and unreadable files should be checked independently because the program’s exit semantics are implementation-specific.

**Engineering focus** — the parent and both children inherit descriptor copies. Closing the unused ends is essential to pipeline completion and EOF delivery.
