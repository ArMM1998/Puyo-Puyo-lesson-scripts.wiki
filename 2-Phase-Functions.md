# Phase Functions

These are functions that are executed without the need to call them.

* `phase_player_init` - This function is executed as soon as the script is loaded. This is used to set things like puyo next colors and some parameters.

* `phase_puyo_main` - This function is executed automatically. It is generally used for the main loop where all your checks are.

* `phase_chain_start` - This function is executed when a chain starts popping, regardless of lenght. So if you do a 1 chain, it will be executed.

* `phase_chain_end` - This function is executed when a chain has finished popping.

* `phase_landing` - This function is executed every time a puyo has been dropped onto the board.

* `phase_fall_start` - This function is executed when the piece starts falling.

* `phase_fever_start` - This function is executed when the player enters Fever mode.

* `phase_fever_end` - This function is executed when the player exits Fever mode.

* `phase_fever_chain_start` - This function is executed when a chain starts popping in Fever mode

* `phase_fever_chain_end` - This function is executed when the chain has finished popping in Fever mode

***
