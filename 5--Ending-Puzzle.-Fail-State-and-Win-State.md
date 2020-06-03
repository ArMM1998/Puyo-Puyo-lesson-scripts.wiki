Puzzles can be either cleared or failed.

* `ExitTutorial` - This command finishes the puzzle.

* `SetFailIf` - This sets a flag telling the game that you have failed the puzzle. It Prevents the game from starting the next turn.

* `SetClearIf` - This sets a flag telling the game that you have cleared the puzzle. It prevents the game from starting the next turn

Examples:  
```
SetClearIf
ExitTutorial
```

This results in a "correct" mark.  
![](https://i.imgur.com/rnXINMq.png)

```
SetFailIf
ExitTutorial
```

This results in a "failed" mark.  
![](https://i.imgur.com/zDtlQmZ.png)