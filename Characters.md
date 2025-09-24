Characters are the objects that the players are in direct control of. They are the player's way of interacting with this world, so it's important to put extra care and attention into making characters feel good. 

# States

Characters do different things depending on the state they are in. Standing still is a state, walking is a state, and jumping is a state. 

## Defining states

States can be defined in ComponentPlayerMove with self.fsm.add(). in this, you pass the name of the state and a struct containing the different bits of information. 

<img width="447" height="352" alt="image" src="https://github.com/user-attachments/assets/f791075a-0bc0-45f8-a679-bd0969f42700" />

most states will have an enter variable.

<img width="420" height="146" alt="image" src="https://github.com/user-attachments/assets/c5a3f156-e8e6-4acb-aba6-8b753bac0e54" />

This enter state is called once when the character's state is changed to this state. Usually, things like setting the animation and preparing variables happens here, as it only runs once and at the start of the state. 

some states change midway through, but not enough to need a new state. If this is the case, a step variable may be needed.

<img width="237" height="115" alt="image" src="https://github.com/user-attachments/assets/ece8b220-83c8-4943-a913-0054f2a0a254" />

the step variable is called every frame that this state is active. step is not called when the current state is not the defined state, so your walk step variable will not be called while you are falling. 

a lot of states have variables that they change drastically, and may need to reset these variables at the end of the state. If so, the leave variable can help. 

<img width="242" height="65" alt="image" src="https://github.com/user-attachments/assets/a1f2a4fa-c9e3-45a7-9ec5-fe6b69f2ca89" />

The leave variable is called when the state is changed from the defined state to another, seperate state. This is useful for cleaning up variables, resetting physics, etc. 

## Transitions

Transitions are definitions on how to change from one state to another. The basic syntax is self.fsm.add_transition().

To make a transition, you require three things: the transition keyword, the states that can be transferred from, and the state that the character gets transferred to. An optional fourth argument may be passed, and it will contain the requirements to change states. if the requirements are not met, nothing happens.

<img width="711" height="15" alt="image" src="https://github.com/user-attachments/assets/c5ecbfdb-3c4d-44c0-ad78-b8ab02176b3e" />

In the above example, The transition happens whenever the t_jump transition is called, and it requires the player to be in the 'air' state. If these two requirements are met, and the function at the end is true, the character's state is set to wall_jump.
//cant do animations yet, along with unique characters. they dont exist yet!
# Animations

The animation system is a different chapter. if you absolutely need to know how, there are examples in the engine. 

# Seperate characters

A major part of the later megaman games were the multiple playable characters. MMXE has support for seperate characters, through the use of global.character and BaseCharacter. 

**_For MMXE staff, IDGAF about doing all of this. im only going to do what is needed for special weapons. most of everything else should be self explanatory in the file, and are not related to the weapon system._**

For an example, the ZeroCharacter constructor will be used. 

<img width="394" height="177" alt="image" src="https://github.com/user-attachments/assets/66c76e05-65ae-42bd-9230-a6356c322366" />

Characters have an init script, which allows them to set stuff they use by default. Most megaman x characters will have add_dash() and add_wall_jump() in there, as these are default function used by megaman x. other (possible) additions include sliding, double jumping, and flight. 

Each character has a list of weapons they can use. This list of weapons also comes with a list of requirements to use the weapon. If the requirement is not met, then the weapon is not added when the stage starts. Weapons can be added to the player entity mid stage regardless of the weapon list in the character constructor, so you can give 'temporary powerups' or force players to use a specific weapon if needed.

## Palettes

Each character can define their default palette. this can be used for things such as base weapons for a character, giga attacks, etc.

The order of colors in the palette is important! the order must be kept when defining weapon palettes!

# Armors

Characters can use armors to have upgrades added to them mid-level. There is no limit to the amount of armors, what they can do to the character, or the amount of copies a character has of an armor. 

## Armor types

There are a few different predefined armor types that exist to make it easier to add armors. You do not need to use these armor types, as making a child of the base armor class works just fine. 

To make your own armor piece, you need to inherit from the armor base that you want. 

<img width="429" height="71" alt="image" src="https://github.com/user-attachments/assets/9715ee4f-6884-465b-a03a-41ea4bd0baf4" />

The top part is the important bit, as it defines all of the things we need to inherit from another object. 
* Function - tells gamemaker that you can call this like a function. 
* XFirstArmorArms() - the name of the function. this can be changed to whatever you want as long as nothing else uses the same name.
* : - tells gamemaker that the function on the left is going to inherit from the function on the right. 
* ArmsPartBase() - the function that you want to inherit from. can be subsituted depending on the need
* constructor - tells gamemaker that this is a struct

Inheriting is a powerful tool to allow one object to reuse code from another object. For example, everything that inherits from the BootPartBase() function is able to call add_air_dash(), a function that adds the air dash without any extra setup. if you have an armor that you can upgrade, it may be useful to make several variations and have the higher tiers inherit from the tier below it. 

There are five default armor types: Helm, Body, Arms, Boot, and Chip. Each of these default armor options have different values and do different things. There are no restrictions on adding armors, though the graphics may look odd. 

## armor functions

some armor types contain premade functions to add states. all you need to do is call the function, and the states will be added when the armor is equipped. 

### Boots

* add_air_dash()

adds air dash. by default, the air dash has a duration of 15 frames, and the same speed as the regular dash. 

### Arms

nothing yet.

### Body

nothing yet.

### Head

nothing yet

### Chips

nothing yet