# Green Lantern for Minecraft

![Green Lantern data pack for Minecraft 26.3](images/banner.jpg)

Two data packs for Minecraft Java 26.3, with no mods needed.

- **Green Lantern: Hard-Light Powers** gives you a power ring. You can fire blasts, fly and build hard-light constructs, and you recharge the ring by reciting the oath at a Power Battery.
- **Oa: Rise of a Lantern** is a story adventure built on top of it. You're chosen by the ring, brought to Oa and trained by the Corps chapter by chapter.

Fan-made and not affiliated with DC or Mojang. Green Lantern and its characters belong to DC. This is a free, non-commercial project made for fun, with AI assistance.

## Downloads

| File | What it is | Needed for |
|---|---|---|
| [GreenLantern_DataPack.zip](../../releases/latest/download/GreenLantern_DataPack.zip) | The ring, battery, powers and constructs | Both |
| [GreenLantern_ResourcePack.zip](../../releases/latest/download/GreenLantern_ResourcePack.zip) | Models and textures for the ring, suit, battery and constructs, plus the on-screen display | Both |
| [Oa_RiseOfALantern_DataPack.zip](../../releases/latest/download/Oa_RiseOfALantern_DataPack.zip) | The Oa map and story | Oa only |
| [Oa_RiseOfALantern_ResourcePack.zip](../../releases/latest/download/Oa_RiseOfALantern_ResourcePack.zip) | Character skins, models and voice lines for Oa | Oa only |

All files are also on the [Releases page](../../releases/latest). Don't unzip them.

## Installing

1. Put the data pack zips in your world's `datapacks` folder (Singleplayer, select the world, Edit, Open World Folder, then `datapacks`).
2. Put the resource pack zips in `.minecraft/resourcepacks` and turn them on in Options > Resource Packs.
3. Open the world, or run `/reload` if it's already open. Chat shows "[Green Lantern] Loaded" when the pack is working.

On a server, set `allow-flight=true` in `server.properties`, otherwise players get kicked for flying.

---

# Green Lantern: Hard-Light Powers

## Crafting

### Green Lantern Ring

![Ring recipe](images/ring_recipe.png)

Gold ingots in the top corners, diamonds in the top and bottom middle, an Eye of Ender in the centre and emeralds in the other four slots.

### Green Lantern Battery

![Battery recipe](images/battery_recipe.png)

Blocks of emerald in the corners, glass on the sides and a lantern in the centre.

### Commands

With cheats on, you can also get the items with commands.

| Command | What it does |
|---|---|
| `/function greenlantern:give` | Gives you a ring and a battery |
| `/function greenlantern:give_ring` | Gives you a ring |
| `/function greenlantern:give_battery` | Gives you a battery |
| `/function greenlantern:recharge` | Fills your ring to 100% |

## Controls

| Action | Control |
|---|---|
| Use the current power | Right-click (hold for powers that need it) |
| Switch power (Blast, Flight, Constructs) | Left-click |
| Open the construct wheel | F (swap hands), from any power |
| Pick a construct | Look at it on the wheel and press F again |

The bar at the bottom of the screen shows your current power, your charge and what the power costs.

## Holding the ring

While the ring is in your hand, a hard-light suit forms over you. Any armour you were wearing is stored and comes back when you put the ring away. You also take no fall damage, the ring lights up the area around you and it can't burn in fire or lava.

## Powers

| Power | How to use it | Charge cost |
|---|---|---|
| Blast | Tap right-click to fire. Hold for 1.5 seconds for a charged beam that goes 48 blocks and hits every creature in its path. | 0.5% to 2% |
| Flight | Hold right-click to boost where you look and let go to hover. While hovering, hold Space to rise and sneak to sink. Touch the ground to land. | 0.2% a second while boosting, hovering is almost free |

## Constructs

Press F to open the wheel, look at a construct, press F again, then right-click to use it.

| Construct | What it does | Charge cost |
|---|---|---|
| Drill | Hold right-click to dig a 3×3 tunnel in front of you. Drops go straight to you. | 0.1% a block |
| Sword | Hold right-click to form a blade, then move your view to swing it. | 0.2% a second |
| Grab | Hold right-click to lift a creature. Hold for a moment and let go to throw it, or tap to pull it to you. | 1.5% |
| Missile | Fires a missile that explodes like TNT on the first block or creature it hits. | 2% |
| Scanner | Places a scanner for 20 seconds. Creatures within 20 blocks and ores within 7 blocks show on the compass strip at the top of the screen. | 1% |
| Shield | Puts up a wall of hard light in front of you. | 1% |
| Cage | Traps the creature you're looking at in a hard-light cage. | 1.5% |
| Bridge | Builds a hard-light walkway ahead of you. | 1% |

