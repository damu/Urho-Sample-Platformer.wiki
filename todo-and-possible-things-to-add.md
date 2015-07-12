# TODO

## Current Issues

* Sometimes the player speed is abruptly reduced or changed into a random direction when hitting the ground after a longer fall
* Sometimes wall jumps have weird angles
* the player robot has thrusters and thruster particle effects. They should be enabled when controlling the player in air but I never got the formula right to enable the logically right thrusters.
* shadows look bad http://urho3d.prophpbb.com/post6076.html
* the level terrain shader has sometimes weird normals
* the framerate can get quite low when there are multiple lights

## Minimum
For a typical but simple platformer.

### death

When the player is below all boundary boxes of static level meshes, he should die and a death menu should appear.
Game state "death" (similar to pause):
* replay level
* back to main menu
* quit game
There could also be other death reasons like smashed by rocks, drop damage or fallen into lava/acid.

### enemies

They could jump towards the player at a certain distance. Had that in a previous platformer and that made those enemies quite interesting and hard, and simple.

### fight

Just jump on the head for the beginning. Most platformers do also have direct attacks, that could be added later or not at all or as an equipable ability.

### level list

A simple GUI list were one can choose a level. The personal best times could be displayed next to them.
Lists .xml files found in a "/maps" folder in a list view (http://urho3d.github.io/documentation/1.32/class_urho3_d_1_1_list_view.html).  
Gives the picked filename to the playing game state.

### simple in-game level editor

To create and edit levels for the level list.
* load and move static level geometry (like the level_1.mdl)
* place the player start point
* place flags
* place torches

The format could be XML based (or maybe the Urho integrated scene loading/saving could be used):  
`<xml>`  
`  <static_model name="models/level_1.mdl" />`  
`  <player pos_x="1" pos_y="2" pos_z="3" />`  
`  <flag pos_x="42" pos_y="12.34" pos_z="34.56" />`  
`  <flag pos_x="12" pos_y="34" pos_z="56" />`  
`  <torch pos_x="98" pos_y="76" pos_z="54" />`  
`</xml>`  

It may be better to write an own in-game editor instead of using the Urho editor because that one is hard to use for a non-developers.

Doing the editor is also nice because of:
* learn more Urho GUI
* learn how to select stuff

Editor:
* models found in the "/models" can be loaded from a list view
* the camera is moving similiar to the playing game state: it's either moving around a axis-model representing nothing or the currently selected model.
* model can be clicked with the left mouse button and then become the new selected model
* movement: awsd, space for up, ctrl for down (the active model is moved, or the axis-model meaning nothing)
* Buttons: new map, open map, save, save as, exit editor

## More

### equipables

Many platformers do have some kind of player character transformations like Fire Mario or Flying Mario. I'm thinking about being able to collect several different abilities in different slots. Like a boot/leg-slot where one can equip a faster running ability, rocket boots for greater jumping height or magnetic boots for certain surfaces. Or a head slot for spinning hair for gliding or a gas mask. Or a vest slot for sustaining great heat or electric shocks (or rubber boots?) or a power vest for great punching power that enables direct attacks (certain enemies could be immune against jumping on).  
Those slots can be used to combine collected abilities. This could be necessary to reach certain goals or make it faster.

### ...

## Even More

### level scripting

Script events and other stuff in levels via LUA or something.

### modability

Mod the whole game.

### Ghost Mode

Watch replays of levels by a ghost player following the path some other player took. One could also compete against a ghost like in Mario Kart.

### in-game community

Inspired by http://xmoto.tuxfamily.org/.  
They have an in-game "browser" to download community made levels and level packs and view replays of record holders and upload own races.