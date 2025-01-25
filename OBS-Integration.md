# Connecting

1. Enable Websocket in OBS: go to `Tools` > `WebSocket Server Settings` and check the `Enable WebSocket server` checkbox, then configure the port and password (if needed)
2. In Strimble, go to `OBS` page
3. Enter your address in the following format: `ws://ip:port`, where `ip` is your address (`127.0.0.1` if it's run on the same computer).
4. Click `Connect`
5. If everything is configured correctly, you'll see the Status changed to `ready` and a green check icon will appear next to the OBS page.
6. Check `Autoconnect` if you want Strimble to connect to OBS automatically. Autoconnect attempts to connect every 15 seconds, so it may take some time if you start OBS after Strimble.

> Don't forget to click `Save` when you've set everything up!

# Triggers

TBD; there's no OBS triggers as of now.

# Actions and Steps

> All actions: where possible, OBS items are identified by their names (scene name, source name, etc). Strimble retrieves the list of all available scenes and sources from time to time, but it doesn't keep track of the renaming. If you rename anything in OBS, it won't be reflected in Strimble automatically. You must find the actions/steps that refer to these modified items and change their names accordingly.

The following OBS-related action steps are implemented (you can find them in the `OBS` submenu when creating a new step):

## Set OBS source visibility

Shows or hides an OBS source.

Parameters:

* `scene`: scene name (can select from the list or enter manually)
* `source`: source name (can select from the list after selecting a scene or enter manually)
* `visible`: set the source state to Visible if checked, hide otherwise

Output:

TBD

## Send custom OBS request

Send a custom request (from [this list](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md#requests)).
Request ID is set automatically.

Parameters:

* `Request type`: requestType from the OBS docs
* `Request data`: requestData as JSON (with enclosing `{` and `}`)

Output:

* `d` from the response OBS message
