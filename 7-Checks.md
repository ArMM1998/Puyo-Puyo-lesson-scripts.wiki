There’s some commands that keep track for specific things. These commands are generally used to keep checks, like for example, how many puyo has the player popped.

These commands don’t do anything on their own, they can return a value so that you may copy it to a variable.

***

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
In this example, every frame, the script sets the value of ChkFail to a variable called "chk_dead" if "chk_dead" is 1 that means there's a puyo on the red X so it exits the puzzle on a cleared state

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
This script checks if the player made a 3 chain or more. If the player makes a 3 chain or more, it will wait until the turn ends and exits the puzzle on a cleared state.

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
In this example, the script checks every frame if the total ammount of red puyo cleared is more than 10. If it's more than 10, it exits the puzzle on a cleared state.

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
In this example, the script checks if the player has popped 2 or more colors at once. If that is the case, it will wait for the chain to finish and it exits the puzzle on a cleared state.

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
This script checks every frame if the player has popped two or more different puyo colors at once. If that is the case, it exits the puzzle on a cleared state.

* `GetPuyoOnField` - Returns the number of available spaces on the board. It seems to account for two hidden rows (?) If the board is empty, it will return 84

Example:  
```
int allclear 0
while
	set allclear GetPuyoOnField
	if allclear = 84
		SetClearIf
		ExitTutorial
	endif
loop
```
This script checks if the player has performed an all clear, if that is the case, the puzzle is cleared

  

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

Example:
```
int frames 0

while
	set frames CheckFrameSames
	if frames = 1
		WaitTurnEnd
		ExitTutorial
	endif
	wait 1
loop
```  
This example checks if the player has popped the puyo marked by a square. If it's been popped, it ends the puzzle


* `GetScore` - Returns the total score

Example:
```  
int score 0
set score GetScore
if score >= 100
	SetClearIf
	ExitTutorial
endif
```  
In this example, the puzzle is cleared if the player gets a total score of 100 or more.

* `GetScoreOne` - Returns the score gained with the current pop

Example:
```  
int score 0
set score GetScoreOne
if score >= 100
	SetClearIf
	ExitTutorial
endif
```  
In this example, the puzzle is cleared if the player gets 100 or more score in one pop