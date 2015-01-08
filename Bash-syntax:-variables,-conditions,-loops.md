### Variables

The syntax of the bash variables is flexible. Unlike many other programming languages, **variables are untyped**. That means that you can not specify if its content is a numeric value, a character string or something else as you do in C programming. A bash variable is always a character strings.

Declare a variable by simply typing its name immediatly followed by the operator `=`:

    MY_VAR=

Fill its content by happening a value immediatly after the operator:

    MY_VAR=42
    MY_VAR="42"
    MY_VAR="Forty two"
    MY_VAR='Forty two'

These commands are similars. They fill the variable with a sequence of characters. 
For greater clarity, we commonly do not use (double) quotes when we want the variable to contain a numeric value, as in the first case.

Beware about spaces when declaring variables. The following commands will result in error:

    MY_VAR = Something                # No spaces around the operator
    MY_VAR=Something else             # Enclose character strings by quotes or double quotes
    MY_VAR="Quotes are "lifes""       # Protect special characters by adding a backslash like `\"`