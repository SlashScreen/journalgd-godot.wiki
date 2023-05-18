## Adding the Quest Engine

Simply add a QuestEngine node to your scene, and when the game stars, call `load_quest_objects()`. This will load all the saved quest objects into a node tree beneath QuestEngine. Save a singleton reference to it somewhere for use later.

## Using the Engine

The quest engine performs operations by passing in a **quest path**, which is in the format of "quest_name/step_name/goal_key". The last two parts of the path are optional.
There are two main ways of interacting with the quest engine: triggering and querying.

### Querying

Often, you may want to get information about an item from the quest system, or ask about its status. There are a few ways to do this.
* `get_member(path)` will get you a dictionary representation of a part of the quest system.
```
Goal:
{
    "progress": int <- how many times this event has been triggered
    "target": int <- the amount of times to be triggered to be considered completed
    "base_id": String
    "ref_id": String
    "optional": bool
    "only_while_active": bool
}
Step:
{
    "type": StepType <- All, Any, Branch
    "is_first_step": bool
    "is_last_step": bool
    "goal_keys": Array[String] <- Keys of all goals
}
Quest:
{
    "steps": Array[String] <- Names of all steps
}
```
* `is_member_active` will get you whether a member is active or not.
* `if_member_complete` will get you whether a member is complete or not. For a quest, an end step must be complete. For a step, the goals must be complete in a way defined by the step type. For goals, the internal trigger counter must be greater or equal to the target amount. 

### Triggering/Registering



## Saving and Loading

## Writing Quests

When you finish writing your quest, save it to the directory defined by the project setting `journalgd/quests_directory`. By defualt, this is `res://Quests`. If you don't see it, click "Advanced settings".

## UI

## Integrating With Your Game
