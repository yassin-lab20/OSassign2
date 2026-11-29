# Operating Systems - Lab 5

## CSE233 - Process Management

This repository contains the solutions and code examples for Operating Systems Lab 5.

## Exercises

### Exercise 1: Process Creation
Demonstrates process creation using the `fork()` system call.

### Exercise 2: Background Process
Demonstrates how to run a process in the background using `sleep 300 &` and check jobs using `jobs`.

### Exercise 3: Process Termination
Demonstrates how to find and terminate a process using `ps` and `kill`.

### Exercise 4: Process Control
Demonstrates how to pause and resume a process using `kill -STOP` and `kill -CONT`.

### Exercise 5: Linking
Demonstrates linking multiple C source files using GCC.

### Exercise 6: Loader and Shared Libraries
Demonstrates how to inspect shared library dependencies using `ldd`.

## Project Files

- `process_creation.c`: Process creation example.
- `file1.c`: Contains the `hello()` function.
- `file2.c`: Contains the `main()` function.
- `simple_program.c`: Simple C program for the loader exercise.
- `Makefile`: Automates compilation.
- `answers.txt`: Exercise explanations and answers.

## How to Compile

Build all programs:

```bash
make
```

Run the programs:

```bash
./process_creation
./output_program
./simple_program
```

Remove compiled programs:

```bash
make clean
```

## Requirements

- Linux environment
- GCC compiler
- GNU Make

## License

This project is licensed under the MIT License.