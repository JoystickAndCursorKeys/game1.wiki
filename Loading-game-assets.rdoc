# Asynchronously Loading assets

Javascript is highly asynchronously.  What does this mean for loading assets?  It means that loading is divided in two parts.

1. Defining what needs to be loaded. Using the "load" method.
2. Initializing your code when the loading is complete. Using the "load" method.

Example loading:

--- statedefinitions.js

```...

myPlaybook.states = {
        'load':                 { _type: "LOADSILENT",  next: 'loadLevel'},

...

this.playbooks = {
        game: { object: myGame, enter: 'load', definition: this },
...
```

--- mygamedefinition.js
```

class myGameDefinition {

  load( _action_, _data_ ) {

    if( _action_ == 'GETURLS' ) {

      var audio = [];
      var pictures = [];

      pictures['mypicture']= 'res/gfx/mypicture.png';
   
      audio['mysound'] = 'res/sfx/mysound.mp3';

      return {  imgSrcArray: pictures, audioSrcArray: audio } ;
    }
    else if( _action_ == 'LOADED' ) {


       this.picture = data.resources.imgArray['mypicture']; //Ready to use now. Object of type "Img".
       this.sound = data.resources.audioArray['mysound'];  //Ready to use now. Object of type "Audio".

}
```

Note that the actual loading is being taken care of by GAME1.
Your code just needs to point out on what urls the assets live, and assign variables to store the assets in.

# Types of assets

## Pictures
Any picture format that is supported by modern web browsers can be loaded.  
For example: gif, jpg and png.
PNG is often preferred for sprites and so on.   JPG can be ok for background and title pictures. 
GIF may be useful in some cases.

### Sprites
Sprites can be initialized with a loaded picture as the source.

### Sprite Animations
Sprites animations can be initialized with a loaded picture as the source.  The loaded picture has to be organized like an image strip.
This means, all frames of the animation should be laid out in a grid, or column or row pattern in a single image.

You need to specify yourself the dimensions of the "grid", when initializing an animation.  Also you need to specify the 
transparent background color, and the resolution of the collision boxes.

```
    this.anim = new SpriteAnim( 
              myLoadedPic ,     //loaded image
              32, 32,           //grid size
              {r: 0, g:0, b:0}, //rgb values of the color to be made transparent
              { xGranularity: 8, yGranularity: 8 } //collision granularity resolution
            );
```

## Sounds & Music
## Data files

--WIP--

