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