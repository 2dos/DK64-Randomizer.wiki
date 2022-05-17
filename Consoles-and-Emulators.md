The DK64 Randomizer is able to be played on many different consoles and emulators. We will list more emulators in here as we test them; both ones that are recommended and ones to avoid.

# Supported

## N64

The DK64 Randomizer is confirmed to work with any Everdrive version 2.5 and above. This includes 2.5, 3, X5 and X7. No special setup is needed, just simply drop the ROM into its SD card and load it as normal.

Everdrive version 2.0 and lower will likely not work due to early versions having various issues with DK64. 

ED64 Plus (the spinoff Everdrive not built by Krikzz), which will boot and run the game, has experienced excessive crashing issues in testing. Your mileage may vary.

The 64drive likely works but has not been tested.

## Wii U VC

The DK64 randomizer works via inject on Wii U VC. Instructions on how to set up a Wii U VC inject can be found [on Ballaam's DK64 Practice ROM website](https://theballaam96.github.io/practicerom/install.html?guide=wii_inject).

## Bizhawk (DK64 Edition)

[Bizhawk (DK64 Edition)](https://github.com/theballaam96/BizHawk-dk64Edition/releases/tag/DK64-1.0) is a special build of Bizhawk specifically for DK64 randomizer. The game otherwise doesn't save on normal Bizhawk builds. This is the recommended emulator for playing DK64 Randomizer.

## Project 64 3.0

[Project 64 3.0](https://www.pj64-emu.com/public-releases) introduced several changes that fixed several problems with DK64 emulation that older versions had. By default, Project 64 should detect that Donkey Kong 64 is the game being played when a DK64 Randomizer ROM is loaded. However, there are still adjustments that need to be made to make it fully playable with DK64 Randomizer. 

1. Go to Options -> Settings to access the settings menu.
2. **Uncheck** "Pause emulation when window is not active" and **uncheck** "Hide advanced settings."
3. Click "Plugins." Ensure "GLideN64" is the selected video plugin.
4. Navigate to the Project64 3.0 directory on your computer (usually in the C drive in the Program Files x86 folder). Go to the Config directory and open _Project64.rdb_ in notepad or another text editor. Add the following code to the bottom:

**[DONKEY KONG 64-C:45]**
**Alt Identifier=69696969-69696969-C:45**
**RDRAM Size=8**

**[69696969-69696969-C:45]**
**Internal Name=DONKEY KONG 64**
**Status=Compatible**
**Counter Factor=1**
**Culling=1**
**Emulate Clear=1**
**Primary Frame Buffer=1**
**Save Type=16kbit Eeprom**
**Linking=Off**

# Needs Testing

## Wii - Not64

The DK64 vanilla game was not released for Wii VC, therefore WAD injections will not be supported. However, Not64 (the Wii N64 emulator) has been reported to work with DK64 romhacks and will require more testing before we can support it. This emulator likely suffers from Mupen build issues with DK64, but will be the closest thing to accurate emulation for Wii players.

# Do not use

## Project 64 versions 0, 1 or 2

Old versions of PJ64 have game breaking bugs such as random void outs and warping across the map. Please use 3.0 or above.

## Retroarch

Retroarch cannot save DK64 save files and therefore is not recommended for use with DK64 randomizer. In addition, the cores have various issues with the way the game is rendered:
- The Mupen core has the usual ugly graphical spiking bugs that exist in basically every other Mupen-based emulator.
- The ParaLLEI core does not have the graphical spiking bugs, but instead has various graphics that don't properly load when you are far away (objects are just black shapes) or simply dont load at all.

## Bizhawk, or any other unmentioned Mupen-based emulator, including most mobile emulators

Use the specific DK64 build of Bizhawk instead; you will not be able to save the game otherwise and will likely experience game-affecting graphical glitches.
