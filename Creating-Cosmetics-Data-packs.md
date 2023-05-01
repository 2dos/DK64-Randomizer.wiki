## Pack Formats

If you want to create your own cosmetic pack you need to adhere to the following format.

Within a zip file, eg: Pack.zip
```
bgm/
    - file1.bin
pickups/
    - file2.bin
events/
    - file3.bin
```

You can name the files whatever you want they just need to have been converted with the n64 midi tool and saved as a .bin file.
Currently we just randomly select from the whole list of files and will eventually allow specific song placement.

   

## Creating Custom music

### Video Tutorial
[![Video Tutorial - Creating Custom Music](https://img.youtube.com/vi/gvPjUqf4ju4/0.jpg)](https://www.youtube.com/watch?v=gvPjUqf4ju4)

### Additional notes specific to DK64 Randomizer
- From 2.0 onwards, DK64 Randomizer can support files as big as 32768 bytes instead of 16512. Additionally, compressed file sizes aren't a concern with regard to DK64 Randomizer.

## Custom Music Categorization
Music in DK64 is classed into 4 categories: BGM (Background Music), Pickups, Events, Other.

### Background Music
*Will play in the background in levels when walking around.*
- Jungle Japes
	- Jungle Japes (Starting Area)
	- Jungle Japes (Minecart)
	- Jungle Japes (Army Dillo)
	- Jungle Japes (Caves/Underground) (NOTE: Also plays in the seasick ship in Galleon)
	- Jungle Japes (Lobby)
	- Jungle Japes (Tunnels)
	- Jungle Japes (Baboon Blast)
	- Jungle Japes
	- Jungle Japes (Cranky Area)
- Angry Aztec
	- Angry Aztec
	- Angry Aztec (Beetle Slide)
	- Angry Aztec (Temple)
	- Angry Aztec (Dogadon)
	- Angry Aztec (5-Door Temple/5DT)
	- Angry Aztec (Lobby)
	- Angry Aztec (Tunnels)
	- Angry Aztec (Chunky Klaptraps)
	- Angry Aztec (Baboon Blast)
- Frantic Factory
	- Frantic Factory (Car Race)
	- Frantic Factory
	- Frantic Factory (Lobby)
	- Frantic Factory (Mad Jack)
	- Frantic Factory (Crusher Room)
	- Frantic Factory (R&D)
	- Frantic Factory (Production Room)
- Gloomy Galleon
	- Gloomy Galleon (Pufftoss)
	- Gloomy Galleon (Seal Race)
	- Gloomy Galleon (Tunnels)
	- Gloomy Galleon (Lighthouse)
	- Gloomy Galleon (2DS)
	- Gloomy Galleon (5DS/Submarine)
	- Gloomy Galleon (Treasure Chest)
	- Gloomy Galleon (Mermaid Palace)
	- Gloomy Galleon (Mechanical Fish)
	- Gloomy Galleon (Baboon Blast)
	- Gloomy Galleon (Lobby)
	- Gloomy Galleon (Outside)
- Fungi Forest
	- Fungi Forest (Anthill)
	- Fungi Forest (Barn)
	- Fungi Forest (Mill)
	- Fungi Forest (Spider)
	- Fungi Forest (Mushroom Top Rooms)
	- Fungi Forest (Giant Mushroom)
	- Fungi Forest (Day)
	- Fungi Forest (Night)
	- Fungi Forest (Minecart)
	- Fungi Forest (Dogadon)
	- Fungi Forest (Winch Room)
	- Fungi Forest (Lobby)
	- Fungi Forest (Baboon Blast)
	- Fungi Forest (Rabbit Race)
- Crystal Caves
	- Crystal Caves (Army Dillo)
	- Crystal Caves (Cabins)
	- Crystal Caves (Rotating Room)
	- Crystal Caves (Tile Flipping)
	- Crystal Caves (Tunnels)
	- Crystal Caves
	- Crystal Caves (Tantrum)
	- Crystal Caves (Beetle Race)
	- Crystal Caves (Igloos)
	- Crystal Caves (Lobby)
	- Crystal Caves (Baboon Blast)
- Creepy Castle
	- Creepy Castle (Wind Tower)
	- Creepy Castle (Tree)
	- Creepy Castle (Museum)
	- Creepy Castle (Kut Out)
	- Creepy Castle (Dungeon Without Chains)
	- Creepy Castle (Inner Crypts)
	- Creepy Castle (Ballroom)
	- Creepy Castle (Greenhouse)
	- Creepy Castle
	- Creepy Castle (Minecart)
	- Creepy Castle (Crypt)
	- Creepy Castle (Dungeon with Chains)
	- Creepy Castle (Lobby)
	- Creepy Castle (Trash Can)
	- Creepy Castle (Baboon Blast)
- Hideout Helm
	- Hideout Helm (Blast-o-Matic on)
	- Hideout Helm (Blast-o-Matic off)
	- Hideout Helm (Bonus Barrels)
	- Hideout Helm (Lobby)
- DK Isles
	- DK Isles
	- DK Isles (K. Rool's Ship)
	- DK Isles (Banana Fairy Island)
	- DK Isles (K. Lumsy's Prison)
	- Training Grounds
	- DK Isles (Snide's Room)
	- K. Lumsy Celebration
	- K. Rool Takeoff
- Miscellaneous
	- Cranky's Lab
	- Funky's Hut
	- Bonus Minigames
	- Mini Monkey
	- Hunky Chunky
	- Snide's HQ
	- Candy's Music Shop
	- Pause Menu
	- Rambi
	- Troff 'n' Scoff
	- Awaiting to enter boss
	- Battle Arena
	- Strong Kong
	- Rocketbarrel Boost
	- Orangstand Sprint
	- DK Rap
	- Mad Maze Maul
	- Bonus Barrel Introduction
	- Stealthy Snoop
	- Minecart Mayhem
	- Boss Introduction
	- Mini Boss
	- Gorilla Gone
	- Intro Story Medley
	- Enguarde
	- Main Menu
	- K. Rool's Theme
	- K. Rool's Battle
	- End Sequence
	- K. Lumsy Ending
	- K. Rool's Entrance
	- Monkey Smash
	- Wrinkly Kong
	- Nintendo Logo

### Pickups
*The song will play whenever an item is spawned or collected and is expected that this may play several times within quick succession*
- Golden Banana (GB) / Key Get
- Company Coin Get
- Banana Coin Get
- Going Through Vulture Ring
- Minecart Coin Get
- Melon Slice Get
- Crystal Coconut Get
- Fairy Tick
- Melon Slice Drop
- Drop Coins (Minecart)
- Checkpoint
- Blueprint Get
- Blueprint Drop
- Move Get
- Gun Get
- Headphones Get
- Pearl Get
- BBlast final star
- Drop Rainbow Coin
- Rainbow Coin Get
- Normal Star
- Bean Get
- Banana Medal Get

### Events
*The song will play sometimes when triggering an event but isn't expected to be played many times within short succession. For example: Unlocking a boss or playing bongos*
- Triangle Trample
- Guitar Gazump
- Bongo Blast
- Trombone Tremor
- Saxophone Slam
- Transformation
- Success
- Failure
- Boss Defeat
- Boss Unlock
- Success (Races)
- Failure (Races & Try Again)
- Baboon Balloon
- Game Over
- Oh Banana
- 100th CB Get

### Other
*(There is no way to randomize these tracks by design. These are purely listed to prevent confusion)*
- Silence
- Unused Coin Pickup (In rando, this is changed to the windows 95 theme that plays on fast boot)
- Water Droplets
- DK Transition (Opening)
- DK Transition (Closing)
- Generic Twinkly sounds
- Fairy Nearby
- Nintendo Logo (Old?)
- Generic Seaside Sounds
- Tag Barrel
- K. Rool Defeat
- Start (To Pause Game)
- Unused High-Pitched Japes