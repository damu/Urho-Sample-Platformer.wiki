# Tricks and Game Mechanics

## Currently Available

### Camera Control

The first person camera mode (toggle with V) was just a test and not really planned. But it worked surprisingly well after just some minor changes (like making the player collider bigger so the camera is not pushed into things) so I kept it in. It's especially useful in narrow spaces.

The player rotation works differently in first person mode: the player model is always rotated to where the camera looks (this is purely visual).  
Also in contrast to most games, the player model is still visible in first person view. You can see the feet and arms when looking down. Though the head is normally hidden, to avoid clipping. I positioned the camera slightly in front of the head to avoid that and have less work.

### Running

Running is simply done by moving with the AWSD-Keys. The speed is increased until a certain running speed is reached, then the speed can no longer be increased but the running direction can be influenced.  
Is is possible to reach higher speed by other means and use the running keys to influence the direction or slow down.

The ground friction is lower when the player is running. This means more sliding. When running down (steep) slopes the gravity is partly transformed into a higher running speed (over the normal limit). This higher speed does logically also increase the possible jumping distance.

### Jumping

All jumps are done by pressing the space key.  
The player can also be slowly controlled while in the air.  
The movement speed is only limited when on the ground. It is possible to get faster and faster by jumping continuously and barely touching the ground.

A jump can be "buffered" by releasing and pressing the space key again while being in the air. The player character will jump again as soon as he is able to do so. This feature was originally not intended but was kept in to make the harder tricks easier. It would be easy to fix though and most games require timing the key press with touching the ground to jump again (no buffering).

### Sideway Jumps / Side Somersault

In "Super Mario 64" it is possible to make a diagonal jump (upwards and sideways) by abruptly changing the running direction and jumping. This jump is higher as a simple jump and does also abruptly change the player speed into a different direction.  
This is often combined with a wall jump (medium difficult jump combination) to get quite high and allows to make shortcuts (alternate shorter routes through the level).  
  
This is also available in USP. The jump forces are 30% higher when jumping after starting to move in the opposite direction but still moving in the original direction. It's useful for fast direction changes or fast accelerations. It's also easy to overshot and jump above something you wanted to land on.

### Walljump

Jumping towards a wall and jumping again when being close to it. Can be used to get quite high.  
The jump is different depending on the speed towards the wall and therefore can be different depending on if the jump was done before or after the wall has been physically touched.

### Walljump Chain

When two walls are close to each other and face each other, walljumps can be chained to get higher and higher. The vertical speed is getting summed so the player can get faster with each jump. -> Speed Gathering

### Walljump in Flat Angle

When running and jumping at a wall in a very flat angle (aka from the side), the walljump can be used to extend the original jump into a real far jump.  
This could also be chained (horizontal walljump chain).

### Speed Eating Wall Jump (SEWJ)

Found this out by random:  
If you are moving towards a wall with a very high speed and make a wall jump, the force applied in the direction away from the wall is not big enough to fully repel the player. Instead the high speed towards the wall and the force away from the wall are combined to just a slight force away from the wall. In combination with the upwards force from the walljump, this can be used to jump at a ledge and make a walljump to get on top of this ledge.  
This can be used to get on something that you normally can't reach. This can be combined with a side sommersault (side sommersault->SEWJ).  
Also useful at the end of a long distance jump.

### The Ground-Speed-Near-Wall-"Bug"

The player should be able to accelerate fast when being on the ground and also to adjust his position/movement when being in the air (as like every game is doing it). The movement forces are currently 0.3 times as strong in the air as they are on the ground.  
To make wall jumps possible, the first implementation used one big raycast to hit walls and the ground. There are now two raycasts but the full force is still applied when being next to a wall instead of the weaker air movement. This means the movement direction can be greatly changed when next to a wall.  
This could be used for some tricks, but is quite hard. It could be used to navigate around a column (while falling) and making a wall jump from the other side of the column or something.  
  
Some games like the "Prince of Persia" series have a Wall Running feature. This Ground Speed Bug and also the Walljumps in Flat Angle are a bit similar.  

## Possible Future Tricks

### Double/Triple Jump on Ground

An most/all 3D Mario games it's possible to make higher and longer jumps when landing after a jump and immediately jumping again. This is quite interesting as it is a jump combination and needs to be planed. The second/third jump needs to be in a certain distance and angle to work, or when being above a certain speed (not sure how they implemented it but the second is easier for us). 

### Jump Extender

In many games something can be done to make a jump longer, often anywhere in a jump.  
In Mario 64 it is called a slide attack (in air) and is done by pressing the attack button while jumping. Can be combined with some jumps like the side somersault or the triple jump to increase the jump length and also change the falling speed and the flight curve.  
In the "New Super Mario Bros." games on the Wii it is done by shaking the WiiMote which lets the player spin and makes the jump also slightly longer and reduces the falling speed.  
The Yoshi Flutter(?) in the Yoshi Island series can also be used to extend the jump (and also moves the player upwards like one meter).  
In other games it can be some kind of gliding or hovering and sometimes goes towards a flying (downwards) movement.  

## Other Common Tricks

### Longjump

In "Super Mario 64" there is also a long jump done by running, ducking and then jumping. This jump is mostly adding a forward force and is not very high.  
I'm not sure if this jump should be added. USPs current equivalent is getting to full run speed, jumping and continue pressing forward, or combine jumps to accelerate in air further and further.  
All current jumps are done with the space key and such a jump would require a duck key, only for this jump. Ducking is not really used in Super Mario 64 besides for these Longjumps and Ground Stomps.

### Double Jump in Air

In some games like Unreal Tournament a second jump can be done when being at the highest point of a jump. The flapping in "Yoshi's Island" Yoshi does when holding the jump button is a bit similar.  
Such a jump could be enabled when having some special equipment but I think it's not that suited for the normal game.

### Ground Stomp

In most Mario/Wario/Yoshi games a ground stomp can be done by pressing the down or duck button when being in the air. This is used in Mario 64 to hover (for like one second) or to abruptly end a jump and go straight downwards. In some games this jumps does a shockwave when hitting the ground that stuns enemies and it can also often break blocks below the player.  
The hovering and jump stopping feels a bit like cheating and makes some enemies super easy like the ghosts in Mario 64. I don't really like it.  
Breaking blocks below the player is nice though. In "The Legend of Zelda: Link's Adventure" (Zelda 2) a similar move is possible where link holds his sword downwards to cut enemies from above. 

### Jump during falling

In the "Donkey Kong Country" Series the player could jump after making a running attack while falling at the same time (run, attack, fall down a ledge, the attack (often spinning) continues, a jump is possible). This enabled the player to make a V motion in the air and could be used to collect stuff below surface level or go around enemies by diving below them.  
I never saw this move in a 3D game and I think it would be difficult when not seeing the scene from the side. Also it is often frame-perfect and even hard for experienced speed runners (saw a world record holder failing several times at a live event with audience before giving up and doing a casual route).