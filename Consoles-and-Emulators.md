The DK64 Randomizer is able to be played on many different consoles and emulators. We will list more emulators in here as we test them; both ones that are recommended and ones to avoid.

# Supported

## N64

The DK64 Randomizer is confirmed to work with any Everdrive version 2.5 and above. This includes 2.5, 3, X5 and X7. No special setup is needed, just simply drop the ROM into its SD card and load it as normal.

Everdrive version 2.0 and lower will likely not work due to early versions having various issues with DK64. 

The 64drive likely works but has not been tested.

## Wii U VC

The DK64 randomizer works via inject on Wii U VC. Instructions on how to set up a Wii U VC inject can be found [on Ballaam's DK64 Practice ROM website](https://theballaam96.github.io/practicerom/install.html?guide=wii_inject).

## Emulator (PC) - Bizhawk DK64 Edition

At this time, the ONLY emulator the DK64 Randomizer we have tested properly is Bizhawk. DK64 has a special build of Bizhawk, which you can download [here](https://github.com/theballaam96/BizHawk-dk64Edition/releases/tag/DK64-0.1). The game otherwise doesn't save on normal Bizhawk builds.

The main issue with Bizhawk is a graphical spiking bug that hasn't been properly fixed, but does have a workaround. Go to Tools -> Cheat Code Converter, insert the following 2 line cheat code (the description can be whatever) and then hard reset the game:

`8161963C 0000`

`8161963E 0000`

## Project 64 3.0

[Project 64 3.0](https://www.pj64-emu.com/public-releases) introduced several changes that fixed several problems with DK64 emulation that older versions had. By default, Project 64 should detect that Donkey Kong 64 is the game being played when a DK64 randomizer ROM is loaded. However, there are still adjustments that need to be made to make it fully playable with DK64 Randomizer. 

1. Go to Options -> Settings to access the settings menu.
2. **Uncheck** "Pause emulation when window is not active" and **uncheck** "Hide advanced settings."
3. Click "Advanced." Change the "VI refresh rate" value to **1488**.
4. Click "Plugins." Ensure "GLideN64" is the selected video plugin.
5. Click "Config: DONKEY KONG 64." Change "Default save type" to **16-kbit EEPROM**.
6. Click "Recompiler." **Uncheck** "Advanced block linking."

# Needs Testing

## Wii - Not64

The DK64 vanilla game was not released for Wii VC, therefore WAD injections will not be supported. However, Not64 (the Wii N64 emulator) has been reported to work with DK64 romhacks and will require more testing before we can support it. This emulator likely suffers from Mupen build issues with DK64, but will be the closest thing to accurate emulation for Wii players.

## Emulator (Android) - Mupen64 Plus FZ

Mupen64 Plus FZ is the recommended emulator if you are playing on Android. Mupen64 Plus FZ setup will be added to the wiki soon. This emulator likely suffers from Mupen build issues with DK64, but will be the closest thing to accurate emulation for mobile players.

## Retroarch (or other Mupen-based Emulators)

Mupen-based emulators such as Retroarch may or may not work well with DK64. We will need players to test out DK64 randomizer on Retroarch and other Mupen emulators. Any emulators that have the graphical spiking bug as mentioned earlier that supports cheat codes should attempt the cheat code fix.

# Do not use

## Project 64 versions 0, 1 or 2

Old versions of PJ64 have game breaking bugs such as random void outs and warping across the map. Please use 3.0 or above.

## Bizhawk

Use the specific DK64 build of Bizhawk instead; you will not be able to save the game otherwise.