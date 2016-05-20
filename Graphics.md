There are two general classes of objects which will be rendered on the screen: Entities and Tiles.

### Art Style, in One Phrase

Fantasy Ancient Egyptian Pixel Art

### Tiles

Tiles are arranged in a space-filling array called a Level, with each position (i, j) holding a Tile enum (e.g. TREE, GRASS, etc.). Thus, Tiles will be used to draw the game's background as well as to differentiate pathable and non-pathable terrain.

All Tile textures are to be specified in a file textures.jpg. Each texture has dimensions 32x32. Textures in textures.jpg are ordered by Tile ID. Here is a list of tiles with

* Sand 1 (Ideally, multiple varieties)
* Wall (Ideally, multiply varieties)
* Palm Tree
* Water
* Rock
* Grass

### Entities

Entities are dynamic objects in the game world. Each Entity has a position in the world, as well as a radius. Thus, Entities can be easily moved around, and collisions between them can be detected. Although all Entities have circular colliders, their visual sprites can take any shape. One entity should have multiple sprites which can be alternated to create the appearance of walking, attacking, etc.