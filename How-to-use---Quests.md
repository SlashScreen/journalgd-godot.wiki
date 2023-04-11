# Quest Engine
The Quest Engine is the "master" of all of the quests, keeping track of active and completed quests. It is a node that is intended to act as a singleton. You can autoload it if you wish, but there is no reason for it to run, say, during the main menu. The way *I* use it is to have an autoloaded singleton holding a reference to the quest engine, and then I set the reference in the engine's `_ready()` function.  

The quest engine will load all quest resources under a subdirectory defined in the settings on startup. It will translate all of these quests into a tree of nodes, which you shouldn't need to concern yourself with.  

The entire system works on Goal events. You can register a quest event in two ways:
1. To register a goal for a specific quest, pass in the goal key like`"QuestName/GoalKey"`. 
2. To register a goal for *all* quests, pass in the goal key alone.

# Quest Steps

Steps come in 3 varieties: `ALL`, `ANY`, and `BRANCH`, each defining their behavior.  
`ALL` requires all goals to be completed.  
`ANY` requires just one of the goals to be completed. (Optional goals are handled at the goal level.)  
`BRANCH` allows for branching quest trees, with each goal corresponding to a different step being marked as "next".  
The "final step" flag lets the system know that if this step is completed, that the entire quest is complete.  