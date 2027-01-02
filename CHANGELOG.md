## Build 6359

Changes prepared for Thunderstore 4.0.13.

### Performance & Path Improvements

- Significant script optimizations throughout Enigma, with particular attention to performance in Deep North.
- Reduced unnecessary background activity in existing worlds.
- Optimized Morkhalla gate registration, Jotun Fortress activity and Morgen Cave encounters.
- Optimized treasure generation, resource replenishment and World Serpent scenery generation.
- Reduced the amount of temporary data stored and repeatedly saved by Enigma.
- Worked on paths that stopped generating without reaching a Tribute Altar.
- Added structural support to path staircases and curved corners.
- Improved `/say fix` and `/say clearpath` to help with obstructed paths and missing structural support.
- Worked on Builder's Bunkers forming inside terrain and existing bases.
- Increased the likelihood of wooded islands appearing along ocean paths.
- Improved the reliability of Pilgrimage progress and Tribute Altar recovery.
- Reduced Bonemass's Surtling Core requirement from 80 to 40 so the offering fits inside the Boss Chest.
- Retired Shadow Person trading, Gluttons, Moose Feeding and Charred Approach parties.
- Removed automatic idle emotes and memorial visitor effects.
- Numerous smaller optimizations to reduce unnecessary processing

**You can continue playing in your existing world.**

## Build 6352

Changes prepared for Thunderstore 4.0.12.

### Dungeon resets & server performance

- Worked on Smouldering Tombs, Howling Caverns and Winding Tunnels where parts of the previous dungeon could remain after a reset.
- Worked on Sunken Crypt gates stacking after a reset.
- Worked on interrupted dungeon resets so they can finish without a second offering.
- Reset warnings now give the dungeon time to finish forming.
- Worked on free Goblin Camp resets getting stuck or leaving old spawn points behind.
- Reduced repeated spawn attempts in crowded Burial Chambers.
- Reduced background activity in empty Winding Tunnels.
- The boss countdown now tells you how to start early with the Challenge emote.

**You can keep playing in your current world. This update won’t remove dungeon layouts that have already stacked.**

## Build 6351

Changes prepared for Thunderstore 4.0.11.

### Crystal Islands, Builder's Refuge & Treasure Chests

- Builder's Refuge shield generators and their decorations are now invincible, allowing you to build them on elevated paths without worrying about structural support.
- Use `/say refuge toggle` beside your shield generator to turn it on or off.
- Worked on Crystal Islands that would get stuck forming and prevent players from teleporting up.
- Worked on inaccessible treasure chests found on the World Serpent and Crystal Islands.
- Improved the reliability of loot generation in floating shipwrecks.
- Improved the reliability of procedurally generated encounters and Ocean Constellations.
- Expanded `/say fix` to help recover incomplete Crystal Islands, inaccessible reward chests and older Builder's Refuges.

**These changes are intended to work with existing worlds.**

## Build 6350

Changes prepared for Thunderstore 4.0.10.

### Jotun Fortress & Morkhalla

- Reduced the number of Jotun required to summon a fortress from 100 to 40.
- Progress is no longer lost when dying or leaving Morkhalla.
- Jotun reinforcements arrive more frequently, both on the fortress and on the ground below.
- Fallen Jotun no longer prevent reinforcements from spawning on the fortress.
- Repositioned the three gate nodes in newly generated fortresses.
- Reduced the number of Jotun required to destroy the Heart from 1,000 to 200.
- Rebalanced the contribution of battering rams.
- Worked on Malicious Ice not breaking when its protection reaches zero.

### World Serpent

- Improved the placement of new islands and structures around Pocket Dimensions and the Meeting Place.
- Worked on Dvergr Coin Traders falling from the World Serpent.
- Worked on the destructibility of older Charred Fortress chests.
- Worked on returning to your Pocket Dimension after exploring the World Serpent.

### Sky Paths

- Worked on performance when Sky Paths cross one another.
- Building platforms now wait for a suitable flat section of path before forming.
- Improved `/say clearpath` to also clear obstructing natural trees.
- Improved the readability of Tribute signs.
- Improved feedback when using `/say up` without a nearby island entrance.

### Exploration & farming

- Expanded Draugr Village encounters to more village variants.
- Removed Enigma's biome-specific planting restrictions.
- Removed Enigma's adjustments to Volture flight behaviour.
- Reduced the amount of naturally occurring loose wood and stone by approximately 30% and removed their clustered placement.

### Quality of life

- Added `/say fix` to help resolve certain stuck mechanics in existing worlds, including Malicious Ice, fallen traders, lost treasure chests and damaged crops.
- Added `/say prices` to browse available building supplies and their prices.
- Improved navigation between price lists.
- Worked on preventing the Deposit Box from disappearing while transferring items.
- Reduced unnecessary background activity across several mechanics.

