1. Many aspects of the game are not controlled by the protocol, but by the way the server implements it. 
- The result of a fight is determined by the server. 
- The regen stat is available for the server to use, but its use is not required. 
- Connections between rooms do not have to be bidirectional. 
- Monsters do not have to remain in a single room, but can move around and enter the room the player is in (CHARACTER should be sent in this case). 
- Monsters can attack the player, or ignore the player until attacked themselves. Each server can manage a very different game.

2. Clients must listen for input both from the user and from the server.

3. The user should not be expected to remember everything the server has presented.

4. Entering a room will cause a number of messages, which should include a ROOM message to describe the room the player has entered, and a CHARACTER message for each entity in the room.

5. Initially, the client will connect to the server, and receive a GAME message. Then, the client is expected to send a CHARACTER message describing their own player. The server will send either an ERROR, or a CHARACTER message indicating the accepted player. If the client receives a CHARACTER message for their own player, with the ready flag set, then a START message should begin the game.

6. If the player is in a room with another player or monster, and the other player or monster leaves the room, the server should send a CHARACTER message indicating that the other player or monster has left the room. This behavior was omitted on previous LURK protocol versions, and as such, legacy servers might not send this message, and legacy clients may not expect it..