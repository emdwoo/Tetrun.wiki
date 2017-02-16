##Naming Convention
1. Write main title and then include the a name that relates to the function of the file.
2. Use underscores instead of spaces. No Camelcase.
3. If there are multiple versions of the same kind of file (such as the same kind of function) put a number at the end.

##Interface Assets
* A main menu that contains: (main_menu)
   + Title of the game 
   + A button that links to the game 
   + A button that links to the control instructions 
   + A button that has different sizes of window (optional)
   + A quit button

* Game play interface: (game_play)
   + A gridded section that is about 10-16 units wide and the height is twice the width. This is where the Tetris pieces are laid out.
   + A side bar that randomly chooses and stores the Tetris pieces that the player will use. The next piece will be highlighted on the top of the stack.
   + A pause button that gives the player options to resume or quit the game.
   + An area that records the current score and level number.

* A score board when the player loses or finishes the game: (score_board)
   + Total score
   + Record the time the level was completed
   + Number of lines cleared 

##Environment
* Background images of Tetris factory that indicates different levels. (Storage Room, Assembly Room, Office Room, etc.)
* 7 Tetris pieces - 4 square blocks that form the letters I, O, T, S, Z, J, and L.
* Door Exit

##Characters (tetra)
Our character is a 2-cubed defected Tetris piece. 

##Animation 
* Main character jumping and running
* Main character exiting the door
* Main character getting crush by a piece (when player loses)
* Main character getting grabbed by a worker to bring it back to defect bin (when player loses)

##Music and Sound Effects 
* Jump sound (similar to Mario's jump sound)
* Drop sound (placing the Tetris piece)
* Either a swift sound that indicates you either rotated the piece or moved it.
* Background music (could be the classic Tetris game)