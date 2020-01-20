# Gameplay
## Life
- Player loses a life when they are touched by Katana or a Tracker.
- Player loses half of a life when they are touched by a henchman.
- When player loses a life, they randomly respawn on one of the **4** spawn points.
- <div align="justify">Player has 2 lifes. They spawn at the beginning and respawn when killed the first time. The second time, the game is over.</div>
## Movements
- The player moves on the ground at a speed of **100%**.
- The player does not slide on the floor.
- The player has an air control of **50%** of the speed.
- The player can climb ladders up and down at a speed of **50%**.
- The player can jump at a height of **20** and double jump at an additional height of **10**.
- <pdiv align="justify">When touching wall during fall, the player hangs on the wall and stops moving. They start moving again when a direction key is pressed or if the jump key is pressed.</div>
- <div align="justify">The player cannot go through platforms, except if the platform is _thin_. In this case, the player can jump and fall through the platform.</div>
## Actions
The player always has the following abilities:
- Kill enemies in melee from behind
- Hide in camouflage areas
- Enter secret passages

<div align="justify">The player also has 2 _Jutsus_ that they can equip from a selection of 6 different Jutsus. Each Jutsu is usable at will but limited by a per-Jutsu cooldown.</div>
<div align="justify">Every action cooldowns starts after the end of the effect of the action.</div>

# Controls
## Displacements
- Left and right arrow keys: Run and air control (left and right) / Hang from a wall if in the opposite direction
- Up arrow key: Climb up a ladder
- Down arrow key: Climb down a ladder / Fall through a thin platform
- Space key: Jump when grounded / Double jump ( when in air )
## Actions
- A key: Assassination that kills an enemy in **0.5 seconds** if in the back and at range I.
- Z key: Jutsu 1, selected at the beginning of the game.
- E key: Jutsu 2, selected at the beginning of the game.
- S key: Hide in **0.1 seconds** the player if there is a hideout at range I and they are not detected.
- R key: Enter secret passage if there is one at range I. Player disappear through secret passage and appears at the other side **1 second** later.
# Jutsus
Jutsus are associated with colors
## Stop time - Purple
**20 seconds** cooldown  
<div align="justify">Stops the time for <b>0.5 seconds</b>. During this time, the enemies stops moving, thinking and spawning. The player is not affected and can move and act freely. The actions that affect the enemies are delayed to the end of the stop time.</div>

## Ghost - Blue
**10 seconds** cooldown  
<div align="justify">Instantly hides the palyer, who disappears from the sight of enemies. Player cannot be detected during the time of the effect. The effect last <b>3 seconds</b> or when the player does an other action.</div>

## Lure - Green
**10 seconds** cooldown  
<div align="justify">The player throws a smoke bomb at a range of III and a speed of <b>200%</b>. All the enemies that are not chasing the player runs as close as possible to the position of the lure at chasing speed. The enemies go back to their patrol pattern from their new position.</div>

## Dash - Yellow
**3 seconds** cooldown  
<div align="justify">Instantly teleports the player at range II in facing direction, without colliding into enemies and projectiles. Collides against walls.</div>

## Riposte - Orange
**5 seconds** cooldown  
<div align="justify">The player becomes invulnerable for <b>0.5 seconds</b>. During this time, every attack that touches the them is sent back to the attacker. The attacker is killed and player earns twice the number of score points.</div>

## Shuriken - Red
**5 seconds** cooldown  
<div align="justify">Player throws a shuriken at a <b>400%</b> speed and at range III in their facing direction. The shuriken stops on the first wall or enemy touched. The enemy is killed if the shuriken touches their back.</div>