## What does it do?
* After parsing token and checking correct semantics of the input code, it is time to generate some code. 
## Important files:

## How to run:

* Go into the folder `parser/` and type:

```
$ make
gcc -c -Wall parser.c
gcc -c -Wall token.c
gcc main.o parser.o scanner.o token.o error.o reader.o -o parser.out
$ ./parser.out <path-to-test-file>

```
