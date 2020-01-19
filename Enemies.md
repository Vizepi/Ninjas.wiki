# Gameplay
## Spawning
- The enemies spawns on a random point choosed from spawn points placed in the level.
- <p align="justify">The spawn time is proportional to the elapsed time. There is **5 seconds** between each spawn at 0 seconds of gameplay. There is **2 seconds** between each spawn at **3 minutes** of gameplay. In between, the time between spawns is **lineary** lerped.</p>
- The chosen spawn point is between **1** to **2** times the range III from the player.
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
- The maximum number of enemies on the level at 0 seconds of gameplay is **10**. The maximum number of enemies on the level at **3 minutes** of gameplay is **50**. In between, the maximum number of enemies is **lineary** lerped.
- <p align="justify">The _President_ has a special treatment: They appears after **60 seconds** of gameplay and is not limited by the maximum number of enemies in the level. There cannot be more than 1 president in the level at the same time. After being killed, the president respawn after **30 seconds**. The spawn points for the president are differents from the ones for the other enemies and are placed in dangerous areas.</p>
## Pattern / Detection
<p align="justify">Once an enemy is spawned, they follows a given pattern until the player or the lure enters in their sight. The lure attract the enemies while the player is gradually detected. When player enters the enemy's sight, the enemy freezes and starts to fill a detection gauge. The gauge continues to fill while the player is in sight. If the player leaves the sight of the enemy, the detection gauge of the enemy empties at the same speed as it fills. If the gauge reaches 0, the enemy returns to their patrol pattern.</p>
<p align="justify">The gauge fills faster and faster during the game. The gauge is instantly filled if the player is seen in a lit area. In the table below, the timings to fill the gauge are multiplied by **50%** after **3 minutes** of gameplay.</p>
<p align="justify">When the enemy's gauge is full, the enemy enters the chasing state and starts chasing the player.</p>
<p align="justify">If the player remains unseen by an enemy for a given period of time (depending on the type of enemy), the enemy stops chasing the player.</p>
## Chasing / Attack
<p align="justify">The enemies with a detection gauge full chase the player to kill them. The enemy moves at their chasing speed in the direction of their last known position of the player. They can jump from a platform to an other, they can fall on a lower platform and they can cross thin platforms to find the player. Once the player is in range of attack, the enemy freezes for a short period of time, then attacks, then freezes again and finally resumes the chasing.</p>