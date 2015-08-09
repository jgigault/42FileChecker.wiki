42FileChecker features a test that checks the rules of a Makefile (Which rule is missing and which rule is failing), here are a sample code and its tips.

***

### <a name="code"></a>Sample code

```bash
# Declare a function that takes 2 arguments
function makefile_checker
{
	local MK_PATH=$1      # 1st argument: Working directory
	local MK_BINARY=$2    # 2nd argument: Name of the binary to be compiled

	# Does a file named 'Makefile' exist in the working directory?
	if [ ! -f "$MK_PATH/Makefile" ]
	then
		echo "Makefile not found"
		return
	fi

	# Read the 'Makefile' and save it into a temporary variable $MK_CAT
 	local MK_CAT=`cat "$MK_PATH/Makefile"`
	local TEST

	# Check if a rule named 'all:' does exist
	TEST=$(echo "$MK_CAT" | awk '$0 ~ /^all[\t ]*:/ {print}')
	if [ "$TEST" == "" ]
	then
		echo "Missing rule: 'all'"
		return
	fi

	# Check if a rule named 'clean:' does exist
	TEST=$(echo "$MK_CAT" | awk '$0 ~ /^clean[\t ]*:/ {print}')
	if [ "$TEST" == "" ]
        then
		echo "Missing rule: 'clean'"
		return
	fi

	# Check if a rule named 'fclean:' does exist
	TEST=$(echo "$MK_CAT" | awk '$0 ~ /^fclean[\t ]*:/ {print}')
	if [ "$TEST" == "" ]
	then
		echo "Missing rule: 'fclean'"
		return
	fi

	# Check if a rule named 're:' does exist	
	TEST=$(echo "$MK_CAT" | awk '$0 ~ /^re[\t ]*:/ {print}')
	if [ "$TEST" == "" ]
	then
		echo "Missing rule: 're'"
		return
	fi

	# Check if a rule named '$(NAME):' does exist	
	TEST=$(echo "$MK_CAT" | awk '$0 ~ /^\$\(NAME\)[\t ]*:/ {print}')
	if [ "$TEST" == "" ]
	then
		echo "Missing rule: '\$(NAME)'"
		return
	fi

	# Clean the working directory by running 'make fclean'
	make -C "$MK_PATH" fclean 1>/dev/null 2>&1

	# Check if the rule 'all' is compiling the proper binary
	make -C "$MK_PATH" all 1>/dev/null 2>&1
	if [ ! -f "$MK_PATH/$MK_BINARY" ]
	then
		echo "Failing rule: 'all' does not compile the binary"
		return
	fi

	# Check if the rule 'clean' is removing the objects
	make -C "$MK_PATH" clean 1>/dev/null 2>&1
	if [ ! -z "$(ls -1 "$MK_PATH" | awk '$0 ~ /\.o$/ {print}')" ]
	then
		echo "Failing rule: 'clean' does not remove the objects"
		return
	fi

	# Check if the rule 'fclean' is removing the binary
	make -C "$MK_PATH" fclean 1>/dev/null 2>&1
	if [ -f "$MK_PATH/$MK_BINARY" ]
	then
		echo "Failing rule: 'fclean' does not remove the binary"
		return
	fi

	# Check if the rule 're' is re-compiling the binary
	# 1. Get inode value of the binary after running 'make all'
	make -C "$MK_PATH" all 1>/dev/null 2>&1
	local TEST1=$(ls -i "$MK_PATH/$MK_BINARY")
	# 2. Get inode value of the binary after running 'make re'
	make -C "$MK_PATH" re 1>/dev/null 2>&1
	local TEST2=$(ls -i "$MK_PATH/$MK_BINARY" 2>/dev/null)
	# 3. When the two inode values are identical, the rule 're' has failed
	if [ "$TEST1" == "$TEST2" -o "$TEST2" == "" ]
	then
		echo "Failing rule: 're' is not re-compiling the binary"
		return
	fi

	# The test did not failed, everything is OK
	echo "Makefile seems to work perfectly"
}

# Call the function with two arguments:
# 1st: The path where the Makefile is working
# 2nd: The name of the binary to be compiled
makefile_checker "." "test.a"
```

***

### Tips

***

##### <a name="tip1"></a>Check if a file or a directory exists

```bash
declare FILENAME=./Makefile    # Declare a variable containing the filename
if [ -f "$FILENAME" ]          # Use the file test '-f'
then
    echo "$FILENAME exists"    # On succes, the file exists
fi

declare DIRECTORY=./includes   # Declare a variable containing the dirname
if [ -d "$DIRECTORY" ]         # Use the directory test '-d'
then
    echo "$DIRECTORY exists"   # On succes, the directory exists
fi
```

