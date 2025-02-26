All protocol message begin with an 8-bit type, followed by 0 or more bytes of further information. The amount of bytes to be read can be determined by the type, and in some cases a message length field further into the message. Messages are listed below by type.

## Types

| Type                  |  [MESSAGE](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#message)  |  [CHANGEROOM](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#changeroom)  |  [FIGHT](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#fight)  |  [PVPFIGHT](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#pvpfight)  |  [LOOT](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#loot)  |  [START](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#start)  |  [ERROR](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#error)  |
|:----------------------|:---------:|:------------:|:-------:|:----------:|:------:|:-------:|:-------:|
| Total Length (Bytes)  |    68+    |       3      |    1    |     33     |   33   |    1    |    5+   |

| Type                  |  [ACCEPT](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#accept)  |  [ROOM](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#room)  |  [CHARACTER](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#character)  |  [GAME](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#game)  |  [LEAVE](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#leave)  |  [CONNECTION](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#connection)  |  [VERSION](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#version)  |
|:----------------------|:--------:|:------:|:-----------:|:------:|:-------:|:------------:|:---------:|
| Total Length (Bytes)  |     2    |   38+  |     49+     |   8+   |    1    |      38+     |     6+    |

> The Lurk Protocol currently handles 14 types of messages as of version 2.3

---

### MESSAGE
Sent by the client to message other players. 

Can also be used by the server to send "presentable" information to the client (information that can be displayed to the user with no further processing). Clients should expect to receive this type of message at any time, and servers should expect to relay messages for clients at any time.
 
> If using this to send game information, the server should mark the message as narration.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 1                            |
| Message Len                          | 1-2   | 16 bits unsigned             |
| Recipient Name                       | 3-34  | 32 bytes total               |
| Sender Name                          | 35-64 | 30 bytes total               |
| End of sender name/ Narration marker | 65-66 |                              |
| Message                              | 67+   | Length was specified earlier |

#### Narration marking
For messages which are related to game narration, as opposed to from one player to another, the last two bytes of the sender name should be 0, then 1 (bytes 65 and 66). This does disallow narrator names longer than 30 characters. When relaying a message from one player to another, server authors should be careful to set byte 66 to 0 unless it is the last character of the player name. The recipient name is either 32 characters or null-terminated in the normal manner.

---

### CHANGEROOM
Sent by the client only, to change rooms. 

If the server changes the room a client is in, it should send an updated room, character, and connection message(s) to explain the new location. If not, for example because the client is not ready to start or specified an inappropriate choice, and error should be sent.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 2                            |
| Room Number                          | 1-2   |                              |

> The server will send an error if an inappropriate choice is made.

#### Sequence for room entry
The server must accomplish a number of tasks when a player enters a room. 

1. The player should receive a ROOM, an updated CHARACTER for the player who just entered the room, 0-n CHARACTER messages describing other players or monsters in the room, and 0-n CONNECTION messages advertising connections from the current room. 
2. It should also send a CHARACTER message to every other player in the room announcing the new entry into the room. 
3. The server should send the ROOM message to the player first, followed by the new CHARACTER message showing the updated room, and then CONNECTION and CHARACTER in any order.

---

### FIGHT
Initiate a fight against monsters. 

This will start a fight in the current room against the monsters which are presently in the room. Players with the join battle flag set, who are in the same room, will automatically join in the fight. The server will allocate damage and rewards after the battle, and inform clients appropriately. Clients should expect a slew of messages after starting a fight, especially in a crowded room. This message is sent by the client. If a fight should ensue in the room the player is in, the server should notify the client, but not by use of this message. Instead, the players not initiating the fight should receive an updated CHARACTER message for each entity in the room. If the server wishes to send additional narrative text, this can be sent as a MESSAGE. 

> Note that this is not the only way a fight against monsters can be initiated. The server can initiate a fight at any time.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 3                            |

---

### PVPFIGHT
Initiate a fight against another player. 

The server will determine the results of the fight, and allocate damage and rewards appropriately. The server may include players with join battle in the fight, on either side. Monsters may or may not be involved in the fight as well. This message is sent by the client. If the server does not support PVP, it should send error 8 to the client.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 4                            |
| Player Name                          | 1-32  | 32 bytes total               |

---

### LOOT

Loot gold from a dead player or monster. 

The server may automatically gift gold from dead monsters to the players who have killed them, or wait for a LOOT message. The server is responsible for communicating the results of the LOOT to the player, by sending an updated CHARACTER message. This message is sent by the client.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 5                            |
| Player Name                          | 1-32  | 32 bytes total               |

---

### START
Start playing the game.

A client will send a CHARACTER message to the server to explain character stats, which the server may either accept or deny (by use of an ERROR message). 

If the stats are accepted, the server will not enter the player into the game world until it has received START. This is sent by the client. 

Generally, the server will reply with a ROOM, a CHARACTER message showing the updated room, and a CHARACTER message for each player in the initial room of the game.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 6                            |

---

### ERROR
Notify the client of an error. 

This is used to indicate stat violations, inappropriate room connections, attempts to loot nonexistent or living players, attempts to attack players or monsters in different rooms, etc.

| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 7                            |
| [Error Code](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#error-codes)                           | 1     |                              |
| Message Len                          | 2-3   |                              |
| Message                              | 4+    |                              |

#### ERROR Codes

| Code | Description                                                                                                        |
|------|--------------------------------------------------------------------------------------------------------------------|
| 0    | Other (not covered by any below error code)                                                                        |
| 1    | Bad room. Attempt to change to an inappropriate room                                                               |
| 2    | Player Exists. Attempt to create a player that already exists.                                                     |
| 3    | Bad Monster. Attempt to loot a nonexistent or not present monster.                                                 |
| 4    | Stat error. Caused by setting inappropriate player stats.                                                          |
| 5    | Not Ready. Caused by attempting an action too early, for example changing rooms before sending START or CHARACTER. |
| 6    | No target. Sent in response to attempts to loot nonexistent players, fight players in different rooms, etc.        |
| 7    | No fight. Sent if the requested fight cannot happen for other reasons (i.e. no live monsters in room)              |
| 8    | No player vs. player combat on the server. Servers do not have to support player-vs-player combat.                 |

---

### ACCEPT
Sent by the server to acknowledge a non-error-causing action which has no other direct result. 

This is not needed for actions which cause other results, such as changing rooms or beginning a fight. It should be sent in response to clients sending messages, setting character stats, etc.

| Meaning         | Byte  | Description                  |
|-----------------|-------|------------------------------|
| Type            | 0     | 8                            |
| Accepted Action | 1     | Type of the accepted Action  |

---

### ROOM
Sent by the server to describe the room that the player is in. 

This should be an expected response to CHANGEROOM or START. Can be re-sent at any time, for example if the player is teleported or falls through a floor. Outgoing connections will be specified with a series of CONNECTION messages. Monsters and players in the room should be listed using a series of CHARACTER messages.

| Meaning         | Byte  | Description                                      |
|-----------------|-------|--------------------------------------------------|
| Type            | 0     | 9                                                |
| Room Number     | 1-2   | This is the same room number used for CHANGEROOM |
| Room Name       | 3-34  | 32 bytes in length                               |
| Description Len | 35-36 |                                                  |
| Description     | 37+   | This can be shown to the player.                 |

---

### CHARACTER
Sent by both the client and the server. 

The server will send this message to show the client changes to their player's status, such as in health or gold. The server will also use this message to show other players or monsters in the room the player is in or elsewhere. The client should expect to receive character messages at any time, which may be updates to the player or others. 

If the player is in a room with another player, and the other player leaves, a CHARACTER message should be sent to indicate this. In many cases, the appropriate room for the outgoing player is the room they have gone to. If the player goes to an unknown room, the room number may be set to a room that the player will not encounter (does not have to be part of the map). 
> This could be accompanied by a narrative message (for example, "Glorfindel vanishes into a puff of smoke"), but this is not required.

The client will use this message to set the name, description, attack, defense, regen, and flags when the character is created. It can also be used to reprise an abandoned or deceased character.

| Meaning             | Byte  | Description                      |
|---------------------|-------|----------------------------------|
| Type                | 0     | 10                               |
| Player Name         | 1-32  |                                  |
| [Flags](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#flags)               | 33    | 32 bytes in length               |
| Attack              | 34-35 |                                  |
| Defense             | 36-37 | This can be shown to the player. |
| Regen               | 38-39 |                                  |
| Health              | 40-41 | Signed bits                      |
| Gold                | 42-43 |                                  |
| Current Room Number | 44-45 | May be unknown to the player     |
| Description Len     | 46-47 |                                  |
| Description         | 48+   |                                  |

#### Flags
| Bit  |   0   |      1      |    2    |    3    |   4   |      5     |      6     |      7     |
|------|:-----:|:-----------:|:-------:|:-------:|:-----:|:----------:|:----------:|:----------:|
| Name | Alive | Join Battle | Monster | Started | Ready | <Reserved> | <Reserved> | <Reserved> |

> Starting from the highest bit, Alive, Join Battle, Monster, Started, Ready. The lowest three are reserved for future use.