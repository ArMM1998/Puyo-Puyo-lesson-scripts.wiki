The field state consists of the puyo currently on the field. This can be changed on the fly with the next commands

***

* `SetField [78 parameters]` - This command changes the board state instantly without any animation. It accounts for the entire board including the ghost row that’s normally obscured. The 78 parameters it requires are puyo index numbers.

Format: 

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
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
```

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