**No new world is required.** Changes to world generation and fortress layouts apply to newly generated areas.

## Build 6345

Changes released in Thunderstore 4.0.9.

### Performance & quality of life

- Reduced unnecessary encounter checks when players join an existing world.
- Updated the in-game version message to display the current release.

## Build 6344

Changes prepared for Thunderstore 4.0.8.

### Sky Paths

- Worked on Sky Paths continuing after Tribute Stops, particularly when crossing water.
- Improved `/say clearpath` to clear obstructing terrain and more types of rocks.
- Worked on the creation of staircases when requested by players.
- Added `/say steps` as an alternative command for creating staircases.

### Exploration & combat

- Removed unintended Volture spawns and nests outside the Ashlands. Trophy summoning and arenas still work.
- Worked on summoned creatures and arena enemies disappearing or changing into other creatures.
- Trading ships can now appear independently of other Dvergr Swap Traders.
- Worked on encounters becoming active again when players return to an area.

### Performance & quality of life

- Reduced unnecessary background activity in Morgen Caves and open-world encounters.
- Simplified several Sky Path construction systems.
- Improved help commands and crafting station notifications at Start Temples.

## Build 6341

Changes prepared for Thunderstore 4.0.7.

### World Serpent

- Worked on reducing persistent stutters after the World Serpent has finished generating.
- Improved `/say up`, `/say rise` and `/say raise` to bring you onto the nearest section of the World Serpent.
- Worked on recovering supply chests that fall into the sea.

### Sky Paths & exploration

- Improved terrain clearance around Sky Paths, staircases and ravines.
- Terrain blocking your path? Use `/say clearpath` to clear the area around you.
- Worked on the visual effects as Sky Paths build.
- Improved Tribute signs and messages to distinguish outstanding payments from cooldowns.
- Worked on path repairs near Tribute Stops.

### Building

- Each Builder rank now grants two additional Builder's Refuges, up to a maximum of 13.
- Worked on returning Refuge credits when placement is cancelled.

### Performance & quality of life

- Reduced unnecessary checks and background activity across Sky Paths, Start Temples and Recall Points.
- Worked on boss arena preparation and reduced unnecessary activity after arenas have formed.
- Updated player instructions for path repairs and travel.

## Build 6339

Changes prepared for Thunderstore 4.0.6.

### World Serpent rework

- The World Serpent now generates villages, ruins, camps and other structures along its body and on its islands.
- Stretches of the Serpent over the Ocean now feature Meadows, Swamp and Plains themed areas.
- Added more islands and a greater variety of settlements, including Fuling villages and damaged Charred Fortresses.
- Added more vegetation to the islands and floating rocks, with greater variation in tree size and shape.
- Added forests and settlements in the Deep North.
- Explore the Serpent to find chests full of building materials. Wood and stone are particularly abundant.
- Scenery now prioritizes the areas you're exploring while the rest continues forming in the background.
- Worked on keeping structures away from the Head of the World Serpent.

### War on the World Serpent

- Added dozens of battles between opposing factions. Large armies of weaker monsters take on smaller groups of stronger monsters.
- Added two-star monster duels and smaller three-versus-one encounters.
- Added areas with opposing monster spawners, including Greydwarf Nests, Body Piles, Evil Bone Piles and Surtling geysers.
- Some battles can happen again when you return to an area.
- One and two-star monsters can now be found throughout the Serpent and its islands.
- Worked on monsters disappearing in areas outside their usual biomes.
- Clear an island of monsters and build your own home on the World Serpent.

### Exploration & building

- Sky Paths now have rounded corners instead of sharp right-angle elbows.
- Natural treasure chests can be destroyed again. Leave them intact if you want their contents to replenish.
- Empty World Serpent supply chests can replenish as part of the existing treasure refill system.
- Floating shipwreck chests remain invincible and can replenish.
- Worked on recovering supply chests that fall into the sea.
- Worked on clearing large floating rocks from the Pocket Dimension.
- The Red Start Temple generates farther from the world's edge in new worlds.
- Half-buried forest crypts generate at least 150 meters from Start Temples.

### Quality of life

- Added more alternatives to existing travel and help commands, including /say rise and /say center.
- Updated World Serpent travel instructions and Coin Trader descriptions.
- Unpaid Coin Traders are more vulnerable to monsters.
- Retired the Serpent Waters and Bonemaw Waters alternate biomes. Both creatures can still be found in the Ocean.
- Worked on vegetation generation and staggered structure placement.

Most of the new World Serpent scenery and encounters are generated when the Serpent forms. If you haven't generated the World Serpent yet, you can experience these changes in your existing world.

