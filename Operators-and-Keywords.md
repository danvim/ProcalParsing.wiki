Boolean operations in Procal treats `0` as **false** and **any other number** as **true**.

**Returns `1` for true and `0` for false** as result of a comparison operation.

# Operators

## Arithmetic Operators

|Operators|Description|Syntax|Left Binding Power|
|---------|-----------|------|------------------|
|`+`|Addition|`[Number]+[Number]`|9|
|`+`|Positive - Has no effect on number. Created for symmetry to the negation operator|`+[Number]`|9|
|`-`|Subtraction|`[Number]-[Number]`|9|
|`-` or `(-)`|Negation|`-[Number]` or `(-)[Number]`|9|
|`*`|Multiplication|`[Number]*[Number]`|10|
|`/`|Division|`[Number]/[Number]`|10|
|`mod`|Modulus|`[Number]mod[Number]`|10|
|`P`|Permutation - left side is `n` and right side is `r`|`[Number]P[Number]`|11|
|`C`|Combination - left side is `n` and right side is `r`|`[Number]C[Number]`|11|
|`E`|Exponential - 10 to the power of right side integer in range of `-99` to `99`. Can hidden multiply with a number before or be used standalone|`[Number]E[Number]` or `E[Number]`|16|
|`root`|Root - Nth root of|`[Number]root[Number]``|14|
|`^`|Power|`[Number]^[Number]`|14|
|`!`|Factorial|`[Number]!`|14|

## Relational Operators

|Operators|Description|Syntax|Left Binding Power|
|---------|-----------|------|------------------|
|`==`|Equal - returns true if both sides are equal.|`[Number]==[Number]`|8|
|`!=`|Not equal- returns true if both sides do not equal.|`[Number]!=[Number]`|8|
|`<`|Lesser than - returns true if the left side is lesser than the right side|`[Number]<[Number]`|8|
|`<=`|Lesser than or equal - returns true if the left side is lesser than or equal to the right side|`[Number]<=[Number]`|8|
|`>`|Greater than - returns true if the left side is greater than the right side|`[Number]>[Number]`|8|
|`>=`|Greater than or equal - returns true if the left side is greater than or equal to the right side|`[Number]>=[Number]`|8|

## Logical Operators

|Operators|Description|Syntax|Left Binding Power|
|---------|-----------|------|------------------|
|`or`|Or - returns true if either side is true.|`[Boolean]or[Boolean]`|5|
|`xor`|Or - returns true if only one side is true.|`[Boolean]xor[Boolean]`|5|
|`xnor`|Or - returns true if both sides are both true or false.|`[Boolean]xnor[Boolean]`|5|
|`and`|And - returns true if both sides are true.|`[Boolean]and[Boolean]`|6|
|`not` WIP|And - returns the opposite Boolean value of the right side.|`not[Boolean]`|7|

## Assignment Operator

|Operators|Description|Syntax|Left Binding Power|
|---------|-----------|------|------------------|
|`->`|Assign the left value to the right variable|`[Number]->[Variable]`|3|

## Conditional Operator

|Operators|Description|Syntax|Left Binding Power|
|---------|-----------|------|------------------|
|`=>`|Will execute the expression on its right (or you may say the rest of the statement) if the left side is true and continue executing the next statement onwards. Otherwise, it will skip that and continue executing the next statement onwards.|`[Boolean]=>[Expression]`|3|

## Special Operators

|Operators|Description|Syntax|Left Binding Power|
|---------|-----------|------|------------------|
|`?`|Input Prompt - Will ask user for number input, **must be followed by an assignment operator `->`**|`?->[Variable]`|16|
|`,`|Comma - Separates input in prefix-function inputs|`[Function]([Number],[Number],...)`|4|

# Keywords

|Keywords|Description|Syntax|Left Binding Power|
|--------|-----------|------|------------------|
|`display`|Display operator - Will display the left side in the output. Must be at end of a statement. Can omit colon afterwards|`[Expression]display`|3|
|`ClrMemory`|Clears variable memory. Must be at end of a statement.|`ClrMemory:`|-|
|`M+`|Adds the result of the left side to the variable `$M`. Must be at end of a statement.|`[Number]M+`|5|
|`M-`|Subtracts result of the left side from the variable `$M`. Must be at end of a statement.|`[Number]M-`|5|
|`Ans`|Returns the last calculated answer of a statement|`Ans`|16|
|`Ran#`|Returns a random 3 significant-digit number from `0` to `1` including `0` but not `1`|`Ran#`|16|