Functions are supplied by the parser. There are 2 types of functions: **prefix** and **suffix**.

## Prefix functions

### Syntax

    [Function Name]([Number]) /*Single Arguments*/
    [Function Name]([Number],[Number],...) /*Multiple Arguments*/

Functions called with mismatched number of arguments will still attempt to return a value. The parser will not return an error if too many is supplied but might if too few.

**\*Remark**: Even if the input function is not supplied. It is still considered a function syntax if it fits the lexing criteria and will throw an error stating the function is not found.

### List of prefix functions

WIP

## Suffix functions

### Syntax

    [Number] [Function Name]

This is similar to Haskell if you have used it before. This form of functions can only have 1 argument. The function name should be a past-participle of a verb for semantic reason.


### List of suffix functions

WIP