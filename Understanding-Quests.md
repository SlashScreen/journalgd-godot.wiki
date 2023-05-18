A `Quest` is an ordered list of steps a player must accomplish. It is made up of small units called `Steps`. Each `Step` is in turn made up of `Goal`s, which is another word for "objectives".  
A step should be a single objective of your quest, and each goal is something the player needs to do to complete that step. For example, a quest structure may look something like this:
**Quest: The Infestation**
   1) Get rid of the rats in the basement
      * Kill **rats** in the basement (10)
   2) Investigate the source of the infestation
      * Search for **clues** (3)
   3) Search the weird cave behind the bookshelf
      * Search the **cave**
   4) Kill the Rat Master
      * **Rat Master** slain (1)
   5) Report your findings
      * Talk to **Rat Hater George**

Quests track progression by Registering Events, which is simply a trigger for a specific goal to change its state in some way.

Let's take a closer look at each part:

## Quest Engine

## Quest

## Step

![image](https://github.com/SlashScreen/journalgd-godot/assets/12375239/9067782f-d27b-4255-b625-b0cdd91319a7)

Steps are a collection of goals, and some tags that determine the behavior for this step. First, let's look at each property.
* Step name: The name of this step. this is required.
* Step type: The type of the step, which will determine its behavior.
    * All: This is the default type, and says that all goals must be met to continue to the next step.
    * Any: Any goal must be met to continue to the next step.
    * Branch: This allows for splitting quests. The number of output ports will change depending on how many goals are present; the ports represent each goal, in order. When a goal is completed, the quest will move to the step connected to the corresponding port for the completed goal.
* Is starting step: Whether this step is the first step for this quest. This is technically optional, but it is strongly recommended that you set this for one of the steps, because otherwise it will choose the first step you added as the starting step, which may cause unintended behavior. Having multiple will also cause unintended behavior.
* Is last step: Whether this is the last step of a quest. When the step is complete, it will mark the quest as complete. At least one must be present for a quest to ever be marked as completed. There can be multiple of these without issue.
* Below is a list of goals.

The step has ports to connect them to other steps. Left is input from other steps, right is output (the next step in the line).
The X button deletes the quest.

## Goal

![image](https://github.com/SlashScreen/journalgd-godot/assets/12375239/0671e0db-2da2-46d2-b72d-3f7b9974af33)

* Goal name: The key for this goal, used to register events. A step should not have 2 goals of the same name, but multiple steps can have goals of the same name.
* BaseID and RefID: These are artifacts of the intended use case for JournalGD being a plugin for [Skelerelams](https://github.com/SlashScreen/skelerealms). These are optional filters for the goal- for example, if you wanted to have a "kill enemy" quest, you can have a goal called "enemy_killed", and then pass in what kind of enemy was killed, like "rat". You can have multiple goals all over your quests called "kill_enemy", but only this one accepts "rat", but another could accept "spider".
* Amount: The amount of times this event must be registered/triggered to be marked as complete. For example, you may have to kill 10 rats. If you want the player to do something without a quantity, like "talk to Rat Hater George", simply set it to be 1.
* Only while active: Whether this goal can only be triggered while the step is active. This should probably be turned on by default, but there are some cases where it's useful- for example, if a player enters a dungeon with a unique item in it and collects it before the quest to get it is started, the player may softlock the game if they are expected to go get it, but have already gotten it. Having the event to get the unique item completeable at any time can help avoid this.

The delete button removes this goal.