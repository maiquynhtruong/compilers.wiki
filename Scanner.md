## What does it do?

* Scanner *scans* the input file character by character.
* The result is a list of *tokens*, the smallest units in a compiler, to feed into the parser.
* Token can be things like: identifier, reserved keyword, number, string, single character, operator, etc.
* Note that scanner just *reads* the characters. It doesn't understand anything about the semantic meaning of the input file. Errors occur during this stage are mostly about finishing a token. For example, missing closing `*/` of a block comment, missing closing double quote of a string, etc.

## Important files:
* **error.h** and **error.c**
    Methods dealing with throwing error messages and printing assertions
* **main.c**
    Main driver method that receives a file to parse and call the parse function
* **reader.c**
    - Contains functions to read each character in the input file and keep track of line and column counts
    - `read_char()` read a new character and increment line and column count, resetting them upon new line

* **scanner.c**
    - Contains functions to "scan" the input file
    - `next_token()` is the main function that decides what individual function to call based on the kind of current character. For example, if the current character is a letter, call `read_ident()`. If the current character is a `/`, `next_token` checks whether the look ahead token is `*` to decide whether the `/` is the start of a block comment or a division.
    This function also skips white space.

* **token.h**
    - Defines enum `TokenType` that lists all token types the language supports.
    - Defines `struct Token` that contains relevant information about a token.
* **token.c**
    - Contains map of keywords to their `TokenType`. For example, `{"program", K_PROGRAM}`, and `{"procedure", K_PROCEDURE}`.
    - Implements important functions like `check_reserved_word()`.

## How to run:

* Go into the folder `scanner/` and type:

        $ make
        gcc -c -Wall error.c
        gcc main.o token.o error.o reader.o -o scanner.out
        $ ./scanner.out <path-to-test-file>    
