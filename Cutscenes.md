# The Cutscene System

The cutscene system can allow you to take control of the player and perform a fixed set of actions. 

Some functions require the cutscene object to be passed through. If you spawn the cutscene in through spawn_cutscene, simply pass in `actor`. 

## Add Dialouge

`cutscene_add_dialouge([dialouge array], actor)`

Spawns a dialouge box and waits for it to dissapear before making it go away

### Example
<img width="332" height="353" alt="image" src="https://github.com/user-attachments/assets/57c78541-d2d8-401a-84c0-8900f971e2c0" />

### Note: dialouge is cut off as the contents of the dialouge do not matter for this function.

## Do Action

`cutscene_do_action([actions], actor)`

Makes the player perform specific actions. The actions array is formatted similarly to the scripted inputs file, as it alternates strings of inputs and integers for input time. 

the last part of the array needs to be "Maverick Dead". If this is not in the array you will get an error!

### Example
<img width="165" height="115" alt="image" src="https://github.com/user-attachments/assets/62ec0519-82bd-4abb-8262-18647f777a0e" />

## Move Player

`cutscene_move_player(Vec2, Additive)`

Takes a Vec2 and moves the player to that position. If Additive is true, the Vec2 is instead added to the player position. 

Additive is optional. only passing the Vec2 is fine. 

### Example
<img width="310" height="24" alt="image" src="https://github.com/user-attachments/assets/acbeeadd-eb25-4be8-99e7-8a67b7e4a328" />

## Set State

`cutscene_set_player_state("state")`

sets the player's state to the listed state. "state" is a string, and should match the name of an existing state.

### Example
<img width="244" height="19" alt="image" src="https://github.com/user-attachments/assets/ff9a77fe-812d-457f-a398-2d7c28578394" />
