All protocol message begin with an 8-bit type, followed by 0 or more bytes of further information. The amount of bytes to be read can be determined by the type, and in some cases a message length field further into the message. Messages are listed below by type.

## Types

| Type                  |  [MESSAGE](https://github.com/The24Kings/LurkProtocol/wiki/Types-of-Messages/#message)  |  CHANGEROOM  |  FIGHT  |  PVPFIGHT  |  LOOT  |  START  |  ERROR  |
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
