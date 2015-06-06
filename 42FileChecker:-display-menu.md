Display an interactive menu in your Bash scripts like 42FileChecker does.

***

1. Prepare the items

We are going to create a 3 items menu so that the user will be asked to type a number between 1 and 3. The idea is to read the sandard input from the keyboard with the function `read`, to check if an action has been defined in an array called `MY_ACTIONS` and finally execute the action with the  
Declare an array that contains the actions to do when a number is typed:

```bash
function do_libft
{
    echo "You selected LIBFT"
    display_menu
}

function do_libftasm
{
    echo "You selected LIBFTASM"
    display_menu
}

function do_exit
{
    echo "Exit the script"
    exit
}

function display_menu
{
    local -a MY_ACTIONS
    MY_ACTIONS[0]="do_libft"
    MY_ACTIONS[1]="do_libftasm"
    MY_ACTIONS[2]="do_exit"

    local SELECTION
    read -s -n1 SELECTION

    local ORD_VALUE=$(LC_CTYPE=C printf '%d' "'$SELECTION")
    (( ORD_VALUE -= 49 ))
    if [ ! -z ${MY_ACTIONS[${ORD_VALUE}]} ]
    then
        eval ${MY_ACTIONS[${ORD_VALUE}]}
    else
        display_menu
    fi
}

display_menu
```