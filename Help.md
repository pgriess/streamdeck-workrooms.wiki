If you need help with the Workplace Rooms Stream Deck plugin, you've come to the right place!

Below are some common problems that people have run into and how to address them. If you see a white message like "E1" on one of your aciton buttons, take a look at the [[errors|Errors]] page for how to fix the problem. Finally, if you don't see your issues listed in either of these places, [[report a bug|Bugs]] and I'll try to help out.

## All of my actions are dark / disabled

![Disabled camera](https://github.com/pgriess/streamdeck-workrooms/raw/main/assets/state_camera_none%402x.png)

This means that the plugin believes you are not currently on a call. The dark icon is meant to indicate that the action is disabled.

This can happen for a variety of reasons

* You are not currently on a call. In this case, there's nothing for the action to do.
* You are on a call, but in a non-Chrome browser.

## One of my icons is dark / disabled

![Disabled camera](https://github.com/pgriess/streamdeck-workrooms/raw/main/assets/state_hand_none%402x.png)

If only one of your icons is disabled, but the others are active this means that the current call doesn't support the given action. For example, calls with fewer than 3 people do not support the raise hands feature and as a result there is no button on the webpage.