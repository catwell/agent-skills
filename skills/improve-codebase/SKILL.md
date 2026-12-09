---
name: improve-codebase
description: Analyze a codebase and report things that could be improved, such as potential bugs, memory, concurrency and security problems, dead code, possible simplifications, speedups and outdated APIs.
argument-hint: "[optional: path or area to focus on]"
---

# Improve Codebase

Analyze this codebase and look for things that could be improved. If arguments are given, restrict the analysis to them: $ARGUMENTS

Look for:

- potential bugs
- memory management problems
- concurrency problems
- security issues
- dead code
- unused constants or function arguments
- parts that could be simplified
- parts that could be made significantly faster
- parts that could use more modern APIs
- side effects that a caller would not expect
- unnecessary coupling, including coupling introduced only to avoid duplication
- failures hard to debug in production (swallowed errors, errors or logs without context...)
- slow feedback loops: slow or missing tests, things that can only be checked late or by hand
- comments or docstrings that don't match the code
- useless comments - often the function name and arguments are enough
- helpers used only once that could be inlined
- indentation that early returns or `continue` would reduce

## Report

Do not change any code. Report findings grouped by category, most important first, each with its `file:line` and a short explanation. Only report what you have checked by reading the code.
