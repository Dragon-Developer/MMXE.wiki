Multiplayer is a feature added by default to MMXE. This feature was the main reason behind the restart; to make a quality multiplayer experience the engine needed to be designed with multiplayer in mind from the start. 

# Multiplayer Lobby

By default, starting a multiplayer server will open up a lobby. After everyone joins in, all players are sent to the same level. This level is considered the lobby, and as such should have an in-game way to access the stage select.

**stage select does not work outside of the stage select area. it will eventually though!**

from this multiplayer lobby, all players must stand within the lobby exit zone. this exit zone should be disguised as something else, like a helicopter or shuttle. 

# Designing for multiplayer

For most of the things you will add, multiplayer should work just fine. When adding code that looks for the nearest player, it is important to remember that with multiple people jumping around, the nearest player can change rapidly. It is reccomended to have one player be the 'target player', and only set this once the enemy is 'activated' or 'engaged'.

**magma dragoon would be a good example, but I should add a 'target player' variable. should it be set manually by the player or when face player is called?**