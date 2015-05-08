The GameManager is the main class used to calculate and keep track of gameplay during a playsession. The main methods of GameManager is

**inputHandling**
Detecting the input given by the player, and acting accordingly.
Uses the method 'playerCollisionTest' to determine whether a movement input is allowed, or if it would cause the player to collide.

**collisionManagement**
Calculating if the player or an enemy has collided with something. In the case of a player colliding with an enemy, it subtracts health from the player (Or in the case of a grunt, kills the player immediately).

**projectileHandling**
Manages projectile movement, and causes projectiles to collide with enemies and walls. If a projectile collides with anything, it will be flagged for removal. If it collides with an enemy, the enemy will lose health.
This also ensures that a projectile will be removed if it goes off-screen.

**deathHandling**
This method will remove any enemy that has reached 0 health, and thereby the has the 'isDead' boolean set to true. It will give points for each enemy removed. Furthermore, deathHandling will check if the player is dead, and if this is the case, it will change the game state to 1.

**enemyActions**
This cycles through every enemy, and prompts them to use their 'AI' method to calculate their next action.

**drawBackground/StaticObjects/Player/Enemies/Projectiles/GUI**
These six methods, placed in render, will draw the gameplay on the screen.


Classes extending 'GameManager'
 