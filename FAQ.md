## FAQ

### Is this ToS friendly

Unlike HRtoVRChat, yes, **HRtoVRChat_OSC** is ToS friendly. It does not modify the VRChat client in *any* way, and uses VRChat's built-in OSC 
feature to work.

### There's references to old HRtoVRChat files/media. Should I be concerned?

No, since this is the exact same system, just not with modifications, this tool and all references on the GitHub page are safe to use.

### The app quits as soon as I open it!

Make sure you have set all values in your `config.cfg` file, and everything is correct. Read the Config section above for more information.

### How do I use launch arguments?

Open a cmd window, navigate to where your `HRtoVRChat_OSC.exe` is located with the [cd](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/cd) 
command, type `HRtoVRChat_OSC.exe ` following the launch argument(s) you want to use. (separated with a space)

### Pulsoid FAQs

While both HypeRate and Pulsoid were affected by their respective API changes, only Pulsoid's setup has changed. First, the old Pulsoid/API config value is **removed**. Now, there's two ways to migrate.

**Method 1** - Official Sockets

Please see [this wiki page](https://github.com/200Tigersbloxed/HRtoVRChat_OSC/wiki/Upgrading-from-Pulsoid-to-PulsoidSocket)

**Method 2** - Third-Party Sockets *(Not Recommended)*

> ___
> ## ⚠️ PULSOID METHOD 2 WILL BE DEPRECATED SOON! ⚠️
> 
> Please look into upgrading to PulsoidSockets! The old method of using WidgetIds will be deprecated in a future release! There will be no support provided for users using Method 2!
> 
> https://github.com/200Tigersbloxed/HRtoVRChat_OSC/wiki/Upgrading-from-Pulsoid-to-PulsoidSocket
> ___

Set `hrtype` to `pulsoid` and set `pulsoidwidget` to your Pulsoid widgetId.

To get your widgetId, go to your Pulsoid dashboard, go to the Widgets tab, hit Configure on any widget (I recommend the default one), and copy the long string of characters after the last slash in the URL (red/highlighted in attached image)

![widgetId](https://cdn.discordapp.com/attachments/887159486677151814/937249892995326012/unknown.png)

### The Config says "Loaded Config is null! Cannot continue"

This means that a config was not found in your `HRtoVRChat_OSC` container for the UI app (only). Please make sure the software is updated and that you have run it at least once.

### I found a bug/issue with the program

Report a bug/issue on the [issues page](https://github.com/200Tigersbloxed/HRtoVRChat_OSC/issues) 

**DO NOT ASK FOR SUPPORT ON THE ISSUES PAGE**

### I need help/support

Use the [discussions board](https://github.com/200Tigersbloxed/HRtoVRChat_OSC/discussions) or join the 
[discord server](https://discord.gg/WF3B2r4xby)