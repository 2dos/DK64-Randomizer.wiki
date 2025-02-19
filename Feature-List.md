# V4.0
## Gameplay
- Added collision on top of the Ice Maze in DK's 5 Door Igloo
- Re-added Visiting Banana Fairy as a check when you start with Camera/Shockwave
- Additionally, Banana Fairy Reward can now be peeked at the first visit of BFI
- Made the rewards for Lanky's and Tiny's checks in Production room not spawn until you slam the switch
- Galleon Top of Lighthouse switch level is now dependant on which level it's in rather than always being a green switch

## Item Randomization
- Shopkeepers can be toggled to be found as items
- The ability to Climb can now be found as an item instead of started with
- Hints can be toggled to be found as items instead of always on Wrinkly doors
- The Starting Move selector has been completely reworked to enhance flexibility in starting moves
- Ice Trap frequency can be customized
- Continuous tweaks and improvements to the item placement algorithm

## Location Randomizers
- Colored Bananas can be shuffled by level
- Additionally, Colored Bananas can now be found in DK Isles
- Bananaport locations can now be shuffled, and they can be shuffled by level
- Level entry portals (DK Portals) can be shuffled to random locations
- Dos' Doors has been added as a variant of Vanilla Door Shuffle
  - One T&S portal will be placed per level
  - One hint door will be placed in each lobby
  - The remaining vanilla T&S portal locations in each level will have a hint door
  - Japes, having fewer T&S portals than the other levels, use two custom locations: one at the start of the level and one in the Hive area

## Global Randomizers
- Enemy sizes can be randomized
- K. Rool phases can be found in place of T&S bosses and T&S bosses can be found in place of K. Rool phases
- Helm can be shuffled outside of Level 8 in Level Order shuffles
- Helm can be shuffled out of its vanilla location in LZR shuffles
- The Prison, the Llama Temple, and the Tiny Temple are now eligible entrances to shuffle in most LZR settings
- Random Puzzle Solutions now has multiple difficulty levels
- Added Phasefalls and Moontails to glitch logic selector

## Overworld Settings
- The Ice in Tiny Temple, the entrance to the Treasure Room, the ice walls in Caves, and the doors inside the Castle Crypt are now toggleable in Remove Barriers
- You can now set a Random Win Condition. To complement this, many new Win Conditions can be manually set for various collectibles at arbitrary thresholds.
- The "Complete the DK Rap" win condition has been added. This requires you to collect items associated with the DK Rap:
  - Donkey Kong
    - Coconut
    - Strong Kong
  - Diddy Kong
    - RocketBarrel
    - Peanut
    - Guitar
  - Lanky kong
    - Orangstand
    - Baboon Balloon
    - Trombone
  - Tiny Kong
    - Mini Monkey
    - Pony Tail Twirl
    - Climbing
  - Chunky Kong
    - Barrel Throwing
  - The Fridge
    - Cranky
    - Peanut
    - Pineapple
    - Grape
    - Orange Throwing
    - Coconut
- Each Kong can be set to Krusha individually for an up-to-5 Krusha run

## Difficulty Settings
- Added a toggle for ice traps dealing damage on pickup
- Added Mirror Mode, where every map in the game is mirrored. Enter at the risk of purging your muscle memory.
- Added toggle for Hard Mode: Shuffled Jetpac Enemies, where you may see enemies from various levels of Jetpac
- Added toggle for Hard Mode: Lower Max Refill Amounts, where you will have a tighter cap on oranges/film/ammo/etc.
- Added toggle for Hard Mode: Strict Helm Timer, where (if you need Helm) Snide will be required because your Helm timer starts at 0!
- Added toggle for Hard Mode: Angry Caves, where the stalactites in Caves will rain destruction upon you
- Added toggle for Hard Mode: Donk in the Dark World, where light sources are few and far between
- Added toggle for Hard Mode: Donk in the Sky, where very little ground is rendered
- Combine Donk in the Dark World and Donk in the Sky for the Memory Challenge!
- Hard Bosses can now be toggled individually
- Added Beta Lanky Phase as a Hard Boss option. Shoot a Balloon to lure K. Rool instead of playing your Trombone

## Progression Settings
- Added Chaos B. Lockers, where B. Locker can require items other than GBs. Adjust the cost of your most expensive B. Locker with the Chaos Ratio from 1-100, where the value corresponds to the % of that item that will be required. For example, a Chaos Ratio of 25 would have a maximum GB B. Locker of 50 (25% of 200).
- Added the ability to choose how many Pearls the Mermaid needs for her reward
- Separated the requirements of Balanced Phases into two parts, the Blast requirement for DK Phase and the Slam requirement for Chunky Phase (which is now customizeable)
- Adjusted the Helm Key Lock to account for Helm not always being Level 8. Now the key will correspond to Helm's place in the level order. In non-complex Level order shuffle, this toggle also forces Key 8 to be in the eighth level.

## Quality of Life
- Added a Misc Setting: Remove Galleon Ship Timers, where the timers to enter both Galleon shipwrecks can be added/removed
- Added a Misc Setting: Japes Bridge Permanently Extended, where the spiral ramp around the mountain spawned by the Peanut switch will stay extended indefinitely
- Added toggle to have slain enemies in Battle Arenas reduce the time remaining in the Battle Arena
- Added the ability to toggle how many Bonus Barrels you must beat in each Helm Room. Zero means you only need to play the instrument to clear the room.
- Item Reward Previews now includes dirt patch contents
- Things that used to explode very loudly (fireballs, the whole crusher room) have been made quieter

## Hints
- Multipath hints now includes a path to Free Kongs. Any item on the path to any Kong will be hinted as such.
- Added the ability to choose what items progress you towards progressive hints
- Entrance hints have been entirely reworked to point at entrance you will need to traverse to beat the seed.
- Progressive hint acquisition curve has been drastically changed
  - For those not interested in the math, the aim of the new curve is to increase the effort needed to get the first few hints, but decrease the jump from batches 8 to 9, and 9 to 10, given that batches 9 and 10 give less hints
  - For those who love math (the good folks), the new formula is cost = (14/30 * cap) * cos(π * (1 + ((index ^ 1.7) / (35 ^ 1.7)))) + (16/30 * cap)

