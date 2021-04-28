## Prerequisites

In order to run the DK64 Randomizer program and patch your DK64 ROM, you must have Python (version 3.6 or later) and Lua (version 5.1 or later) installed on your computer. You also must have a program called Beat downloaded to apply a BPS file to your DK64 ROM for patching setup. (This only needs to be done one time, any subsequent games you generate from DK64 Randomizer will use the setup rom you generated the first time.)

[Click here](https://www.python.org/downloads/) to go to the Python download page.

[Click here](https://github.com/rjpcomputing/luaforwindows/releases) to go to the Lua download page.

[Click here](https://www.romhacking.net/utilities/893/) to go to the Beat download page.

If for whatever reason you are not able to install either Python or Lua on your computer, 5 BPS files with various settings have been pre-generated and included in the "Demo Patches" folder. You will still need Beat to apply these BPS files to your DK64 ROM.

## Using the Randomizer Script

Once Python is installed, you can download the program from the [main code page](https://github.com/2dos/DK64-Randomizer) on GitHub, click the green "Code" button and then download the ZIP (or open one of the other listed methods if preferred). Double click "GUI.py" and the main window will open.

The script currently has two tabs with various options to select from. Hover over the options for a description on what each one does. Once you are satisfied with the selected options, click "Generate Game" at the bottom of the window. A popup window will appear saying the game was generated if successful (or if you entered an invalid option, it will tell you why) and two files called "settings.asm" and "spoilerlog.txt" will appear in the root folder. Do not modify or open settings.asm; you can open spoilerlog.txt for an overview of the options you selected as well as the log of anything that was randomized. Note that "settings.asm" and "spoilerlog.txt" get overwritten every time you use the program; save them as a different filename and/or move it to a different folder if you want to keep them archived on your computer.

## Set Up Your DK64 ROM for Patching

This step only needs to be done once. Using Beat, apply the file in the root folder called "DK64 Rando Setup Patch.bps" to your DK64 ROM and name the output file "randoSetupDK64.z64". Put this file in the folder called "asm2gs".

## Generating the Randomized DK64 ROM

Run "ROM_Generator.py", which is located in the "asm2gs" folder. A Python terminal window will open. **Do not close this window. It will auto-close once the rom is generated.** A DK64 Randomizer ROM called "DK64_Randomizer.z64" will have appeared in the "asm2gs" folder. You can then load the ROM using your desired emulator or console. Note that "DK64_Randomizer.z64" gets overwritten every time you use the program; save it as a different filename and/or move it to a different folder if you want to keep it archived on your computer.