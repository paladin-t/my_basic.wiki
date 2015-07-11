MY-BASIC is a two passes interpreter. A loading phase and a running phase comprise a complete interpretation procedure.

**Loading**

It does tokenization and parsing in a single loading pass. Characters are analysed one by one. It will be appended to an abstract syntax list when a lexical token is cut off. It doesn't check syntax legality during loading pass.

MY-BASIC lookup from hash tables (or called symbol table) to tell if a tokenized symbol is a function, an identifier or something else, thus the `_HT_ARRAY_SIZE_DEFAULT` macro described in [Customizable macros](https://github.com/paladin-t/my_basic/wiki/Customizable-macros) could influence the loading speed.

**Running**

MY-BASIC iterates each node in an abstract syntax list. In simple terms, when the interpretation pointer met a function symbol it just hand execution over to that function which could retrieve arguments, then do some calculation, finally push something back to the interpreter context. It triggers errors when an unexpected token was reaching, and break off the entire interpretation.

An interpretation terminates normally if there is no error.

For detail information about full interpreter workflow, see the [interpreter workflow diagram](https://github.com/paladin-t/my_basic/wiki/Interpreter-workflow-diagram) wiki page.