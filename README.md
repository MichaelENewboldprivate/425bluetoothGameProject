# 425bluetoothGameProject

A turn-based strategy game that is using 2d graphics, probably at most a 5x5 grid (I would like to go larger, but the screen size of an M5Core2 is the limiting factor. 
The size of the map might be able to be increased if we use AI tools to help develop scrolling capabilities. 

Stratego-like combat, where each sprite has a hidden number that only their player knows, and they can attack, and whoever has the highest number wins. 
Since we have machine computing powers, we can make each piece, or rather probably just a selection of pieces, have unique movement like knights in Chess.
Also, the key will be to keep the flag safe, like in Stratego, loss of one's flag would result in a loss for that player.

If scrolling can be developed, it will probably be increased to a 6x6 or 8x8. Traditionally stratego is on a rectangular board that has a large frontage,
however the screens offered by hardware might not be in conjunction with this traditional design. Which will force a smaller engagement zone, but with the
enhanced movement tech, could create some interesting strategies. 

All art will need to be taken from the internet or AI-generated. As I can not make my own art for the life of me. 

A game would go like this:
Players both pick a preset for deployment (Possibly not need to do this but going to leave this in for now incase we increase the size, 
if size is not increased this will instead be done by hand {Hopefully simultaneously to speed up for both players.})

Turn 1 start
Player 1 (P1) will move a piece
Player 2 (P2) will move a piece
Turn 1 ends
Turn 2 start
P1 attacks a piece (Their(P1) 7 versus a P2 8): They loses their 7 
P2 attacks a piece (Their(P2) 8 versus a P1 6): P1 loses their 6
Turn 2 ends
Turn 3 start
P1 attacks a piece (Their(p1) 9 versus a P2 8): P2 loses their 8
P2 will move a piece
Turn 3 end
....
Game continues until someone loses their flag.
