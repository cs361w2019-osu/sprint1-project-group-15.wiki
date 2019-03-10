1. As a user, I want to play with a submarine, to add more variety to the game.
- Conversation: A submarine will take up 5 blocks. It can be placed on the surface or submerged.
- Confirmation: Two JUnit tests are written to ensure the "sail" of the submarine is placed correctly. One checks for horizontal placement, the other does vertical. Captain's quarter test now includes testing the submarine as well.
2. As a user, I want to place a submerged submarine under a ship, in order to add unpredictability to the game.
- Conversation: A submerged submarine can be placed under a ship.
- Confirmation:
3. As a user, I want to move my ships, to add unpredictability to the game.
- Conversation: Player can move each ship in 4 directions (N, S, E, W). The option will become available after 2 opponent's ships have been sunk. Player moves the entire fleet; in other words, a movement command will move all ships in the fleet. Ships that are unable to move along with the fleet will stay put.
- Confirmation: Several JUnit tests will be needed to properly test the functionality of moving ships. There will be one validating a move in each direction, and one for actually handling the move. The tests will confirm that the ship is going to move in correct direction, the correct distance, and all parts of the ship will move(captains quarters, all other squares).
4. As a user, I want to fire a space laser, to attack the opponent's submarine.
- Conversation: The space laser has the advantage over conventional bombs, in that it can penetrate water and ships. Therefore, it can attack a submerged submarine, even one placed under a surface ship. (Conventional bombs can still attack surfaced submarines, however). The option to use space lasers becomes available after player sinks the first opponent's ship.
- Confirmation: A JUnit test will be written to assure a submerged submarine is only hit after at least one enemy ship is sunk. Another test will check that the space laser hits both a ship and a submarine underneath. One final test will check that a submarine under a ship is not hit during the initial bomb phase.