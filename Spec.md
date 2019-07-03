The main gameloop should probably look like this:

* ask for input from the user on how many players there are in the game
* the game initializes a Player object for each player, and puts all Players into an array to keep track of the order 
  * Player objects have the following fields/methods:
      * hand -> array which contains cards
      * discard -> array which contains discarded pile
      * deck -> array which contains deck of cards
      * _______ -> returns string repr of cards in hand
      * _______ -> returns # of cards in hand
      * ________ -> returns # of times len(deck) reaches 0, inits at 0
          * this prevents infinites since we plan to end the turn once the value reaches 2
      * VP -> keeps track of # of victory points in each deck
          * i plan to keep this hidden from the player
  *Card objects
      * we retrieve card info through an id, which we use as a key in json. ids 1-3 are reserved for base 
        treasures, and ids 4-6 are reserved for base VP cards. id 7 is reserved for curse cards.

  * Card object fields and methods
      * id -> key which we use to access card info
      * name -> name of card
      * text -> description of what card does
      * cost -> card cost in coins
      * effects -> array which hosts the effects the card has
      * value -> card value in coins
      * points -> card value in VPs
      * type -> card type in string
  * Card effects
      * discard -> can be int or string "any", denotes how many cards player discards
     
we're letting the game keep track of actions, coins and buys      
* actions -> returns current # of actions, initialized to 1 at each start of turn
* coins -> returns current value of treasures, initialized to the value of treasures at start of turn
* buys -> returns current # of buys, initialized to 1 at start of turn

