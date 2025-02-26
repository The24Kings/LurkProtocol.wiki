Here is an example of how the logic of fights should work on your server.

> Note: The server is in charge of the outcome of fights, and thus as the developer you have full control over this logic.

## Players 
|             | Player 1                  | Player 2                     |
|-------------|---------------------------|------------------------------|
| Name        | Trudy                     | Glog                         |
| [Flags](https://github.com/The24Kings/LurkProtocol/wiki/Messages:-Types#flags)       | 0xD8                      | 0xF8                         |
| Attack      | 60                        | 20                           |
| Defense     | 30                        | 30                           |
| Regen       | 10                        | 100                          |
| Health      | 100                       | 100                          |
| Gold        | 10                        | 50                           |
| Location    | Broom Closet              | Broom Closet                 |
| Description | Black Hat Security Expert | A slimy and toothy character |

## Calculation
Trudy may or may not be able to defeat this monster, depending on the way the server calculates fight results. 

Suppose for example that in fighting each sustains the attack of the other in damage, minus the defense. In this case, Trudy receives no damage at all (20 attack from Glog, minus Trudy's 30 defense, leaves no damage). Glog receives 30 damage (60 attack from Trudy, minus 30 defense from Glog). However, Glog has a very high regen of 100. If the server allocates 10\% of the regen to health per turn, than Glog will receive a 10 point health increase, and Trudy will receive only 1 point increase. Still, in a few turns, Trudy defeats Glog. If, on the other hand, the server were to allocate 30\% of regen as gained health each turn, neither would defeat the other.

The exact method of calculation is a game design decision made at the server level. Clients should not attempt to calculate damage themselves, but expect to receive a CHARACTER message after each fight their player is involved in.