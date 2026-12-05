# hrk_shell (`custom-shell`)

A lightweight Unix shell written in C from scratch, featuring a custom command parser, built-in commands, environment variable management, and external binary execution via `fork` and `execve`.

## Features

- **Interactive REPL**: Reads commands in a `[hrk-shell]>> ` prompt loop and handles `EOF` (`Ctrl+D`).
- **Custom String & Environment Helpers**: Implements string manipulation (`my_strcmp`, `my_strncmp`, `my_strlen`, `my_strcpy`, `my_strncpy`, `my_strdup`, `my_strchr`, `my_strtok`) and environment lookup (`my_getenv`) from scratch without relying on `<string.h>`.
- **Built-in Commands**:
  - `pwd` — Print the current working directory.
  - `cd <path>` — Change the current working directory.
  - `echo [-n] [args...]` — Print arguments to stdout (supports `-n` to suppress the trailing newline and `$VAR` environment variable expansion).
  - `env` — Display all environment variables.
  - `setenv VAR=value` / `setenv <var> <value>` — Set or add an environment variable.
  - `unsetenv <var>` — Remove an environment variable.
  - `which <command>` — Identify shell built-ins or resolve external commands in `PATH`.
  - `exit` / `quit` / `q` — Exit the shell.
- **External Command Execution**: Forks a child process, resolves executables across `PATH` directories (with a fallback to the current working directory), executes via `execve`, and reports signal termination.

## Project Structure

```text
.
├── main.c              # Shell loop and built-in dispatch
├── parser.c            # Whitespace tokenizer and memory cleanup
├── builtins.c          # Built-in command implementations
├── executor.c          # Process forking, PATH resolution, and execve
├── helper_functions.c  # Custom string and environment utility functions
├── hrk_shell.h         # Shared headers and function prototypes
└── Makefile            # Build configuration
```

## Build & Run

### Prerequisites
- `gcc`
- `make`
- A POSIX/Linux environment

### Commands

```bash
# Build the shell (compiles with -Wall -Wextra -Werror)
make

# Run the shell
./hrk_shell

# Remove the compiled binary
make fclean

# Rebuild from scratch
make re
```
