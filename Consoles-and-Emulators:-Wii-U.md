This article covers how to run DK64 Randomizer on the Wii U utilizing homebrew

# Setup Instructions

The DK64 randomizer works via inject on Wii U VC. To do so, follow these instructions:
1. Set up Aroma by following [this](https://wiiu.hacks.guide/#/aroma/getting-started) guide
2. Once Aroma is set up, use the homebrew app installer to install NUSspli Lite
3. Go find the sigpatches module and add it to Aroma
4. Go to injecting and select "Do pack" to start the injection
5. Open [PhacoxsInjector](https://gbatemp.net/threads/release-phacoxs-injector-nes-snes-n64-gba-nds-for-wii-u.554521/)
6. Click `Choose` and select your modified ROM that has been converted with any of the above methods
7. Add the Wii U "Common Key" on the settings tab. We cannot provide this for you
8. Click `Load Base` and select the [DK64 Base](https://cheapergamer.co.uk/wii-u-usb-helper-guide/).
9. Go to Config file and select the `.ini` [file](https://phacoxcll.blogspot.com/2019/09/archivos-ini-de-la-consola-virtual-de.html).
10. Select the install folder on your FAT32 SD Card. Your SD card will also need the following folders correctly set up:
    - apps
    - hax chi
    - Nintendo
    - saves
    - wiiu
11. Put the SD card in the Wii U and install the randomizer rom via NUSspli Lite

# Valid OS Versions

Versions other than the latest version of the Wii U OS have issues running DK64 Randomizer and have been known to cause stability issues.

| Wii U Region   | OS Version |
| -------------- | ---------- |
| US             | 5.5.6      |
| Europe & Japan | 5.5.5      |

# Troubleshooting

## I'm getting a "your emulator setup is wrong" error on the main menu
This is due to an error you made in the injection process. Make sure to include the `.ini` file

## My injection failed
This is due to an error you made in the injection process. Make sure to include the common key.

## I'm getting a weirdly glitchy camera or frequent crashes
This is due to an error you made in the injection process. Make sure to include the config file