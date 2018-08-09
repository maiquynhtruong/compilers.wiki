## How to run:

* Go into the folder `scanner/` and type:

        $ make
        gcc -c -Wall error.c
        gcc main.o token.o error.o reader.o -o scanner.out
        $ ./scanner.out <path-to-test-file>

## Important files:
* **error.h** and **error.c**
    Methods dealing with throwing error messages and printing assertions
* **main.c**
    Main driver method that receives a file to parse and call the parse function
* **reader.c**
    - Contains functions to read each character in the input file and keep track of line and column counts
    - `read_char()` read a new character and increment line and column count, resetting them upon new line

* **scanner.h**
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
