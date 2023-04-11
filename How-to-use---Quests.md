# Quest Engine
The Quest Engine is the "master" of all of the quests, keeping track of active and completed quests. It is a node that is intended to act as a singleton. You can autoload it if you wish, but there is no reason for it to run, say, during the main menu. The way *I* use it is to have an autoloaded singleton holding a reference to the quest engine, and then I set the reference in the engine's `_ready()` function.  

The quest engine will load all quest resources under a subdirectory defined in the settings on startup. It will translate all of these quests into a tree of nodes, which you shouldn't need to concern yourself with. However, you can register your own dynamically created quests (but I don;t know how you would save and load that).  

The quest engine also allows you to ask whether a quest is active or complete - handy for dialogue.  
The engine does not handle giving out rewards by default.  
 
The entire system works on Goal events. You can register a quest event in two ways:
1. To register a goal for a specific quest, pass in the goal key like`"QuestName/GoalKey"`. 
2. To register a goal for *all* quests, pass in the goal key alone.

# Quest Steps

Steps come in 3 varieties: `ALL`, `ANY`, and `BRANCH`, each defining their behavior.  
`ALL` requires all goals to be completed.  
`ANY` requires just one of the goals to be completed. (Optional goals are handled at the goal level.)  
`BRANCH` allows for branching quest trees, with each goal corresponding to a different step being marked as "next".  
The "final step" flag lets the system know that if this step is completed, that the entire quest is complete.  
All steps must have a unique name - the system works on keys, and having two steps with the same name will cause unintended behavior.  

# Quest Goals

Goals are perhaps the most important, and most complicated, element of a quest. This is what each property does:  
`key`: The name of this step. This is used when attempting to register an event.  
`refID` and `baseID`: These are artifacts of JournalGD's intended use as the journal system of a Skyrim-like system, [Skelerealms](https://github.com/SlashScreen/skelerealms). In short, a refID is a unique key referring to a distinct object, such as `npc_RatHater`, or `spooky_dungeon_DoorLever`. BaseID refers to a kind of object without referring to any specific object, like `enemy_RabidWolf` or `item_Egg`. The best way to think about it is that refID means **the** thing, versus baseID meaning **a** thing. However, there is no built-in enforcement of any of these rules, and you can use them how you wish. There is no enforcement of string format, either.  
`amount`: the number of times this event must be registered to be complete. For example, set this to 10 if you want the player to collect 10 eggs. If you want to only do something once, set it to 1.  
`only_while_active`: This determines whether the quest has to be active and the quest's current step must be the one this goal is on for it to be registered. By disabling this, you can allow some goals to be achieved before the quest is active. This is recommended for collecting unique items in dungeons or defeating a boss, because the player may have already done that before starting the quest.  
`optional`: Whether this goal is necessary for the step to complete. They are not marked completed by default, however, a quest step will always count them as completed when determining if the event is complete.  