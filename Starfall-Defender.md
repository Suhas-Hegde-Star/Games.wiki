A wave-based space shooter in a 960 × 720 window. Enemies fly in, settle into formation and dive at you. Every fifth wave is a boss.
 
[View the source code](https://github.com/Suhas-Hegde-Star/Games/blob/main/Advanced/Space%20Invader/space_invader.py)
 
## Run the game
 
```bash
python -m pip install pygame
python "Advanced/Space Invader/space_invader.py"
```
 
Run these from the `Games` folder.
 
## Modes
 
| Mode | Rules |
|---|---|
| Endless | Three lives. Survive as many waves as you can. |
| Time Attack | Starts with 2:00 on the clock. Each cleared wave adds 10 seconds. You still have three lives. |
 
Each mode keeps its own high score.
 
## Controls
 
| Input | Action |
|---|---|
| Arrow keys / WASD | Move, including up and down in the lower part of the screen |
| Space, Z or J (hold) | Fire |
| Shift (hold) | Focus: about half speed, and shows your small hitbox |
| B / X | Bomb |
| E | Swap bullet skin (needs a `bullet.png`) |
| M | Mute |
| Esc / P | Pause |
| R / Q (while paused) | Restart / quit to menu |
| 1 / 2 (in the menu) | Start Endless / Time Attack |
 
The game pauses itself when its window loses focus.
 
## Weapons and bombs
 
Your weapon has five levels. Each `P` pickup raises it by one, and losing a life lowers it by one.
 
| Level | Shots |
|---|---|
| 1 | Single |
| 2 | Twin |
| 3 | Triple, slightly spread |
| 4 | Four |
| 5 | Five, plus homing missiles |
 
You start with two bombs. A bomb:
 
- Turns every enemy bullet into 10 points
- Removes boss lasers
- Damages everything on screen (6 to enemies, 5 to a UFO, 25 to a boss)
- Makes you invulnerable for 1.5 seconds
 
## Pickups
 
| Icon | Effect |
|---|---|
| `P` | Weapon level +1, or 1,000 points at level 5 |
| `S` | Shield that absorbs one hit, lasts up to 12 seconds |
| `B` | One bomb, up to 5 |
| `R` | Rapid fire for 8 seconds |
| `1UP` | One extra life, up to 9 |
 
Regular enemies drop a pickup 6% of the time and tanks 25%. UFOs always drop one, and bosses drop three.
 
## Enemies
 
| Enemy | HP | Points | Behaviour |
|---|---:|---:|---|
| Drone | 1 | 100 | Fires straight down |
| Gunner | 2 | 150 | Fires aimed shots |
| Kamikaze | 1 | 200 | Never shoots, dives straight at you |
| Shield | 4 | 250 | Tougher, fires straight down |
| Tank | 8 | 500 | Fires three aimed shots at once |
| UFO | 3 | 300 to 1,500 | Crosses the top of the screen |
 
Every type except the drone and the UFO gains 1 HP every six waves. Enemies also fire more often and shoot faster bullets as waves go on.
 
## Boss: Dreadnought
 
A Dreadnought arrives on waves 5, 10, 15 and so on. The first has 260 HP, and each later one has 170 more. It changes phase at 66% and 33% health, and each change clears the bullets on screen.
 
| Attack | What happens |
|---|---|
| Fan | Aimed spreads of bullets |
| Spiral | Rotating arms of bullets |
| Rain | Random downward spray |
| Laser | A warning column, then a beam. One column in phase 1, up to three in phase 2 and up to five in phase 3 |
| Minions | Launches kamikazes, from phase 2 onward |
 
## Scoring
 
| Action | Points |
|---|---|
| Kill | Enemy points × multiplier |
| Kill during a dive | Double |
| Graze a bullet | 20 × multiplier |
| Clear a wave without losing a life | 1,000 × wave number |
| Damage a boss | 5 per point of damage |
| Destroy a boss | 5,000 × boss number × multiplier |
 
The multiplier goes up by 1 for every five kills in a chain, to a maximum of ×8. The chain ends if you go 1.6 seconds without a kill, or when you lose a life.
 
## Custom images
 
The game looks for these optional files in an `assets` folder beside the script, then beside the script itself:
 
| File | Used for |
|---|---|
| `player.png` | Your ship |
| `enemy.png` | All enemies and the boss, recoloured by type |
| `ufo.png` | UFO |
| `bullet.png` | Alternate bullet skin |
| `image.png` or `background.png` | Scrolling background |
 
None of these images are in the repository. Built-in shapes and a star field are used when they are missing.
 
## Tips
 
- Only a tiny spot in the centre of your ship can be hit by bullets. Hold Shift to see it.
- Shoot enemies while they dive for double points.
- Save bombs for boss spirals. They clear the screen and score points.
 
## Save data
 
Your best score for each mode is saved in `starfall_save.json`, beside the script, when a run ends and when you exit. A run you quit before it ends does not count. Delete the file to reset your scores.
 
## How the code works
 
This game shares its design with the other Python game. See **How the Python games work** on the [[Home]] page.
 
## Add an enemy
 
1. Add an entry to `ETYPES` with its HP, colour, score, size and fire chance. Its sprite is created automatically.
2. Add it to the row selection in `Game.start_wave()`.
3. For a special attack, add a branch in `Enemy.shoot()`. Otherwise it fires straight down.
 
---
 
[[Home]] · [[Neon Brawl Arena]] · [[Terraforge]] · [[Tidewright]]
 