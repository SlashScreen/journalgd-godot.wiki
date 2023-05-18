## Adding the Quest Engine

Simply add a QuestEngine node to your scene, and when the game stars, call `load_quest_objects()`. This will load all the saved quest objects into a node tree beneath QuestEngine. Save a singleton reference to it somewhere for use later.

## Using the Engine

The quest engine performs operations by passing in a **quest path**, which is in the format of "quest_name/step_name/goal_key". The last two parts of the path are optional.
There are two main ways of interacting with the quest engine: triggering and querying.

### Querying

Often, you may want to get information about an item from the quest system, or ask about its status. There are a few ways to do this.
`get_member(path)` will get you the node representation of a part of the quest system.
`is_member_active`

### Triggering/Registering



## Saving and Loading

## Writing Quests

When you finish writing your quest, save it to the directory defined by the project setting `journalgd/quests_directory`. By defualt, this is `res://Quests`. If you don't see it, click "Advanced settings".

## UI

## Integrating With Your Game
