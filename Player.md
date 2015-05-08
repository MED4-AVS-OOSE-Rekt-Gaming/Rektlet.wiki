## The Player class

This class extends Unit as is an entity that the user can control through the inputs which is taken from the GameManager.

W = Up

A = Left

S = Down

D = Right


Space = Shoot Projectile

The class also holds its own SpriteSheets & Animations which is called out from the direction you are moving. The animations work by switching between two positions in the SpriteSheets at a speed of 0.3 seconds, to give the illusion of movement when moving around. Though the Down animation is continousley played when the player stands still as an idle animation. This method is altered through Unit which holds a Move(facingDirection, delta) function this means that the player sends a facingDirection to determine which animation and direction to move in. 

The player uses slick2D's org.newdawns.slick.geom library - Rectangle to detect collision as it is inherited from the Unit class with a width and height of 16. The player have three health points which can go up to a max of five, as you progress through the levels you gain a health point everytime you go through the Exit Doors 

the player class also holds the Shoot() function which gets the facingDirection and checks which direction to shoot through a switch case