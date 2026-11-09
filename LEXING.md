## Lexical Analysis
Transformation from source code to tokens

```mermaid
flowchart LR
    SRC[Source Code] --> TOK[Tokens]
    TOK --> AST[Abstract Syntax Tree]
```

The first transformation of the process

The process:
1. For the following input ```let x = 5 + 5;```
2. The output after the process should look like

````
    [
        LET,
        IDENTIFIER("x"),
        EQUAL,
        INTEGER(5),
        PLUS,
        INTEGER(5),
        SEMICOLON
    ]
````

## REPL
Read Eval Print Loop:  It reads input, sends it to the interpreter for evaluation, prints the result/output of the interpreter and starts again