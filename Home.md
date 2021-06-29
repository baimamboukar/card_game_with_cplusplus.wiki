# CARD GAME USING OOP APPROACH WITH C++

## <center> ENTITIES OF THE GAME <center>

<h3>Player</h3>: The player is characterized by his name, number of wins, number of loses, high score and hand. He can change his hand of cards as many time as he wants until he is satisfied with the given hand of cards.<br/>
<h3>Card</h3>: Each card is characterized by its name, worth and suit (from where the colour can also be deduced).<br/>
<h3>Deck</h3>: the deck is the collection that contains all the 52 cards of the game. We can either pick a card inside the deck or a hand (set of 5 cards).<br/>

## HOW THE GAME WORKS
This is how the game works (logically):
o It requires a player (the user) and the computer. The game starts when the player is satisfied with the hand of 5 cards that have been randomly picked from the deck and given to him. 
o The user has the possibility to change the first 5 cards that have been given to him to a new hand that is taken from the deck.  The computer’s cards are only displayed only once the player has made the choice to keep his cards (to avoid cheating).
o Once both players have their hands ready, their hands are compared and the one with the highest total value of points is announced as the winner.

