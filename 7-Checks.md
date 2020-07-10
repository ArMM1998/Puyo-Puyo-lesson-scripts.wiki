There’s some commands that keep track for specific things. These commands are generally used to keep checks, like for example, how many puyo has the player popped.

These commands don’t do anything on their own, they can return a value so that you may copy it to a variable.  
To do that, use the command `set [variable name] [check command]`

For example:  
```
int chain
set chain GetChainCount
```  
This sets the variable to contain the value 'GetChainCount' returns. So if the player makes a 7 chain, a 7 will be stored in 'chain'
***

* `ChkFail` - this function checks if the player has a puyo on the red X. By default it returns 0, if there's a puyo on the red X then it returns 1

* `GetChainCount` - Returns the lenght of the chain being popped. It gets the exact chain number as soon as the player pops the trigger.

* `GetChainCounter` - Returns the number on the chain counter.

This may seem the same as GetChainCount, however GetChainCounter doesn’t get the exact chain length automatically. It counts the chain as it happens.  
If you use Ice puyo, the chain count and the chain counter will be out of sync, so it's best to use GetChainCounter if your puzzle has Ice puyo

* `GetTotalEraseColorNum [puyo index]` - Returns the total amount of a specific color of puyo the player has cleared 
If puyo index is set to 0, it will check the amount of puyo total the player has cleared.

* `GetEraseColorNum` Returns the number of colors being popped at once

* `GetEraseNum` Checks the number of puyo popped at once

* `GetPuyoOnField` - Returns the number of available spaces on the board. It seems to account for two hidden rows (?) If the board is empty, it will return 84

* `GetOjamaRemain` - Returns the amount of nuisance on the nuisance tray

* `CheckFrameSames` - Returns 1 if the puyo covered by squares are popped (Check SetTryFrame)

* `GetScore` - Returns the total score

* `GetScoreOne` - Returns the score gained with the current pop

* `GetUsedPuyoSet` - Returns the total amount of pieces used.