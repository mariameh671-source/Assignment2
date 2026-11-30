# Assignment 2
## Project Overview

This project demonstrates basic process management concepts in Operating Systems using the C programming language and Linux commands.

The project covers process creation using `fork()`, managing background processes, stopping and resuming processes, linking multiple C files, and inspecting dynamic libraries.

## Objectives

- Understand how processes are created using `fork()`.
- Learn how to manage processes using Linux commands.
- Understand the role of the linker.
- Understand the role of the loader.
- Compile and run C programs using GCC and Makefile.
- Inspect shared libraries using `ldd`.

## Project Structure

The repository contains the following files:

| File | Description |
|---|---|
| `process_creation.c` | Demonstrates process creation using `fork()`. |
| `file1.c` | Contains the `hello()` function. |
| `file2.c` | Calls the function defined in `file1.c`. |
| `simple_program.c` | A simple C program used to inspect dynamic libraries. |
| `Makefile` | Automates the compilation of the C programs. |
| `answers.txt` | Contains the explanations and theoretical answers. |
| `LICENSE` | Contains the open-source license. |
| `Screenshots/` | Contains screenshots of compiling and running the programs. |

## Requirements

To run this project, you need:

- Linux operating system or GitHub Codespaces.
- GCC (GNU Compiler Collection).
- GNU Make.
- `ldd` utility.

To install the required build tools on Ubuntu, run:

```bash
sudo apt update
sudo apt install build-essential -y
```

## How to Compile

Open the terminal inside the project directory and run:

```bash
make
```

This command uses the Makefile to compile the C programs.

## How to Run

After successful compilation, run each program using:

```bash
./process_creation
```

```bash
./output_program
```

```bash
./simple_program
```

## Process Management Commands

The following Linux commands demonstrate background process management:

Start a process in the background:

```bash
sleep 300 &
```

List background jobs:

```bash
jobs
```

Find the process ID:

```bash
ps aux | grep sleep
```

Stop a process:

```bash
kill PID
```

Pause a process:

```bash
kill -STOP PID
```

Resume a process:

```bash
kill -CONT PID
```

Replace `PID` with the actual process ID.

## Inspecting Dynamic Libraries

To inspect the shared libraries used by the simple program, run:

```bash
ldd simple_program
```

This command displays the dynamic library dependencies of the executable.

The exact process IDs and the order of process messages may vary between runs. The output text is illustrative and can be changed, for example, to display a message about a Banana.

## Documentation and Answers

The theoretical explanations, code explanations, and the difference between the linker and loader are provided in `answers.txt`.

## License

See the `LICENSE` file for information about the license.
