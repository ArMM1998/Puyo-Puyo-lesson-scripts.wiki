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

* `SetPuyoPattern [number of pieces] [shape of the puyo]` - This command hides all the pieces after the [number of pieces] on the next queue.
Pieces will still be randomly given to the player, they just won't be shown on the next queue.

The [shape of the puyo] determines (unsurprisingly) the shape of the puyo. Below is a list of the possible shapes.  

512 = normal piece  

768 = L shaped piece  

1024 = big puyo  

**NOTE: It is recommended that this command is contained in phase_player_init, otherwise the game will draw the pieces on the next queue, and as soon as the player gains control, it will hide them as opposed to hiding them from the start
Not recommended to be used more than once.**

Example:
```
SetPuyoPattern 3
512 512 1024
```
This example gives the player two normal pieces and a big puyo. It hides the rest on the next queue.  

![](https://i.imgur.com/kHJh21r.png)