## Build 6326

Changes prepared for Thunderstore 4.0.5.

### Pocket hotfixes for crossplay players

- Give a Thumbs Up to enter or leave your Pocket Dimension. The /say pocket command still works.
- Only your first visit requires a second confirmation. After that, one activation triggers the teleport.
- Thumbs Up still works as before for leaving dungeons.
- Updated pocket instructions.

## Build 6325

Changes prepared for Thunderstore 4.0.4.

- Unpaid Main Path Tribute altars now show when payment reopens after the shared cooldown has been reached. The remaining tribute cost stays visible.
- Player and enemy R.I.P messages now use yellow damage text at the normal size.

## Build 6324

Cumulative changes prepared for Thunderstore 4.0.3.

### Sky Paths & exploration

- Paths now build while a player is nearby. Walk back towards an unfinished path to see it come to life again.
- Worked on path forks so they can pause and resume as you explore.
- New elbows can form staircases down to the water, giving you access to the path from a boat.
- Worked on gaps and rail alignment around sharp turns.
- Worked on Tribute signs and their remaining payment displays, including existing unpaid Tributes.
- Worked on the height of half-buried forest crypt entrances in newly generated areas.

### Building & your Pocket Dimension

- Place a wooden portal in a No Portals world to summon a Builder's Bunker automatically. No commands needed.
- Workbenches, beds, Refuges, nearby structures and Sky Paths no longer prevent a Bunker from forming.
- Bunkers still need to be above the waterline and at least 40 metres from another bunker.
- Newly placed portals disappear in a burst of effects as Bunkers begin forming.
- Worked on ground excavation and oversized rocks around Bunkers, especially in the Mountains.
- Worked on Pocket Dimension travel while aboard a boat.
- The Pocket's grove fills in much sooner, without reducing the number of trees.
- Added more vegetation around the base of newly generated Floating Islands.
- Worked on Deposit Box handling and recovery.
- Worked on Builder's Refuge effects, conveyors, gemstone fuel and Dinner Bells.

### Sailing & travel

- Longship and Drakkar propulsion and steering force increased by 30%.
- Worked on Havsvelg ocean rifts so nearby players, boats, carts and cargo can travel together.
- Worked on World Serpent scenery and travel.
- Worked on player memorial recovery.

### Bosses, dungeons & combat

- Worked on recovering companions in boss arenas.
- Worked on Bosschest progression and reward handling.
- Worked on the effects and encounters in red and blue crypts.
- Worked on Morkhalla rubble and dungeon population.
- Worked on Deep North dungeon resets and Draugr village encounters.
- Worked on parasite cures and temporary combat effects.

### Dvergr & trading

- Removed the magic-themed offers from Coin Traders to bring their stock back to useful trades.
- Worked on Coin Trader payments, recovery and ordinary offers.
- Items empowered by Coin Traders and Scrappers show the player's name when available, along with clearer status and date information.
- Worked on Dvergr services, fishing and Townfall.

### Performance & quality of life

- Reduced unnecessary object searches and repeated checks across many Enigma mechanics.
- Simplified temporary visual effects and scenery generation.
- Worked on keeping player messages readable, including biome names in activity announcements.
- Previous update compatibility files are retained.

## Build 6299

Cumulative changes for Thunderstore 4.0.2.

- Worked on monsters falling out of Morgen Caves.
- Morgen Caves in new worlds are now placed at least 600 metres away from all Start Temples.
- Worked on fire arrow explosions, simplifying how impacts trigger their blasts.
- Bow, spear and lightning notifications now name the player and biome.
- Upgrade World updated to 1.91.0.

## Build 6294

### Update compatibility

- Added compatibility files that overwrite retired Enigma scripts from every previously published version when installing over an older profile.
- This prevents obsolete rules from remaining active when the old files are overwritten. It does not undo changes already made to a world.

### Other changes since build 6287

- Some biome loot boxes now include additional building materials.
- Clearer Northern Trader messages about nearby traders and viewing wares.
- Clearer feedback for `/say report`, including when rule logging is disabled.
- Reorganized Metaphysical Bank and Sky Path data while retaining the existing definitions.

## Build 6287

Cumulative changes for Thunderstore 4.0.1.

### Exploration & travel

- Worked on Sky Path forks, ravine clearance and Boss Stone placement.
- Sky Path status messages explain when to visit a Start Temple or finish Eikthyr’s Bosschest.
- Clearer World Serpent ride and floating island travel instructions.
- Clearer fork and path repair instructions. Complete Moder’s Bosschest to unlock forks.
- Worked on Rally and Hearth recall, with clearer messages when travelling with friends or returning home.
- Dungeon recall messages tell you to use the entrance when there is no safe recall point.
- If your cargo crate doesn't follow you out of a dungeon, try `/say recovercrate` outside.

