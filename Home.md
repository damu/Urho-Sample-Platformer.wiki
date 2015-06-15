# Welcome to the Urho Sample Platformer wiki!

This wiki explains a lot of the game mechanics and ideas behind the Urho Sample Platformer. It's partly written in a manual-like-style and sometimes in a more writing-ideas-down-style.

### Links

[Tricks](tricks)  
[Highscores](highscores)  
[TODO and Possible Things to Add](todo-and-possible-things-to-add)  
[Story/Setting](setting)  
USP on the Urho3D wiki: http://urho3d.wikia.com/wiki/USP_-_Urho_Sample_Platformer

Super Mario 64 Manual: http://s3.amazonaws.com/szmanuals/b3a3fbf02b2af80bcae8c46335703a37 (one of the first 3D platformer and still one of the most played, also still one of the biggest games in the speedrunning scene)

### Ideas

I always wanted to do a 3D one with speedrunning in mind. Mario 64 is the first 3D Mario and so nice because its the most open world Mario Game and one can do so many acrobatic tricks to shorten routes. The order of everything can be quite freely chosen and is not so pre-determind as in later Mario games.  
Speedrun: https://www.youtube.com/watch?v=5qM278YSN2s and https://www.youtube.com/watch?v=H6r5oF73gNI (11 million views!)  
3 person race: https://youtu.be/jeoRWpArHWg?t=9m00s  

One of the key mechanics is speed gathering: the player can gain very high speed by falling or sliding down slopes and use that to run much faster and make longer jumps.  
One of my ideas was to use the Urho editor to create the levels and place certain targets that need to be collected. The order (in which to collect the targets) should be more or less free and the time needed should be displayed at the end to make it "race-ish". Though chaining levels or make level switches possible with things in the levels would also be nice to make campaigns possible (like Mario 64 with the castle as the hub world to enter the real levels). Using Lua to allow scripting the levels or modding the whole game could also be interesting. We could also play around with the gravity as they are doing with Super Mario Galaxy (when speedrunning that game, they use the small planets to make slingshot-maneuvers to shorten the levels). I really love such tricks / using the game mechanics in weird ways.  

As for the graphic style: it should be more cartoon-ish to have it easier to do and not fall into the Uncanny Valley (http://en.wikipedia.org/wiki/Uncanny_valley).  
The terrain and other static level geometry is using a 3D realtime generated material by using Simplex Noise. This is more hardware hungry as I had hoped and would make realistic material even more difficult.

### Controls

Movement: A W S D  
Jump: Space  
Camera movement: Mouse (mouse wheel for camera distance)
Toggle first/third person camera: V  
Spawn a torch (for testing purposes): L  

### Technical Details

The source code has many comments which explain those things where they are done in greater detail.

This game uses a game state system with stacking game states to switch between different modes and also to stack certain modes like the pause mode on top of the playing game mode.  

At the beginning it was possible to glitch through walls if the player moved at a very high speed. This was fixed by doing a physical raycast between the last and the current position and check if the player passed through a collider, and reset the player position to the raytrace hit if something was hit. 

### Copyright Notes for Third-Party Assets in /Build/bin/Data/

File: Models/robot.mdl and /blends/Robot.blend (the player model) Based on http://www.blendswap.com/blends/view/77792 and heavily modified. Original licence: Creative Commons Attribution 3.0 Unported (CC BY 3.0)

File: Sounds/Drums of the Deep.ogg (the music in level_1, I made it ~76% faster) Artist: Kevin MacLeod Licence: Creative Commons: By Attribution 3.0 Found at: http://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400021

File: Sounds/Lord of the Land.ogg (the music in level_2) Artist: Kevin MacLeod Licence: Creative Commons: By Attribution 3.0 Found at: http://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400022

File: Sounds/littlerobotsoundfactory__jingle-win-synth-04.ogg (the flag collect sound) Artist: LittleRobotSoundFactory Licence: Creative Commons Attribution 3.0 Unported (CC BY 3.0) Found at: https://www.freesound.org/people/LittleRobotSoundFactory/sounds/274183/

File: Sounds/torch.ogg (torch/fire sound) Artist: leosalom Licence: Creative Commons Attribution 3.0 Unported (CC BY 3.0) Found at: https://www.freesound.org/people/leosalom/sounds/234288/

Files: Sounds/step1.ogg step2.ogg and steam.ogg are recorded by me Artist: gawag Licence: MIT or CC BY 3.0

All other files are either from Urho3D or made by me.