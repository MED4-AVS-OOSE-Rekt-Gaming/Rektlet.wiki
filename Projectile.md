Projectile extends [GameObject](https://github.com/MED4-AVS-OOSE-Rekt-Gaming/Rektlet/wiki/Game-Object)

The projectile is a GameObject instantiated by the player's 'Shoot' method. A projectile contains one Animation, a flyingDirection string to determine which way it goes, a float 'projectileSpeed' to determine how fast it goes, and a shape 'rect' to enable collisions. 

The projectile will use the 'Fly' method, to continously fly one direction, and will be removed by the Game Manager once it collides or goes off-screen.