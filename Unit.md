Unit extends [GameObject](https://github.com/MED4-AVS-OOSE-Rekt-Gaming/Rektlet/wiki/Game-Object)

The Unit is a definition for every GameObject that can move.
Units contain a sprite for every one of the eight movement directions, a boolean 'isDead', a float 'speed', and a shape 'rect' for calculating collisions.

A Unit can use the 'Move' method to change position.

Objects that extends 'Unit' are:
- [Grunt](https://github.com/MED4-AVS-OOSE-Rekt-Gaming/Rektlet/wiki/Enemies)
- [Ghost](https://github.com/MED4-AVS-OOSE-Rekt-Gaming/Rektlet/wiki/Enemies)
 