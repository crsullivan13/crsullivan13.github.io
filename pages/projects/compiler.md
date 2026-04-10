---
layout: default
title: Drewgon Compiler
---

# Drewgon Compiler

**Code:** [crsullivan13/665-compiler](https://github.com/crsullivan13/665-compiler)

A full-stack compiler for Drewgon, a C-like language, built as a course project. The compiler implements the complete pipeline from source to x86-64 assembly using flex for lexical analysis and bison for parsing.

## Pipeline

- **Lexer** — flex-based tokenizer
- **Parser** — bison LALR parser producing a typed AST with unparsing support
- **Name Analysis** — symbol table construction and declaration/use checking
- **Type Analysis** — static type checking across expressions and statements
- **IR Generation** — lowering to three-address code (3AC)
- **x86-64 Codegen** — register allocation, stack frame management, and emission of executable object files

## Language Features

Drewgon supports functions with parameters and return values, control flow (if/else, while, for), typed variables (int, bool, void), I/O primitives, and increment/decrement operators.
