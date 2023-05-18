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
    "filter": String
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

`register_quest_event` has different behavior based on the quest path you give it. 
* `key_name` - Will attempt to register this on *all* quests loaded in the system.
* 'quest_name/key_name' - Will attempt to register this on all steps in the quest.
* 'quest_name/step_name/_step_key' - Will attempt to register a specific goal on a specific step.

The `args` argument is a dictionary holding the filter for the goal condition. It's a dictionary for potential future expansion. Its shape is `{"filter":String}`.  

The `undo` argument is whether it should count *down* the goal instead. This may un-complete a goal if it was already completed, but it will never un-complete a step.  

## Saving and Loading

Calling `save` on the QuestEngine will return a large dictionary capturing the state of all loaded quests, plus some data about the quest engine itself. Calling `load_data` and passing in the same dictionary will return the quest tree to that state. This system is somewhat inefficient - ideally, quests that have been changed would have a "dirty" flag that would be set when changed, and it would save only if it's dirty. But I don't really feel like doing that right now.

## Writing Quests

When you finish writing your quest, save it to the directory defined by the project setting `journalgd/quests_directory`. By defualt, this is `res://Quests`. If you don't see it, click "Advanced settings".

## UI

There is no built-in UI and menu integration - that's up to you. However, there are a few signals you can hook into for user feedback: `quest_started`, `quest_complete`, `goal_updated`, and `step_updated` - when they are emitted is pretty self-explanatory. For more information, refer to the in-editor documentation. Use these combined with `get_member` to provide HUD feedback on quests. As for an in-game journal, you are intended to use the keys of the quest, steps, and goals with Godot's `tr` functionality to get any descriptions.

## Integrating With Your Game

How you do it is up to you, but how *I* would do it is:
- Have a bunch of general goal keys and events for anything that may be called more than once - for example, whenever I pick up an item, I would register an `pick_up_item` event with the item's name passed into the filter. Then, I would add a `pick_up_item` goal to some steps across the game, and set the filter to different item names as appropriate. This would only trigger anything that is looking for that filter.
- If I need to pick up 2 kinds of items in one step, I would probably add several "channels" like `pick_up_item_1` and `pick_up_item_2` to get around the fact that all goals in a step must have a unique key.
- Any unique goals don't have collision problems, and probably don't need to have filters or anything.
- There is no built-in quest rewards system. You handle that yourself, since it's tied into inventory management systems. I would either add rewards via dialogue, or create some sort of quest:rewards table that the game would cross-reference with the quest ID and dole out rewards.