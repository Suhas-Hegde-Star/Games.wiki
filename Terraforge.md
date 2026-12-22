A first-person 3D block sandbox. Explore a generated world, dig, build, light it up and set off explosives. Blocks are unlimited, and there is no crafting.
 
[View the source code](https://github.com/Suhas-Hegde-Star/Games/blob/main/Advanced/Minecraft/index.html)
 
## Run the game
 
Open `Advanced/Minecraft/index.html` in a modern desktop browser. There is nothing to install.
 
## Controls
 
| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Space | Jump, or swim up |
| Space twice, or F | Turn flying on or off |
| Shift | Sneak, or fly down |
| Left click (hold) | Dig, attack or fire the mining laser |
| Right click | Place a block, or light a blast crate |
| Shift + right click | Place a block against a blast crate without lighting it |
| Middle click | Copy the block you are looking at |
| 1 to 9 / mouse wheel | Choose a hotbar slot |
| E | Open the full block list |
| R | Turn sprint on or off |
| W twice | Sprint until you release W |
| T (hold) | Speed up time 40 times |
| F3 | Debug information |
| Esc | Pause |
 
If the browser blocks mouse capture, drag to look around or use the arrow keys.
 
## The world
 
Worlds are 96 blocks tall with sea level at 30, and new terrain generates as you travel. The same seed always produces the same terrain. Enter one in the **Seed** box to share a world's landscape.
 
| Biome | What you find |
|---|---|
| Meadow | Open grass, flowers and a few trees |
| Forest | Dense trees |
| Dunes | Sand, sandstone and cacti |
| Frostlands | Snowy ground and tall pines |
| Bloomwood | Pink-leaved trees and many flowers |
| Peaks | High bare stone, with snow on the tallest summits |
 
Underground there are winding tunnels and larger caverns. Basalt replaces stone below height 14, and unbreakable corestone forms the floor.
 
| Ore | Found below height |
|---|---:|
| Coal | 70 |
| Iron | 48 |
| Gold | 28 |
| Sky crystal (glows) | 20 |
 
## Blocks
 
| Group | Blocks |
|---|---|
| Ground | Grass, Dirt, Sand, Snowy grass, Snow block |
| Stone | Stone, Cobblestone, Basalt, Sandstone, Bricks |
| Wood and plants | Log, Planks, Leaves, Bloom leaves, Pine needles, Cactus, Tall grass, Rose, Daisy |
| Ores | Coal ore, Iron ore, Gold ore, Sky crystal |
| Lights | Ember lamp, Neon cyan, Neon magenta (sky crystal also glows) |
| Special | Glass, Water, Blast crate, Mining laser |
 
Some blocks behave in their own way:
 
- **Sand** falls when the block under it is removed.
- **Water** stays where it is and does not flow.
- **Cactus** hurts when touched.
- **Glowing blocks** also light your surroundings while you hold them.
- **The mining laser** reaches 48 blocks and cuts through everything except corestone. It takes a hotbar slot like any block.
 
## Blast crates
 
Right-click a crate to light its three-second fuse. The explosion clears a radius of about four blocks, damages you and nearby gloomlings, and sets off other crates. Hitting a crate with the laser also sets it off. Digging one up by hand is safe.
 
## Day, night and gloomlings
 
A full day lasts eight minutes. After dark, gloomlings appear 18 to 34 blocks from you, with up to seven at once. They fade away at dawn.
 
| | Gloomling |
|---|---|
| Health | 4 hits |
| Damage | 3 per touch |
| Reward | 1 gloom shard |
 
Shards are a running score. You keep them when you die.
 
## Health
 
- You have 20 health, shown as 10 cells.
- After six seconds without damage, you recover 1 health every three seconds.
- Falls of more than about 3.6 blocks hurt. Landing in water or flying is safe.
- When you die you return to the spawn point with full health.
 
## Settings
 
| Setting | Range | Default |
|---|---|---|
| Render distance | 3 to 10 chunks | 6 |
| Field of view | 60° to 100° | 75° |
| Mouse speed | 1 to 20 | 8 |
| Volume | Off to 100% | 70% |
 
> **Only one world is saved at a time.** Choosing **New world**, or pressing **Play** with a different seed typed in, replaces your current world.
 
## Save data
 
Your world, position, hotbar, shards and settings are saved in the browser every 20 seconds, on pause and when you leave the page. The storage keys are `terraforge-save-v1` and `terraforge-settings-v1`. Clearing the site data deletes them.
 
## How the code works
 
- **Rendering.** Raw WebGL with custom shaders, and no 3D library.
- **Textures.** Every 16 × 16 block texture is painted in code at startup.
- **Terrain.** Gradient noise seeded from the world seed decides height, temperature and moisture. These choose the biome.
- **Chunks.** The world is split into 16 × 16 × 96 chunks. Only visible block faces become geometry, with soft corner shading baked in.
- **Lighting.** The shader handles up to 16 point lights at once, choosing the ones nearest to you.
- **Saving.** Only the blocks you changed are stored. The rest is generated again from the seed.
 
The page exposes a `window.__tf` object for debugging in the browser console.
 
## Add a block
 
1. Choose an unused ID from 31 to 99 and add it to the constants.
2. Paint a texture with `tile('name', ...)`.
3. Register the block with `blk(...)`, setting its type, textures, hardness, sound and optional light colour.
4. Add it to `ITEMS` so it appears in the block list.
 
Avoid changing existing IDs, because saved worlds store them.
 
---
 
[[Home]] · [[Starfall Defender]] · [[Neon Brawl Arena]] · [[Tidewright]]