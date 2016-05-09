Deep in the core of the Player lurks an object that should, from the outside, be fairly placid. Inside, it's a hairy, confusing place. Let's look at the outside first.

### What it does
The AvailableInteractions object represents all the Actors with which the Player can interact. Actors in an entirely different location should not be here. Objects hidden away should not be here. (The Always objects is always with the player, and never visible -- but it can receive commands, which is how it handles `examine` and `jump` and so on).

Here is what we need from the AvailableInteractions object, when we provide it with a Player object:
* It needs to be able to get all the visible (more on that in a second) objects in to the Player's current location, and enroll them in the list.
* It needs to get all the objects from the Player's inventory, and enroll it in the list.
* It needs to put Mr. Always (keeper of universal commands) in the list.
* It needs to be able to return all objects above or at a certain visibility level from the list, keyed to their typeName (which is what we use to call on them).
* It needs to be able to 