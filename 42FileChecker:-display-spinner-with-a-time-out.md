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

    while [ "$(ps a | awk '{print $1}' | grep $PID)" ];
    do
        local temp=${SPIN_SYMBOLS#?}
        printf " [%c]  " "$SPIN_SYMBOLS"
        local SPIN_SYMBOLS=$temp${SPIN_SYMBOLS%"$temp"}
        sleep $DELAY
        printf "\b\b\b\b\b\b"
    done
}
```