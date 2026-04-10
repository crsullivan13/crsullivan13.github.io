---
layout: default
title: RISC-V ISA Simulator
---

# RISC-V ISA Simulator

**Code:** [crsullivan13/riscv-isa-sim](https://github.com/crsullivan13/riscv-isa-sim) *(work in progress)*

A RISC-V ISA simulator written in Rust, built as a side project to deepen my understanding of the RISC-V architecture and learn Rust. The long-term goals are to support enough extensions to be technically Linux-capable and to add performance counter tracking.

## Current State

The simulator currently implements the complete **RV32I** base integer instruction set, including:

- **R-type:** ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, SLTU
- **I-type:** ADDI, XORI, ORI, ANDI, SLLI, SRLI, SRAI, SLTI, SLTIU
- **Loads/Stores:** LB, LH, LW, LBU, LHU, SB, SH, SW
- **Branches:** BEQ, BNE, BLT, BGE, BLTU, BGEU
- **Jumps:** JAL, JALR
- **System:** ECALL, EBREAK

## Architecture

The simulator is structured around a single-cycle `step(cpu, memory)` function that fetches, decodes, and executes one instruction at a time. Key components:

- **cpu.rs** — 32 general-purpose registers with x0 hardwired to zero, plus a program counter
- **memory.rs** — Byte-addressed, little-endian memory with configurable size, alignment checking, and bounds checking
- **lib.rs** — Main execution engine: fetch → decode → execute → update PC, returning a trap on any exception
- **trap.rs** — Exception handling for misaligned accesses, out-of-bounds memory, invalid instructions, and ECALL/EBREAK
- **elf_parser.rs** — Minimal ELF loader that parses program headers and loads binary data into simulated memory
- **encode.rs** — Instruction encoding utilities, useful for generating test programs without an assembler

The codebase has a comprehensive test suite (49+ unit tests) covering all instruction types, sign extension edge cases, and memory alignment behavior.

## Planned Work

- ISA extensions toward Linux capability (Zicsr, M, A, and eventually privilege levels)
- Performance counter support
- Continued Rust learning
