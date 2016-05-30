## Art Style, in One Phrase

> Fantasy pixel art that looks like Egyptian wall paintings

## Visual Elements

This game is 2D and will be rendered in top-down view. Visual elements can be 2.5D (i.e. they can incorporate perspective/pretend to be 3D even if they are actually 2D as far as the game is concerned). There are two general classes of objects which will be rendered on the screen: Entities and Tiles.

### Tiles

Tiles are arranged in a space-filling array called a Level, with each position (i, j) holding a Tile enum (TREE, SAND, etc.). Thus, Tiles will be used to draw the game's background as well as to differentiate pathable and non-pathable terrain.

Tile textures have pixel dimensions 32x32. Gradient Tiles like sand should fit together continuously (like in Minecraft). Here is a preliminary list of basic Tiles. Other Tiles welcome at artists' discretion!

* Sand (Multiple varieties)
* Wall (Multiply varieties)
* Palm Tree
* Water
* Abyss
* Rock
* Grass
* Column

Tiles should be customized for every area of the game slightly, but should overall be of a similar theme. Check the floor design page for that information.

### Entities

Entities are dynamic objects in the game world. Each Entity has a position in the world, as well as a radius. Thus, Entities can be easily moved around, and collisions between them can be detected. Although all Entities have circular colliders, their visual sprites can take any shape. One entity should have multiple sprites which can be alternated to create the appearance of walking, attacking, etc.

All units (the player, enemy mummies, etc.) will be represented as entities. In addition, projectiles which units fire are also entities. Finally, static scenery that doesn't quite fit into the grid (e.g. a large pyramid image) can be drawn as an entity.

Examples of entities needed:
* Player
* Enemies
* Pots
* Projectiles
* Fire
* Spikes
* Background images
