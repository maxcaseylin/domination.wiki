The main gameloop should probably look like this:

* ask for input from the user on how many players there are in the game
* the game initializes a Player object for each player, and puts all Players into an array to keep track of the order 
  * Player objects have the following fields/methods:
      * hand -> array which contains cards
      * discard -> array which contains discarded pile
      * _______ -> returns string repr of cards in hand
      * _______ -> returns # of cards in hand

