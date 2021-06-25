If you need help with the Workplace Rooms Stream Deck plugin, you've come to the right place!

Below are listed common problems that people have run into and how to address them. If you don't see your problem listed here, email me at [pgriess@std.in](mailto://pgriess@std.in) and I'll try to help out.

## Some of my actions have a weird question mark badge

![Hand with question mark badge](https://github.com/pgriess/streamdeck-workrooms/raw/main/assets/state_hand_unknown%402x.png)

If you see this, it means that the plugin is unable to determine the current status of the action on the current call. The plugin works by looking at the names of the buttons on the webpage and these can be different for different users. For example, users in the USA may see different text than users in Portugal. This is not something that you can fix yourself, but if you send me some information, I can fix it and update the plugin.

Please send the following information to [pgriess@std.in](mailto://pgriess@std.in)

* Browser in which you're access Workplace Rooms (e.g. Chrome, Firefox, etc)
* OS (e.g. macOS, Windows, etc)
* On an active Workplace Rooms call, select the View->Developer->JavaScript Console menu item. Run the following code into the console and send the results. This should be something like `"Turn Off Camera!Mute Microphone!Test Speaker!Settings!Close!Submit!Submit"`. Note that the specific words will likely be different, e.g. if your language is not English.

```
Array.from(document.querySelectorAll('button')).map((n) => { return n.textContent; }).join('!');
```

## My icons stay dark all the time

![Disabled camera](https://github.com/pgriess/streamdeck-workrooms/raw/main/assets/state_camera_none%402x.png)

This means that the plugin believes you are not currently on a call. The dark icon is meant to indicate that the action is disabled.

This can happen for a variety of reasons

* You are not currently on a call. In this case, there's nothing for the action to do.
* You are on a call, but in a non-Chrome browser.
* You are on a call in Chrome, but have not enabled "Allow JavaScript from Apple Events" in the View->Developer menu.