Display an animated spinner until a child process has terminated and check for a time out, like 42FileChecker does.

***

### <a name="code"></a>Sample code

Credits for this tip: [Bash Spinner](http://fitnr.com/showing-a-bash-spinner.html) (Author: LOUIS MARASCIO) to which I added the time-out feature.


```bash
function display_spinner
{
    local PID=$1               # 1st argument: PID of the child process
    local TIMEOUT=$2           # 2st argument: Time out in seconds

    local DELAY=0.75           # Delay for each frame of the animation
    local FRAMES='/-\|'        # Each symbol is a frame of the animation

    # Calculate the number of maximum loop (time out)
    local -i MAX_LOOP
    MAX_LOOP=$(awk -v t=$TIMEOUT -v d=$DELAY 'BEGIN {printf "%d", t/d}')

    # Start the loop until the child process has terminated
    while [ ! -z "$(ps a | awk '{print $1}' | grep $PID)" ];
    do
        # Get the current frame (last symbol of $FRAMES)
        local CURRENT=${FRAMES#?}

        # Display the current frame and the time out
        printf " [%c] %-4d " "$CURRENT" "$MAX_LOOP"

        # Move the current frame at the beginning of $FRAMES
        FRAMES=$CURRENT${FRAMES%"$CURRENT"}

        # Wait during the delay and erase the current frame
        sleep $DELAY
        printf "\b\b\b\b\b\b\b\b\b\b"

        # If the time out has been reached:
        # kill the child process and exit function
        if [ "$MAX_LOOP" -le 0 ]
        then
            kill $PID            # Call the builtin kill
            wait $! 2>/dev/null  # Wait for the killing process
            return               # Exit the function
        fi

        # Decrement the time out
        (( MAX_LOOP -= 1 ))

    done
}

(sleep 10) &           # Send a process to the background with '&'
                       # e.g.: (ft_ls -R /) &

display_spinner $! 60  # Call the spinner animation with:
                       # - 1st argument: the last PID
                       # - 2nd argument: time out in seconds
```

***

### Tips

***

##### Arithmetic operation with float numbers

```bash
local N1=60
local N2=0.75
local RESULT

RESULT=$(awk -v n1=$N1 -v n2=$N2 'BEGIN {printf "%.2f", n1/n2}')
```

***

##### Check if a process ID has terminated

```bash
while [ ! -z "$(ps a | awk '{print $1}' | grep $PID)" ];
do
    echo "$PID is running"
done
```

***

##### Place the last character of a string at the beginning

```bash
declare MY_STRING="ABCDEF"
echo $MY_STRING                    # Print "ABCDEF"

declare CHAR=${MY_STRING#?}
MY_STRING=$CHAR${MY_STRING%"$CHAR"}
echo $MY_STRING                    # Print "FABCDE"
```