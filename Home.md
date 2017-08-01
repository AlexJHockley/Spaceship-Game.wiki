# Spaceship Game Description

## Quick Overview
This is a spaceship game that I built for the DSDN 142 "creative coding I" course at Victoria University of Wellington. In the game, two spaceships which are player controlled using keyboard inputs, fight against each other until one dies.

## Some Features & Facts
* The game has a menu screen at the start, which informs you of controls and allows you to select ship colours. Due to the limitations of processing, this screen is a 2D rectangle placed in 3D space, with the camera aimed to view it straight on. This took a decent amount of tinkering, as I had never worked this way before.
* The spaceship models are in two parts. One part remains the same colour always, but the second part, consisting of about 50% of the model, changes colours based on user input at the start of each round. This also changes the colours of the ships effects, such as explosions, bullets, shields, etc.
* The game has 3 main tools for the player: 

       1. A Shield, which temporarily blocks all incoming damage. 
       2. A laser, which is a long-reload weapon that deals large damage. 
       3. A Bullet, which travels through space to its target, with low reload time but also low damage.
* All effects are 3D models, placed and coloured in the space. 
* A laser hitting a shield has a different model to a laser hitting a ship.
* Bullets "fire" directly from the gun barrels, getting this to work involved a lot of changing camera angles and drawing on top of the models, to work out the exact co-ordinates of the gun barrel as the bullet's starting point.
* The game is resizable, if started on a different screen size it will adjust.
* The game background is a GIF of blinking stars. The stars themselves were built by a program I made, which made small ellipses glow and fade. I then looped the fading, and outputted images of the star's changing, to use in the background of this program.


## Technical Details
1. The game is coded in Processing, a specialised extension language of Java that makes it easy to display and interact with a fixed application screen.
2. The models were designed in the 3D modelling tool Blender. 

## Extra Information
1. All of the project was completed by myself, over the course of around 2 weeks.
2. This was my first time I had built a game of this size.
3. This was the first time I had worked with 3D modelling in this way, and the first time I had used 3D objects in a coding environment.
