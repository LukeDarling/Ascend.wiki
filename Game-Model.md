![Image Here](https://raw.githubusercontent.com/TeamIndex0/Ascend/b8f3d4e80a7d7ac622695ade1e04ec318852cd9b/gamemodel.jpg)
![Game Class Image Here](https://raw.githubusercontent.com/TeamIndex0/Ascend/master/gameclass.jpg)

## Game Class

### Properties / Fields
* Platforms is a List of Platform objects currently active in the game.
* CurrentPlayer holds a reference to the Player and stores all data for them
* GameBeginTimer is a Timer that starts when the game begins. It handles the intro countdown as well as each tick of actions

### Methods
* StartGame has the code to set up a game.
* FinishGame has the code to properly end a game.
* UpdateScreen has the code to update the location of objects on the screen for the player.

## Player Class

### Properties
* Property to check if player is on the ground
* PlayerState tracks what state a player is in: Standing, Jumping, Walking, etc.
* XLoc and YLoc are the coordinates of the player
* XVelocity and YVelocity tell how far a player will move during the next frame.

### Methods
* HandleInput runs when a key press happens, and handles the player's movement.

## Platform Class

### Properties
* Dimensions is an array of the platform's x-length (index 0) and y-height (index 1)
* Location is an array of platform's x-position (index 0) and y-position (index 1)

### Methods
* ScrollDown is used by the Game to move each platform down by an appropriate amount for however fast the screen is scrolling.