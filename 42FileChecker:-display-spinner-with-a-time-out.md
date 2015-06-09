Display an animated spinner until a child process has terminated and check for a time out, like 42FileChecker does.

***

### Sample code

[Original sources of this tip](http://fitnr.com/showing-a-bash-spinner.html) (Author: LOUIS MARASCIO)

```bash
function display_spinner
{
    local PID=$1               # 1st argument: PID of the child process
    local TIMEOUT=$2           # 2st argument: Time out in seconds

    local DELAY=0.75           # Delay for each frame of the animation
    local SPIN_SYMBOLS='/-\|'  # Each symbol will be used as a frame of the animation

    # Calculate the number of maximum loop (time out)
    local -i MAX_LOOP=$(awk -v timeout=$TIMEOUT -v delay=$DELAY 'BEGIN {printf "%d", timeout/delay}')

    # Start the loop until the child process has terminated
    while [ "$(ps a | awk '{print $1}' | grep $PID)" ];
    do
        # Get the current frame (last symbol of $SPIN_SYMBOLS)
        local CURRENT=${SPIN_SYMBOLS#?}

        # Display the current frame and the time out
        printf " [%c] %-4d " "$CURRENT" "$MAX_LOOP"

        # Move the current frame at the beginning of $SPIN_SYMBOLS
        local SPIN_SYMBOLS=$CURRENT${SPIN_SYMBOLS%"$CURRENT"}

        # Wait during the delay and erase the current frame
        sleep $DELAY
        printf "\b\b\b\b\b\b\b\b\b\b"

        # If the time out has been reached:
        # kill the child process and exit function
        if [ "$MAX_LOOP" -le 0 ]
        then
            kill $PID            # Call the builtin kill
            wait $! 2>/dev/null  # Wait for the killing process has terminated
            return               # Exit the function
        fi

        # Decrement the time out
        (( MAX_LOOP -= 1 ))

    done
}

(sleep 10) &           # Send a process to the background
display_spinner $! 60  # Call the spinner animation with the last PID and a time out in seconds
```