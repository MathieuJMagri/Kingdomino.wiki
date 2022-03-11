1) 
For each kingdom:

currentWidth <= maxWidth and
currentHeight <= maxHeight

Description of Constraint #1:
The current width cannot exceed the max width; and the height cannot exceed the max height.

2) 

For each game:

∀p1,p2 in Player it is true that (p1<>p2) implies (p1.profile <> p2.profile)

Description of Constraint #2:
Two different players cannot have the same profile.

3) 

For each draft:

∀ k1,k2 in King, it is true that (k1<>k2) implies that (k1.dominoSelected <> k2.dominoSelected)

Description of Constraint #3: 
Two different kings cannot select the same domino.

4)
For each Deck:

∀ d1, d2 in Domino it is true that (d1<>d2) implies (d1.number<>d2.number)
	
Description of Constraint #4:
two dominos cannot have the same number.

5)
For each CastleTile:

xPosition = 0 and 
yPosition = 0

Description of Constraint #5:
The castle tiles have to be the reference tile therefore their x and y positions are 0.

6)
For each Kingdom:

∀ dt1, dt2 in DominoTile, it is true that (dt1<>dt2) implies that (dt1.xPosition<>dt2.xPosition) and (dt1.yPosition<>dt2.yPosition).

Description of Constraint #6:
Two different domino tiles cannot have the same x and y position.

7)
For each Deck: 

(Game.numPlayers = 2) implies that (inGameDominos = Domino[24) and
(Game.numPlayers = 3) implies that (inGameDominos = Domino[36]) and
(Game.numPlayers = 4) implies that (inGameDominos = Domino[48]).

Description of Constraints #7:
In two player mode, there are 24 dominos in the deck.
In three player mode, there are 36 dominos in the deck.
In four player mode, there are 48 dominos in the deck.

8) 
For each Domino:

∃ a dt in dominoTile such that (dt.isReference == true).

Description of Constraints #8:
There is always a dominoTile on each domino that serves as the reference and stays immobile when the domino is to be rotated.

9)
For each Domino in each Kingdom :

∃ dt1 and dt2 in dominoTile and region r1 and r2 in region such that (dt1.landscape == r1.landscape) or
(dt2.landscape == r2.landscape)

Description of Constraints #9:
A dominoTile of the Domino selected can only be attached to another region with a matching landscape.

10)
For each region:

∃ r1 and r2 such that r1.isConnected(r2)==true ∪ r1.isConnected(castleTile)==true

Description of Constraints #10:
A region has to be connected to another region or to the castle.
