
Commands i haven't categorized yet.

***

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

* `SetText [text block index] [line index] [speaker] [line style]` - This command displays text on the right side.  

It draws the text from `Puyo Puyo Champions\gameAsset\steam\gameAsset\tenp\text\lesson\lesson_try[language].mtx`.  

[text block index] determines what block of text it will be drawing from. 
.mtx files in puyo puyo champions can have multiple blocks of text separated by '[],'. In the case of 'lesson_try[language].mtx', there's 3 blocks of text. The first block is for the puzzle title, the second block is for the puzzle description in menu and the third block is for the description in-game.

[line index] determines the line of text contained in the block.

[speaker] and [line style] are values used in cutscene scripts, so they will not work in puzzles, however they are still mandatory values. So just set them to 0.

Example:

`SetText 0 2 0 0`

This displays the third line of text on the first block of 'lesson_try[language].mtx'. Which in this case it's the title of the third puzzle.  

![](https://i.imgur.com/WdrWuXy.png)  

* `ClearText` - This clears all the text on screen. Including the puzzle title.

![](https://i.imgur.com/blIjXfn.png)


* `FadeOut [seconds]` - This fades the screen out to black

* `FadeIn [seconds]` - This fades the screen back in


* `RestoreNextPuyo [Puyo set index?] [Puyo set amount?]` - This seems to restore the next queue colors to a previous set. Not 100% sure how to use it yet.

It seems the first value determins from where it will be drawing the pieces. So if you set it to 0, it will start from the first puyo color.

Example:
```
: phase_player_init
	SetPuyoColors 10
	1 3 1 3 4 4 4 4 4 4
;

: phase_fall_start
	RestoreNextPuyo 0 4
;
```

This example gives the player a specific set of puyo colors (red, blue and some others) and everytime the player places a piece down, it will reset back to the first colors of the set.
It needs to be researched more.