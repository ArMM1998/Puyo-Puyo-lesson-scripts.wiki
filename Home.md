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

***

# Puyo Index

Some functions use puyo index numbers as parameters to set a specific puyo color or variant.

* 0 - Nothing

* 1 - Red

* 2 - Green

* 3 - Blue

* 4 - Yellow

* 5 - Purple

* 6 - Regular Nuisance

* 7 - Hard Nuisance (Shows no graphic)

* 8 - ??? (Shows no graphic. Acts like puyo block, however if you set it floating in the air and you hover a piece below it, it will disappear)

* 9 - Ice Red

* 10 - Ice Green

* 11 - Ice Blue

* 12 - Ice Yellow

* 13 - Ice Purple

***

# Change Field State

The board state consists of the puyo currently on the field. This can be changed on the fly with the next commands

* `SetField [78 parameters]` - This command changes the board state instantly without any animation. It accounts for the entire board including the ghost row that’s normally obscured. The 78 parameters it requires are puyo index numbers.

Example:

```
SetField
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
5 5 5 6 6 6
4 4 4 3 3 3
2 2 2 1 1 1
```
Results in the board being:  
![](https://i.imgur.com/RMJSE8N.png)

* `SetFallField [72 parameters]` - This command changes the board state with an animation of the puyo falling. It does not account for the entire board as it does not affect the 
ghost row like SetField does. So it has 6 less parameters.

Example:  
```
SetFallField 
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
5 5 5 6 6 6
4 4 4 3 3 3
2 2 2 1 1 1
```
Results in the following animation:  
![](https://i.imgur.com/EatMPyl.gif)

* `BreakField` - This command clears the field with an animation

***

# Ending Puzzle / Fail State

The game, by default has a "cleared" state. However, in order to actually show a "correct" popup and end the puzzle, you need to execute the exit tutorial command

* `ExitTutorial` - This command exits the tutorial. If the state is "cleared" it will show a "correct" popup and exit the puzzle. However if the state is "fail" it will show a "failed" popup and show options to retry or exit the puzzle.

* `SetFailIf` - This sets a flag telling the game that you have failed the puzzle. It disables player input and prevents the game from starting the next turn.

Examples:  
```ExitTutorial```

This results in a "correct" mark.  
![](https://i.imgur.com/rnXINMq.png)

```
SetFailIf
ExitTutorial
```

This results in a "failed" mark.  
![](https://i.imgur.com/zDtlQmZ.png)

***

# Puzzle Parameters and flags

Puzzles have a number of flags and parameters that can be adjusted with these commands. Any of these commands can be changed on the fly unless stated otherwise.  

* `SetColors [number]` - This sets the amount of colors that will be randomly given to the player.
The value of this parameter can only be 3 4 or 5. If you set it to anything else, the 
game will crash

* `SetEnableQuickDrop [one or zero]` - If set to one, it enables quickdrop.

* `SetFever [one or zero]` - If set to zero, it will disable the fever gauge, however you will still have two red X

* `SetAllClear [one or zero]` - If set to zero, it disables all clear bonus

* `SetFallLevel [number]` - Sets the speed at which the puyo fall. (Seems to range from 0 to 255 but i’m not sure)

* `SetMargin [number]` - Changes the margin time

* `SetRate [number]` - Changes the garbage rate.

* `SetOjamaTime [?] [amount of nuisance]` - Sets nuisance to the nuisance tray. Unsure of what the first value does.

Example:
```SetOjamaTime 0 30```  
Sets a rock on the nuisance tray (30 individual garbage puyo)  
![](https://i.imgur.com/SxtqE5B.png)  

* `SetPuyoColors [number of puyo] [set of puyo indexes]` - Sets the list of puyo color that will be given to the player.
[number of puyo] is the amount of individual puyo colors that will be set. 
[set of puyo indexes] is the set of puyo colors.  

**NOTE: In order for this command to work properly, it needs to be contained in the phase_player_init function. Otherwise the game will draw 4 random colors, and then replace the rest with the next puyo indexes.  
Not recommended to be used more than once.**

Example:
```
: phase_player_init
SetPuyoColors 6
1 1 2 2 3 3
;
```
This sets the next puyo colors to be two reds, two greens and two blues.

* `SetPuyoPattern [number of pieces] [?]` - This command hides all the pieces after the [number of pieces] on the next queue.
Pieces will still be randomly given to the player, it just won't show anything on the next queue.
The [?] is a set of "512" numbers. You need to place "512" as many as [number of pieces]. Not sure what the value "512" means or why it's needed.  

**NOTE: It is recommended that this command is contained in phase_player_init, otherwise the game will draw the pieces on the next queue, and as soon as the player gains control, it will hide them as opposed to hiding them from the start
Not recommended to be used more than once.**

Example:
```
SetPuyoPattern 3
512 512 512
```
This example hides the next queue puyo after the first 3 pieces have been given to the player.  
![](https://i.imgur.com/qIOWxFU.png)

***

# Checks

There’s some functions that check for specific things.
These functions don’t do anything on their own, they can return a value so that you may copy it to a variable.
Some of these checks cannot be compared on their own and their value has to be stored on a variable in order to compare it.

* `ChkFail` - this function checks if the player has a puyo on the red X. By default it returns 0, if there's a puyo on the red X then it returns 1

Example:
```
int chk_dead 0

while
	set chk_dead ChkFail
	if chk_dead = 1
		ExitTutorial
	endif
wait 1
loop
```
In this example, every frame, the script sets the value of ChkFail to a variable called "chk_dead" if "chk_dead" is 1 that means there's a puyo on the red X so it exits the tutorial on a cleared state

![](https://i.imgur.com/YlbqMgk.gif)

* `GetChainCount` - Returns the lenght of the chain being popped. It gets the exact chain number as soon as the player pops the trigger.

Example:  
```
int chain 0

while
	set chain GetChainCount
	if chain >= 3
		WaitTurnEnd
		ExitTutorial
	endif
	wait 1
loop
```
This script checks if the player made a 3 chain or more. If the player makes a 3 chain or more, it will wait until the turn ends and exits the tutorial on a cleared state.

* `GetChainCounter` - Returns the number on the chain counter.

This may seem the same as GetChainCount, however GetChainCounter doesn’t get the exact chain length automatically. It counts the chain as it happens

Example:  
```
int chaincount 0
while
	set chaincount GetChainCounter
	if chaincount = 5
		SetOjamaTime 0 30
	endif
wait 1
loop
```
This script checks if the chain counter is ever “5” If it’s exactly 5, it will add a rock of nuisance in the nuisance tray (Sorry, i couldn’t think of any useful application to this check function)


* `GetTotalEraseColorNum [puyo index]` - Returns the total amount of a specific color of puyo the player has cleared 
If puyo index is set to 0, it will check the amount of puyo total the player has cleared.

Example:
```
int totalred 0

while
	set totalred GetTotalEraseColorNum 1
	if totalred > 10
		WaitNextTurn
		ExitTutorial
	endif
wait 1
loop
```
In this example, the script checks every frame if the total ammount of red puyo cleared is more than 10. If it's more than 10, it exits the tutorial on a cleared state.

* `GetEraseColorNum` Returns the number of colors being popped at once

Example:  
```
int colors_at_once 0
while
	set colors_at_once GetEraseColorNum
	if colors_at_once >= 2
		WaitTurnEnd
		ExitTutorial
	endif
wait 1
loop
```
In this example, the script checks if the player has popped 2 or more colors at once. If that is the case, it will wait for the chain to finish and it exits the tutorial on a cleared state.

* `GetEraseNum` Checks the number of puyo popped at once

Example:
```
int colors_at_once 0
while
	set colors_at_once GetEraseNum
	if colors_at_once >= 2
		WaitTurnEnd
		ExitTutorial
	endif
wait 1
loop
```
This script checks every frame if the player has popped two or more different puyo colors at once. If that is the case, it exits the tutorial on a cleared state.

* `GetPuyoOnField` - Returns the number of available spaces on the board

Example:  
```
int totalpuyo 80
while
	set totalpuyo GetPuyoOnField
	if totalpuyo < 50
		ExitTutorial
	endif
loop
```
This script checks every frame if there are less than 50 available spaces on the board. If there are less than 50, it will end the tutorial (Another one i couldn’t think of a good use for)

  

* `GetOjamaRemain` - Returns the amount of nuisance on the nuisance tray

Example:  

```
int nuisance 0

while
	set nuisance GetOjamaRemain
	if nuisance = 0
		SetOjamaTime 0 10
	endif
	wait 1
loop
```
The example above checks every frame if there is no nuisance in the nuisance tray. If there isn’t, it adds 10

* `CheckFrameSames` - Returns 1 if the puyo covered by squares are popped (Check SetTryFrame)


***

# Miscellaneous stuff

Commands i haven't categorized yet.

* `SetArrow [X] [Y] [direction]` - Draws an arrow on the screen. X and Y are the coordinates of the board itself.  
![](https://i.imgur.com/zY9qVjg.png)

The direction determined by the third value can be:
* 0 = up
* 1 = down
* 2 = left
* 3 = right

Example:  
```
SetArrow 1 10 1
```  
![](https://i.imgur.com/IMfHD8H.png)

* `SetArrowEx [X] [Y] [direction] [?]` - Draws an arrow on the screen where X and Y are the coordinates of the entire screen.  
Third value needs to be set to 1, otherwise the arrow won’t be visible. Perhaps the other values have some function Puyo Puyo Champions doesn’t have?

See above for direction value.

(This grid is an approximation. Not exact values.)  
![](https://i.imgur.com/vgRhuaG.png)

Example:  
```
SetArrowEx 135 185 2 1
```  
![](https://i.imgur.com/H8RKN0E.png)

* `ClearArrow` - Removes all the arrows drawn on screen

* `SetTryGuide [72 puyo index numbers]` - It draws a guide over the board. It follows the same format as SetFallField.

Example:  
```
SetTryGuide
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
5 0 0 0 0 1
5 5 0 0 1 1
```  

![](https://i.imgur.com/0qTXy9K.png)


* `SetTryFrame [72 values]` - It draws squares over the board. It follows the same format as SetFallField except it doesn't use puyo indexes, just 0 for no square and 1 for square.


Example:  
```
SetTryFrame
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 1 0 0 1 0
0 0 0 0 0 0
0 1 0 0 1 0
0 0 1 1 0 0
0 0 0 0 0 0
0 0 0 0 0 0
```   

![](https://i.imgur.com/hq6SPQY.png)
