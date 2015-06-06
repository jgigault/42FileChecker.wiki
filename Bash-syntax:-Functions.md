Functions enable you to structure your code, to increase readability and to avoid repetition of lines of code.

***

#### 1. Syntax of a function

Declare a function by using the keyword `function` followed by its name:

```bash
function name_of_function
{
    # Lines of code here
}

name_of_function
```

To simply call the function, put its name at the beginning of a command line. It will cause the code between the two embraces `{ ... }` to be executed. 

As a C program, functions may return a numeric value called **exit status** by using the keyword `return`. When `return` is encountered, the execution of the function is stopped and the immediate value after `return` is returned:

```bash
function return_one
{
    # Lines of code executed
    return 1
    # Lines of code NEVER executed
}

return_one         # Call the function
echo $?            # Print the exit status of the last command
```

***

#### 2. Local and global variables

When you declare a variable, wherever in a script and even in a function, its reference is globally accessible. To specify a variable to be local only, use the keyword `local`:

```bash
GLOBAL_VAR="Hello"
function display_global_and_local
{
    local LOCAL_VAR="World"
    echo "${GLOBAL_VAR} ${LOCAL_VAR}"
}

display_global_and_local            # Print "Hello World"
echo "${GLOBAL_VAR} ${LOCAL_VAR}"   # Print "Hello "
```

***

#### 3. Arguments of a function

The arguments of a function are not explicitly declared. As you read it in the chapter "Bash syntax: Variables", the arguments of a script or a function are called **positional parameters**. They are listed and named like this: `$1`, `$2`, `$3`...

Passing a list of arguments to a function `display_text` will cause the positional parameters to be declared:

```bash
function display_text
{
    echo "$1"
}

display_text "This is the first argument"
```

`$0` is not a positional parameter, it always contains the name of the script that is currently executed.

***

#### 4. Passing an array as argument

Arguments can only be text like in C programming and the array `**argv`. The tip consists in passing the name of the array as an argument, declaring a local one and filling it by using a substitution by referenced name.



```bash
declare -a MY_ARRAY=("First item" "Second item" "Third item")
function display_array
{
    OLD_IFS=$IFS
    IFS=''
    local ref="$1[*]"
    local -a MY_LOCAL_ARRAY=(${!ref})     # Expand the array with the reference
    IFS=$OLD_IFS

    echo $MY_LOCAL_ARRAY[0]
    echo $MY_LOCAL_ARRAY[1]
    echo $MY_LOCAL_ARRAY[2]
}

display_array MY_ARRAY
```