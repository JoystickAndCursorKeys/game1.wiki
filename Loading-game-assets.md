# Asynchronously Loading assets

Javascript is highly asynchronously.  What does this mean for loading assets?  It means that loading is divided in two parts.

1. Defining what needs to be loaded. Using the "load" method.
2. Initializing your code when the loading is complete. Using the "load" method.

Example usage of LOADSILENT state type:

---
myPlaybook.states = {
        '**load**':                 { _type: "LOADSILENT",  next: 'loadLevel'},

---

this.playbooks = {
        game: { object: myGame, enter: '**load**', definition: this },
---

class myGameDefinition {

  **load**( _action_, _data_ ) {

    if( _action_ == '_GETURLS_' ) {

  id='res_font3';
    pictures[id]= 'res/font/greendawn_medium1_36x45.png';
    this.data[ id ]={ type: 'font',  w:36, h:45, bg: {r:0, g:0, b:0} };



    var audio = [];
    audio['shoot'] = 'res/sfx/cannon4.wav';
    audio['shoot2'] = 'res/sfx/cannon4.wav';
    audio['enemyhit'] = 'res/sfx/hit-arg3.wav';

    return {  imgSrcArray: pictures, audioSrcArray: audio } ;


      return;
    }
    else if( _action_ == 'LOADED' ) {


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
## Sounds & Music
## Data files

--WIP--

