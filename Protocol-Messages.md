## Message Format
All protocol message begin with an 8-bit type, followed by 0 or more bytes of further information. 

> The amount of bytes to be read can be determined by the type, and in some cases a message length field further into the message. Messages are listed below by type. 

## Notes
- Variable-length text fields are sent without a null terminator. This doesn't include fixed-length text fields like room and player names. Fixed-length text fields must be null-terminated unless they are exactly the maximum size.
- All numbers are sent little-endian. This makes things easy for x86 users at the expense of being unusual.
- Except as noted (health), all integer fields are unsigned.