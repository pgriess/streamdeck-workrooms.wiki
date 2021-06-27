# E1

The plugin was unable to invoke the helper script to query the browser.

This is often due to Chrome having "Allow JavaScript from Apple Events" disabled in the View->Developer menu.

If this option was already enabled and you are still seeing this error, look in the `~/Library/Logs/streamdeck-workrooms.log` log file for further details and consider [[reporting a bug|Bugs]].

# E2

The plugin is unable to determine the current status of the action on the current call.

The plugin works by looking at the names of the buttons on the webpage and these can be different for different users. For example, users in the USA may see different text than users in Portugal. This is not something that you can fix yourself, but if you send me some information, I can fix it and update the plugin.

Please [[report a bug|Bugs]] and, in addition to the usual information, include the following additional information

On an active Workplace Rooms call, select the View->Developer->JavaScript Console menu item. Run the following code into the console and send the results. This should be something like "Turn Off Camera!Mute Microphone!Test Speaker!Settings!Close!Submit!Submit". Note that the specific words will likely be different, e.g. if your language is not English.

```
Array.from(document.querySelectorAll('button')).map((n) => { return n.textContent; }).join('!');
```