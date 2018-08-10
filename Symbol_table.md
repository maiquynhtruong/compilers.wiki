## What does it do?

## Important files:

This folder is surprisingly an independent folder.

* **symbol_table.h** and **symbol_table.c**
    - Contains `create_*_entry(char *name)` methods to create different entries (program, variable, procedure, etc) to insert into the symbol table. Since the compiler is written in C, these functions have to call `malloc` for every entry.

    - It also has functions to declare, find and insert entry into a scope in the symbol table.

    - There are also functions that operate on the symbol table as a whole, such as `init_symbol_table()`

    - Scope related methods are also implemented in here. The symbol table enters a scope with `enter_scope()` and exit a scope with `exit_scope()`.
## How to run:

* Go into the folder `symbol_table/` and type:

```
$ make
gcc debug.o main.o symbol_table.o -o symtab.out
$ ./symtab.out <path-to-test-file>

```
