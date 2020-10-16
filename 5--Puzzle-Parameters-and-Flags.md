Puzzles have a number of flags and parameters that can be adjusted with these commands. Any of these commands can be changed on the fly unless stated otherwise.  

***

* `SetColors [number]` - This sets the amount of colors that will be randomly given to the player.
The value of this parameter can only be 3 4 or 5. If you set it to anything else, the 
game will crash

* `SetEnableQuickDrop [one or zero]` - If set to one, it enables quickdrop.

* `SetFever [one or zero]` - If set to zero, it will disable the fever gauge, however you will still have two red X

* `SetFeverCount [number]` - If the player offsets nuisance from their nuisance tray, it will fill the fever gauge by the number this command is set to.

Example:  
`SetFeverCount 7`  

This fills the fever gauge if the player offsets any nuisance.

* `SetAllClear [one or zero]` - If set to zero, it disables all clear bonus

* `SetFallLevel [number]` - Sets the speed at which the puyo fall. (Seems to range from 0 to 255 but i’m not sure)

* `SetMargin [number]` - Changes the margin time

* `SetRate [number]` - Changes the garbage rate.

* `SetEnableTurn [one or zero]` - Zero disables rotating, One enables it.

* `SetOjamaTime [time in seconds] [amount of nuisance]` - Sets nuisance to the nuisance tray.

Example:

```SetOjamaTime 10 30```  

Sets a rock on the nuisance tray (30 individual garbage puyo) after 10 seconds have passed  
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

* `SetPuyoPattern [number of pieces] [shape of the puyo]` - This command hides all the pieces after the [number of pieces] on the next queue.
Pieces will still be randomly given to the player, they just won't be shown on the next queue.

The [shape of the puyo] determines (unsurprisingly) the shape of the puyo. Below is a list of the possible shapes.  

512 = Normal piece. Grabs two colors from the set

![](https://i.imgur.com/Xdhl8Kb.png)

513 = Split normal piece (for pair colors). Grabs two colors from the set

![](https://i.imgur.com/Tdr8BzE.png)

768 = L shaped piece. Grabs two colors from the set, if all colors match, it will have an L shape, otherwise it will have just a pair shape and an extra puyo.

![](https://i.imgur.com/0ZUJhZn.png)

1155 = L shaped piece with an extra puyo. Grabs two colors, the first one for the L shape, and the second one for the extra puyo.

![](https://i.imgur.com/tl6pUvb.png)

1024 = Big puyo. Grabs only one color.

![](https://i.imgur.com/4ALz6jr.png)

1025 = Double pair. Grabs two colors.

![](https://i.imgur.com/76Z7LRi.png)

1028 = Quartet Puyo. Grabs four colors (can't have two of the same color adyacent and if that's the case in the puyo set, the game will try to compensate for this by changing one of the conflicting colors)

![](https://i.imgur.com/t1FgP3E.png)

**NOTE: It is recommended that this command is contained in phase_player_init, otherwise the game will draw the pieces on the next queue, and as soon as the player gains control, it will hide them as opposed to hiding them from the start  
Not recommended to be used more than once.**

Example:
```
SetPuyoPattern 3
1028 1025 1155 
```
This gives the player a quartet piece, a double pair piece, and an L piece with an extra puyo. It hides the rest.

![](https://i.imgur.com/eUOGYda.gif)

* `StopFeverTimer [one or zero]` - One stops the fever mode timer, zero enables it.

* `DecFeverTimer [number]` - Decreases the fever timer by number of frames (not seconds).

* `RestoreNextPuyo [puyo set index] [piece set index]` - Restores the puyo on the next queue
'puyo set index' indicates what puyo color in the set it's restoring from. Remember it's 0 indexed.
'piece set index' indicates what piece shape in the set it's restoring from Remember it's 0 indexed.

Example:
```
RestoreNextPuyo 4 2
```
![](https://i.imgur.com/GNMXciu.png)  

In this example, it will be restoring a yellow big puyo, because the 5th color in the set is 4 (yellow), and the 3rd piece shape in the set is 1024 (big puyo).
Don't forget it's 0 indexed!

**NOTE:** If you want to restore the next queue after a specific amount of turns, you need to add 3 extra colors and pieces to the set, otherwise it will not restore them properly.  
For example, if you want to restore the puyos after 5 turns, you need to have 8 pieces in your set and 10 colors (you may need to accomodate this depending on the type of pieces you're using.)