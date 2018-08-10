## What does it do?

* Parser *parses* the tokens scanned by the scanner.
* For each token, the parser checks with the language grammar in `projectLanguageDescription.pdf` file. From there, the parser knows what token to expect next. If the next token is not what was expected, the parser throws a parsing error. For example,
    - If the current token is the keyword `if`, the parser expects the next token to be a opening parenthesis `(`, then an assignment statement.
    - If the current token is the keyword `program`, the parser expects the next token to be an identifier, then the `is` keyword.

* In some compiler, the parser builds a data structure called an *Abstract Syntax Tree* as it parses. The AST keeps track of different types of token in the code file and their dependencies. For example, a comparison statement would need two terms and a function would possibly need a list of parameters. In the AST, the terms are children of the comparison statement node, and each parameter is a child of the function's node. The purpose of the AST is to make semantic checking and code generation steps easier.

* This compiler doesn't build an AST, however. Type checking and code generation is implemented right in the parser.

## Important files:

All files from `scanner/` folder are transferred here and improved upon. This article only lists the difference:

* **parser.h** and **parser.c**
    - Contains different functions to parse the tokens
    - `match_token()` is the function that calls `next_token()` from scanner, checks whether the next token is what expected according to the language grammar.
    - `parse()` is the main driver function for parser. This function opens the input file, sets up the `current_token` and `look_ahead` variables, calls `parse_program()` (which starts by trying to match the `K_PROGRAM` token), and closes the input stream.
    - Other `parse_*` functions parse tokens in the input file according to the language grammar. For example, the `parse_statement()` method will call different `parse_*_statement()` methods based on the type of the `look_ahead` variable. If the `look_ahead` is `K_IF`, `parse_if_statement()` will be called. These parse functions follow the rules in the language grammar.

* **main.c** is modified a bit. The `main()` function now calls `parse()`, passing the input file path taken in as a command line argument.

## How to run:

* Go into the folder `parser/` and type:

```
$ make
gcc -c -Wall parser.c
gcc -c -Wall token.c
gcc main.o parser.o scanner.o token.o error.o reader.o -o parser.out
$ ./parser.out <path-to-test-file>

```
