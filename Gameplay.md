# Overview Description
Tetrun is a twist on classic Tetris. Like Tetris, the player will be able to move Tetris blocks around and clear full lines of blocks. Tetrun then adds a new game mechanic of a controllable Tetrun character that must be navigated through levels. By adding this character in, the focus is taken away from clearing lines of blocks, to aiding the character up the blocks to a door that will access the next level. 

# Controls

## Interface
### Game Screen Layout
If not playing a transition animation, the game will always display the same screen. The screen will mostly be filled with the gridded Tetris gamespace on the left. On the right, there will be a sidebar. The sidebar will display the player's current score, the next Tetris block to be dropped, and a "Pause" button.
### Pause Menu
The player may pause the game by clicking the "Pause" button in the sidebar. This will lead to an overlaying pause menu. From this pause menu, the player may quit the game or resume.

## Movement
### Tetrun Character
The player controls the Tetrun character. It can move left, right, and jump one block's height.
### Tetris Blocks
The player simultaneously controls the current falling Tetris block. It can move left, right, rotate clockwise, soft drop, and hard drop into place.

## Rules
1. Tetris blocks that fall into one complete row will clear, add to the player's score, and cause any Tetris blocks lying above the cleared row to all down. 
2. If any Tetris block is placed so that it is above the upper limit of the game space, the game is over.
3. If a Tetris block falls directly onto the Tetrun character, the game is over.
4. If the Tetrun character reaches the door, and the door is unobstructed by a Tetris block, the level is complete, points are awarded, and the game loads the next level.

## Scoring
* 1000 points for each level cleared
* 100 points for each single line cleared
* 800 points for clearing 4 lines at once


# Levels
The first level starts with the door placed on the bottom row, with a set Tetris block fall velocity. Each sequential level places the door one block higher, with the Tetris block fall velocity at 1.05x the previous velocity.


# Player Goals
The player's main goal is to gain as many points as possible by both clearing levels and clearing lines of Tetris blocks within each level.