More primaries test here: [Bash Beginners Guide](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_07_01.html)

***

##### <a name="tip2"></a>Read a whole file into a variable

```bash
declare MY_VAR=`cat "./path/to/the/file"`   # Using `...`
declare MY_VAR=$(cat "./path/to/the/file")  # Using $(...)
```

***

##### <a name="tip3"></a>Find a string in a file using awk

Awk reads a file descriptor one line at a time. For each line, called **records**, awk executes one or more blocks of instructions surrounded by braces `{...}`. The most basic instruction is `print`:

```awk
{print}               # Print each line on the standard output
```

Awk splits each **record** into **fields**, or columns, according to a character (the character `<space>` by default). Each **field** is stored in a positional parameter $1, $2, $3.. where $1 is the first field:

```awk
{print $1, $2, $3}    # Print the first three fields of each line
                      # If a line is:    "This is a line from a file"
                      # Output would be: "This is a"
```

The positional parameter `$0` contains the entire line, as the following instructions are similar:

```awk
{print}               # Print each line on the standard output
{print $0}
```

Awk may execute several blocks of instructions for each line:

```awk
{print $0} {print $0} # Print each line twice on the standard output
```

A block of instructions may have a condition which is prefixed:

```awk
$0 == "this is a string" {print $0}
# Print each line that is strictly equal to "this is a string"

$0 ~  /this is a string/ {print $0}
# Print each line that contains the string "this is a string"
```

An awk script may have a BEGIN and an END statements. These blocks of instructions are executed before or after reading the file. Use it to declare local variables or to display headings/footers:

```awk
BEGIN {print "START"}              {print $0}  END {print "END OF FILE"}
BEGIN {print "START"}  $0 ~ /word/ {print $0}  END {print "END OF FILE"}
```

An awk script can be applied either to a file or to the standard entry:

```bash
cat "path/to/the/file" | awk '<AWK SCRIPT>'  # Using 'cat' and a pipe
awk '<AWK SCRIPT>' "path/to/the/file"        # Using the file path as an argument
```

For greater readability of the following examples, the file is first read into a variable "$TEXT" which is sent within the standard entry to awk:

```bash
declare TEXT=$(cat "./path/to/the/file")

echo "$TEXT" | awk '$0 ~ /word/ {print $0}'
# Print every lines that contain the term 'word'

echo "$TEXT" | awk '$0 ~ /^word/ {print $0}'
# Print every lines that begin with the term 'word'

echo "$TEXT" | awk '$0 ~ /word$/ {print $0}'
# Print every lines that end with the term 'word'

echo "$TEXT" | awk '$0 ~ /^word$/ {print $0}'
# Print every lines that strictly contain the term 'word'

echo "$TEXT" | awk '$0 ~ /word\t/ {print $0}'
# Print every lines that contain the term 'word' followed by a tab

echo "$TEXT" | awk '$0 ~ /[\t]word/ {print $0}'
# Print every lines that contain the term 'word' prefixed by a tab

echo "$TEXT" | awk '$0 ~ /word[\t]?/ {print $0}'
# Print every lines that contain the term 'word' followed by zero or one tab

echo "$TEXT" | awk '$0 ~ /word[\t]+/ {print $0}'
# Print every lines that contain the term 'word' followed by one or more tabs

echo "$TEXT" | awk '$0 ~ /word[\t]*/ {print $0}'
# Print every lines that contain the term 'word' followed by zero, one or more tabs

echo "$TEXT" | awk '$0 ~ /word[\t ]/ {print $0}'
# Print every lines that contain the term 'word' followed by either a space or a tab

echo "$TEXT" | awk 'BEGIN {print "I found this:"} $0 ~ /word/ {print $0}'
# At the beginning of the script, print the sentence "If found this:"
# Then find and print every lines that contain the term 'word'

echo "$TEXT" | awk '$0 ~ /word/ {print $0} END {print "I have read all."}'
# Print every lines that contain the term 'word'
# At the end of the script, print the sentence "I have read lines."

echo "$TEXT" | awk '$0 ~ /word/ {print "true"; exit} END {print "false"}'
# Find a line that contains the term 'word', print "true" and stop searching by exiting the script
# If no line is found, the 'END' block is executed and prints "false"
```

***

##### <a name="tip4"></a>Get inode of a file

```bash
declare MY_FILE="./path/to/the/file"

ls -i "$MY_FILE"                     # Use 'ls' to get inode
ls -i "$MY_FILE" | awk '{print $1}'  # Use awk to keep the 1st column only

# Save the result in a variable
declare MY_VAR=$(ls -i "$MY_FILE" | awk '{print $1}')
```