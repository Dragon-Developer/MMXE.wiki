In order for your game to have any challenge, there need to be Rooms for the player to explore. This page will tell you about all of the features you can use, along with some reccomendations at the end.

# Fundamentals
The two most important things in a Room are the tileset and the collision.

### tilesets

The tileset is the harder of the two to set up, but it is the more important one. The steps to make a tileset in a Room is as follows:
* make a new tilemap, with the button circled below:

<img width="224" height="636" alt="Image of the Inspector in gamemaker. An isometric grid icon is highlighted, which is to show that the icon can make tilesets" src="https://github.com/user-attachments/assets/b7ccb3cf-b696-4a15-86ae-a6c9a3da3a50" />

* select a tileset for the tilemap to reference here:

<img width="212" height="374" alt="Screenshot 2025-07-26 120443" src="https://github.com/user-attachments/assets/31fc7f84-e3ad-4b7a-a544-7d9aad66daaf" />

* when the tilemap has a reference to a tileset, you should see a new tab on the right called "Room Editor". 

With the tileset set up, you can now draw tiles onto the stage.

### collision

collision is easier to set up and use, by comparison. 

In the assets tab, use the searchbar to find obj_square_16. this is the basic collision block.

<img width="209" height="112" alt="image" src="https://github.com/user-attachments/assets/1042071c-4499-4251-89cc-50ea553ad140" />

You can click and drag obj_square_16 onto the stage to make a new collision block. if it prompts you to make a new layer for it, select yes.

Once the collision block is in the stage, you can click and drag the highlighted edges to stretch it. having a large amount of collision blocks in a stage can affect performance, so it is reccomended to strech collision blocks so the least amount of blocks is used.

# objects

objects are the things that make the level challenging. there are plenty of objects to select from, and if you don't mind getting your hands dirty you can create objects yourself. 

All objects have two parts: the object itself and the spawner. the spawner is what you as a level designer place into the level, and the object is what the player interacts with in the stage.

A good example of this would be the player spawner. find obj_player_spawner in the assets tab, and click and drag it onto the level.

<img width="203" height="93" alt="image" src="https://github.com/user-attachments/assets/d9dcf40d-8da1-4441-b4e5-b384640ea08b" />

Once it's in, you can (in theory) play the stage. all other objects work the same as this; you find the spawner, and click and drag it onto the stage as desired.

# Tips and Tricks

### tilesets

Gamemaker has a built in system for making 'brushes' from tiles in a tileset. these brushes can be used to quickly draw stuff that are more than 1 tile large. 

There is also a system for automatically placing down the desired tile, called auto tiling. once set up, it removes the legwork of placing down tiles for the top, bottom, and most other common orientations, though tiles placed this way tend to look 'samey'. It is reccomended to use this as a starting point, not as the only tool you will ever use.

### objects

You can create new instance layers to seperate different kinds of objects (collisions, player, enemies, etc). This makes it easier to see things, as you can toggle the visibility of each instance layer individually. 

Most objects use creation code to change what they do on an instance by instance basis. This is convenient for things like armor capsules. 

### Room Designing

There isn't a lot of complicated stuff regarding the design of Megaman X stages. The best way to make a level is to make a squiggly line, straighten it out a bit, and add obstacles along this line. 

When dealing with stage gimmicks, make sure to show the gimmick off in a safe environment and escalate the danger from there. If the gimmick is a rising platform, show an enemy on the platform, then put the platforms over a deep pit to make the player use the platforms to progress, then have spikes or a bottomless pit under the platforms to increase the danger. 

Enemies help control the difficulty of the stage, so placing them can be quite daunting. There are only a few things you need to follow when adding enemies, however:
* Keep them somewhat seperated. Dealing with more than three enemies can become overwhelming to any player at any skill level.
* Don't put them on the edge of ledges players must climb up. It's hard to deal with enemies at that angle, and can frustrate players.
* Have checkpoints be a distance away from enemies. Checkpoints are meant to be a safe spot, not a place to repeatedly die. 