# Welcome to the Urho Sample Platformer wiki!

This wiki explains a lot of the game mechanics and ideas behind the Urho Sample Platformer. It's partly written in a manual-like-style and sometimes in a more writing-ideas-down-style.

## Links

[Tricks](tricks)  
[TODO and Possible Things to Add](todo-and-possible-things-to-add)  
[Story/Setting](setting)  

Super Mario 64 Manual: http://s3.amazonaws.com/szmanuals/b3a3fbf02b2af80bcae8c46335703a37 (one of the first 3D platformer and still one of the most played, also still one of the biggest games in the speedrunning scene)

## Ideas

I always wanted to do a 3D one with speedrunning in mind. Mario 64 is the first 3D Mario and so nice because its the most open world Mario Game and one can do so many acrobatic tricks to shorten routes. The order of everything can be quite freely chosen and is not so pre-determind as in later Mario games.  
Speedrun: https://www.youtube.com/watch?v=5qM278YSN2s and https://www.youtube.com/watch?v=H6r5oF73gNI (11 million views!)  
3 person race: https://youtu.be/jeoRWpArHWg?t=9m00s  

One of the key mechanics is speed gathering: the player can gain very high speed by falling or sliding down slopes and use that to run much faster and make longer jumps.  
One of my ideas was to use the Urho editor to create the levels and place certain targets that need to be collected. The order (in which to collect the targets) should be more or less free and the time needed should be displayed at the end to make it "race-ish". Though chaining levels or make level switches possible with things in the levels would also be nice to make campaigns possible (like Mario 64 with the castle as the hub world to enter the real levels). Using Lua to allow scripting the levels or modding the whole game could also be interesting. We could also play around with the gravity as they are doing with Super Mario Galaxy (when speedrunning that game, they use the small planets to make slingshot-maneuvers to shorten the levels). I really love such tricks / using the game mechanics in weird ways.  

As for the graphic style: it should be more cartoon-ish to have it easier to do and not fall into the Uncanny Valley (http://en.wikipedia.org/wiki/Uncanny_valley).  
The terrain and other static level geometry is using a 3D realtime generated material by using Simplex Noise. This is more hardware hungry as I had hoped and would make realistic material even more difficult.

## Controls

Movement: A W S D  
Jump: Space  
Toggle first/third person camera: V  
Spawn a torch (for testing purposes): L  

The first person camera was just a test and not really planned. But it worked surprisingly well after just some minor changes (like making the player collider bigger so the camera is not pushed into things) so I kept it in. It's especially useful in narrow spaces.

## Technical Details

The source code has many comments which explain those things where they are done in greater detail.

This game uses a game state system with stacking game states to switch between different modes and also to stack certain modes like the pause mode on top of the playing game mode.  

At the beginning it was possible to glitch through walls if the player moved at a very high speed. This was fixed by doing a physical raycast between the last and the current position and check if the player passed through a collider, and reset the player position to the raytrace hit if something was hit. 