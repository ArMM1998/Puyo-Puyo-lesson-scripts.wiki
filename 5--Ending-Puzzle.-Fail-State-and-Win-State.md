

The game, by default has a "cleared" state. However, in order to actually show a "correct" popup and end the puzzle, you need to execute the exit tutorial command

* `ExitTutorial` - This command exits the tutorial. If the state is "cleared" it will show a "correct" popup and exit the puzzle. However if the state is "fail" it will show a "failed" popup and show options to retry or exit the puzzle.

* `SetFailIf` - This sets a flag telling the game that you have failed the puzzle. It disables player input and prevents the game from starting the next turn.

Examples:  
```ExitTutorial```

This results in a "correct" mark.  
![](https://i.imgur.com/rnXINMq.png)

```
Set