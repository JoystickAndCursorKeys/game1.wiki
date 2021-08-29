# What is it?
Sprite mover is an implementation of software sprites.
There are 3 parts to it:

## The Sprite object
A sprite is just an object in JS.  The sprite contains all properties needed for rendering, moving and collision detection.

In it's simplest form, it's an image, with an onscreen x and y position. 
However it also contains:
* dx/dy attributes. This makes it easier to move many sprites "automatically"
* linkage. A sprites position can be linked to another sprites position. 
* boundary.  A boundary box can be set to a sprite. When the sprite exists the box, you can decide if the sprite bounces back, comes back on "the other side", or disapears.
* collision boxes. This makes it possible to see when two sprites "collide"
* Animations (a sequence of images)
* display effects. Rotate, transparency and composite operator.  Note: Some of these disable the possibility of collision detection.

## The sprite image (or animation). 
This contains all the properties for rendering and moving.
* A canvas containing the image. (in RGBA format)
* The offset.  Normally the offset is so, that when you draw a sprite on coords (x,y), the center of the sprite will be on coord(x,y).  With the offset, you can change that behaviour.
* Collision boxes. To detect if sprites are collided, GAME1 uses collision boxes.  This is a speed optimization. However sprite images are hardly square. Bullets are round, cars are rectangular (ish), and dragons have, well, dragon shapes.  So to make the collision accurate and speed optimal GAME1, enables the image to be divided up into boxes.  So the accuracy becomes more.  The top accuracy is one box per pixel, but this of course is very slow. So you can set the granularity of collision box, to something less granular. For example 4 pixels.  Collision detection is a little complex, but GAME1, has 2 simple parameters to work with. CollisionBoxGanularity. This is just a single number.  And enable-per-sprite collision detection. (smoke does not need to be detected in most cases, neither do 'particles')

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