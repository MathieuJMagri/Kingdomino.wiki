# The UML diagram
![](https://github.com/Donkeyh/temp_image0/blob/master/85196775_117589773018356_792696116385677312_n.png)
# Classes and their interactions
## Kingdomino
The main class of the game, represents the internal system of the game. It directly contains two classe: Game and Profile.
## Game
The class that represents each round of the game, most of the operations will be conducted here.
This class contains two integer attributes, numPlayers, representing the number of participants per game as well as numbTurns, represented the number of rounds per Kingdomino game. It is contained by the Kingdomino class in a 1 to 1 composition relationship. It contains classes Player, Deck and Draft.
## Player
Contained within the Game class in a 2 to 4 players to 1 game composition relationship, represents the player. It has no attributes. It is linked to the Profile class in a 1 to 1 relationship and contains classes Kingdom and King.
## Profile
Contained within the Kingdomino class, Profile represents the profile and status of the player (associated with Player class in a 1 to 1 relationship). It has one string attribute, username, and 6 integer attributes: wins, gamesPlayed, losses, highscore, totalPoints and ties. Most of these integer attributes will be used to determine the statistics of a given profile.
## Draft 
Contained within Game class in a 1 to 2 drafts per 1 game composition, Draft represents a pile of three or four dominos for players to place their king(s) on. It contains one attribute, slots, which is an array of dominos that will be used to store the dominos from a specific draft. It is also linked to the King class in a 1 draft to 2 to 4 kings relationship.
## Deck
Contained within Game class in a 1 to 1 composition relationship. It is the representation of all dominos. Dominos will be popped from the deck at the beginning of each round and be pushed into the Draft. Deck possesses two attributes: inGameDominos which is an array of dominos, and size which is an integer. The size of the deck will depend on the amount of players participating in a given game. There are three possible sizes: 24, 36 and 48. Deck also contains the Domino class.
## King
Contained within Player class in a 1 player to 1 to 2 composition. Represents the king chosen by the player. It contains two attributes, color, of type Color, and dominoSelected of type Domino. King also has a multiplicity link 2 to 4 kings per 1 draft.
## Domino
Contained within the Deck class in a 1 deck per 24 to 48 dominos composition. It represents the dominos. It contains the DominoTile class in a 2 tiles per 1 domino composition. Domino has 4 attributes. Number, which is an integer that represents the number value of a given domino, direction, which is a Direction, that represents the orientation of the domino, and two booleans, isSelected and isRevealed. isSelected returns true if a domino has been chosen by a player and isRevealed returns true if a domino has been flipped, thus revealing each tiles landscape.
## DominoTile
Contained within the Domino class in a 2 tilesOnDomino per 1 domino composition. The smallest indivisible object in the game. It is also linked to the Kingdom class in a 1 kingdom per 0 to 24 tilesInTerritory relationship. It is also connected to the Region class in a 1 region per many tiles link. DominoTile has 3 attributes, landscape, which is of type Landscape and represents the terrain of a given tile, numOfCrowns, which is an integer that represents the number of crowns a player possesses and isReference which is a boolean. isReference is true when one of the two tiles on a domino is used as a pivot to rotate the given domino. An inheritance relationship between DominoTile and the abstract class Tile.
## CastleTile
The tile that the player starts on. It is contained by the Kingdom class in a 1 castle to 1 kingdom relationship. CastleTile possesses no attributes and it is also has an inheritance relationship with the abstract Tile class.
## Abstract Tile Class
The class that generalizes DominoTile and CastleTile class. Contains information about the coordinates in x and y on the board for each tile-like object. Both coordinates, xPosition and yPosition are integers.
## Region
Contained within Kingdom Class in a many regions to 1 Kingdom composition. Represents the area formed by domino tiles with the same colour. It is also linked to DominoTile in a 0 to 24 tilesInTerritory per 1 region. Region has three attributes: landscape, which is of type Landscape and represents the type of terrain of a certain region, size which is an integer that represents the size of the region in domino tiles, and numCrowns which is an integer that represents the amount of crowns on a given region. numCrowns will be used to count each player's point total.
## Kingdom 
Contained within Player Class in a 1 personalKingdom to 1 player composition. Represents the player's kingdom during the game. Kingdom also contains the class Region in a many regions to 1 kingdom composition and the class CastleTile in a 1 kingdom to 1 castleTile composition. Kingdom is also linked to the DominoTile class in a 1 kingdom per 24 to 48 tilesInTerritory. Kingdom also has five integer attributes: totalScore, which represents a user's point total at the end of a game, currentWidth and currentHeight, which both represent the dimensions of a given kingdom, and maxHeight and maxWidth, which both represent a kingdom's maximum dimensions.
# What happens in a typical game round: 
**Game** class initializes number of players (numPlayers) and uses numTurns to monitor which round is the current round. It then creates **Player** objects according to numPlayers. **Deck** is initialized and pre-filled with 48 domino objects that represent the 48 cards. 

Player choose their King's colour and the **King** objects will be assigned to different player objects accordingly.

When it's a player's turn to place the domino onto his/her **Kingdom**, it will be connected to the **CastleTile** Object which coordinated will be set to (0,0). As the game move on, the system (**Game** object checks if the player's Kingdom's dimensions have exceeded the 5*5 limit, if so, it will stop the illegal placement of a Domino.)

When Dominos are being placed down, **Region** objects will be created for **Domino**s of the same landscape. 

At the end of a game, All **Region**s objects will have their scores calculated by **Game** and the total score is added to the player's **Profile**.
  
