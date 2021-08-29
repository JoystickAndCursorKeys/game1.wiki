# What is it?
Sprite mover is an implementation of software sprites.
There are 3 parts to it:

## The Sprite object
A sprite is just an object in JS.  The sprite contains all properties needed for rendering, moving and collision detection.

## The sprite image (or animation). 
This contains all the properties for rendering and moving.

## The sprite mover. 
This is the code that needs to be executed explicitly to move the sprite, detect collisions, and render sprites.

### Moving
For moving the sprite has x,y and dx and dy attributes.  

Also it is having a boundary flag. 
(what happens to the sprite if it crosses it's boundary)

The SpriteMover does the work.

### Rendering and collisions
Sprites are rendered based on the SpriteImage or SpriteAnim they point to.  Collision detection also.


## The SpriteImage and SpriteAnim objects


## The SpriteMover object
This is the class that contains the collection or set of sprites.
The mover has methods to manage the following actions:
* Managing the collection. Adding, removing and counting and "getting" sprites.
* Moving the sprites according to their delta x/y and boundary values.
* Detecting collision between sprites. An array will be returned with the sprites that collide. To determine what to do, you can examine the sprites "type" attribute. (example, a sprite player and a sprite bullet collide)
* Animating.  Cycling the sprites that have animations instead of simple images.
* Rendering. Render the sprites onto a canvas.


 


All sprites are canvases in your browser.  So in practice everything you can do with a canvas, you can do with a sprite.