Shields, cages, bridges and the other built constructs fade after 10 seconds.

## Recharging

The ring doesn't recharge by itself. To fill it, place a Battery (it places like an item frame, and you punch it to pick it back up). Then hold your ring and crouch beside it. The oath appears line by line above your hotbar, and when the last line is done the ring is at 100%.

Standing up, walking away or putting the ring away stops the oath. After a full charge, stand up before starting another one.

### Using your own oath

The pack comes with an original oath. To change it, run:

```
/data modify storage greenlantern:oath lines set value ["First line","Second line","Third line","Fourth line"]
```

You can use any number of lines, and each one shows for 2 seconds. Your oath stays through `/reload`. To go back to the default, run `/function greenlantern:oath/reset`.

## Uninstalling

Run `/function greenlantern:uninstall` before removing the data pack. It takes off the suit, gives back your stored armour and removes the pack's scoreboards.

---

# Oa: Rise of a Lantern

A single-player story map for the Green Lantern pack. It opens with a cutscene where the ring chooses you and brings you to Oa. After that you train under Hal Jordan, Kilowog, Guy Gardner, John Stewart, Kyle Rayner and Sinestro, and get promoted along the way until the final battle.

## Setting up

You need all four zips from [Downloads](#downloads).

1. Create a new world. Set World Type to Superflat, then Customize > Presets > The Void, and turn Allow Commands on. Use a fresh world, because starting the map clears your inventory and changes the time, weather and mob spawning rules.
2. Before creating it, add both data packs under Data Packs. Turn on both resource packs in Options > Resource Packs.
3. In the world, run `/function oa:start`. Oa is built in a few seconds (the progress shows above your hotbar) and then the opening cutscene starts.

## How to play

- Right-click characters to talk to them. Dialogue shows in chat and the voice lines play as they speak.
- Your current objective is always on the right side of the screen. Run `/function oa:quest` to show it in chat.
- Your ring has every power from the start. Each mentor teaches you some of them.
- To recharge, hold your ring and crouch beside the Power Battery on the plaza, east of the spire.
- Step into the Medbay to restore your health and hunger.
- Falling off Oa is safe, because the ring pulls you back.

| Chapter | Mentor | Where | You learn |
|---|---|---|---|
| Prologue | Hal Jordan | The Citadel plaza | |
| 1 | Kilowog | Training Grounds (north) | Blast |
| 2 | Guy Gardner | Launch Pad (east) | Flight |
| 3 | John Stewart | Southern Chasm (south) | Bridge, Shield |
| 4 | Kyle Rayner | Collapsed Mine (west) | Drill, Grab |
| 5 | Sinestro | The Arena (north-east) | Sword, Cage |
| 6 | | The Undercity (below) | Scanner, Missile |

You start as a Recruit and get promoted to Initiate, Lantern, Veteran and Elite as you finish chapters, then become a Master at the end.

## Oa commands

| Command | What it does |
|---|---|
| `/function oa:start` | Builds Oa and starts from the beginning (also a full restart) |
| `/function oa:quest` | Shows your current objective in chat |
| `/function oa:cs/skip` | Skips the opening cutscene |
| `/function oa:cs/replay` | Plays the opening cutscene again without changing your progress |
| `/function oa:chapter {n:3}` | Jumps to the start of a chapter (1 to 6) |
| `/function oa:build/done` | Puts the characters back and restarts the story without rebuilding Oa |
| `/function oa:npc/reskin` | Reapplies the skins to the characters already in the world |

## Character skins

The skins are in `Oa_RiseOfALantern_ResourcePack.zip` under `assets/oa/textures/entity/npc/`. You can swap any of them for a 64×64 player skin with the same file name, then press F3 + T to reload. Without the resource pack, the characters show the purple and black missing texture.

## Troubleshooting

- Only the outline of Oa appears: the world isn't a Void world, or the chunks loaded too slowly. Run `/function oa:start` again.
- No characters and it's still daytime: run `/function oa:build/done`. It shows any failed step in red and ends with "Oa setup finished."
- Oa is built around 0, 100, 0, from about x −90 to 130 and z −90 to 110, and the map runs in Adventure mode. The drill, constructs and missiles can still change the world.
