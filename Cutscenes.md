# The Cutscene System

The cutscene system can allow you to take control of the player and perform a fixed set of actions. 

## Add Dialouge

`_cut.add_dialouge([dialouge array])`

Spawns a dialouge box and waits for it to dissapear before making it go away

### Example

<img width="368" height="116" alt="image" src="https://github.com/user-attachments/assets/586b5264-59d4-4816-9b7d-850d19327b49" />

## Do Action

`_cut.do_action([actions])`

Makes the player perform specific actions. The actions array is formatted similarly to the scripted inputs file, as it alternates strings of inputs and integers for input time. 

the last part of the array needs to be "Maverick Dead". If this is not in the array you will get an error!

### Example
<img width="147" height="368" alt="image" src="https://github.com/user-attachments/assets/818d0ef2-7e9c-41c8-bef9-949ed4facb63" />

## Move Player

`_cut.move_player(Vec2, Additive)`

Takes a Vec2 and moves the player to that position. If Additive is true, the Vec2 is instead added to the player position. 

Additive is optional. only passing the Vec2 is fine. 

### Example

<img width="265" height="18" alt="image" src="https://github.com/user-attachments/assets/a85dbb4a-ed40-4351-b949-749837a01828" />
