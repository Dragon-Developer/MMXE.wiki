MMXE uses a unique animation system that does not use gamemaker's built in animation system. Animations are loaded from an external folder and animations themselves are defined in .JSON files. 

# Sprite Directory

All sprites are loaded from the sprite directory. The directory can be found in the same folder as the project files, shown here:

<img width="715" height="565" alt="Screenshot 2025-08-04 114149" src="https://github.com/user-attachments/assets/38f5eb26-8b56-4df7-88c6-f73ee5154b3d" />

Entering datafiles will bring you here:

<img width="361" height="224" alt="image" src="https://github.com/user-attachments/assets/88412d9d-3091-451d-809c-81db2e9d0b07" />

All of the things that are not folders can be safely ignored. They are not related to the animation system in any way.

## Adding in new animations

In datafiles/sprites, the file system should look like this: 

<img width="370" height="448" alt="image" src="https://github.com/user-attachments/assets/5a533c26-9d86-469d-a9c0-c112c4e88de3" />

Keeping this folder clean is not required, but it can reduce confusion and headaches later down the line.

**_for our programmers, you should use the weapons folder. you can add a subdirectory within datafiles/sprites/weapons if you want, though the animation system might not like it._**

Once you find or make the file you want, take a look inside one of the already existing folders. Some only contain a folder called 'normal', while others contain multiple folders alongside a 'normal' folder. These are called **Subdirectories**, and they hold the image files that are loaded into the game.

The image files are standard .PNG files. You can edit them in most art programs, and they look like long strips of animations like this:

<img width="778" height="172" alt="image" src="https://github.com/user-attachments/assets/ddf243df-18de-4e68-bc12-1165dc069fa1" />

Aseprite, a paid pixel art program, has the ability to load and export sprite sheets in the format MMXE uses. 

**_for mmxe programmers, we can provide an executable of aseprite if you do not already have it._**

## Naming Conventions

The files have a very specific naming convention: 
spr_ [the main directory name, such as "x" or "weapon"] _ [the animation name, such as "idle" or "explode"] _strip[the amount of frames in the image].

An example of the naming convention is |spr_x_idle_strip6.png|. it shows you that it is a sprite for x, it is the idle animation, and that it has six frames of animation. 

If a file is misnamed, or the end of the filename has the wrong number, rendering errors will occur.

**_for MMXE programmers, the animator is a little bitch and can decide your files do not exist. if this happens, try to use x's idle animation until we can resolve the issue._**

# Animation.JSON

In each main directory, there is a file called Animation.JSON. This file contains all of the animations for that specific sprite set, along with the sprite offsets and other details.

While you should edit this file by using the animator program, it may be needed to hand tweak the file in certain instances. It is reccomended to copy the file to prevent losing important data.

The animations themselves look like this:

<img width="197" height="453" alt="image" src="https://github.com/user-attachments/assets/5e6dacbe-aed2-450a-a520-8e26a709ccdd" />

* "name" - the string that you pass when you ask to play an animation
* "properties" - the animation data. it tells the system how to show the animaton
* "action" - not required. if it is there, it tells the system what image to render when playing the animation. if it is missing, it uses "name" in it's place.
* "keyframes" - the actual animation data. holds an array of structs that contain "key" and "frame" data.
* "key" - how many frames after the animation starts to change the animation frame to the provided "frame" variable
* "frame" - the frame of animation that is switched to when the animation progresses to the provided "key"

# Future Doccumentation

## animation tool

only kind of exists at the moment, will ask dark about it. would be cool if it could reposition sprites, though i doubt thats in scope.

## spriteloader

it exists. seems to have issues if something else loads the same folder. nine times out of ten, it should be fine. otherwise, use generic animated object.