Keep up with all things Hints in [All About Hints on our wiki!](https://dev.dk64randomizer.com/wiki/index.html?title=All-About-Hints)

## Cosmetics
- Added the ability to randomize enemy colors
- Added the ability to randomize the head sizes of many models
- Added the ability to randomize and customize the color of GBs
- Fire and Shockwave sparkle colors can be randomized
- Added an option for a "smoother" camera, closer to how the Banjo-Tooie camera controls
- Added in-game song name display
- Added in-game statistics at the end credit
- Arena names can now be randomized from a selected list of names
- A statistics screen has been added to the end sequence, which displays:
	- % time played as each of the 5 kongs
	- Amount of tags performed
	- Amount of photos taken
	- Amount of times caught by kops
	- Amount of enemies killed
- Paintings can now be altered with cosmetic packs by placing png images in a specific folder. [See our wiki for details.](https://dev.dk64randomizer.com/wiki/index.html?title=Creating-Cosmetics-Data-packs) Files can be any size, but it's recommended to have the images be larger than 128x128px for a better experience. It's best you have multiple images in this folder so that you have variance in your paintings. This affects:
  - The paintings in Castle Museum (which are reused in some cabins)
  - The paintings in DK's treehouse
  - The painting of DK Isles that's present in Snide's HQ and Japes Lanky Cave
- The T&S Portal texture can be altered in the way in your cosmetic pack in a similar way, see the link above
- The loading zone transition silhouette can also be altered in a similar way

## Plandomizer
The first version of the plandomizer has been enabled. Some things you can do with the Plandomizer include:
- Manually place items into certain locations
- Choose your starting Kongs
- Choose your level order
- Choose what locations you can find bosses in
- Choose what K. Rool Phases you will end your seed with
- Plan certain custom locations

This *very* powerful tool requires extensive knowledge to use to its fullest extent, but can be easily used for smaller tweaks. Go bananas!

## Misc
- Website backend has been overhauled to load at lightning speeds
  - Plando is not yet a part of the overhaul, so expect some slow down on the site when you enable plando
- Fixed a number of crashes

# V3.0
## New Hints
- **Multipath**: A whole new rework to the hint system from 2.0 where a region check can hint multiple path items. Example below:
	- "Something in the Outer Isles is on the path to Keys 7 and 8 and K. Rool vs. Chunky and Diddy."
	- ONE item in the Outer Isles will be on the path to Key 7, Key 8, Chunky's K. Rool Phase, and Diddy's K. Rool Phase
	- That one item will ONLY be on the path to those Keys/Phases meaning that it will not lead to Key 4 or Tiny's K. Rool Phase
- **Direct Item Hinting**: Instead of your standard hints with paths and Way of the Hoard, this new hint system will directly tell you where your moves and keys are. This hint system will also tell you some other important hints such as Helm and Krool Phases. This hint system will prioritize which moves you need, but it can give you useless moves. It is up to you to figure out which moves you need. For Example: Looking for Simian Spring? Try looking in Forest with Chunky
- **Advanced Item Hinting**: Same functionality as above, but instead of telling you the specific move, it will instead hint the Item type. For Example: Looking for kong pad moves? Try looking in the Giant Mushroom Insides.
- **Spoiler Hints**: This is an independent hint system from the Wrinkly doors. Your spoiler log will contain a "Spoiler Hints" section that will reveal some information about the seed that may help you as you explore. This "Spoiler Hints" section will be in the spoiler log regardless of whether or not you checked the Generate Spoiler Log option. This makes these hints viable for racing, if you were wondering. One small quirk: training moves count as Isles! Spoiler Hints come in two forms. Vials, and Points
	- **Vials**: The levels of Keys, Kongs, and vials are hinted. Vials include their color.
	- **Points**: Inspired by other randomizers, each world is assigned a point value based on its contents. The value of each category of items provides can be customized on the website.
	- **Tracker**: This Hint system works with OnlySpaghettiCode's Track-o-Matic Tracker which can be found [here](https://github.com/Brian0255/Track-O-Matic/releases/latest)
- **Progressive Hints**: You can now unlock your hints with Golden Bananas instead of going through each lobby. You can select how many GBs it costs to unlock your last hint.
- **Dim Solved Hints**: This option will dim any hints that you have acquired the item to. (This won't be enabled in any Racing Preset)
- **New Hint Type Changes**: There are now a few changes made to the types of hints you can see:
	- **Region Potion Counts**: You can now get hints that tell you how many potions are in a region. These potions can very from very important to bait potions
	- B. Locker and Troff & Scoff hints are now removed from filler hints
	- You can no longer find more than 1 K. Rool/Helm Order Hint in a seed.

## **NEW** Major Features
- **Melon Crate Randomization**: With popular demand, Melon Crates are now added into the Item Pool! You can now find all your favorite items such as a suspiciously looking Gloden Banane in one of these boxes!
- **Melon Crate Shuffler**: In addition to above, you can now find Melon Crates in Wacky Places such as Underwater.
- **Hard Mode**: Spice up your DK64 Randomizer experience with new difficulty toggles, such as lower fall damage threshold and all water is lava!
- **Start without Simian Slam**: You can now start a DK64 Seed without a single Slam Move
- **Dropsanity**: Ever wanted to shoot a Zinger and it drop Key 4? Well now you can with Dropsanity! Most enemies that can respawn have been added to the item pool. You can tell if they have an item if they have a sparkling effect on them. This adds 289 checks into the game.
- **Switchsanity**: Various pads and switches across the game have been randomized, resulting in different requirements to reach certain areas. For example, the pad on top of the llama cage can be any instrument pad, not just guitar. You can also pick between having all switches enabled or just the Monkeyport/Gorilla Gone pads randomized. A full list of switches can be found [here](https://dev.dk64randomizer.com/wiki/SwitchsanitySwitches)
- **Random Settings**: Ever wanted to play a seed without knowing what settings you choose? Well, now you can with this new feature. There are 4 options to choose from:
	- [Easy](https://dev.dk64randomizer.com/wiki/RandomSettingsEasy.html)
	- [Standard](https://dev.dk64randomizer.com/wiki/RandomSettingsStandard.html)
	- [Difficult](https://dev.dk64randomizer.com/wiki/RandomSettingsDifficult.html)
	- [Difficult with Quality of Life Shuffle](https://dev.dk64randomizer.com/wiki/RandomSettingsDifficultWithQolShuffle.html)
- **Fungi Forest Day/Night Rando**: Tired of always starting Fungi Forest at Day time? Worry no more, because with this feature, you can now customize how you want to start Fungi Forest. Five new options have been added:
	- Day Time Start (Vanilla)
	- Night Time Start
	- Random Start
	- Dusk: All Time based gates are now open irregardless of whether its day or night
	- Progressive Time: Time will now advance progressively. Each cycle is around 5 minutes long and only progressives when you're in Forest Outdoors.
- **Galleon Tides**: You can now choose what Tide level you want to start Galleon with. You can pick from High, Low, or even Random.
- **Pincode Number Rando**: The Door Combinations for Diddy's R&D Room will now be randomized with Puzzle Rando Enabled.
- **Music Overhaul**: Cosmetic Packs now accept a new type of file `.candy`. This file contains the song binaries and a bunch of other data for filtering. This means the songs you pick will only show up in appropriate places. Additionally, you can now pick a percentage of Vanilla Music that can appear in your seeds.
- **Rambi and Enguarde Bonus Barrels**: The Rambi and Enguarde Arena has been added to the minigame pool. Rambi Arena requires 100 points, Enguarde Arena requires 125. Enguarde Arena logically requires diving to complete
- **Training Barrels**: The Four Training Barrels you see at the start of a Vanilla Game are now added to the Bonus Barrels Pool. Try not to get 2%ed with Oranges 😉
 
## Minor Features
 - **Custom Location Update**: Arenas, Dirt Patches, and Melon Crates now share the same list of possible location (With a few exceptions). A full list of all available locations can be found [here](https://dev.dk64randomizer.com/wiki/Custom-Location-Lists.html)
 - **Starting Move Selector**: You can now pick what moves you want to start with.
 - **Starting Kong Selector**: You can now also pick what Kong you what to start your seed with.
 - **Quick Fungi Transition**: Fungi Forest's Time of Day transitions have been heavily reduced
 - **Global Instrument**: All Kongs now share the same amount of Instrument Energy rather than it being separate based on the Kong
 - **Fast Pause Transition**: Pause Transition no longer take 5-10 Business days to Transition between Screens. This has been sped up by a factor of 10
 - **Item Acquisition**: You can now see where you have obtained items in the Pause Menu.
- **Delayed Spoiler Log Release**: You can now choose to release your spoiler log after a certain period of time if you wanna race or just not look at the log until after you finish the seed.
- **Hint Region Pause Screen**: No longer will you be confused on what hint region you are in. When you pause the game, you can see what Hint Region you are in. Example: [Region Hint](https://discord.com/channels/463917049782075395/559837132428935170/1203096476239134770)
- **Junk Bosses Begone**:  Every boss is now guaranteed to have an item on it.
- **Mystery Menu is back**: The Cheats toggle from the mystery menu is now always available.
- **No Hard Minigames**: A new toggle has been added to remove Hard Variations of minigames in the Minigame Pool.
- **New Multiselectors**: Remove Barriers and Faster Checks now have Multiselectors so you can pick and choose what Barriers/Checks you want turned on.
- **Random Helm Door Improvements**: Random Helm Door requirements have been split into 3 separate random options:
	- [Easy]( https://dev.dk64randomizer.com/wiki/Random-Helm-Door-Changes.html#easy)
	- [Medium](https://dev.dk64randomizer.com/wiki/Random-Helm-Door-Changes.html#medium)
	- [Hard](https://dev.dk64randomizer.com/wiki/Random-Helm-Door-Changes.html#hard)

## Cosmetics
- **Music Selection**: Users can now choose which songs they want to appear in specific locations, using the UI in the new Music tab.
- **Music Exclusion**: A new setting to make certain music not play
	- Transformation Songs such as Mini Monkey or Hunky Chunky
	- **Sub Areas**: Going through sub areas will not change the song being played, It will, however, be played if you go through a Loading Zone and enter back
	- Pause Menu
	- Wrinkly Doors
- **Crosshairs**: Crosshair for guns/cannon barrels (etc) now has a black outline to aid visibility. Additionally, the color of the crosshair is now impacted by colorblind mode. 
- **Random Menu Background**: The Background on the Main Menu now has Random Textures applied to it Example: [Region Hint](https://discord.com/channels/463917049782075395/559837132428935170/1203096476239134770)
- **Krusha now Exists**: Krusha's moves will have a Krusha twist to them, and the kong name will in most cases be replaced with Krusha's name
- **New Cosmetic Options**: All random model-related settings have been merged into one "Random Model Swaps". It has 3 options to choose from:
	- **Off**
	- **Random**
		- 50% chance that the tomato in Caves looks like the regular one
		- 50% chance that the tomato in Fungi looks like the ice one
		- Peril Path Panic fairy/Teetering Turtles Turtle model rando. The model chosen for the Peril Path Panic fairies will also be reflected with the fairies that you see in the End Sequence.
		- Random Klaptrap colors in Beaver Bother, Searchlight Seek and Peril Path Panic
	- **Extreme**:
		- All things from "Random", plus all that is below
		- 50% chance the Aztec/Caves races are against the rabbit
		- 50% chance that the Fungi race is against the beetle (will also change the NPC in Chunky 5DI)
		- Random model for the Klaptrap in Beaver Bother
- **T&S Visual Indicator**: Added a Visual Indicator for when you have enough Colored Bananas to fight the Boss
- **Additional Color Options**: Added the ability to customize the Color of DK's Tie, Tiny's Hair, and Lanky's Fur.
- **Cosmetic Restoration**: Thanks to JXJacob, The Patch on Lanky's overalls and the "DK" on Donkey's Tie are now restored and work with custom colors.
- **Cannon Game Speed**: Holding A while in the Galleon Cannon will slow down the rotation speed, making it easier to control.
- **Vanilla K. Rool Requirements**: You can now only require Key 3, and Key 8 to spawn K. Rools Ship.
- **Press Start to Skip Cutscene**: There is now an option to press start to skip the cutscene if you wish to see the cutscene.

## Bug Fixes/Improvements
- **Bonus Barrel Fixes**: Bonus Barrels are now truly Random and the chance of a Barrel being rolled twice are no longer higher than inteded.
- **Starting Key Slider**: The Starting Key Slider has been updated to be more intuitive at a glance.
- **Japes Alcove Logic**: The Troff & Scoff portal alcove now requires Vines to reach if you don't have Advanced Platforming turned on
- **Chunky Phase Slam Hint**: Fixed a bug where Chunky Phase Slam hint wouldnt work 50% of the time.
- **Helm Hurry fix**: Fixed a bug where the bean would give the Helm Hurry bonus of Pearls.
- **Fake GB Restriction**: Added Aztec Diddy Gongs and Lanky Vulture to list of banned Ice Trap Locations.
- **Mushroom Interior CB Fix**: The Coordinates of the Colored Bananas on the ladders are now fixed so you do not need to jump off to grab them with Diddy or Tiny.
- **Helm Hurry Timer Increase**: Helm Hurry start time can now go as high as 65,535 seconds.
- **Japes Mountain Cutscene**: The "No Chimpy Charge" Cutscene has now been removed if you have Remove Cutscenes turned on.
- **Helm Fairies Ban**: The 2 fairies behind the second Helm door are now banned to have anything that is required for the Helm doors to unlock if you have Fairies in the Item Pool.
- **Stash Patch**: The Stash Snatch/Stealthy Snoop hybrid Minigame will only appear in seeds where both Stash Snatch and Stealthy Snoop are enabled.
- **Bounce Fix**: For the longest time, Ice Traps and Kong Items would have excessively high gravity applied to their bounce to fix a bug with their bounce function. This bug has now been fixed and those items will no longer bounce weirdly.
- **"Jacob Rolling Patch"**: [Jacob Rolling](https://clips.twitch.tv/VibrantBoredLasagnaKAPOW-HEe8AmUtB9dTtUsg) has been patched by resetting the speed back to walking speed if the player was previously moving than that.

## Other notes
- **New Presets**: Some new Presets have been added:
	- **Beginner Preset**: A new preset tailors to beginners of DK64 Randomizer. For logic tips and tricks, [Click Here](https://dev.dk64randomizer.com/wiki/Logic-Tips-and-Tricks.html)
	- **Hitlist**: A Kingdom Hearts II Style preset focused on completing the worst checks in the game. This preset uses OnlySpaghettiCode's Tracker: [Track-o-Matic](https://github.com/Brian0255/Track-O-Matic/releases/latest)
	- **KEVIN**: A preset created by KeiperDontCare. This preset has an All Keys Wincon with Key 8 **NOT** Locked in Helm. Also uses the same Tracker mentioned above.
	- **Treasure Hurry**: A preset created by Kamerson. This preset has Helm Hurry enabled where collecting items lowers the time. The goal is to either get the timer to zero, or to beat K. Rool.
- **Modified Presets**: Some presets have also been modified from the Master Branch:
	- **NSAK**: Full list of changes are mentioned [Here](https://dev.dk64randomizer.com/wiki/NSAK-Racing-Rules.html)
	- **Balanced LZR**: Added Fungi Dusk, Removed Custom Colored Bananas, and Added Progressive Hints.

## Changes that didnt get updated
- **Plandomizer**: This is not getting pushed to the Main Branch and is still staying on Dev Site until it's ready
- **Widescreen Hack**: This is also staying in dev as it is still being fixed. 

# V2.0
## Item Randomizer
- **Added Items / Locations**:
	-	Moves / Shops
	-	Golden Bananas (Including separation between tougher challenges and easier challenges to enable the user to avoid tougher, longer challenges like Caves Beetle Race)
	-	Battle Crowns / Crown Pads
	-	Blueprints / Kasplats
	-	Keys / Bosses
	-	Banana Medals / Medal Reward
	-	Company Coins / 8bit Minigame Rewards
	-	Kongs
	-	Fairies
	-	Rainbow Coins / Dirt Patches
	-	Bean / 2nd Anthill Reward
	-	Pearls / Galleon Pearl Chest
	-	Ice Traps (Slightly green Golden Bananas which rotate the opposite way. Picking them up will put you in a trap bubble and deal 1 damage).
	-	Junk Items (Melons which refills a melon slice-worth of health)
- **Related Changes**:
	- Bonus Barrel skin will now show the reward inside
	- The reward for defeating a boss will show above the boss door when you open it up
	- The reward for completing a crown will show in the background
	- The baboon blast courses in Fungi Forest and Crystal Caves will show a brief cutscene upon entrance which shows the bonus barrel, enabling the user to determine whether the course is worth completing.
	- Various lengthy tasks will now hint the item that you will obtain for beating the task
	- A cutscene will play upon talking to the Banana Fairy Queen (after obtaining the first reward) which will show what is behind the door that is opened by obtaining a certain amount of fairies

## More Randomizers
- **Location Randomizers**:
	- Wrinkly Doors
	- Troff 'n' Scoff Portals
	- Battle Crowns
	- Fairies
	- Colored Bananas
	- Coins
- **More Moves Added**: Training Moves (Diving, Vine Swinging, Oranges and Barrel Throwing), Camera and Shockwave have been added to Move Randomizer.'
- **Cross-Map Warps**: Additional modes for `Bananaport Randomizer`. Warps can now be paired with warps in other levels.
- **Arcade Level Order Rando**: The four stages in DK Arcade are now in a random order.
- **Random Starting Location**: You can now start almost anywhere in the game.

## Server and UI Updates
- **Server**: Huge revamp means that seeds will generate significantly faster than 1.5.
- **Patches**: Now works across version, meaning that patches generated on 2.0 will work on future versions.
- **Settings String Revamp**: Settings Strings have been overhauled to be more condensed and more adaptable to site updates.
- **Minor UI Updates**: Replaced randomization toggles with a dice icon.
- **More Selectors**:
	- Starting Keys: You can now select the exact keys you want to start with in your seed
	- Quality of Life (Misc Changes): You can now select which quality of life options you want to enable or disable that is part of the `Misc Changes` setting.
	- Enemy Rando: You can now select which enemies you want to add into the pool for enemy and crown randomizer.
	- Starting move count: The user can now pick how many moves they want to be given at the start of the seed. This can range from 0 to 40. As a result, the "unlock all moves" setting as this can be replicated by setting the starting move count to 40.
	- Colored Bananas: The user can now set the amount of colored bananas required to obtain the medal reward
	- Fairy Requirement: The user can now set the amount of fairies required to open the door inside Banana Fairy Island
	- Bananaport Randomization: The user can now select which levels will have the bananaport randomization setting applied
- **Advanced ROM Header**: Enables DK64 Randomizer to work and save on more emulators and platforms than before.
- **Greater Music Capabilities**: Custom Music can now be as large as 32kb instead of 16,512 bytes
- **Presets**: Presets have been altered to accommodate all of the new changes. This includes removing Season 1 settings, and replacing it with Season 2 settings.

## New Settings
- **Glitch Logic**: For glitch enthusiasts, you can now generate seeds which expect you to do particular glitches in certain locations to access locations and/or items earlier than you would be able to with glitchless scenarios. Additionally, you can select which glitches you would like to be in logic.
- **Helm Hurry Mode**: DK64, but we added a timer. You can customize the bonuses that are provided for obtaining certain items as well as the starting time. Try to beat as much of the game as you can.
- **File Screen Tracker**: The file progress screen will now display a whole host of information about the file, including the moves that you have.
- **Progressive Slam Switches**: Slam switches  can be tied to level order, so that red slam switches will always be in level 7 regardless of what level is occupied in that slot.
- **Extra Hints**:
	- Extra Hints have been added to hint the locations of very important items in the very late stages of the seed
	- The following extra hints have been added under the scenario of the player not having the move:
		- **Monkeyport**: Accessible by touching the lower monkeyport pad in DK Isles upon obtaining enough Golden Bananas to enter all of the first 7 levels.
		- **Gorilla Gone**: Accessible by touching the pad in Helm Lobby upon obtaining enough Golden Bananas to enter all levels.
		- **Simian Slam Upgrades**: Accessible by entering Chunky Phase without any slam upgrades.
		- **All Instruments**: Accessible by touching the pads in Hideout Helm, as long as the pad is spawned. These hints are only applied if the extra hint setting is set to "all"
- **Complex Level Progression**: A level order randomizer mode which disables a lot of measures that simple level order randomization uses to generate fair seeds.
- **Changes to existing settings**:
	- Faster Checks:
		- Mill Lever Puzzle is shortened from 5 levers to 3 levers
		- Jetpac will require only 2500 points to obtain the reward instead of 5000
	- Random Puzzle Solutions:
		- Mill Lever Puzzle will be randomized
		- Crypt Lever Puzzle will be randomized
- **Helm Doors**: The required item and amount of that item to open the two doors before getting Key 8 (or whatever item is placed there) can be changed or randomized, depending on the user's preferences.
- **Win Condition**: The user can change the trigger that will pull up the game's credits from the following list:
	- Beat K. Rool
	- Acquire Key 8
	- Obtain All Keys
	- Obtain All Fairies
	- Obtain All Blueprints
	- Obtain All Medals
	- Kremling Kapture: Take a photo of all enemies in the game. A checklist can be found [here](https://docs.google.com/spreadsheets/d/1nTZYi36dFaTB1XCgB7dJJffMsaKz-wOFmP5nDo8l3Uo/edit#gid=0).

## Difficulty
- **Tiny Phase**: Toe sequence is now randomized with hard bosses.
- **Smaller Shops**: Shops will have, at most, 3 items in them. This makes shops a little less overpowered in settings such as Item Rando
- **Hard Enemies**:
	- Kasplats will now have a 6% chance of shockwaving
	- Guards will have triple health
	- Spider Projectiles unfortunately needed to be removed because of the strange and bizarre crashes that they would end up causing, including corruption of the game's memory management systems.

## Cosmetics
- **Disco Chunky**: Optional cosmetic modifier for Chunky Kong
- **Krusha**: Now playable in Adventure mode by replacing a random kong or a kong of your choice. Pressing Z+B will allow Krusha to skate. In order to perform moves that normally require Z+B (Chimpy Charge, Orangstand, Primate Punch), you'll have to be below a certain speed. Krusha will fire out explosive limes instead of the replacement kong's ammo type.
- **Various cosmetic options randomized**: Klaptraps in Minigames, skybox colors and many more minor things have some cosmetic modifier applied.

### Pause Menu Overhaul
- **Level In-Game Time**: The game now stores and displays the in-game time played in a level.
- **Checks**: Added a screen which displays the checks that have been completed in game. For example, if you kill a kasplat which drops a key, acquiring the key will complete a kasplat check.
- **Hints**: Hints that have been read will now be added to the pause menu, which can be quickly re-read through the pause menu.
- **Moves Tracker**: The tracker from the file screen has been ported to the pause menu.

## Quality of life changes
### Optional Changes
- **Remove Cutscenes**: Removed over 250 cutscenes from gameplay, greatly speeding up the flow of the game for experienced players.
- **Vanilla Fixes Additions**:
	- The second race with the Fungi Forest Rabbit will now provide infinite crystals.
	- The Hideout Helm timer will now correctly pause when selecting an option in the pause menu that isn't "unpause"
	- A softlock will no longer occur upon entering a battle crown with Strong Kong
	- "Squawks with a spotlight" will behave slightly better
	- Fixes a bug where Tiny throwing a TNT Barrel from a pad would occasionally result in the TNT Pad moving along with the barrel.
- **Reduced Lag Additions**:
	- Anti-aliasing is disabled, improving the game's fps by as much as 4fps.
	- More weather effects have been removed.
- **Homing Balloons**: Homing Ammo will now home in on Balloons
- **Raise Fungi Dirt Patch**: The dirt patch hidden under some grass in Fungi Forest that was famously hidden until 2017 has been slightly raised to make it more obvious that it is there.
- **Kongless Hint Doors**: Kongless hint doors will remove the kong unlock requirement in order to read a hint
- **Fast Hints**: Wrinkly will now appear faster to enable quicker reading of hints.
- **Save K. Rool Progress**: K. Rool will now save the progress that is made during the fight. In other words, if you die in Tiny Phase (where Tiny Phase is the 2nd phase of the fight), re-entering the fight will put you back in Tiny Phase instead of the 1st phase.
- **Small Bananas always visible**: Makes colored bananas and banana coins always visible regardless of whether you have the kong unlocked
- **Brighten Mad Maze Maul Enemies**: Forces the enemies inside Mad Maze Maul to be full brightness regardless of their positional lighting conditions, making them easier to spot.
- **Remove Wrinkly Puzzles**: Makes all doors accessible in Fungi Lobby without spinning the wheel, removes the crystals in Caves Lobby, and places Chunky's wrinkly door behind feather door in Aztec Lobby.
### Non-Optional Changes
- The Tag Barrel near the mermaid palace has been shifted.
- The Lanky and Chunky balloons in Galleon have been shifted to fix some bugged loading.
- Guards will no longer spot players who are in a gorilla gone/strong kong/orangstand sprint state
- The bean is now permanently saved to your file upon collection
- Vines will now render as red and translucent if you have not obtained vine swinging
- More lives are given at the start of DK Arcade, meaning that you won't get a game over as often.
- The fairy that is behind the bars in the 5-Door Ship in Galleon has been relocated to not be behind the bars. Not only does this make this fairy easier to obtain, but it also makes it possible on some PC/Emulator configurations.
- Hints will now have text that is highlighted in various colors allowing the player to parse the hint quicker
- The lever puzzle in the Creepy Castle crypt will now have the numbers on the signs denoting the order which you are intended to pull the levers.
- Shop indicator will now display both the kong and the item that will be obtained from that kong

## Accessibility Changes
- **Remove Water Oscillation**: Removes water oscillation and the oscillation in the Seasickness ship and the Mech fish to reduce potential motion sickness
		- Additionally, the underwater items in Caves have been raised in accordance with this setting.
- **Inverted Camera Controls**: Option has been added to the options menu in-game to invert the direction the camera moves when moving the analog stick up or down.
- **Dark Mode Textboxes**: Textboxes can be optionally changed to dark mode for all dark mode enthusiasts
- **Kong Heads on Balloons**: Kong heads will be placed on balloons, making it easier to distinguish the kong assigned to a balloon in troubling lighting conditions.
- **Colorblind Mode**: Item colors and various other color-based elements will be altered to make them more distinguishable to users with various types of colorblindness. The user can input their type of colorblindness, which will affect what the altered colors are.

## Miscellaneous Changes	
- Autocomplete bonus barrels: Behavior has been modified so that it will only autocomplete once the barrel is visible.
- The boot messages which are shown during fast boot are randomized.
- Chunky Phase is not always the last phase in K. Rool. Likewise, DK Room is not always the first room in Helm.
- Kop Changes:
	- They will now drop crystals.
	- Kops will be momentarily distracted whenever they are playing with their walkie talkie. When distracted, the kop will have reduced visibility.
- The block elevators in Block Tower room in Factory now go up and down faster, and more randomly
- In Irondonk, the monkeyport pad to get to Helm Lobby is useable by every kong. Additionally, the Helm B. Locker will respond to all kongs.
- Cranky will now refill crystal coconuts, if you have a crystal coconut move.
- Item Collision has been overhauled to be significantly better with varied item sizes (notably the Golden Bananas in Galleon 2-Door Ship and the one hidden by the large rock in DK Isles) and items placed in specific locations which expose flaws with the vanilla game's collision system.
- Oranges will now be translucent if you do not have the orange throwing ability
- Tag Anywhere now buffers the input. In other words, if you pause, and hold either D-Pad left or right, upon unpausing, you will change kong instantly
- Shockwave & Camera can now be decoupled to be separate moves.
- The default value for the settings that can be set on the in-game main menu can be set on the randomizer website.
- Logo has been updated.

## Bug Fixes and other dev-related minutiae
- Fixed GetOut enemies in battle crowns occasionally crashing the game
- Many other crashes and bugs fixed.
- The stack trace screen (only visible when the game has crashed from an invalid operation) has been overhauled to yield more information. Hopefully you never see this change, but it helps us (the developers) debug and fix sources of crashes faster. Unfortunately, Wii U still doesn't render this.

# V1.5
## Fresh Website
- **New Presets**: Season 1 Level Order Race Settings (aka Spike's settings) preset has been added, as well as a preset with just the quality of life changes offered by the randomizer.
- **New Website UI**: Revamped UI scales better on various screen sizes. The spoiler log has also had a revamp to be easier to interpret for everyone.
- **Getting Started**: New Getting Started tab dedicated to applying presets and providing resources.
- **Setting Strings**: Settings Strings for exporting and importing settings.
- **Caching**: Your ROM will be cached by the website after uploading it. No more choosing your ROM file every time you enter the site. Additionally, the past 10 seeds generated will also be cached.
- **Cosmetics**: You can now select your own cosmetics after applying a patch file.
- **Code Alert**: If the randomizer code has been updated since you loaded the site, the website will produce an alert to let you know of this.
- **Performance Updates**: Generally improved performance, load times, and responsiveness.

## New Randomizers
- **Dirt Patch Location Shuffling**: This shuffles dirt patch locations across the seed while keeping the distribution between levels consistent.
- **Shop Location Shuffling**: Candy's shop in Factory might be at Snide's instead. Shops are only shuffled within levels so you don't get multiple of one shop.
- **Cross Kong Purchases**: Any Kong can buy any other Kong's moves. For example, you might have Chunky purchasing Rocketbarrel.
- **Kasplat Location Shuffling**: Kasplats locations are picked from a large set of hand-picked location. Each Kong still has one per level, but where was the Kasplat?
- **No Logic**: For those feeling brave. I hope you know what you're doing.
- **Shuffled Helm**: The order and number of rooms required for Helm can be randomized.
- **Crown Randomizer**: Crown enemies have been decoupled from the enemy randomizer and have multiple difficulties to pick from.
- **Randomize Pickups**: Pickups (ammo, crystal coconuts, oranges, etc.) are randomized. There is a weighting to it so not everything ends up as film.

## New Options
- **Activate Bananaports**: Either the Isles warps or all warps are activated from the start of the seed. The logic does take this into account.
- **Shuffle Puzzle Solutions**: Various puzzles throughout the game have been randomized. See [the wiki](https://github.com/2dos/DK64-Randomizer/wiki/Feature-Explanations#puzzle-solution-randomizer) for a full list.
- **Extreme Prices**: Prices so high you must start with shockwave!
- **Open Levels**: Some levels with annoying gates can have those gates pre-opened. The logic does take this into account.
- **Remove High Requirements**: Some areas that have prohibitively high and/or specific requirements to enter have skipped a step or two in the process of entry. For example the switches to enter Aztec's 5-Door Temple start spawned.
- **Fast GBs**: Particularly slow GBs have been sped up significantly. This includes things like making races 1 lap or doing more damage to the Mechanical Fish. A full list can be found on [the wiki](https://github.com/2dos/DK64-Randomizer/wiki/Feature-Explanations#fast-golden-bananas).
- **Randomize Medal Requirement**: Instead of having a set medal count, you can randomize the amount of medals needed to play Jetpac.
- **Bonus Barrel Customization**: You can now pick and choose the minigames that will appear in a seed.
- **Key 8 Door Requirements**: You can now require the door to Key 8 require one, both, or none of the coins typically required in vanilla.
- **Maximize Helm B. Locker**: Force the Helm B. Locker to be the maximum amount specified while still being able to randomize the rest.
- **Hard Bosses**: Some bosses will get a little bit harder or require you to fight them with unusual Kongs.
- **Shorter Bosses**: Ever feel like the boss fights are annoyingly long? With this option, you can shorten the boss fights to be roughly a minute shorter. Changes to the boss fights with this setting can be found on [the wiki](https://github.com/2dos/DK64-Randomizer/wiki/Feature-Explanations#shorter-bosses).

## Quality of Life Upgrades
- **Troff 'n' Scoff Indicator**: An audio indicator is added for when you reach the required colored banana count for Troff N' Scoff in a level
- **Auto Key Turn Ins**: Keys are automatically turned in without having to return to K. Lumsy, opening lobbies instantly.
- **Fast Warps**: The bananaport animation is sped up significantly.
- **D-Pad Display**: Icons will appear on your HUD showing who you can tag to, what ammo you currently have toggled, or functionality to show your current blueprint & total colored banana count.
- **Tag Anywhere Improvements**: Tag Anywhere has been optimized to speed up the delay between tags after item collection.
- **Misc Changes update**: The weather in various levels has been removed to reduce lag and improve stability. Extreme lag when taking a photo on some emulators has been removed as well. A full list of what "Misc Changes" does can be found on [the wiki](https://github.com/2dos/DK64-Randomizer/wiki/Feature-Explanations#misc-changes).
- **Strong Kong in Ice Maze**: This difficult banana is easier should you have Strong Kong. A strong kong barrel has been placed next to the entrance.
- **Emulator Warning**: If you have an incorrectly set-up emulator, a warning will appear on the main menu informing you of this, suggesting you look up [the wiki guide](https://github.com/2dos/DK64-Randomizer/wiki/Consoles-and-Emulators).

## Improved Cosmetics
- **Kong Coloring**: Kongs, Rambi and Enguarde can now be any RGB color, whether random or user-selected.
- **Beaver Bother Klaptrap**: The Klaptrap model you play as in Beaver Bother can be swapped with some other interesting models

## Other Changes
- **Boot Sequence**: Boot sequence has been shortened by about 60% with a nostalgic callback to your favorite 1990s operating system whilst you wait.
- **Improved Hints**: The hints system has undergone a major rework and should now be significantly more useful. This includes a hint inside Hideout Helm which provides the kongs used to fight King K. Rool.
- **Guards!**: K. Rool has sent out his police force. Watch out for Kops when enemies are randomized.
- **Beaver Bother**: Golden beavers have been added to Beaver Bother. They move faster but are worth 2 points.
- **Minigame Changes**: Enemy Rando has been extended to work with some minigames. Additionally, oranges are now enabled in minigames, allowing you to beat *that* Mad Maze Maul without shockwave.
- **Bonus Barrels**: Two Bonus Barrels have been slightly moved to improve the consistency of entry: Tiny's in Aztec Lobby and Diddy's in Factory Storage Room
- **Kong Buffs**: Barrel throw speeds have been improved for Kongs previously terrible at it, and DK's boat speed in Pufftoss has been buffed. This now allows some Kongs to fight bosses they could not before.
- **Fast Transform**: The transformation animation upon entering a barrel has been sped up significantly.
- **Extra Enemy Rando Changes**: Purple and Red Klaptraps will now be shuffled in with the harder enemies. Koshas have been removed from the pool for the Enemy Gauntlet Cabin in Caves. Enemy Speed Rando, Crown Rando and General Enemy Rando have been split into separate options.
- **Item Pickup as Transformations**: Rambi and Enguarde will now be able to pick up DK and Lanky's items respectively.
- **Isles Cranky**: This shop tucked away inside DK Isles can now sell you moves.
- **Caves Troff 'n' Scoff**: An extra Troff 'n' Scoff has been placed inside Crystal Caves which doesn't require any moves to access. This vastly improves seed generation success rates for Level Order Randomizer.
- **In-Game Time**: The ingame timer that is displayed on the file progress screen has been restored to vanilla behavior.
- **Ammo Swap Remap**: The ammo type swap funcitonality has been changed from "Hold L" to "Press D-Down to toggle".

## Bug Fixes
- **Vanilla Bug Fixes**:
	- Vine sequences have been recalculated to prevent situations where a kong misses a vine.
	- Tag Barrels now properly update all background variables
	- Rocketbarrel slow-turn glitch has been fixed
	- Falling off Mad Jack in a particular way will no longer make you fall off the elevator ride up.
	- The banana bunch inside the rock in Japes and the coins spawned by beating the first rabbit race in Fungi will always spawn as a Chunky bunch and Lanky coins respectively.
	- The phase reset plane in Mad Jack has been lowered.
	- The ice maze in Crystal Caves now responds to all kongs. No more cheating!
	- Guards no longer produce solar flare effects from their torches.
	- Diddy & Chunky's medals in Helm now are mapped correctly to their respective flags.
	- DK will no longer show up in the statistics portion of the pause menu if he isn't freed.
	- Fixed [Fake Production Room](https://clips.twitch.tv/SuperPlayfulMomRaccAttack-XIGy4D-zhChQe0EN)
	- The door to Frantic Factory Lobby has been solidified.
- **Text**: Textboxes will now auto-close (vanilla behavior) if the textbox has been produced outside of a lobby or shop. This fixes some bugs and crashes.
- **Music Rando**: Some songs in v1.0 when placed in certain slots would incorrectly loop or not loop. This has been fixed in 1.5.
- **Move Use Text**: The textbox that shows up after purchasing a move that instructs you on how to use the move now informs you about the correct move.

# V1.0

## Loading Zone Randomizer
- Two extra types
	- **Coupled (Formerly known as DKoupled)**: Going back through the loading zone where you entered brings you to the place you came from. Example: Entering the portal in Japes Lobby brings you to DK’s Ice Maze room. Exiting the Ice Maze Room brings you to Japes Lobby (from the DK Portal).
	- **Decoupled (Formerly known as DKhaos)**: No loading zone linking occurs

## Kong Randomizer
- **Shuffle Kongs**: Your starting kong may be different and all the other 4 kongs will be randomly placed amongst the 4 vanilla cage locations. Additionally, a random kong will be required to free them (for instance, Tiny could free Lanky in Japes)
- **Starting Kong Amount**: If you want a little bit of a head-start, you can change the amount of kongs you are initially provided, from 1 to 5.

## Move & Shop Price Randomizer

- **Move Randomizer**: Shuffle moves within the 19 available shops. Moves aren’t restricted to only being purchasable from the intended shop (eg. An instrument may be sold by Cranky).
- **Price Randomizer**: Randomize the prices of moves within a few presets:
	- **Vanilla**: All moves will be their vanilla price
	- **Free**: All moves will cost 0 coins
	- **Low**: Moves will mostly cost fewer than 5 coins
	- **Medium**: Moves will be a little more expensive
	- **High**: Moves will be pretty expensive. Coin hunting will be required

## Bonus Barrel Randomizer

- Bonus Barrels will have random minigames placed inside them, including the Snide’s Minigames and some unused ones. There are currently two modes:
	- **Regular**: All minigames will be considered. Some minigames will be banned in Helm due to difficulty
	- **Oops All Beaver Bother**: As the name suggests, every minigame will be beaver bother

## Boss Randomizer
- **Boss Kong Randomizer**: Hate always fighting Army Dillo as DK? With Boss Kong Randomizer, the game may want you to fight Army Dillo as Lanky. This also changes the order of kongs in the King Kut Out boss fight.
- **Boss Location Randomizer**: Bosses will be in different levels to where they normally are in vanilla. For example: Mad Jack (normally the boss of Factory) could be the boss of Crystal Caves

## Bananaport Randomizer
- Shuffles bananaports around their vanilla locations. This may yield useful results (such as a bananaport pair that takes you between the start of Aztec and the back of Aztec) or very useless results (such as a bananaport pair that takes you between two warps at the start of Isles).

## K. Rool Phases
- **Shuffle**: K. Rool Phases will be swapped around. For example, the order could go: Diddy, Tiny, Lanky, DK, Chunky. Chunky will always be the final phase
- **Length modifier**: Change the amount of phases you will need to complete to beat K. Rool

## Enemy Randomizer
- **Enemies types**: All of the enemies in the game can now be almost anywhere.
- **Enemy speed**: Each enemy spawner will now have a random speed assigned to it. You could get a very slow enemy, or you could get a very speedy enemy.

## Kasplat Randomizer
- Kasplats will be shuffled in amongst their vanilla locations. For example, in Helm Lobby, you could get a Chunky Kasplat (In the vanilla game, it’s a DK Kasplat)

## B. Locker and Troff ‘n’ Scoff requirement randomizer
- In the demo, you had to set the requirements for all 8 B. Lockers and all 7 Troff ‘n’ Scoffs. In V1, you will be able to randomize it and set a maximum value that the randomization is capped to.

## Difficulty Modifiers:
- **Damage Multiplier**: Choose between normal damage, double damage, quad damage and one-hit KO (12x damage).
- **No Heals**: Various in-game elements which normally fully refill health will not heal you anymore if this setting is enabled.
- **No Melon Slice Drops**: Enemies will no longer drop melon slices. The only chance you have of refilling health is limited to the melon crates if you have this setting and no heals on.
- **Kong Perma Death**: DK Isles has been afflicted with a terrible curse. If a kong dies, you will lose that kong forever. Lose all of your kongs and you will game over. You may be temporarily given a kong back to beat a boss, but that is all the grace you will get. To remove this curse, you must reach Hideout Helm and turn off the Blast-o-Matic. Do be careful though, turning on this setting and losing too many kongs may make your playthrough unbeatable.
- **Disable Tag Barrel Spawning**: If you have Tag Anywhere on, you can now disable Tag Barrels spawning

## Random Medal Requirement
- The vanilla game normally requires you to have 15 banana medals to play Jetpac. In randomizer, you can randomize this requirement.

## Random Race Coin Requirement
- Each race will have a random amount of coins you will need to collect. The amount of coins required can be seen with the HUD.

## Key Modifier
- Change the amount of keys required to spawn the K. Rool boss fight from 0 to 8. You can also toggle whether Key 8 will be required or not within your pool of mandatory keys.

## Cosmetics
- **Music Rando**: Randomizes the music within the game within 3 categories. Those categories being Background Music, Fanfares, and Events.
- **Kong Colors**: Randomizes the color of each kong within a shortlist of available colors.

## Miscellaneous Settings
- **Auto-complete Bonus Barrels**: If this setting is enabled, Bonus Minigames will instantly produce their golden banana as soon as you load the bonus barrel.
- **Open Lobbies**: Opens all lobbies in the game. This doesn’t turn in any additional keys
- **Wrinkly Hints**: If this setting is enabled, Wrinkly will provide exhilarating hints which may help you beat your seed. Then again, she may just tell you some useless knowledge.
- **Shop Hints**: If this setting is enabled, shop owners will provide a hint to what move you are being offered before you buy it
- **FPS Display**: Displays an FPS display at the bottom left of the screen
- **Warp to Isles Menu Option**: If enabled, on the pause menu, you will occasionally be provided an option to warp directly to DK Isles, therefore saving you a console reset in situations where you want to just head back to the start of Isles.
- **Helm Start Location**: There are three options on where you want to start Helm from:
	- **Vanilla**: You will start Helm from the beginning of the level
	- **Skip Start**: You will start Helm next to the lever in the Blast-o-Matic room with all of the roman numeral doors open.
	- **Skip All**: You will start Helm next to the Coin door with the Blast-o-Matic off.
- **Troff ‘n’ Scoff Portal Numbers**: Shows a number on the Troff ‘n’ Scoff portal with the amount of bananas left to turn into Troff ‘n’ Scoff in that level.
- **Shop Indicator**: Displays a series of faces of all the kongs who have a move purchasable in that shop. A “SOLD OUT” sign will appear if there are no moves left to purchase in that shop.

## Miscellaneous Changes
    
- **Shop owners**: They will now only sell you 1 move at a time
- **Moves**: They have been decoupled from their vanilla order. Therefore you can purchase Cranky’s special moves out of sequence should the seed dictate so
- **Vanilla bugs fixed**: “Fake Key” and “Helm Medals glitch” have been fixed as these two glitches are heavily detrimental to casual play.
- **Aztec Sandstorm & Castle Rain**: Both have been disabled to heavily reduce lag. Additionally, turning off the castle rain/lightning effects helps improve playability of Castle for those who have photosensitivity.
- **Speedy T&S Turn-ins**: Colored Banana turn-ins in Troff ‘n’ Scoff are now 4x faster.
- **In-Game Time**: Now displayed in H:M:S.ms format, and it removes all lag from IGT calculation to provide some additional balance between cross-console races
- **File Screen**: Displays some extra statistics including seed hash, moves obtained, keys obtained and blueprints obtained.
- **K. Lumsy Keys**: All keys you possess will be turned in at the same time and will skip their associated cutscene in Isles.
- **Homing Ammo**: If you have homing ammo, and you want to use standard ammo instead, you can hold L to use standard ammo instead
- **Krazy Kong Klamour**: No longer affected by lag, which should make playing this minigame on Wii U VC and some emulators a lot easier without pause buffering.
- **Sniper Scope**: No longer shows overlay, improving FPS from 20fps to 30fps. The crosshair for Sniper has been changed to yellow to better indicate when you have Sniper Scope.
- **Lowered requirements for freeing Aztec Kongs**: Llama Temple gun switches are pre-spawned (you no longer have to do the Baboon Blast course) and the Ice is already melted in Tiny Temple
- **Textboxes**: Will no longer close until you press B, making it easier to read important text.
- **Stack Trace**: If the game crashes (which we have done everything to prevent), the game will show a stack trace which is useful for debugging. (N64/Emu only. Wii U is weird)
- **Exit Softlocks**: Some exit locations have been slightly modified so that you are no longer softlocked if you come out of certain exits with insufficient progression
- **Dance Skips**: No longer occur in races, fixing some oddities surrounding dance skipping race golden bananas
- **Tag Anywhere**: Bunch of bug fixes surrounding this to make it a better experience
- **End Sequence**: Shows credits of all those who helped make V1 of DK64 Randomizer possible

# V0.1 Beta
## Level Order Randomizer
- Randomizes the order of levels. Hideout Helm will always be the last level (Unlock all kongs is forced on if this setting is enabled)
## Gameplay length Modifiers
- **B. Locker and Troff ‘n’ Scoff Requirement**: Change the requirements for each B. Locker and Troff ‘n’ Scoff in the game
- **Presets**: There are 4 presets which you can select which will change the requirements:
	- **Vanilla**: B. Lockers and Troff ‘n’ Scoffs are their vanilla amount
	- **Steady**: Gradual and consistent increments from one level to the next
	- **Half**: B. Lockers and Troff ‘n’ Scoffs are roughly half their vanilla amount
	- **Hell**: B. Lockers and Troff ‘n’ Scoff requirements are vastly increased.
## Miscellaneous settings
- **Unlock all Kongs**: Unlocks all kongs from the start of a new file
- **Unlock all Moves**: Unlocks all moves (excluding Sniper Scope) from the start of a new file
- **Unlock fairy camera/shockwave**: Unlocks the Banana Fairy’s reward (fairy camera and shockwave attack) from the start of the game
- **Fast Helm Start**: Starts Hideout Helm in the Blast-O-Matic Room with the roman numeral doors opened
- **Crown Door Open**: Opens the crown door in Helm by default
- **Coin Door Open**: Opens the coin door in Helm by default
## Quality of life features
- **Tag Anywhere**: Pressing D-Pad Left or D-Pad Right will change kongs between what kongs you have unlocked
- **First Time Text**: Most of the annoying first time text has been removed
- **Cutscenes**: Some of the unnecessary cutscenes are auto-skipped
- **Fast Boot**: The game skips the rap and DK TV upon boot
- **Story Skip**: Set to “on” by default