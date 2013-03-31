A controllable thing is one which a Controller can attach to.  Any thing which can be controlled by a player, AI, or via the network should inherit from elation.engine.things.controllable

## Commands ##
When defining a controllable thing, you first tell the engine what commands a thing exposes.  Examples of common commands would be "move_forward", "turn_left", "fire", "jump", etc.  These commands tell the engine what any instances of this type of thing is capable of doing, and if a controller is attached it uses these commands to update the state of the object in response to events.

## Controllers ##
A controller turns input-based decisions from the player, logic-based decisions from AI, and remote decisions received via the network into actions to control a thing.

* PlayerController
* AIController
* NetworkController
