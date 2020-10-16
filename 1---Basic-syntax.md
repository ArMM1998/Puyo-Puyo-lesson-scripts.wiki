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

### **Variables**

Variables are used to store information. In the case of puyo scripts, we can only declare integers (as far as i can tell) so we can only store numbers.
  

* `int [name] [initial value]` - declares an integer variable with the given initial value

Example:
```
int myvariable 0
```

This declares an integer named 'myvariable' with the value 0
  

* `set [variable name] [value]` - Gives the variable a specific value.

Example:
```
set myvariable 5
```

This sets the value of the variable named 'myvariable' to 5
  

* `add [variable name] [value] [value]` - Saves the sum of the two values into the variable. The values can also be replaced with variables themselves.

Example:
```
add myvariable myvariable 1
```
This adds 1 to the value of myvariable and then saves it back to myvariable.
  

* `dec [variable name] [value] [value]` - Saves the subtraction of the two values into the variable. The values can also be replaced with variables themselves.

Example:
```
dec myvariable myvariable 1
```
This substracts the value of myvariable by 1 and then saves it back to myvariable
  

* `mul [variable name] [value] [value]` - Saves the multiplication of the two values into the variable. The values can also be replaced with variables themselves.

Example:
```
mul myvariable myvariable 2
```
This multiplies the value of turn_count by 2 and then saves it back to myvariable

***

### **Flow**

Code flow is how the code flows from the starting point to a final point.
  

* `if` - checks a condition. If true, continues on. If false, jumps to "else". If there's no "else" it continues on below endif.

* `else` - marker for "else".

* `endif` - marker for end of "if" statement.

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
This checks if the variable loop_count has a value of 5. If it does, it sets the value to 0. If not, it adds 1 to its value.
  
* `switch [variable]` - Marks the beginning of a switch. The variable will be used to compare it's value and execute the corresponding case.

* `endswitch` - Marks the end of a switch.

* `case [value]` - Marks the beginning of a case. If the value of the variable matches the value of the case, the code inside the case will be executed.

* `endcase` - Marks the end of a case.

Example:
```
switch myvariable
	case 1
		set myvariable 2
	endcase
	
	case 2
		set myvariable 3
	endcase
	
	case 3
		set myvariable 1
	endcase
endswitch
```
In this example, if the value of 'myvariable' is 1, the case 1 will be executed ('set myvariable 2'), if it's 2 then case 2 will be executed and so on.
If the value of 'chain' doesn't match any case, nothing will be executed.

Switches are a good alternative to 'if' statements if you want to compare the value more than once.

* `wait [number of frames]` - Waits a number of frames before executing the next instruction.

* `while` - It marks the start of the loop.

* `loop` - marks the end of the loop and jumps to the corresponding while command.

Something else to note, If the game runs out of instructions to read, it will crash. So it is recommended to have a constant loop in your code. However you need a wait of at least 1 inside your loop, otherwise the game will crash.

Example:
```
while
	call check
	wait 1
loop
```
This calls a function named "check", waits one frame and jumps back to the call line.

* `break` - jumps to the line after the loop command.

Example:
```
while
	if variable = 1
		break
	endif
	call check
	wait 1
loop
```
This loop will continue until 'variable' has a value of 1.
  

* `WaitFallField` - It waits until the pieces have completed their falling animation before executing the next instruction

* `WaitTurnEnd` - It waits until a turn has ended before executing the next instruction (every time a piece is dropped onto the board. Nuisance falling also counts as a turn)

* `NextTurn` - It starts the next turn. (Used when SetTutoreal is set to 1. check Puzzle Parameters for more info)

### Comments

In order to make comments to your code you may use `/*` to indicate the start of a comment and `*/` to indicate the end of a comment.

`/* this is a comment */`