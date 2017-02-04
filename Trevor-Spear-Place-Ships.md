**Card:**

As a user, I want to be able to place ships on the board so that I can start playing the game. I want to be able to place ships only on the tiles of the board. I want to be able to place my ships anywhere on the 10x10 board. I want to be able to place the ship vertically or horizontally.

**Conversation:**

On the main screen, I want to select what ship I want to place down and which coordinates for the start of the ship by using rows and columns of the board. Then before I place the ship, I want the option to specify whether the ship will have a horizontal or vertical orientation from the point that I specified. If I specify the ship to have a horizontal orientation, I want the ship to go to the right from the point that I put in; if I specify the ship to have a vertical orientation, I want the ship to go down from the point that I put in. And I don't want to be able to place a ship on another ship because some people will cheat by doing that. Another thing I want to do is to be able to move a ship that I placed down in case I accidentally place it in the wrong spot.

**Confirmation:**

The screen will give all necessary options to place the ship on the rows and column of the board as well as vertical or horizontal orientation of the ship. After placing the ship, the tiles on the board that have the ship will turn from blue to yellow. We can test to make sure no other ship is on another by testing the coordinates from the start to the end of the ship to make sure that they don't overlap; if they are overlapping, the ship to be placed will not be set to the board until the user has moved the ship to an appropriate set of tiles. We will also test to make sure that the length of each ship is within the perimeter of the 10x10 board before placing the ship. 

