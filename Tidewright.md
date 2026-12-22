A factory automation game seen from above. A storm has destroyed the great lighthouse. Automate the island with belts, kilns, arms and workbenches, and rebuild it floor by floor.
 
[View the source code](https://github.com/Suhas-Hegde-Star/Games/blob/main/Advanced/Tidewright/index.html)
 
## Run the game
 
Open `Advanced/Tidewright/index.html` in a modern desktop browser. There is nothing to install.
 
## Goal
 
Deliver the listed goods to the lighthouse store, then press **Build this floor**. Each floor unlocks new buildings and recipes.
 
| Floor | Name | Goods needed | Unlocks |
|---:|---|---|---|
| 1 | Lay the footings | 120 iron bars, 60 copper bars | Power, workbenches, splitters, tunnels, crates, ship orders |
| 2 | Raise the walls | 60 planks, 40 gears, 50 glass | Steel, valve tubes, coal dynamos, long arms, power harvesters |
| 3 | Hang the stairs | 50 steel, 60 valve tubes, 80 gears | Brine pumps, motors, batteries, lenses, fast belts, fast arms |
| 4 | Fit the clockwork | 50 motors, 60 salt batteries, 40 lenses | Frames, lanterns, tide turbines, arc kilns, battery banks |
| 5 | Glaze the lamp room | 50 frames, 40 lanterns, 60 motors | Beacon cores |
| 6 | Light the beacon | 25 beacon cores | Completes the lighthouse. You can keep building. |
 
## Controls
 
| Input | Action |
|---|---|
| Click a building | Inspect it, choose a recipe or set a filter |
| 1 to 9, 0 | Pick a building from the bar |
| Drag | Move the map, or draw belts |
| Right click | Put the tool away, or remove a building |
| Mouse wheel / pinch | Zoom |
| WASD / Arrow keys | Move the map |
| R | Rotate |
| Q | Build another of what you point at |
| X | Remove tool |
| C | Copy an area, then click to paste |
| Z | Undo |
| Space | Pause. You can still build. |
| Esc | Close or cancel |
 
The top bar also offers 1×, 2× and 4× speed. Removing a building refunds its full cost and everything inside it.
 
## Your first ten minutes
 
A small iron line already runs when you arrive, and you start with 160 iron bars and 20 copper bars.
 
1. Place a second harvester on the grey iron ore, with its arrow pointing at the old belt.
2. Place a harvester on the copper to the east. There is coal just below it.
3. Put copper ore and coal on one belt and run it into a kiln.
4. Use an arm to unload the kiln, and run a belt from the arm to the lighthouse.
5. When both bars are full, press **Build this floor**.
6. Place a windmill, a workbench and a power pole close to both, then set the workbench to gears.
 
## Production chain
 
```mermaid
flowchart LR
  ironOre[Iron ore] --> iron[Iron bar]
  copperOre[Copper ore] --> copper[Copper bar]
  sand[Sand] --> glass[Glass]
  log[Log] --> plank[Plank]
  iron --> steel[Steel]
  iron --> gear[Gear]
  copper --> wire[Wire]
  glass --> tube[Valve tube]
  wire --> tube
  gear --> motor[Motor]
  wire --> motor
  copper --> battery[Salt battery]
  coal[Coal] --> battery
  brine[Brine] --> battery
  glass --> lens[Lens]
  brine --> lens
  steel --> frame[Frame]
  plank --> frame
  lens --> lantern[Lantern]
  battery --> lantern
  tube --> lantern
  lantern --> core[Beacon core]
  motor --> core
  frame --> core
```
 
## Kiln recipes
 
A kiln works out what to make from what arrives. A standard kiln also burns one coal every 24 seconds of work.
 
| Output | Input | Time | Available |
|---|---|---:|---|
| Iron bar | 1 iron ore | 1.6 s | Start |
| Copper bar | 1 copper ore | 1.6 s | Start |
| Glass | 2 sand | 2 s | Start |
| Steel | 3 iron bars | 4 s | After floor 2 |
 
## Workbench recipes
 
| Output | Input | Time | Available |
|---|---|---:|---|
| 2 planks | 1 log | 1 s | After floor 1 |
| 1 gear | 2 iron bars | 1 s | After floor 1 |
| 2 wires | 1 copper bar | 0.8 s | After floor 1 |
| 1 valve tube | 1 glass, 2 wires | 2 s | After floor 2 |
| 1 motor | 2 gears, 3 wires | 3 s | After floor 3 |
| 1 salt battery | 1 copper bar, 1 coal, 2 brine | 3 s | After floor 3 |
| 1 lens | 3 glass, 1 brine | 3 s | After floor 3 |
| 1 frame | 2 steel, 3 planks | 4 s | After floor 4 |
| 1 lantern | 1 lens, 1 salt battery, 1 valve tube | 5 s | After floor 4 |
| 1 beacon core | 2 lanterns, 2 motors, 1 frame | 8 s | After floor 5 |
 
## Buildings
 
**Moving goods**
 
| Building | Size | Cost | Available | Notes |
|---|:---:|---|---|---|
| Belt | 1×1 | 1 iron | Start | Two lanes, up to 960 goods a minute |
| Arm | 1×1 | 3 iron, 1 copper | Start | Moves goods from the tile behind to the tile in front |
| Splitter | 1×1 | 4 iron, 2 gears | Floor 1 | Can filter one item straight ahead |
| Tunnel | 1×1 | 6 iron | Floor 1 | Place an entrance, then an exit, with up to 6 tiles between |
| Crate | 1×1 | 6 planks | Floor 1 | Holds 200 goods |
| Long arm | 1×1 | 4 iron, 2 gears | Floor 2 | Reaches two tiles each way |
| Fast belt | 1×1 | 1 iron, 1 gear | Floor 3 | Twice the speed. Draw over old belts to upgrade them |
| Fast arm | 1×1 | 3 iron, 1 motor | Floor 3 | More than twice as fast as an arm |
 
**Gathering and making**
 
| Building | Size | Cost | Available | Power | Notes |
|---|:---:|---|---|---:|---|
| Harvester | 2×2 | 8 iron, 2 copper | Start | None | About 41 a minute with all four tiles on a resource |
| Kiln | 2×2 | 12 iron | Start | None | Burns coal |
| Workbench | 2×2 | 12 iron, 6 copper | Floor 1 | 20 kW | Click it to choose a recipe |
| Power harvester | 2×2 | 5 steel, 4 gears, 2 valve tubes | Floor 2 | 30 kW | About 120 a minute with all four tiles on a resource |
| Brine pump | 2×2 | 10 iron, 6 gears, 10 copper | Floor 3 | 25 kW | Must sit across the shoreline. 84 a minute |
| Arc kiln | 2×2 | 10 steel, 6 valve tubes, 10 copper | Floor 4 | 60 kW | 2.3 times as fast as a kiln, and needs no coal |
 
**Power**
 
| Building | Size | Cost | Available | Output | Notes |
|---|:---:|---|---|---:|---|
| Power pole | 1×1 | 1 iron, 2 copper | Floor 1 | None | Covers 7×7 tiles and links to poles up to 8 tiles away |
| Windmill | 2×2 | 15 iron, 10 copper | Floor 1 | 16 to 56 kW | Changes with the wind |
| Coal dynamo | 2×2 | 20 iron, 10 gears, 20 wires | Floor 2 | Up to 130 kW | Burns only what you use |
| Tide turbine | 2×2 | 12 steel, 5 motors, 20 wires | Floor 4 | 180 kW | Steady. Must sit across the shoreline |
| Battery bank | 1×1 | 8 salt batteries, 8 wires | Floor 4 | Up to 100 kW | Stores spare power |
 
"Floor 1" means the building becomes available once floor 1 is complete. If power runs short, every machine on that network slows down.
 
## Belts and arms
 
- Harvesters fill the belt lane nearest to them and arms fill the far one, so one belt can carry two goods.
- Arms cannot pick up from, or drop onto, splitters and tunnels.
- Kilns and workbenches need an arm to unload them. Harvesters and pumps unload themselves.
- An arm taking goods from the lighthouse onto a belt needs a filter.
- Arms leave 40 iron bars and 20 copper bars in the store so that you can always build.
- Arms stop delivering an item to the store at 500. Belts pointing into the lighthouse keep going.
 
## Ships and upgrades
 
After floor 1, three ships at a time ask for goods. Filling an order pays one medal, rising to two after floor 2 and three after floor 4. You can swap an order you don't like for free.
 
| Upgrade | Effect per level |
|---|---|
| Sharper blades | Harvesters and pumps 15% faster |
| Hotter fires | Kilns 15% faster |
| Better tools | Workbenches 15% faster |
| Oiled joints | Arms 15% faster |
| Smooth rollers | Belts 10% faster |
| Finer windings | 15% more power |
 
Each upgrade has 10 levels. The first level costs one medal, the second two, and so on.
 
## Status messages
 
| Message | What to do |
|---|---|
| Waiting for goods | Bring more input |
| Full | Add an arm or belt to take the output away |
| Not enough power | Add power, or move a pole closer |
| Not linked to a power pole | Place a pole near the generator |
| Needs coal | Send coal to the kiln or dynamo |
| Choose what to make | Click the workbench and pick a recipe |
| Choose what to take from the store | Click the arm and set a filter |
 
## Save data
 
Your whole island is saved in the browser every 12 seconds and when you leave the page. The storage key is `tidewright-1`. To start again, use **Help → New island**. Clearing the site data also deletes the save.
 
## How the code works
 
- **Simulation.** Runs in fixed steps of 1/30 second, separate from drawing. Faster speeds run more steps.
- **Belts.** Each belt keeps two sorted lanes of items. Belts update from the end of the line backward so goods stay packed.
- **Power.** Linked poles form networks. Each network compares supply with demand and slows its machines when it falls short.
- **Rendering.** Canvas 2D, with artwork drawn in code and cached.
 
In the source, the simulation sits between the `SIM-START` and `SIM-END` comments, apart from the interface code.
 
## Add a recipe
 
1. Add the item to the end of `ITEMS`. Saved belts store item positions in this list, so do not reorder it.
2. Add the recipe to `REC` with its time, inputs, output count and unlock floor.
3. Draw its icon in `ART`.
4. Add a value in `VAL` if ships should ask for it.
 
---
 
[[Home]] · [[Starfall Defender]] · [[Neon Brawl Arena]] · [[Terraforge]]