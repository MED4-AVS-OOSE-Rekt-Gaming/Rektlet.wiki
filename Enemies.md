Grunt, Ghost extends [Unit](https://github.com/MED4-AVS-OOSE-Rekt-Gaming/Rektlet/wiki/Unit)

The enemies are Units which will hurt the player if they collide with him. Enemies will lose health if they get hit by a projectile, if an enemy reaches 0 health, they will die, and be removed from the game by the GameManager.
The current enemies are:

The Ghost:
This enemy can be spawned directly into the gameworld, or created by a ghostSpawner. The ghost has an AI that will tell it to go directly for the player, depending on where the player is in relation to it. The ghost will not collide with walls, but will die when colliding with the player. 

The Grunt: 
This enemy is spawned directly into the gameworld. The grunt has an AI that will tell it to patrol between two points, completely ignoring the player. The grunt will not die when colliding with the player, but will kill the player instantly if they touch it.