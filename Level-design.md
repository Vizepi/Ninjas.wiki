# Directives
## Circulation
- The player can cross the map horizontaly in **12** seconds.
- <div align="justify">The vertical circulation must be fluid, with a minimum of 1 option of vertical displacement every 4 seconds and a minimum of 2 vertical access between each platforms.</div>
- Levels should be as asymmetrical as possible to avoid déjà-vu in different areas of the level.
- Level is divided in multiple indoor and outdoor areas to vary circulation and situations.
- <div align="justify">Player should be able to go from one high point to another at least one-screen far horizontaly without the need to go back to the floor.</div>
## Areas
The level design should tend to create different areas of intent:
- _Peaceful areas_ around player spawn points. No hard light sources, few enemie spawns and lot of access.
- <pdiv align="justify"><i>Dangerous areas</i> in the heart of buildings. Near the swpan points of half of the relics and near the spawns of the president. There is at least one source of hard light, lot of enemy spawns and few issues.</div>
- <div align="justify"><i>Average areas</i> form most of the level. They are half-way between peaceful and dangerous areas. A few hard light sources, a moderate number of enemy spawns and a balance number of access and issues.</div>
- <div align="justify"><i>Inaccessible areas</i> are hard to reach. They contains few enemies and few access and are in higher part of the level. There is one area for each relic not in dangerous areas. Once reached, it should be possible to fall to multiple lower areas easily.</div>
# Gameplay elements
## Spawns
- The enemies, the president, the ninja and the relics appear at specific spawns.
- Spawn repartition should allow player to always show one or two enemies at the same time.
- The president has **3** special spawns placed in dangerous areas.
- The player has **4** special spawns placed close to the level limits in peaceful areas.
- The relics have **4** special spawns placed in dangerous areas and in inaccessible areas.
## Light
The level is divided in different lit areas:
- _Dark_, which is the default level lighting.
- _Lit_, which are areas exposed to hard lights like lamps.
- _Unlit_, which are areas without light and where the ninja can hide to.
## Displacement
Player can move verticaly thanks to the following options:
- Stairs.
- Conditional platforms.
- Platforms accessible with a double jump or a wall jump.
- Ladders.

<div align="justify">The level contains secret passage like vent that teleport them instantly to an other defined point. Secret passage are always two points linked together and entering one always teleport to the second and vice versa.</divp>

## Score
- <div align="justify">Relics appears in dangerous and inaccessible areas at a regular rate. They spawn randomly at a common rate. Every <b>25-40 seconds</b> a relic appears in a spawn point and the player is informed. The relic disappears after <b>20 seconds</b>. If player is at range I from the relic, it is collected and player earn <b>1000</b> score points.</div>
- Every score points earned by the player is multiplied by a coefficient that increases by the combo done by the player.
- Each enemy killed adds **1** to the coefficient.
- Each collected relic adds **3** the the coefficent.
- <div align="justify">Every time the coefficient is modified, it resets the coefficient timer to <b>5 seconds</b>. The timer decreases with time and when it reaches 0, the coefficient is reset to 1.</div>