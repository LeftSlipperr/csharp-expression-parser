# Arithmetic Expression Syntax Analyzer

A C# console learning project that checks arithmetic assignment expressions, splits input into statements, and prints a lexical breakdown for valid expressions.

## Expression format

The parser currently expects assignments in the form name := operand operator operand, where operands are identifiers or Roman-numeral-like tokens. Statements are separated by semicolons. The implementation uses regular expressions and reports malformed expressions.

## Run

Open SyntaxAnalizer.sln in Visual Studio and build the solution. The current program reads from a hard-coded local text-file path in SyntaxAnalizer/Program.cs; update that path or replace it with a command-line argument before running on another machine.

This is a small educational syntax-analysis exercise, not a general-purpose parser.