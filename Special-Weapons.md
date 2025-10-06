# Weapons

weapons are created very similarly to enemies, containing variables that hold functions they use to do things. 

A major distinction between weapons and enemies is that weapons do not end up as instances. You cannot use instance related functions to detect projectiles; it will always return false. 

For the example, a weapon called Xeno Missile will be used. it is meant to replicate the missiles from super metroid.

<img width="690" height="342" alt="image" src="https://github.com/user-attachments/assets/44692ca1-007b-47d7-87cf-283157fc710e" />

In the image above, there are 2 different functions: the XenoMissile() constructor and the XenoMissileData() constructor. The two constructors do very different things, so we will go over them seperately. 

<img width="686" height="63" alt="image" src="https://github.com/user-attachments/assets/292875bf-a3aa-4521-bc1e-53e55143608d" />

This is Xeno Missile's Weapon constructor. Weapon constructors carry things that are usually static, such as the charge limits and what data is used at what charge level. It also contains the name of the animation used.

Weapon data can also contain a different player animation name, in the case that you wish to use a unique animation. This is useful in cases where you want megaman to throw something instead of shoot it, for instance. 

<img width="507" height="260" alt="image" src="https://github.com/user-attachments/assets/dc7df6cd-ab64-446d-9d14-54fec5baac4f" />

This is Xeno Missile's weapon data. It carries things that can change during operation, such as speed. 

The weapon data also carries the create and step functions. 
* Create is called when the projectile is made, and only runs once. 
* Step is called every frame that the projectile exists. If your projectile has a state machine, the state step functions would be called here. 

Weapon data also carries a variable for comboiness. If you wish to make a game like the original snes megaman x games, then keep this value at zero. otherwise, the system works as follows:
* projectiles have a comboiness value. A regular enemy always has a comboed value of zero when not hurt.
* projectiles raise the enemy's comboed value to the projectile's comboiness value.
* if a projectile has a lower comboiness value than the enemy's current comboed value, the shot is ignored. 

# Weapon Types

There are a planned total of four weapon types. 
* Projectile based weapons. You define the projectiles and charge limit, and the player can charge the weapon and shoot them as needed. 
* State based weapons. When the player is made, they get extra states and will be placed into these states when the weapon is fired. 
* Aimable weapons. these weapons will prevent movement while using, and can be aimed in the listed directions. the listed directions only cover 180 degrees in front of the player, as these angles will be mirrored to cover the other direction. 
* Melee weapons. Similar to projectile weapons, but also includes putting the player into a dedicated "melee" state. 

a raw code type weapon may also be added. it would just run code provided by the weapon. it would be used for things like the gears or x-drive from x8. 

# Future doccumentation

## melee weapons

presumably they would just need a corresponding swing weapon sprite. otherwise, if the player contains a weapon that is classified as melee, enable the melee state. 

## aimable weapons

same as melee, adds aiming states. there should be options for smooth aiming (bullets dont snap), and codeside rotation vs image based rotation.

## state based weapons

when detected, it adds the defined states. when used, it puts the player into the state

## weapon energy

uses the weapon energy defined on a per-shot basis. when reloading, remember that x comes with energy balancer by default.

## loadout

may not be in first release. will save to player save.

