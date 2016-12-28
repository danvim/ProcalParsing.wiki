Welcome to the ProcalParsing wiki!

### Inspired by...

Procal is a language for programmable calculators based on that on the Casio fx50-f scientific calculator (below refers to this language as "the foundation language"). The main differences between Procal and other common programming language are:

- A list of predefined functions and scientific constants are given
- The user design "programs" (calculation procedures) to be run by the parser, but cannot create "functions".
- There is only 1 type of data, which is "Number".
- Variables are accessed without needing to be declared, and they persist unless the parser is closed without saving.

### Design Aims

- Fully emulate the `COMP` mode on a Casio fx50-f
- Backward-compatible with Casio fx50-f programs in `COMP` mode.
- Add new functions 

### Features

There are a few differences between Procal and the foundation language and they are considered as "features":

- Behavior changed: `:` can be omitted after a statement if that statement is the end of a code block, e.g. `If 1==1 Then 2 Else 3 IfEnd` and not strictly `If 1==1:Then 2:Else 3:IfEnd`.
- Function added: `Ran(n)` generates a number with 3 decimal places from 0 to `n` including 0 but not `n`, where `n` is any number.
- Operator added: `a mod b` returns the remainder of `a` divided by `b`.
- Feature added: Variables names can be over 1 character long and can accept `A-Z`, `a-z` and `_`.
- Behavior changed: Procal is case-sensitive.
- Behavior changed: Procal supports nested loops.