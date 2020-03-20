# Gameplay
## Spawning
- The enemies spawns on a random point choosed from spawn points placed in the level.
- <div align="justify">The spawn time is proportional to the elapsed time. There is <b>5 seconds</b> between each spawn at 0 seconds of gameplay. There is <b>2 seconds</b> between each spawn at <b>3 minutes</b> of gameplay. In between, the time between spawns is <b>linearly</b> lerped.</div>
- The chosen spawn point is between <b>1</b> to <b>2</b> times the range III from the player.
- The enemy that spawn is chosen in function of the elapsed time from the game start:

| Elapsed time | Henchman | Katana | Tracker |
|--------------|----------|--------|---------|
| 0 seconds    | 100%     | 0%     | 0%      |
| 30 seconds   | 90%      | 10%    | 0%      |
| 60 seconds   | 80%      | 20%    | 0%      |
| 90 seconds   | 70%      | 30%    | 0%      |
| 120 seconds  | 60%      | 30%    | 10%     |
| 150 seconds  | 45%      | 35%    | 20%     |
| 180 seconds  | 30%      | 40%    | 30%     |

_All values from the table should be modified_
- <div align="justify">The maximum number of enemies on the level at 0 seconds of gameplay is <b>10</b>. The maximum number of enemies on the level at <b>3 minutes</b> of gameplay is <b>50</b>. In between, the maximum number of enemies is <b>lineary</b> lerped.</div>
- <div align="justify">The <i>President</i> has a special treatment: They appears after <b>60 seconds</b> of gameplay and is not limited by the maximum number of enemies in the level. There cannot be more than 1 president in the level at the same time. After being killed, the president respawn after <b>30 seconds</b>. The spawn points for the president are differents from the ones for the other enemies and are placed in dangerous areas.</div>

## Pattern / Detection
<p align="justify">Once an enemy is spawned, they follows a given pattern until the player or the lure enters in their sight. The lure attract the enemies while the player is gradually detected. When player enters the enemy's sight, the enemy freezes and starts to fill a detection gauge. The gauge continues to fill while the player is in sight. If the player leaves the sight of the enemy, the detection gauge of the enemy empties at the same speed as it fills. If the gauge reaches 0, the enemy returns to their patrol pattern.</p>
<p align="justify">The gauge fills faster and faster during the game. The gauge is instantly filled if the player is seen in a lit area. In the table below, the timings to fill the gauge are multiplied by <b>50%</b> after <b>3 minutes</b> of gameplay.</p>

<p align="justify">When the enemy's gauge is full, the enemy enters the chasing state and starts chasing the player.</p>

<div align="justify">If the player remains unseen by an enemy for a given period of time (depending on the type of enemy), the enemy stops chasing the player.</div>

## Chasing / Attack
<div align="justify">The enemies with a detection gauge full chase the player to kill them. The enemy moves at their chasing speed in the direction of their last known position of the player. They can jump from a platform to an other, they can fall on a lower platform and they can cross thin platforms to find the player. Once the player is in range of attack, the enemy freezes for a short period of time, then attacks, then freezes again and finally resumes the chasing.</div>

# Types of enemies
## Values
| Name              | Henchman        | Katana          | Tracker     | President   |
|-------------------|-----------------|-----------------|-------------|-------------|
| Patrol speed      | 33%             | 66%             | 25%         | 50%         |
| Chasing speed     | 66%             | 125%            | 100%        | 150%        |
| Give up time      | 3 seconds       | 5 seconds       | 7 seconds   | 3 seconds   |
| Detection range   | 0.5 * Range III | 0.5 * Range III | Range III   | Range III   |
| Detection time    | 1.5 seconds     | 1 second        | 0.7 seconds | 0.5 seconds |
| Pre-attack delay  | 0.5 seconds     | 0.1 seconds     | 0.5 seconds | N/A         |
| Post-attack delay | 0.5 seconds     | 1 second        | 0.5 seconds | N/A         |
| Attack damage     | 0.5 life        | 1 life          | 1 life      | N/A         |
| Attack range      | 4 * Range III   | Range I         | Range II    | N/A         |
| Score             | 100             | 250             | 500         | 1000        |

_All values from the table should be modified_
## Patterns
### Henchman
<p align="justify">Patrols along the platform on wich they starts to patrol (after spawning or stop chasing). Stops for <b>1 second</b> when they reach the end of the platform, then starts to walk in the opposite direction. They attack the player with a gun and need to touch the player two times to kill them.</p>

### Katana
<p align="justify">Follows the same pattern as the Henchman except that they randomly change their direction every <b>3 to 7 seconds</b>. When they are close to a thin platform, they can choose to fall/jump through the platform with <b>50%</b> of chance and no more than once every <b>5 seconds</b>. They obviously attack the player with a katana.</p>

### Tracker
<p align="justify">Guess the position of the player for <b>0.5 seconds</b> every <b>5 seconds</b> and go in this direction. The tracker detects the player even if the player is hidden. THey attack the player with a spear.</p>

### President
<p align="justify">The president is very hard to catch. They do not attack the player but run in the opposite direction at their chasing speed.</p>