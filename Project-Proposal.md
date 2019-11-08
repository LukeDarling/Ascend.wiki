# Ascend Project Proposal

***

## Overview
Ascend is a Multiplayer, Competitive Platformer, where the goal is to get higher than your opponents. Anywhere from 2-4 players can play at a time, as they hop from platform to platform. If a player falls off the bottom of the screen, they die, and can no longer play until only one player remains. Players can perform an "attack" that sends nearby enemies away from them, which can be used to attempt to kill them. Once only one player remains, the round ends. Bonus points are given to the player who lasted the longest, and the next round begins with all players respawned. This repeats until either 3 or 5 rounds are played, where the winner is announced. As the players "Ascend" higher and higher, animals will begin appearing that attempt to attack players and push them off their platforms. Players can get bonus points for knocking the animals off screen.
***

## Game Details

### Gameplay:
Gameplay begins after the player connects to a running game. Once connected, they can select their character's color (The characters will be stick figures), as well as their username. After a few seconds of multiple players being connected, the game will begin. The screen will be scrolling up constantly. The player can move left and right, as well as jump. The player can also attack, which knocks away enemies in a certain radius. The only way a player can die is by falling off the bottom of the screen. The end goal for each player is to be the last one surviving, the result being having earned the most points. As the players ascend higher, the scrolling increases in speed, making it harder to survive.

### Levels:
When all players have fallen except for one, the survivor is granted bonus points, and the map is reset. All players will respawn, and will fight for the high score once again. Once 5 rounds have been played, the winner will be decided by the player with the highest overall score.

### Point System:
Points are awarded based on how high a player ascended before they fell. If a player is the last one remaining, they gain bonus points, then the game restarts. Once 5 rounds have been finished, the player with the highest score is deemed the winner. Your wins are saved between games.

### Technical Aspects:
The game will run on Windows 10 platforms, and will use WPF for GUI Interfacing. The game will have a Title Screen which gives the player the opportunity to join a server to play on. The Title Screen will also have a link to an about screen, as well as a help screen.

## Sketch

![Sketch](https://github.com/TeamIndex0/Ascend/blob/master/docs/images/sketch.jpg?raw=true)

## Features

### C-Level:
* Technical Requirements
  * Runs on Windows 10
  * GUI interface using C#
  * Will work with 1440x900 resolution
* Functionality
  * Title Screen
  * About Screen
  * Scoring
  * Difficulty
    * Changes where the player(s) begin(s)
  * Sound Effects
  * Cheat Mode
    * Player will be able to air jump
  * Help Screen
  * Singleplayer game save/load
* Singleplayer mode

### B-Level:
* Real-time, continuous action

### A-Level:
* Randomly spawned animals/non-player characters
* Temporary weapons that increase the player's attack range
* Several Easter eggs

### Bonus:
* Networked multiplayer capability