**Other languages:** [[中文|Home (中文)]], [[Deutsch| Home (German)]], [[Bahasa Indonesia|Home (Bahasa Indonesia)]], [[Polski|Home (Polish)]], [[Русский|Home (Русский)]]

Public test server available at **104.131.93.87**. This server is being actively developed, so it may go down or be restarted at times.

Be sure to delete your WFC profile or save file before connecting to the server or else it will give you an error when you connect. For DS, an Action Replay DS(i), flashcard or emulator is required. For Wii/Wii U, your console must be able to run homebrew.

### Troubleshooting
If you have any issues connecting to the server and get an error code, take a look at the [[Troubleshooting]] page to see what they mean.

***

# Nintendo DS/DSi/3DS/2DS Configuration
1. Make sure you are using the right Action Replay DS(i) code ([see below](#action-replay-dsi)) or you have patched your ROM with the WfcPatcher ([see below](#rom-patcher)).
2. Go to Nintendo Wi-Fi Connection Setup. Do not use the System Settings but start up an online-enabled game.
3. Choose "Options".
4. Choose "Erase Nintendo WFC Configuration". (See picture 1.) This will allow you to make a new Friend Code on the new server for all games. This only has to be done once per console, not per game.
5. Set up a new wireless access point connection.
6. Set "Auto-obtain DNS" to "No" and insert **104.131.93.87** into both "Primary DNS" and "Secondary DNS". Leave "Auto-obtain IP" on "Yes". (See picture 2.)
7. Save your settings and exit the menu.

![Picture 1](http://i.imgur.com/DurhBxs.png) ![Picture 2](http://i.imgur.com/x7dfPVw.png)

#### Action Replay DS(i)
Action Replay DS(i) codes are the most 'legal' method to bypass server verification. These will allow retail cards to connect to the new server. You will need an Action Replay DS(i) or flashcard to use these. For now, you will also need the ROM of the game you want to use. Note that some games are incompatible and require a different patching method to be used.

1. Download Prof. 9's WfcReplay v0.7 (requires .NET 4.0): https://github.com/Prof9/wfcreplay/releases
2. Drag and drop the ROM file onto `WfcReplay.exe`.
3. Use the code from the text file that was created in the same folder as the ROM.

#### ROM patcher
If you can't or don't want to use Action Replay cheats, you can patch your game directly.

1. Download the most recent version of WfcPatcher: https://github.com/AdmiralCurtiss/WfcPatcher/releases
2. Drag and drop the ROM file(s) onto `WfcPatcher.exe`.
3. Use ROM file that now has (AltWfc) at the end of its filename.

#### NitroHax (3DS)
Note: this is for 3DS users who have custom firmware and have the ability to install CIA files.

1. Download PokeAcer's premade cheat file: https://raw.githubusercontent.com/PokeAcer/wiimmfi-cheatcodes/master/cheats.xml  
AND (if your game is not included in this cheats file)
* Generate an Action Replay code for your desired game using Prof. 9's WfcReplay v0.7 (requires .NET 4.0): https://github.com/Prof9/wfcreplay/releases  
and use the generated code to make a custom `cheats.xml`.
+ NOTE: In order to make a custom `cheats.xml`, you will need the game ID, on top of having to edit an XML file. It is recommended to download PokeAcer's file and edit the name, id, and cheat.
2. Download the latest release of NitroHax (NitroHax.cia ONLY): https://github.com/ahezard/NitroHax3DS/releases
3. Place both files on the root of your SD card.
4. Install and delete `NitroHax.cia`.
5. Launch NitroHax from the main menu.
6. Select your game from the list (if it is not automatically selected) and use the <kbd>A</kbd> button to enable a cheat. Once enabled, press <kbd>START</kbd> to launch the game. Once open, do not open the WFC settings, as it will remove the enabled cheat.

***

# Nintendo Wii/Wii U Configuration
**NOTE:** You must have a homebrew-capable Wii/Wii U to use the custom server; i.e., the Homebrew Channel must be installed (note that this voids your warranty). You must also delete any previous saves you have in a game. Ways around this might be possible in the future, so please make a full backup of your save data before deleting it if possible.

### General configuration
Regardless of the method chosen to boot your games the following steps are required for connection:
1. Go to the Wii/Wii U Internet settings and choose the connection you're using.
2. Set "Auto-obtain DNS" to "No".
3. Insert **104.131.93.87** into "Primary DNS" and "Secondary DNS".
4. Save Settings and perform a connection test. It should succeed. On the Wii U, you can choose "End" to skip the connection test.

### Playing via Disc
Install [brainslug](http://save-nintendo-wifi.com/brainslug.zip) to your SD card.
* Extract it to the root folder of the SD card (it doesn't seem to work from a USB drive.)
* Start Brainslug via the Homebrew Channel and insert the game you want to play when prompted.

### USB Loader
**USB Loader GX** has a built-in solution for enabling connections to custom servers located under the loader configuration settings menu.
* Find the "Private Server" option and change the associated value to "No-SSL".

Alternatively you can use the following Ocarina code (thanks to FIX94 on GBAtemp for making this code): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)

***

If you have questions or can't get a game working, you can join us in [#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc).