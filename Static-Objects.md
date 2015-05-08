StaticObject extends [GameObject](https://github.com/MED4-AVS-OOSE-Rekt-Gaming/Rektlet/wiki/Game-Object)

Static Objects are Game Objects that do not move. There are four different static objects, that have different functionality within the game.

The Wall:
This static object will block the player, and any projectile from passing through. If a player collides with the wall, the "playerCollisionTest" method will prevent him from moving any further. If a projectile collides with a wall, it will be flagged for destruction on next update.

The Rock:
This static object will block the player from passing through. Unlike the Wall, the Rock will not have any collisions with projectiles, projectiles can therefore pass freely through.

The GhostSpawner:
This static object will create Ghost Units at an interval. This static object has health, and can be destroyed and removed from the game.

The Door:
This static object will allow the player to progress to the next level. Like the GhostSpawner, this object has health. When the door is destroyed, it is not removed from the gate, it will rather open, and cause a certain collision with the player, that will progress the game to the next level.