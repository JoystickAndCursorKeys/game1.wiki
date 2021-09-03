# Developing

## Operating System

Games developed with GAME1, can be developed and run on many operating systems.
This is since GAME1 is a framework for games in the browser.
So to speak, your OS (Operating System) that you need to be compatible with, are the different browsers that exist.

You can without issues use GAME1 on Mac, Windows or Linux.  
And probably a host of other operating systems as well.

## Getting started

To develop a game with GAME1, you need 2 things.
1. The game code.
2. The game assets.

To code the game you can use a simple text editor (see Tools), 
or an IDE (Integrated development environment).

To create the assets, you can create any paint program for the graphics, and any recording program to make the sounds and any music program to create the music.  In the tools section you will find some links to handy tools.


The main 4 things are:
1. Knowledge of Javascript
2. Knowledge of the GAME1 game engine
3. Knowledge how to create graphics and sound, or get hold of.
4. Include the distributed libraries of GAME1 into you project


# Testing
To test the game, you need to have 2 things available.
1. One or preferably multiple web-browsers.
2. A webserver.

The game is going to run into the browser.
So to test it you need a browser.

The webserver is needed, since the index.html which hosts your game, will only work properly when hosted
on a webserver.  If you click on it in the local disk, you will find it does not work, due to a series of
security limitations.

This is a little frustrating at first, but then again, when you show the game to the world, you still have to host it on a webbrowser.


# Tools

## Webbrowsers
Not all browsers are the same.  
This is actually a really big problem that all developer that develop for the browser have to deal with.
It probably pays off to read up on this, and understand some of the things you can do to keep your code compatible.

It is strongly recommended to do a regular sanity check.
So try to have the most popular browser installed, and check if your game works fine in these.

Here is a short list:
1. Chrome
2. Edge
3. Firefox
4. Safari

However not all browsers are the same.  
This is actually a really big problem that all developer that develop for the browser have to deal with.
It probably pays off to read up on this, and understand some of the things you can do to keep your code compatible.

## Webserver / HTTP Server
You need a webserver for testing. However it does not need to be a heavy one. 
Lighter can be better. 

Below are some webservers you can choose.

* Linux: lighthttpd
* Windows: mongoose

## Paint programs

There are many paint programs out there.
Be sure that yours can edit in pixel mode.
If you want to make sprites and have control of what is transparent, and what is not, you need to have full control over single pixels.
Many modern paint programs don't really have that.

Some pixel editors are:
* Linux: GrafX2 - See linux software repository
* Windows: PRO MOTION - http://www.cosmigo.com/promotion/index.php (up to 256 colors, license cost)
* Web: Hyperpyxel - https://hyperpyxel.com/ (only modern browsers, old school gui)

## Misc tools

* Convert Images to ImageStrip - this is a tool to convert a set of images into 1 image strip. You can check it out here: 
  https://joystickandcursorkeys.github.io/game1/convert.html



