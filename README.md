# Mini-C Compiler using ANTLR4 and Python

## Description

This project implements the front-end phases of a Mini-C compiler using Python and ANTLR4.

## Features

- Lexical Analysis
- Syntax Analysis
- Semantic Analysis
- Symbol Table Generation
- Three Address Code (TAC)
- Lexical Error Detection
- Semantic Error Detection

## Technologies Used

- Python
- ANTLR4
- Java
- VS Code

## Supported Features

- int and float declarations
- arithmetic expressions
- relational operators
- arrays
- if-else statements
- while loops
- print() function

## Compiler Workflow

Source Code  
→ Lexical Analysis  
→ Syntax Analysis  
→ Semantic Analysis  
→ Symbol Table  
→ TAC Generation

## Run Command

```bash
python main.py
```

## Generate Parser Files

```bash
java -jar antlr-4.13.2-complete.jar -Dlanguage=Python3 -visitor MiniC.g4
```
## Have added screenshots as a file for refrence 
