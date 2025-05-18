This is not strictly required for day-to-day usage, but may be useful for some complex scenarios.

# Action Queues

Each action can use a queue to run. If an action is running and another action on the same queue is started by a trigger, this second action will be `queued`, waiting for the current action to finish. You can utilize this to extract long-running actions (like some long sounds, or those that use `delay`s inside) into a separate queue so they don't interfere with immediate actions like simple chat command replies. This can also be used the other way around, if you don't want your sounds to overlap, use the same queue for all your sound actions.

# Action Context

When an action execution is started, a context for this execution is created. Initially it is populated with some values by a trigger. Steps can read and write to the context, and you can utilize this to first extract some data from a step (get the follower's avatar URL, for example), store it in a variable in the context, and use it in the next step (to show it in OBS). Listing all the possible variables is out of scope for this page, there will be a separate section in the docs.

# Outputs and Variables

Most steps can have an `output`, the result of the step execution. It varies from step to step, and is described for each step in the `output` section of the corresponding wiki page. That output is what is saved to the variable, if `save to variable` textbox is not empty. Here's an example on how to get the last game a twitch user was streaming:
1. Create a new action
2. Add a new `Get channel info` step
3. Enter `$user.id` (this value will be filled by the trigger)
4. Click `More...` in the step dialog
5. In `Save to variable` field enter `channel_info`
6. Click OK to save the step
7. Add another step, `Send Twitch Message`
8. In the message field enter `$channel_info.game_name`
9. Click OK to save the step

Now assign this action to any Twitch related trigger (for example, create a new comand trigger), and see how it works.