### Bosses & perks

- Worked on boss arena preparation and free re-entry with `/say rejoinfight`.
- Clearer Bosschest offering and reward messages. The first Yagluth Bosschest includes the Dead Raiser.
- Bubble Strength help now explains how either trial strengthens your bubble and both max it out.
- Fins of Destiny: Sea Hunt gives clearer guidance about boats, cooldowns and open water.

### Dvergr, trading & boats

- Dvergr summoning messages explain which coins, workstations or nearby space you need.
- Worked on Hildir's assistant spawning to avoid duplicate assistants.
- Added a reminder to build a Finewood Table beside your Fishmonger.
- Clearer Fishing Raft offer requirements, including the 80 Raw Fish payment.
- Coin Trader cooldown messages now appear in the centre of the screen.
- Banking explains the cost of withdrawing remotely (two coin piles) versus at a teller (one).
- Sold-out player shops remind buyers to take back any payment left in the tray.

### Building & Townfall

- `/say town?` now shows the current stage of your town's war.
- Clearer instructions for waking a sleeping town. Use `/say resumetown` within 200 m of its Heart.
- Retiring a town now warns that wars will end there permanently before you confirm.
- Worked on `/say builder lights` when several lights are nearby.
- Builder's Barrel and Refuge messages are easier to understand.
- Clearer Freebuild site instructions. Complete Fader’s Bosschest to unlock them.
- Deposit Box messages give clearer instructions when your Box is still being prepared.
- Rename a closed chest you built with `/say name My Chest` within 4 metres.

### Wolves & companions

- Wolf status and transport messages show actual star counts.
- Nursery messages show the remaining cooldown in minutes and the growth stage of your pups.
- Clearer instructions for travelling with wolves and recruiting a Brave wolf.

### Quality of life

- More important command messages now appear in the centre of the screen, including spellcasting, Grave Reclaim and Material Recovery.
- Help pages tell you when to wave for the next page.
- Worked on scheduled server restart and weekly maintenance handling.

## Build 6280

Simplified the Sky Path inner clearance check.

## Build 6279

Worked on separating development and administrative commands from normal play.

## Build 6277

Earlier 4.0.1 snapshot. See the cumulative notes above.

## Build 6198

Public source snapshot for the Thunderstore 4.0.0 launch.

- Clarified boss arena re-entry, magic casting and chest recovery instructions.
- Simplified magic menu checks and Sky Path completion feedback.
- Clarified island treasury restock messages.
- Removed a redundant tutorial overlay lock.

## Build 6192

- Simplified Sky Path progress and repair messages.
- Clarified Meet travel and return instructions.
- Removed redundant object-limit checks from three boat commission rules.

The GitHub download remains on the seven public dependencies used by the 4.0.0 launch.

## Build 6189

Public launch snapshot from December 16, 2026. The GitHub build uses the build number. The matching Thunderstore package uses 4.0.0. Dependencies are pinned to the current public releases.

**You know the biomes. Forget the order.**

- Start in the Meadows at the Blue Temple. Stay on its path or take a rift to Green in the Black Forest or Red in the Mountains.
- Follow Enigma Paths as they grow across the world. Each seed puts different biomes within reach.
- Retreat to your Pocket Dimension from anywhere, or summon your Deposit Box for a second inventory.
- Hosts can choose Winding, Classic, Straight or Combo paths and adjust tribute costs and cooldowns.

**For hosts** — Maintenance and restart settings are in `[Enigma]`. Gameplay settings are in `[Enigma Development]`. Paths are enabled by default.

**Returning from 3.x?** Use a fresh profile and a new world. Back up your previous world and its `expand_world/ewp_data.yaml` together.

## Build 6131

GitHub previews now show the build number in game and on the download page.

**For hosts** — The maintenance and restart settings are in `[Enigma]`. The remaining settings are in `[Enigma Development]`. If you previously set `Enable paths = false`, use `Disable paths = true`. Paths are on by default.

**You know the biomes. Forget the order.**

- Start in the Meadows at the Blue Temple. Stay on its path or take a rift to Green in the Black Forest or Red in the Mountains.
- Follow Enigma Paths as they grow across the world. Each seed puts different biomes within reach.
- Retreat to your Pocket Dimension from anywhere, or summon your Deposit Box for a second inventory.
- Hosts can choose Winding, Classic, Straight or Combo paths and adjust tribute costs and cooldowns.

**Playtesting** — Use a fresh profile and a new world for this build. Keep a backup of your previous world and its `expand_world/ewp_data.yaml` together.
