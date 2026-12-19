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
