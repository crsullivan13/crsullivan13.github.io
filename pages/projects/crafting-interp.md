---
layout: default
title: Tree-Walk Interpreter
---

# Tree-Walk Interpreter

**Code:** [crsullivan13/crafting-interp](https://github.com/crsullivan13/crafting-interp) *(work in progress)*

A tree-walk interpreter for the Lox language, built from scratch in C while working through [*Crafting Interpreters*](https://craftinginterpreters.com/) by Robert Nystrom. The book uses Java — I'm doing it in C. Currently a side project I return to when time allows.

## Current State

The implementation covers the front end of the interpreter pipeline:

- **Scanner** — Full tokenizer handling keywords, identifiers, string and number literals, operators, and comments
- **Parser** — Recursive descent parser with proper operator precedence and panic-mode error recovery
- **AST** — Expression nodes for literals, unary/binary operations, and grouping, with a pretty-printer for visualization

The execution engine (evaluation, variable environments, control flow, functions, and classes) is next on the list.

## Goals

- Complete the tree-walk interpreter through the full Lox feature set
- Use the project as a vehicle for writing more C
