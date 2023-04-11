# Quest Engine
The Quest Engine is the "master" of all of the quests, keeping track of active and completed quests. It is a node that is intended to act as a singleton. You can autoload it if you wish, but there is no reason for it to run, say, during the main menu. The way *I* use it is to have an autoloaded singleton holding a reference to the quest engine, and then I set the reference in the engine's `_ready()` function.  

The quest engine will load all quest resources under a subdirectory defined in the settings on startup. It will translate all of these quests into a tree of nodes, which you shouldn't need to concern yourself with.  

