## Level Editor
http://www.mapeditor.org/

Keyboard Shortcuts:

https://github.com/bjorn/tiled/wiki/Keyboard-Shortcuts

## New Level Settings
* Orientation: Orthogonal
* Tile layer format: XML
* Tile render order: Left Up
* Tile size: 16 px * 16 px
* Map size: One screen height is 15 tiles and width is 25 tiles. Maximum width something like 200 tiles and maximum height 60 tiles.

![](http://i.imgur.com/RiWFac4.png)

## Level Properties

### Layers

* **ForegroundLayer**: for things that are drawn in front of the players, like fences etc.
* **GameLayer**: the layer where the action happens, ground etc.
* **BackgroundLayer**: for the visible trees, houses, etc.
* **SilhouetteLayer**: for the black silhouettes.
* **Triggers**: object layer for all the triggers, codeobjects, and instructions.

### Custom Map Properties

* **exitLeft**: give the filename of the level where the player will go when he exits the left side of the screen.
* **spawnLeft**: give the name of the object in the level where the player will spawn when he exits the left side of the screen.
* **exitRight**: give the filename of the level where the player will go when he exits the right side of the screen.
* **spawnRight**: give the name of the object in the level where the player will spawn when he exits the right side of the screen.
* **drainRate**: Value of ticks in seconds when sanity is drained.

### Flags (objects)

* **playerSpawnLeft**: determines the position on the left side of the map, where the player can spawn in. X and Y positions in the properties specify the tile where the player character's feet will be in.
* **playerSpawnRight**: determines the position on the right side of the map, where the player can spawn in. X and Y positions in the properties specify the tile where the player character's feet will be in.

#### Doors
Name: **door_01**: determines a point of a door in the level. The size should be a little bigger than the door itself (e.g. 34 x 42).
* **type**: set to 'door'.

* **Custom properties:**
* **changeLevel**: determines the level where the player will spawn when they exit in this door.
* **spawn**: determines the point in the target level where the player will spawn.

#### Signs
Name: **sign_01**: determines a point of a sign in the level. The size should be a little bigger than the door itself (e.g. 24 x 40).
* **type**: set to 'sign'.

* **Custom properties:**
* **text**: type in the text the player will when at the sign.

#### Enemy Spawns

Example name: "enemy_spawn_01".

* **type**: set to 'enemySpawn'.

* **Custom properties:**
* **amount**: amount of enemies spawning at this location. Normally 1.
* **enemyType**: name of the type of the enemy, e.g. "skeleton".


#### NPC Spawns

Interactions with this NPC are based on its name. Example name: "lumbroffMerchant_01".
* **type**: set to 'npcSpawn'.

* **Custom properties:**
* **npcType**: "commoner", "merchant", or "monk".
* **script**: the script used for dialogue.

#### Items

* **type**: set to 'item'.

* **Custom properties:**
* **itemType**: "gold", etc.
* **value**: value of the item.
