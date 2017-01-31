***

Evan Milton: 

As a user, I would like to fire at enemy battleships by selecting a specific square from the computer player's 10x10 board as a target. I'd like to be able to tell if I have already fired at a space. If a ship is hit I'd like the tile to be a red color and if a shot misses I'd like the tile to be a green color. The system should prevent me from firing at the same space twice a game with an error message and allow me to try my firing again.  
 

We can test this by making sure the firing mechanism registers each square into an array and have the front end detect the points of the array and mark them appropriately. We can also prevent an illegal fire by checking these arrays.
***
