# V1.5
### Fresh Website
- **New Presets**: Season 1 Level Order Race Settings (aka Spike's settings) preset has been added, as well as a preset with just the quality of life changes offered by the randomizer.
- **New Website UI**: Revamped UI scales better on various screen sizes. The spoiler log has also had a revamp to be easier to interpret for everyone.
- **Getting Started**: New Getting Started tab dedicated to applying presets and providing resources.
- **Setting Strings**: Settings Strings for exporting and importing settings.
- **Caching**: Your ROM will be cached by the website after uploading it. No more choosing your ROM file every time you enter the site. Additionally, the past 10 seeds generated will also be cached.
- **Cosmetics**: You can now select your own cosmetics after applying a patch file.
- **Code Alert**: If the randomizer code has been updated since you loaded the site, the website will produce an alert to let you know of this.
- **Performance Updates**: Generally improved performance, load times, and responsiveness.

### New Randomizers
- **Dirt Patch Location Shuffling**: This shuffles dirt patch locations across the seed while keeping the distribution between levels consistent.
- **Shop Location Shuffling**: Candy's shop in Factory might be at Snide's instead. Shops are only shuffled within levels so you don't get multiple of one shop.
- **Cross Kong Purchases**: Any Kong can buy any other Kong's moves. For example, you might have Chunky purchasing Rocketbarrel.
- **Kasplat Location Shuffling**: Kasplats locations are picked from a large set of hand-picked location. Each Kong still has one per level, but where was the Kasplat?
- **No Logic**: For those feeling brave. I hope you know what you're doing.
- **Shuffled Helm**: The order and number of rooms required for Helm can be randomized.
- **Crown Randomizer**: Crown enemies have been decoupled from the enemy randomizer and have multiple difficulties to pick from.
- **Randomize Pickups**: Pickups (ammo, crystal coconuts, oranges, etc.) are randomized. There is a weighting to it so not everything ends up as film.

### New Options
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

### Quality of Life Upgrades
- **Troff 'n' Scoff Indicator**: An audio indicator is added for when you reach the required colored banana count for Troff N' Scoff in a level
- **Auto Key Turn Ins**: Keys are automatically turned in without having to return to K. Lumsy, opening lobbies instantly.
- **Fast Warps**: The bananaport animation is sped up significantly.
- **D-Pad Display**: Icons will appear on your HUD showing who you can tag to, what ammo you currently have toggled, or functionality to show your current blueprint & total colored banana count.
- **Tag Anywhere Improvements**: Tag Anywhere has been optimized to speed up the delay between tags after item collection.
- **Misc Changes update**: The weather in various levels has been removed to reduce lag and improve stability. Extreme lag when taking a photo on some emulators has been removed as well. A full list of what "Misc Changes" does can be found on [the wiki](https://github.com/2dos/DK64-Randomizer/wiki/Feature-Explanations#misc-changes).
- **Strong Kong in Ice Maze**: This difficult banana is easier should you have Strong Kong. A strong kong barrel has been placed next to the entrance.
- **Emulator Warning**: If you have an incorrectly set-up emulator, a warning will appear on the main menu informing you of this, suggesting you look up [the wiki guide](https://github.com/2dos/DK64-Randomizer/wiki/Consoles-and-Emulators).

### Improved Cosmetics
- **Kong Coloring**: Kongs, Rambi and Enguarde can now be any RGB color, whether random or user-selected.
- **Beaver Bother Klaptrap**: The Klaptrap model you play as in Beaver Bother can be swapped with some other interesting models

### Other Changes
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

### Bug Fixes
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