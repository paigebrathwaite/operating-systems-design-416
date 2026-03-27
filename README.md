Operating Systems / Systems Projects

This collection includes C projects focused on operating systems concepts such as user-level threading, virtual memory simulation, low-level thread management, and file system design. The work covers custom schedulers, memory translation and paging, context switching, and building a simplified user-space file system. Together, these projects reflect experience with concurrency, systems abstractions, memory management, and low-level C programming.

Project 1: Low-Level Threading and Context Management

This project focuses on low-level thread and context-related systems programming in C. It includes core thread logic, context handling, and bit-level operations, and is an earlier threading-oriented project that helped build a foundation for later user-level thread library work.
	1.	thread.c: Main thread management logic for creating, scheduling, or coordinating thread execution.
	2.	ucontext.c: Context-switching support code built around low-level execution context management.
	3.	bitops.c: Utility functions for bit-level operations used by the threading or systems code.
	4.	report.pdf: Project writeup describing the implementation and results.

Project 2: User-Level Thread Library

This project implements a user-level thread library in C with its own thread management and scheduling logic. It includes a worker thread implementation, thread API definitions, and benchmark programs for testing behavior and performance on parallel and compute-heavy tasks. The project highlights scheduling, synchronization, context switching, and the design of a lightweight threading system in user space.
	1.	thread-worker.c: Main implementation of the user-level thread library and worker scheduling behavior.
	2.	thread-worker.h: Header file defining the thread library interface and related structures.
	3.	demo.c: Demonstration program showing how to use the thread library.
	4.	benchmarks/test.c: General benchmark or correctness test for the thread library.
	5.	benchmarks/vector_multiply.c: Benchmark using vector multiplication to test multithreaded execution.
	6.	benchmarks/parallel_cal.c: Parallel computation benchmark for evaluating thread scheduling and execution.
	7.	benchmarks/external_cal.c: External or comparison-style benchmark for thread performance.
	8.	benchmarks/genRecord.sh: Shell script for generating benchmark records or test data.
	9.	benchmarks/README: Notes describing how to run or interpret benchmark programs.
	10.	Makefile: Build instructions for compiling the library and benchmarks.

Project 3: Virtual Memory Simulator

This project simulates a virtual memory system in C, including address translation, memory allocation, and benchmarking. It includes multiple versions of the memory-management logic along with test programs for single-threaded and multi-threaded evaluation. The project demonstrates operating systems concepts such as paging, virtual-to-physical mapping, and custom memory subsystem design.
	1.	my_vm.c: Main implementation of the virtual memory simulator.
	2.	my_vm.h: Header file defining the main virtual memory interface and structures.
	3.	my_vmb.c: Additional virtual memory support implementation, likely for benchmarking or alternate behavior.
	4.	my_vmb.h: Header for the virtual memory benchmark or support module.
	5.	my_vm64a.c: 64-bit addressing or alternate implementation of the virtual memory simulator.
	6.	my_vm64a.h: Header file for the 64-bit or alternate VM implementation.
	7.	benchmark/test.c: Benchmark test program for the memory simulator.
	8.	benchmark/multi_test.c: Multi-threaded or larger-scale benchmark for evaluating VM behavior.
	9.	report.pdf: Project report describing design decisions, implementation, and results.
	10.	Makefile: Build instructions for compiling the simulator and benchmarks.

Project 4: RUFS User-Space File System

This project implements a simplified file system in C, running in user space. It includes a main implementation file, a header defining file system structures and interfaces, and a report describing the design. The project focuses on file system operations, data layout, and low-level storage management concepts.
	1.	rufs.c: Main implementation of the RUFS file system.
	2.	rufs.h: Header file defining RUFS structures, constants, and function interfaces.
	3.	report.pdf: Project writeup describing the file system design and implementation.
	4.	Makefile: Build instructions for compiling the file system project.
