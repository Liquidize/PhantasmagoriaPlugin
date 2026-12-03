# Phantasmagoria

Release builds of Phantasmagoria, a Dalamud plugin that lets the hosts of a roleplay venue dress a house and its yard with lights, atmosphere and furnishings, shown only to guests who choose to join.

This repository holds the packaged plugin and the file Dalamud reads to install it. These are early testing builds.

## Installing

1. In game, open Dalamud's settings with `/xlsettings` and go to **Experimental**.
2. Under **Custom Plugin Repositories**, add this address, tick it as enabled, and save:

   ```
   https://raw.githubusercontent.com/Liquidize/PhantasmagoriaPlugin/main/repo.json
   ```

3. Open the plugin installer with `/xlplugins`, search for **Phantasmagoria** and install it.
4. Type `/phantasm`, open the **Lantern** section and press **Link this plugin**. Sign in with Discord in the browser that opens and follow the steps there.

## Using it

- `/phantasm` opens the main window.
- `/phantasm playbill` shows who is changing what you see, and lets you leave.
- `/phantasm off` restores the real world at once; `/phantasm on` allows scenes again.

Nothing is changed for you until you join a venue, and you choose which kinds of change you allow.
