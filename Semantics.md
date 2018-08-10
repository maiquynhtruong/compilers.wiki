## What does it do?

* Semantics checking for this compiler is mainly type checking and is incorporated in the parser. As the name suggests, the parser checks for the type of the current token to determine if the type matches or can be cast to the expected type. For example, if the left side of an assignment statement is an integer, the right side should also be an integer.

* Semantics checking also makes use of the symbol table. When parse comes across an identifier in a declaration or a procedure call, it needs to check whether the identifier has been declared before, and proceed accordingly.

## Important files:

All files from `parser/` folder are transferred here and improved upon. This article only lists the difference:
* **semantics.h** and **semantics.c** includes functions to check if an identifier is new, if it is declared, and functions to check if a token's type belongs to the expected type.

## How to run:

* Go into the folder `semantics/` and type:

```
$ make
gcc main.o error.o parser.o reader.o scanner.o semantics.o symbol_table.o token.o -o semantics.out

$ ./semantics.out <path-to-test-file>

```
