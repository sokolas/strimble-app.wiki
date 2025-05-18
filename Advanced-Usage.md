# Advanced

This is not strictly required for day-to-day usage, but may be useful for some complex scenarios.

## Action Queues

Each action can use a queue to run. If an action is running and another action on the same queue is started by a trigger, this second action will be `queued`, waiting for the current action to finish. You can utilize this to extract long-running actions (like some long sounds, or those that use `delay`s inside) into a separate queue so they don't interfere with immediate actions like simple chat command replies. This can also be used the other way around, if you don't want your sounds to overlap, use the same queue for all your sound actions.

## Action Context

When an action execution is started, a context for this execution is created. Initially it is populated with some values by a trigger. Some steps can read and write to the context, and you can utilize this to first extract some data from a step (get the follower's avatar URL, for example), store it in a variable in the context, and use it in the next step (to show it in OBS). Listing all the possible variables is out of scope for this page, there will be a separate section in the docs.

## Variables

> TBD