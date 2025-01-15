# Understanding Strimble

In the core of Strimble there is a simple sequence:
`Trigger -> Action -> Steps`

`Trigger` is the source of an event. It can be a chat message, a timer, a hotkey, a command, etc. One `trigger` can trigger one `action`.

`Action` is the task that can be run. One `action` can be triggered by multiple `triggers`, and they are like reusable blocks to build your streaming enrichment. For example, you can have the same action to greet first-time chatters and followers on Twitch.

Each `Action` can have any number of `steps`. While an `action` is like a container, a `step` is what actually performs some operation: play a sound, reply in the chat, trigger a source in OBS, wait for a few seconds, etc. Steps in the action are executed in order, top to bottom. Generally, the next step is only executed when the previous one has finished, but there are exceptions.

> Always save your changes! If you add triggers/actions/steps and just close the program without saving, all your changes will be lost!

# Basic usage

## Adding a trigger

1. go to Triggers page
2. right-click on the type of action you want to add
3. select `Add...` from the menu
4. fill in the fields. They can vary from trigger to trigger, but there are the common ones:
  * `name`: how it is displayed
  * `action`: what to run when this event happens
  * `enabled`: to trigger or not to trigger
5. click `OK`

## Editing a trigger

Right-click a trigger and select `Edit...` or double-click it. You can also enable/disable and delete a trigger from the right-click menu.

## Adding an action

1. go to Actions page
2. right-click on a group in the left pane
3. select `Add...` from the menu
4. fill in the fields
  * `Name`: how it is displayed
  * `Group`: which group it is put into. Can be an existing group or a new one; if it is not existing yet, it will be created.
  * `Description`: how it is displayed but longer
  * `Queue`: which action queue to use. More on these in the Advanced Usage section below.
  * `enabled`: to run or not to run
5. click `OK`

## Editing an action

Right-click an action and select `Edit...` or double-click it. You can also enable/disable and delete an action from the right-click menu.

## Adding steps to an action

1. Go to Actions page
2. Select an action from the left list
3. Right-click anywhere on the right pane labeled `Steps`
4. Choose an action from the menu. They are grouped together for better navigation.
5. Fill in the details
6. Click `OK`

## Assigning an action to a trigger

Edit a trigger and select (or type manually) the `action` name into `Action` field.

> If the action is not found by the name, it will be reset to empty. Fill it with an existing action!

## Editing an action step

1. Go to Actions page
2. Select an action from the left list
3. Double-click on the step you want to edit, or right-click it and select `Edit...` from the menu. You can also delete or clone a step from the same menu.

To reorder the steps, select a step you want to move and click the Up or Down buttons on the right.

## Failed steps

When a step has failed to execute, the action is dropped, and all subsequent steps in that action are not executed.

# Advanced

This is not strictly required for day-to-day usage, but may be useful for some complex scenarios.

## Action Queues

Each action can use a queue to run. If an action is running and another action on the same queue is started by a trigger, this second action will be `queued`, waiting for the current action to finish. You can utilize this to extract long-running actions (like some long sounds, or those that use `delay`s inside) into a separate queue so they don't interfere with immediate actions like simple chat command replies. This can also be used the other way around, if you don't want your sounds to overlap, use the same queue for all your sound actions.

## Action Context

When an action execution is started, a context for this execution is created. Initially it is populated with some values by a trigger. Some steps can read and write to the context, and you can utilize this to first extract some data from a step (get the follower's avatar URL, for example), store it in a variable in the context, and use in the next step (to show it in OBS). Listing all the possible variables is out of scope for this page, there will be a separate section in the docs.

## Variables

> TBD
