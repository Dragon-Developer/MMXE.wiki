enemies and bosses are the main way to make stages more challenging. 

# Enemies

Enemies are simpler than bosses, and generally don't need a complicated system to handle their AI. Enemies by default do not come with a state machine, but they do come with a function that is called during step. 

## ComponentDamageable

Enemies, alongside anything else that can take damage, come with ComponentDamageable. CD, as I will call it, contains values for health, max health, and handles collisions with projectiles or damage zones. 

# Bosses

Bosses are the biggest part of the stages. Being at the very end of a stage, players will remember them above all else. Because of this, bosses should be more complicated than a regular enemy.

## Boss State Machine

Each boss comes with a state machine. By default, it comes with four states.

### Intro

The intro animation. Comes with variables to set what happens in the intro. 

### Pose

The boss pose. waits for the pose animation to complete before ticking up it's health and then going to the idle state.

### Death

When the boss has no health left, it goes to this state. the player loses control, the boss gets destroyed, and the game transitions to the stage select.

The transition can be disabled if you wish to have a boss in the middle of a stage. The transition is on by default. 

## Boss Constructors

To create a new boss, make a script that inherits from BaseBoss(). 

from there, you can add states just like how the player would. The way that you set up the transitions and the states themselves are up to you. If you have issues defining states, refer to the snowstate doccumentation.

**add picture of flamestagboss's states. I cleaned up the notes of me being lazy**

**add something about customizing intro. dragoon is going to need a special thing (preferrably with a curve of some sort) so that would be a good example**

**add note about messing with the player in multiplayer. all players are the same type of object, so looking for the nearest player might give funky results.**