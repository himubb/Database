Database Engine (C++)
=====================

Overview
--------
This project implements a lightweight relational database engine in C++. It provides:

- A file layer with heap and sorted storage formats.
- Record and schema management.
- A comparison and predicate evaluation engine.
- A relational operator pipeline (selection, projection, join, group-by, etc.).
- A query parser and interpreter using Lex/Yacc.
- Query planning using statistics.

The system is designed to run SQL-like queries over TPC-H style datasets and to generate query plans.

Key Components
--------------
- `DBFile`, `HeapFile`, `SortedFile`: Storage management and file formats.
- `Record`, `Schema`, `File`: Record layout, schema definitions, and low-level file access.
- `Comparison`, `ComparisonEngine`: Predicate evaluation for selections and joins.
- `RelOp`, `Pipe`, `BigQ`: Relational operators and pipeline execution.
- `Parser.y`, `Lexer.l`, `Interpreter`: SQL parsing and execution.
- `Statistics`: Cost estimation for query planning.

Build
-----
Use the provided Makefile.

1. From this folder, run `make`.
2. The build will generate the database binary according to the Makefile rules.

Run
---
The executable reads SQL-like queries and executes them against the loaded tables. Input data is the TPC-H dataset described by the `.bin` files and the schema catalog file.

Common files:
- `catalog` / `test.cat`: schema definitions.
- `*.bin`: binary table data.
- `Statistics.txt`: statistics used by the query planner.

Tests
-----
Use the SQL scripts under `testCases42` or `testcases` to validate functionality.

Example:
- `testCases42/runTestCases42.sh` executes a set of queries in `tc*.sql`.

Notes
-----
- If you modify schemas or data, regenerate or update statistics in `Statistics.txt`.
- Query planning quality depends on accurate statistics.

Project Structure
-----------------
- `*.cc` / `*.h`: core engine implementation
- `Lexer.l`, `Parser.y`: query language definition
- `lex.yy.c`, `y.tab.c`: generated lexer/parser sources
- `testCases42/`: sample SQL queries and expected output
