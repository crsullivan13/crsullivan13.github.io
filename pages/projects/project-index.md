---
layout: default
title: Projects
---

# Projects

Here are some of the projects that I have worked on recently. Some are still in progress!

#### [Drewgon Compiler](/pages/projects/compiler.html)
Full-stack compiler for a C-like language, covering lexing, parsing, semantic analysis, 3AC IR, and x86-64 code generation.

#### [RISC-V ISA Simulator](/pages/projects/riscv-sim.html)
A work-in-progress RV32I simulator written in Rust, with long-term goals of Linux capability and performance counter support.

#### [Tree-Walk Interpreter](/pages/projects/crafting-interp.html)
A work-in-progress Lox interpreter written in C, following *Crafting Interpreters* — currently implements the scanner, parser, and AST.

#### [FASED Memory Controller Enhancements](/pages/projects/fased-enhancements.html)
Extended FireSim's DRAM simulation model with separate read/write queues, write batching, and proof-of-concept DDR4 support.

#### [RISC-V CBQRI Compliant Bandwidth Regulators](/pages/projects/cbqri-bw-reg.html)
Two CBQRI-compliant bandwidth regulation IPs targeting the LLC and DRAM levels of the memory hierarchy, implemented in Chipyard and simulated in FireSim.

#### [Cache Way Partitioning for Deterministic Memory](/pages/projects/cache-way-part.html)
Implemented way partitioning in the Rocket Chip inclusive cache to support the Deterministic Memory abstraction, enabling full-system simulation in FireSim.

#### [BOOM Core Deadlock Fix](/pages/projects/boom-deadlock.html)
Identified and resolved a circular-wait deadlock between the RISC-V BOOM core and the inclusive cache, restoring correct multi-core SoC execution simulated in FireSim.
