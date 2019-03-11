# Captain's Quarters
1. As a user, I want to place ships that have the captain's quarters, in order to add variety to the gameplay.
* Conversation: Each placed ship will have a captain's quarter assigned, in the middle of the ship. This location is fixed depending on the type of ship.
* Confirmation: To test, place a minesweeper, battleship, and destroyer at arbitrary (but valid) locations. Check that the minesweeper's captain's quarter is in the first square, destroyer's is the second, and battleship's is the third.
2. As a user, I want the captain's quarter to be armored according to the size of the ship, in order to add variety to the gameplay.
* Conversation: Minesweeper's captain's quarter will only take 1 hit; battleship and destroyer's quarters will both take 2 hits. The first hit will register as a miss.
* Confirmation: To test, attack the minesweeper's captain's quarter once, destroyer's twice, and battleship's twice. Print to console the result of each attack. They should be, in order: SUNK, MISS, SUNK, MISS, SURRENDER.

# Sonar Pulse
3. As a user, I want to reveal a portion of the opponent's board, in order to end games quicker.
* Conversation: Users will be allotted 2 sonar pulses to reveal a portion of the opponent's board after sinking the first ship.
* Sonar pulses will reveal the board's cells as being _free_ or _occupied_, but not which squares are a captain's quarter.
* Upon availability, the user will have the Sonar Pulse option displayed to them (being prompted to press 'S' when they want to use it).
* When enabled, the cursor will highlight the area of effect (5x5 diamond) in grey.
* When clicking, all squares in the area of effect will turn grey, except ships within the area, which will display as black.
* Confirmation: This is all accomplished on the javascript front-end. Majority of testing will be done manually, by playing the game. The steps will be: 
1. Play until 1 ship has been sunk to activate sonar pulse. 
2. Verify proper highlighting on each board square 
3. Use Java Console to locate enemy ships
4. Test sonar on and off ship locations to confirm perfect highlight