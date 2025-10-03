Multiplayer is a feature added by default to MMXE. This feature was the main reason behind the restart; to make a quality multiplayer experience the engine needed to be designed with multiplayer in mind from the start. 

# Multiplayer Lobby

By default, starting a multiplayer server will open up a lobby. After everyone joins in, all players are sent to the same level. This level is considered the lobby, and as such should have an in-game way to access the stage select.

**stage select does not work outside of the stage select area. it will eventually though!**

from this multiplayer lobby, all players must stand within the lobby exit zone. this exit zone should be disguised as something else, like a helicopter or shuttle. 

# Designing for multiplayer

When making new components, you should consider what variables change a lot during gameplay. if the variable changes significantly, consider adding it to the serializer so rollback can consider it during multiplayer sessions.

to add a variable to the serializer of a component, use self.serializer.addVariable("name of variable"). if the variable is a struct, change addVariable for addCustom.