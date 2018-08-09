## What does it do?

* Parser parses the tokens scanned by the scanner.

## Important files:

All files from `scanner/` folder are transferred here and improved upon. This article only lists the difference:

* **parser.h** and **parser.c**
    - Contains different functions to parse the tokens
    - `match_token()` is the function that calls `next_token()` from scanner, checks whether the next token is what expected according to the language grammar.
    - `parse()` is the main driver function for parser. This function opens the input file, sets up the `current_token` and `look_ahead` variables, calls `parse_program()` (which starts by trying to match the `K_PROGRAM` token), and closes the input stream.
    - Other `parse_*` functions parse tokens in the input file according to the language grammar. For example, the `parse_statement()` method will call different `parse_*_statement()` methods based on the type of the `look_ahead` variable. If the `look_ahead` is `K_IF`, `parse_if_statement()` will be called. These parse functions follow the rules in the `projectLanguageDescription.pdf` file.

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
