All protocol message begin with an 8-bit type, followed by 0 or more bytes of further information. The amount of bytes to be read can be determined by the type, and in some cases a message length field further into the message. Messages are listed below by type.

## Types

| Type                  |  [MESSAGE](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#message)  |  [CHANGEROOM](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#changeroom)  |  FIGHT  |  PVPFIGHT  |  LOOT  |  START  |  ERROR  |
|:----------------------|:---------:|:------------:|:-------:|:----------:|:------:|:-------:|:-------:|
| Total Length (Bytes)  |    68+    |       3      |    1    |     33     |   33   |    1    |    5+   |

| Type                  |  ACCEPT  |  ROOM  |  CHARACTER  |  GAME  |  LEAVE  |  CONNECTION  |  VERSION  |
|:----------------------|:--------:|:------:|:-----------:|:------:|:-------:|:------------:|:---------:|
| Total Length (Bytes)  |     2    |   38+  |     49+     |   8+   |    1    |      38+     |     6+    |

> The Lurk Protocol currently handles 14 types of messages as of version 2.3

---

### MESSAGE
| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 1                            |
| Message Len                          |  1-2  | 16 bits unsigned             |
| Recipient Name                       | 3-34  | 32 bytes total               |
| Sender Name                          | 35-64 | 30 bytes total               |
| End of sender name/ Narration marker | 65-66 |                              |
| Message                              | 67+   | Length was specified earlier |

#### Narration marking
For messages which are related to game narration, as opposed to from one player to another, the last two bytes of the sender name should be 0, then 1 (bytes 65 and 66). This does disallow narrator names longer than 30 characters. When relaying a message from one player to another, server authors should be careful to set byte 66 to 0 unless it is the last character of the player name. The recipient name is either 32 characters or null-terminated in the normal manner.

### CHANGEROOM
| Meaning                              | Byte  | Description                  |
|--------------------------------------|-------|------------------------------|
| Type                                 | 0     | 2                            |
| Room Number                          |  1-2  |                              |


