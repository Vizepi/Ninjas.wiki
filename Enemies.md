# Gameplay
## Spawning
- The enemies spawns on a random point choosed from spawn points placed in the level.
- The spawn time is proportional to the elapsed time. There is **5 seconds** between each spawn at 0 seconds of gameplay. There is **2 seconds** between each spawn at **3 minutes** of gameplay. In between, the time between spawns is **lineary** lerped.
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
- The _President_ has a special treatment: They appears after **60 seconds** of gameplay and is not limited by the maximum number of enemies in the level. There cannot be more than 1 president in the level at the same time. After being killed, the president respawn after **30 seconds**. The spawn points for the president are differents from the ones for the other enemies and are placed in dangerous areas.
## Pattern / Detection