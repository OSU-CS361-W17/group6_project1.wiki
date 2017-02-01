***

Evan Milton: 

**CARD:**   As a user, I would like to fire at enemy battleships by selecting a specific square from the computer player's 10x10 board as a target. The system should prevent me from firing at the same space twice a game with an error message and allow me to try my firing again.  
 
**CONVERSATION:**   Using a menu I can select the space I want to target and submit my decision. The system would keep track of my shots, which would allow it to know if I'm firing at the same point.

**CONFIRMATION:**   We can test this by making sure the firing mechanism registers each square into an array and have the front end detect the points of the array and mark them appropriately for visual feedback. We can also prevent firing at the same square twice by checking these arrays.
***
