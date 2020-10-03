Hello! So you've agreed to test out this whole beta thing! 

# Here's how to do this

1. Shut down Foundry if it's running.

2. You'll need to locate your system and world files. Unless you've changed the default locations, they should be at 

**Windows:** %localappdata%/FoundryVTT/Data/

So if your Windows username is SolarBear, it should be on C:\Users\SolarBear\AppData\Local. It may be a hidden folder, though, so you'll need to enable seeting it, see this: https://support.microsoft.com/en-us/help/4028316/windows-view-hidden-files-and-folders-in-windows-10

**MacOS:** ~/Library/Application Support/FoundryVTT/Data

**Linux (in order of availability):**

* /home/$USER/.local/share/FoundryVTT/Data
* /home/$USER/FoundryVTT/Data
* /local/FoundryVTT/Data

3. Back up your world files! IF you intend to use an existing world for testing, just make a copy of its folder inside the `Data/worlds/` and save the copy elsewhere. If you're going to use a test world built from scratch, this is not necessary.

4. In the `systems` subfolder, remove the `numenera` folder, you'll be able to reinstall it normally afterwards.

5. Restart Foundry.

6. Once back in the Foundry interface, go to the Game Systems tab and click Install System. In the next window, copy-paste this URL in the Manifest URL field at the bottom: https://raw.githubusercontent.com/SolarBear/Numenera-FoundryVTT/effort-test/system.json

7. Either create a new world using the Numenera system or enter the world you intended to use for testing.

You're now able to test !

# What changed ?

Every single roll function related to PCs (eg. roll button for attributes, skills, etc. ; skill/ability/weapon macros) in the game no work in the following way:

* Click: a standard roll. The only notable difference is that I've removed any shenanigans about adding skill levels and such the value. The chat message simply tells what task level you've succeeded at: the rest of the math is up to you!
* Ctrl+Click: this is where the new voodoo magic happens. The dialog is fairly self-explanatory (or so I hope!).

## What works (ie. should work)

* Opening the dialog should pre-select whatever you used to make it show up (eg. you selected the Perception skill, it shuold be pre-selected along with its related stat)
* Adding Effort is optional
* Edge should be taken into account
* Using an ability should subtract its cost from your pool
* Using effort should subtract its cost from your pool

##  Missing/incomplete stuff

I'm aware of the following missing features and bugs:

* No handling for automatic successes or failures (eg. task level <= 0 or >= 7)
* Damage bonus from Effort
* Effort on initiative rolls (that one's going to have to wait an upcoming release, it's not going to be trivial... :( )
* Bug: on Mac OS, the dialog will not open since a PC's Ctrl key and a Mac's CMD key are different beasts

# Okay, I'm done testing! What now?

1. Come back to your Foundry data files.

2. Remove the numenera folder from the `systems` subfolder.

3. Restart Foundry.

4. Reinstall the Numenera system from the list of available systems, not from the Manifest URL.

You should be good! Now the only step left is to send me your comments, requests and bug reports.