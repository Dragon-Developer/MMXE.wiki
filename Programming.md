While you can get away with not programming for smaller projects, anything new that you may want will require some programming. 

As stated on the home page, this expects you to already know some of the basic programming rules. If you ask for help in regards to understanding the basic code, you will be ignored.

# Components

All objects use components to do things. These components can do whatever you want, but there are premade components to handle certain things like enemy AI and taking damage. 

## ENTITIES.destroy_instance(_instance)

destroys the provided instance. 

## self.get_instance()

gets the object that holds this component.

* x - the x position of the object
* y - the y position of the object

## self publish(_title, {data})

broadcasts data to all other components in the object. 

## self.publish("animation_play", {name: _animation_name})

plays the provided animation.

can also be passed frame and reset parameters. frame is the frame of animation it starts at, and reset makes the animation reset if the current animation is the same as the new animation.

# Weapons

weapons are created very similarly to enemies, containing variables that hold functions they use to do things. 

For the example, a weapon called Xeno Missile will be used. it is meant to replicate the missiles from super metroid.

<img width="690" height="342" alt="image" src="https://github.com/user-attachments/assets/44692ca1-007b-47d7-87cf-283157fc710e" />

In the image above, there are 2 different functions: the XenoMissile() constructor and the XenoMissileData() constructor. The two constructors do very different things, so we will go over them seperately. 

<img width="686" height="63" alt="image" src="https://github.com/user-attachments/assets/292875bf-a3aa-4521-bc1e-53e55143608d" />

This is Xeno Missile's Weapon constructor. Weapon constructors carry things that are usually static, such as the charge limits and what data is used at what charge level. 

Weapon data can also contain a different animation name, in the case that you wish to use a unique animation. This is useful in cases where you want megaman to throw something instead of shoot it, for instance. 

<img width="507" height="260" alt="image" src="https://github.com/user-attachments/assets/dc7df6cd-ab64-446d-9d14-54fec5baac4f" />

This is Xeno Missile's weapon data. It carries things that can change during operation, such as speed. 

The weapon data also carries the create and step functions. 
* Create is called when the projectile is made, and only runs once. 
* Step is called every frame that the projectile exists. If your projectile has a state machine, the state step functions would be called here. 

Weapon data also carries a variable for comboiness. If you wish to make a game like the original snes megaman x games, then keep this value at zero. otherwise, the system works as follows:
* projectiles have a comboiness value. A regular enemy always has a comboed value of zero when not hurt.
* projectiles raise the enemy's comboed value to the projectile's comboiness value.
* if a projectile has a lower comboiness value than the enemy's current comboed value, the shot is ignored. 

**_For MMXE programmers, this functionality hasnt been implemented yet. it is still a good idea to plan the value out ahead of time. generally, keep special weapon values above 4 to allow them to combo with the fully charged shot of an arm part._**