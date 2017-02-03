***

Evan Milton: 

**CARD:**   As a user, I would like to fire at enemy battleships by selecting a specific square from the computer player's 10x10 board as a target. The system should NOT prevent me from firing at the same space twice a game, but should just let me waste my turn. Users will be allowed to use their fire turns as they want.  
 
**CONVERSATION:**   Using a menu I can select the space I want to target and submit my decision. The system would keep track of my shots, which would allow it to know if I had hit or miss a ship at that point. Front end would give feedback, perhaps in the form of a color for hit and another for miss.

**CONFIRMATION:**   We can test this by making sure the firing mechanism registers each square targeted into an array and have the front end detect the points of the array and mark them appropriately for visual feedback.
***
