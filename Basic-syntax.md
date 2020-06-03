# Basic syntax

***

### **Functions**

Functions are parts of the code that are represented with a name. They need to be called before they are executed.

```
: function
;
```

This declares a function named "function"


```
call function
```
This calls the function to be executed.


### Special Functions

These are functions that have special properties. None of these functions need to be called to be executed

* `phase_player_init` - This function is still a bit of a mystery to me. It seems to be executed as soon as the game loads the script. Some commands need to be in this function, otherwise they will not work properly (check puzzle parameters)

* `phase_landing` - This function is executed every time a puyo has been dropped onto the board.
This function can be used to check if the player has used a certain amount of pieces.

* `phase_puyo_main` - This function will be executed automatically. Not sure if it has any other special property.

In order for your code to work you need at least one of these functions.
I recommend using "phase_puyo_main" to be the main function, since it will be executed automatically, you can use it to call other functions, run checks, set the state of the board, etc.

***

### **Variables**

Variables are used to store information. In the case of puyo scripts, we can only declare integers (as far as i can tell) so we can only store numbers.
  

* `int [name] [initial value]` - declares an integer variable with the given initial value

Example:
```
int turn_count 0
```

This declares an integer named "turn_count" with the value 0
  

* `set [variable name] [value]` - Gives the variable a specific value.

Example:
```
set turn_count 5
```

This sets the value of the variable named "turn_count" to 5
  

* `add [variable name] [variable name] [value]` - Adds the value to the variable

Example:
```
add turn_count turn_count 1
```
This adds 1 to the value of turn_count
  

* `dec [variable name] [variable name] [value]` - Decreases the value to the variable

Example:
```
dec turn_count turn_count 1
```
This decreases the value of turn_count by 1
  

* `mul [variable name] [variable name] [value]` - Multiplies the value to the variable

Example:
```
mul turn_count turn_count 2
```
This multiplies the value of turn_count by 2

***

### **Flow**

Code flow is how the code flows from the starting point to a final point.
  

* `if` - checks a condition. If true, continues on. If false, jumps to "else". If there's no "else" it continues on below endif

* `else` - marker for "else"

* `endif` - marker for end of "if" statement

**Logical Comparisons**

* = - equal to

* != - not equal to

* \>= - more or equal to

* <= - less or equal to

Example:
```
if loop_count = 5
	set loop_count 0
else
	add loop_count loop_count 1
endif
```
This checks if the variable loop_count has a value of 5. If it does, it sets the value to 0. If not, it adds 1 to its value
  

* `wait [number of frames]` - Waits a number of frames before executing the next instruction

* `while` - It marks the start of the loop

* `loop` - marks the end of the loop and jumps to the corresponding while command

Something else to note, If the game runs out of instructions to read, it will crash. So it is recommended to have a constant loop in your code. However you need a wait of at least 1 inside your loop, otherwise the game will crash.

Example:
```
while
	call check
	wait 1
loop
```
This calls a function named "check", waits one frame and jumps back to the call line

* `break` - jumps to the line after the loop command

Example:
```
while
	break
	call check
	wait 1
loop
```
This loop breaks as soon as it starts, so neither "call check" nor "wait 1" are executed
  

* `WaitFallField` - It waits until the pieces have completed their falling animation before executing the next instruction

* `WaitTurnEnd` - It waits until a turn has ended before executing the next instruction (every time a piece is dropped onto the board. Nuisance falling also counts as a turn)

* `NextTurn` - It starts the next turn. (Used when SetTutoreal is set to 1. check Puzzle Parameters for more info)
