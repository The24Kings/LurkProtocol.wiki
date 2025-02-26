## What is the Lurk Protocol?
The Lurk protocol is intended to support text-based [MMORPG](https://en.wikipedia.org/wiki/Massively_multiplayer_online_role-playing_game)-style games, also known as [MUDs](https://en.wikipedia.org/wiki/Multi-user_dungeon) (Multi-User Dimension). It consists of 14 types of message, some of which are primarily sent by servers and some by clients. 

Behavior and game rules are primarily defined by the server, and clients should expect that their character may be updated with different health, location, and wealth at any time. The server is responsible for all computation related to game rules, results of battles, or collecting gold. The client is responsible for communicating with the server and interacting with the player.

The lurk protocol does not specifically contain support for increasing the experience of players. However, the server can allow players to increase their stats. For example, a server could allow an initial stat total of 150, but then for each 1,000 gold collected, increase the player's stats. 
> This behavior is not required, but would allow gold to take on a role more like XP.

## Example of [GAME](https://github.com/The24Kings/LurkProtocol/wiki/Messages:-Types#game) Message
```
Version 2.3 with 0 bytes of extensions
Game has 40 initial points, 500 stat limit, description:
                                       /@
                       __        __   /\/
                      /==\      /  \_/\/
                    /======\    \/\__ \__
                  /==/\  /\==\    /\_|__ \
               /==/    ||    \=\ / / / /_/
             /=/    /\ || /\   \=\/ /
          /===/   /   \||/   \   \===\
        /===/   /_________________ \===\
     /====/   / |                /  \====\
   /====/   /   |  _________    /  \   \===\    THE LEGEND OF
   /==/   /     | /   /  \ / / /  __________\_____      ______       ___
  |===| /       |/   /____/ / /   \   _____ |\   /      \   _ \      \  \
   \==\             /\   / / /     | |  /= \| | |        | | \ \     / _ \
   \===\__    \    /  \ / / /   /  | | /===/  | |        | |  \ \   / / \ \
     \==\ \    \\ /____/   /_\ //  | |_____/| | |        | |   | | / /___\ \
     \===\ \   \\\\\\\/   /////// /|  _____ | | |        | |   | | |  ___  |
       \==\/     \\\\/ / //////   \| |/==/ \| | |        | |   | | | /   \ |
       \==\     _ \\/ / /////    _ | |==/     | |        | |  / /  | |   | |
         \==\  / \ / / ///      /|\| |_____/| | |_____/| | |_/ /   | |   | |
         \==\ /   / / /________/ |/_________|/_________|/_____/   /___\ /___\
           \==\  /               | /==/
           \=\  /________________|/=/         ______
             \==\     _____     /==/         / _____)
            / \===\   \   /   /===/         ( (____  _____  ____ _   _ _____  ____
           / / /\===\  \_/  /===/            \____ \| ___ |/ ___) | | | ___ |/ ___)
          / / /   \====\ /====/              _____) ) ____| |    \ v /| ____| |
         / / /      \===|===/               (______/|_____)_|     \_/ |_____)_|
         |/_/         \===/
                        =

You find yourself standing in front of a towering log entrance somewhere in the Kokiri Forest, a sign close 
by reads "Lost Woods". You can hear the faint tune of an ocarina playing from the hollow entrance. Dark shadows 
engulf the inside of the log preventing you from seeing any farther inside.
```