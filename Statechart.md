# The Statechart
![](https://github.com/McGill-ECSE223-Winter2020/ecse223-group-project-03/blob/Images/StateChart.jpg)
# Description of extra methods for triggers, guards and actions
## setGameStatus
Takes in a string and does not return a value. It is used as a setter to initialize the game in the correct state for further proceedings.
# Guards
## isCurrentPlayerTheLastInTurn
Checks if the active player selecting a domino is the last player in the round.Returns true if the player is indeed the last one in the turn.
## isCurrentTurnTheLastInGame
Checks if the current round is also the last round in the game. Returns true if the turn is indeed the last one in the game.
## isSelectionValid
Verifies if the player has chosen and selected a domino and that the selection is valid and does not breach any rules within the game. Returns true if the conditions are met.
## isDominoCorrectlyPreplaced
Checks if the current status of the domino is CorrectlyPreplaced. Returns true if so.
## isImpossibleToPlace
Checks if the current status of the domino is anything but CorrectlyPreplaced. Returns true if the status is not CorrectlyPreplaced.
# Actions
## shuffleDominos
Makes sure that the dominos are randomly placed in the current game's pile. Returns nothing.
## setNextDraft
Gets a new draft from the current game's domino pile and makes sure the draft starts face down. Returns nothing.
## orderNextDraft
This method takes the next draft in the current game and sorts it by smallest to biggest value in terms of domino IDs. Also sets the draft status to sorted. Returns nothing.
## revealNextDraft
Reveals the next draft and sets the draft status to FaceUp. Returns nothing.
## generateInitialPlayerOrder
Generates the order in which the players will be making their selections at the beginning of the game. Returns nothing.
## nextPlayer
Gets the next player in the current game. Returns nothing.
## generatePlayerOrder
Generates the order in which the players will be making their selections during the current game. Returns nothing.
## placeDomino
Places a player's domino in the same player's kingdom. Updates the domino's status as PlacedInKingdom and returns no values.
## discardDomino
Checks if the player's domino can be placed in that same player's kingdom. If not, the domino is deemed discardable and is discarded. Returns nothing.
## calculatingScores
Calculates the players' scores at the end of the game and ranks them from first to last while considering tiebreaks. Returns no values.
## updateScore
Refreshes and updates players' scores during a game. Returns nothing.