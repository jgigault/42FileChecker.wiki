Display an animated spinner until a child process has terminated and check for a time out, like 42FileChecker does.

***

### Sample code

[Original sources of this tip](http://fitnr.com/showing-a-bash-spinner.html) (Author: LOUIS MARASCIO)

```bash
function display_spinner
{
    local PID=$1
    local TIMEOUT=$2

    local DELAY=0.75
    local SPIN_SYMBOLS='|/-\'

    local MAX_LOOP=$(awk -v timeout=$TIMEOUT -v delay=$DELAY 'BEGIN {printf "%d", timeout/delay}')

    while [ "$(ps a | awk '{print $1}' | grep $PID)" ];
    do
        local temp=${SPIN_SYMBOLS#?}
        printf " [%c] %-4d " "$SPIN_SYMBOLS" "$MAX_LOOP"
        local SPIN_SYMBOLS=$temp${SPIN_SYMBOLS%"$temp"}
        sleep $DELAY
        printf "\b\b\b\b\b\b\b\b\b\b"

        if [ "$MAX_LOOP" -le 0 ]
        then
            kill $PID
            wait $! 2>/dev/null
            return
        fi
    (( MAX_LOOP -= 1 ))
    done
}

(sleep 10) &
display_spinner $! 60
```