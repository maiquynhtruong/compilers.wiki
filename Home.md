Welcome to the compilers wiki!

The wiki gives more in depth information about compiler implementation.

On a high level, compiler includes:

![Structure of a compiler](https://ruslanspivak.com/lsbasi-part13/lsbasi_part13_img03.png)

Taken from [this tutorial](https://ruslanspivak.com/) (The author has an awesome tutorial on building interpreter with a lot of pictures! 100% recommended to check it out!)

In a typical compiler, the **scanner** breaks the source code file into token. An example source code for this language is [this one](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/tests/test-proc-statements.src). The scanner's implementation is in the file [`scanner.h`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/scanner.h) and [`scanner`](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/scanner.c). A scanner in this compiler is a big switch.

After that, the tokens are passed to the **parser**. The parser's job is to expects and parses the tokens according to the language grammar. The parser here is a top-down parser that allows one look ahead. Therefore, it can decide which production grammar it needs to use, or throw an error if no production rule matches. A good reference I read to understand the parser is [this](http://web.stanford.edu/class/archive/cs/cs143/cs143.1128/handouts/090%20Top-Down%20Parsing.pdf). Another job of the parser is to build the [abstract syntax tree (AST)](https://www.wikiwand.com/en/Abstract_syntax_tree). This tree is useful in later stages of type checking and symbol table construction. It is entirely possible to incorporate type checking and building symbol table into the parser without having to build the AST. In fact, the parser of this compiler does just that! However, doing so makes the parser code monolithic, and even difficult at times. Almost all good and commercial compilers use an AST. For an example of a parser that does build an AST while parsing, check out [this great tutorial](https://ruslanspivak.com/lsbasi-part7/)! The Kaleidoscope programming language compiler on LLVM documentation page is a good example of a parser building AST too. Check it out [here](https://llvm.org/docs/tutorial/LangImpl02.html). The implementation of the parser for this project are in two files [parser.h](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/parser.h) and [parser.c](https://github.com/maiquynhtruong/compilers/blob/master/code_gen/parser.c).

There are a few tools out in the wild Internet to make building the scanner and parser easier. Some of them include, but not limit to: [flex](https://www.wikiwand.com/en/Flex_(lexical_analyser_generator)), [bison](https://www.wikiwand.com/en/GNU_bison). [This article](http://dinosaur.compilertools.net/) gives a good overview of all the tools.
