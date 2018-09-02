Welcome to the compilers wiki!

The wiki gives more in depth information about compiler implementation.

On a high level, compiler includes:

![Structure of a compiler](https://ruslanspivak.com/lsbasi-part13/lsbasi_part13_img03.png)

Taken from [this tutorial](https://ruslanspivak.com/) (The author has an awesome tutorial on building interpreter with a lot of pictures! 100% recommended to check it out!)

There are a few stages a compiler goes through to *compiles* your code:

### Scanner

In a typical compiler, the **scanner** analyzes the source code breaks the text file into **tokens**. An example source code for this language is [this one](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/tests/test-proc-statements.src). A scanner in this compiler is a big switch. Its implementation is in the files [`scanner.h`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/scanner.h) and [`scanner.c`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/scanner.c).

### Parser

After that, the tokens are passed to the **parser**. The parser's job is to expects and parses the tokens according to the language grammar. The parser here is a top-down parser that allows one look ahead. Therefore, it can decide which production grammar it needs to use, or throw an error if no production rule matches. A good reference I read to understand the parser is [this](http://web.stanford.edu/class/archive/cs/cs143/cs143.1128/handouts/090%20Top-Down%20Parsing.pdf).

Another job of the parser is to build the [abstract syntax tree (AST)](https://www.wikiwand.com/en/Abstract_syntax_tree). This tree is useful in later stages of type checking and symbol table construction. It is entirely possible to incorporate type checking and building symbol table into the parser without having to build the AST. In fact, the parser of this compiler does just that! However, doing so makes the parser code monolithic, and even difficult at times. Almost all good and commercial compilers use an AST. For an example of a parser that does build an AST while parsing, check out [this great tutorial](https://ruslanspivak.com/lsbasi-part7/)! The Kaleidoscope programming language compiler on LLVM documentation page is a [good example](https://llvm.org/docs/tutorial/LangImpl02.html) of a parser building AST too. The implementation of the parser for this project are in two files [`parser.h`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/parser.h) and [`parser.c`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/parser.c).

There are a few tools out in the wild Internet to make building the scanner and parser easier. Some of them include, but not limit to: [flex](https://www.wikiwand.com/en/Flex_(lexical_analyser_generator)), [bison](https://www.wikiwand.com/en/GNU_bison). [This article](http://dinosaur.compilertools.net/) gives a good overview of all the tools.

### Semantic Analyzer

If the parser builds the AST, the Semantic Analyzer walks the tree and checks for semantic and type correctness. That is the semantic analyzer enforces semantic rules like:
    - Type signatures of a procedure's arguments must match exactly their parameter declaration.
    - Arithmetic operations (add, sub, multiply, divide) are defined for integers and floats only.
    - For relational operations, only comparisons between the compatible types is possible, and that relational operators return a boolean result.
    - Array indexes must be of type integer.
    and more.

The semantic analyzer also uses the AST to build and check a scoped [symbol table](https://ruslanspivak.com/lsbasi-part11/). As the analyzer encounters an identifier in the tree that is not a reserved word, it will check to see if the identifier has been declared in the symbol table. If the identifier is a variable, the symbol table helps the analyzer to decide whether it can declare another variable of the same name and type, to use the variable, or to throw an error. If the identifier is a procedure name, the symbol table helps the analyzer to decide whether it can declare another procedure with the same name and return type, to call the procedure, or to throw an error.

This compiler uses nested scopes, so the symbol table is actually a nested symbol table, where one symbol table holds a reference to its outer scope. The outer scope of global scope is `NULL`. This nested scope scheme can be compared to a linked list of symbol tables.

For this compiler, semantic checking is carried out in the files [`semantics.h`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/semantics.h) and [`semantics.c`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/semantics.c). The symbol table is implemented in [`symbol_table.h`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/symbol_table.h) and [`symbol_table.c`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/symbol_table.c).
