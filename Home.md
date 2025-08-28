## What is the Lurk Protocol?
The Lurk protocol is intended to support text-based [MMORPG](https://en.wikipedia.org/wiki/Massively_multiplayer_online_role-playing_game)-style games, also known as [MUDs](https://en.wikipedia.org/wiki/Multi-user_dungeon) (Multi-User Dimension). It consists of 14 types of message, some of which are primarily sent by servers and some by clients. 

Behavior and game rules are primarily defined by the server, and clients should expect that their character may be updated with different health, location, and wealth at any time. The server is responsible for all computation related to game rules, results of battles, or collecting gold. The client is responsible for communicating with the server and interacting with the player.

The lurk protocol does not specifically contain support for increasing the experience of players. However, the server can allow players to increase their stats. For example, a server could allow an initial stat total of 150, but then for each 1,000 gold collected, increase the player's stats. 
> This behavior is not required, but would allow gold to take on a role more like XP.

## Example of [GAME](https://github.com/The24Kings/LurkProtocol/wiki/Messages:-Types#game) Message
```
Version 2.3 with 0 bytes of extensions
Game has 100 initial points, 65535 stat limit, description:

 ______    _     _           _____ 
|___  /   | |   | |         / ____|                         
   / / ___| | __| | __ _   | (___   ___ _ ____   _____ _ __ 
  / / / _ \ |/ _` |/ _` |   \___ \ / _ \ '__\ \ / / _ \ '__|
 / /_|  __/ | (_| | (_| |   ____) |  __/ |   \ V /  __/ |   
/_____\___|_|\__,_|\__,_|  |_____/ \___|_|    \_/ \___|_|  

You find yourself standing in front of the gaping maw of a towering tree.
You hear a booming voice from above telling you to enter, but beware for danger lies ahead!

         @@@@@@@@@@@@@@@@@@@@@@@@@@@@
      @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ 
     @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ 
   @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ 
  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@  
  @@@@@@@@@@@@@@  '.@@@@@@@@@@@@@@@@@.--.@@@@@@@@@ 
    @@@@@@@@\   @@  ¯ @@@@@@@@@@@ '¯¯ ___..@@@@@@  
     @@@@@@@@|                 @    .'@@@@@@@@@@   
        @@@@@@\                    /@@@@@@@@  
               \                  / 
               |   .--'|__|'--.   |
               |  /.--'/  \'--.\  |
   __  ___     /      /____\      \     ___
 _(  )(   )_  |     .' .''. '.     |  _(   )__  __      __
(           )_|    |__/    \__|    |_(        )(  )_   (
             /                      \__             )_(¯
_______.---./    .'                    \_.--._ ___________
  --''¯        _/    __                       '--..       
             ''    .'
```