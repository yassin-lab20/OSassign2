# Operating Systems Lab 5

## CSE233 - Process Management

This repository contains the solutions and code examples for Operating Systems Lab 5

The project covers process creation process management linking and shared libraries using C and Linux commands

## Exercises

### Exercise 1 - Process Creation

This exercise demonstrates how to create a new process using the fork() system call and how to display the PID of the parent and child processes

### Exercise 2 - Background Process

This exercise demonstrates how to run a process in the background using sleep 300 & and how to check running jobs using jobs

### Exercise 3 - Process Termination

This exercise demonstrates how to find a process using ps and terminate it using the kill command

### Exercise 4 - Process Control

This exercise demonstrates how to pause and resume a process using kill -STOP and kill -CONT

### Exercise 5 - Linking Multiple C Files

This exercise demonstrates how to use GCC to compile and link two C source files into one executable program

### Exercise 6 - Loader and Shared Libraries

This exercise demonstrates how to compile a simple C program and inspect its shared library dependencies using ldd

## Project Files

- process_creation.c contains the code for the fork() example
- file1.c contains the hello() function
- file2.c contains the main() function that calls hello()
- simple_program.c contains a simple program used in the loader exercise
- Makefile contains the commands used to compile all C programs
- answers.txt contains the explanations and answers for all exercises
- screenshots contains screenshots showing the compilation and execution of the programs
- LICENSE contains the MIT License

## How to Compile

Make sure GCC and GNU Make are installed before building the programs

To compile all programs run

```bash
make
```

## How to Run

After compiling the programs you can run them using

```bash
./process_creation
./output_program
./simple_program
```

## How to Clean

To remove the generated executable files run

```bash
make clean
```

## Requirements

- Linux environment
- GCC compiler
- GNU Make

## License

This project is licensed under the MIT License