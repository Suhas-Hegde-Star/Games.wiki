A top-down shooter with roguelike upgrades. Fight waves of enemies in a 2,600 × 1,800 arena, collect XP and choose an upgrade at each level. Walls and bushes are placed at random every run.
 
[View the source code](https://github.com/Suhas-Hegde-Star/Games/blob/main/Advanced/LS%20Brawl/Brawl_Stars.py)
 
## Run the game
 
```bash
python -m pip install pygame
python "Advanced/LS Brawl/Brawl_Stars.py"
```
 
Run these from the `Games` folder.
 
## Controls
 
| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Mouse | Aim |
| Left click (hold) | Shoot |
| Right click / Space | Super |
| Shift | Dash |
| 1 / 2 / 3 or click | Choose an upgrade |
| M, or the on-screen button | Mute |
| P / Esc | Pause |
| R / Q (while paused) | Restart / quit to menu |
 
The game pauses itself when its window loses focus.
 
## Starting stats
 
| Stat | Value |
|---|---|
| Health | 100 |
| Damage | 12 per bullet, 3 bullets per shot |
| Ammo | 3 shots, each reloads in 0.75 seconds |
| Critical chance | 5%, for double damage |
| Dash cooldown | 1.1 seconds |
 
## Core mechanics
 
**Dash.** A short burst of speed that makes you briefly invulnerable, so you can go straight through bullets.
 
**Super.** Charges as you deal damage, and needs 250 damage from empty. It fires 36 piercing bullets in a ring, deals triple damage to nearby enemies and clears nearby enemy bullets.
 
**Bushes.** While you are in a bush, shooters more than 230 units away stop firing and dashers that far away stop charging. Enemies still walk toward you.
 
**Combo.** Each kill within 2.2 seconds of the last adds 5% to the points you earn, up to triple at 40 kills. Taking damage resets it.
 
**Between waves.** Clearing a wave gives 100 × wave number points, restores 20% of your maximum health and pulls in all remaining XP.
 
## Power-ups
 
Enemies other than bosses have a 7% chance to drop one.
 
| Icon | Power-up | Effect |
|---|---|---|
| `+` | Heal | Restores 35 HP |
| `R` | Rapid fire | Faster shots that use no ammo, for 8 seconds |
| `S` | Shield | Blocks all hits for 6 seconds |
| `>` | Speed | 45% faster for 8 seconds |
| `B` | Bomb | Damages enemies in a wide area and clears enemy bullets |
 
## Upgrades
 
Each level offers three random choices from this list.
 
| Upgrade | Effect | Stops appearing at |
|---|---|---|
| Heavy Rounds | +25% bullet damage | No limit |
| Extra Barrel | +1 projectile per shot | 9 projectiles |
| Trigger Happy | Fire and reload 15% faster | Very fast fire rate |
| Big Mag | +1 ammo slot | 7 slots |
| Vitality | +25 maximum HP and heal 50 | No limit |
| Sneakers | +10% move speed | 450 speed |
| Piercing | Bullets pass through one more enemy | 5 enemies |
| Railgun | +18% bullet speed and +12% bullet lifetime | 1,800 bullet speed |
| Lucky Shot | +8% critical chance | 75% |
| Regeneration | +1.5 HP per second after 3 seconds unhurt | No limit |
| Vampire | Heal 1.5 HP per kill | No limit |
| Magnet | +70 XP pickup radius | No limit |
| Supercharger | Super charges 35% faster | No limit |
| Blink Boots | Dash cooldown -25% | 0.35 seconds |
 
## Enemies
 
| Enemy | From wave | HP | Damage | Points | XP | Behaviour |
|---|---:|---:|---:|---:|---:|---|
| Grunt | 1 | 28 | 12 | 10 | 1 | Chases you |
| Shooter | 2 | 24 | 10 | 15 | 2 | Keeps its distance and leads its shots |
| Dasher | 3 | 34 | 18 | 20 | 2 | Flashes, then charges |
| Splitter | 4 | 60 | 14 | 25 | 3 | Breaks into three minis |
| Tank | 6 | 150 | 26 | 45 | 6 | Slow and tough |
| Mini | From splitters and bosses | 10 | 8 | 5 | 1 | Small and fast |
| The Overlord | Every 5th | 900 | 30 | 600 | 56 | Boss |
 
These are base values. For regular enemies, each wave after the first adds 12% HP, 1.5% speed and 4% damage. Shooter bullets deal 80% of the listed damage. A circle and cross on the floor marks each spawn before it happens.
 
## Boss: The Overlord
 
The Overlord appears on every fifth wave, and each new one gains another 60% of its base health. It picks from four attacks:
 
- **Ring:** circles of bullets
- **Spiral:** rotating streams
- **Summon:** calls in grunts and minis
- **Charge:** winds up, then rushes you
 
Below half health it becomes enraged: it moves faster, rests less, fires denser patterns and summons more.
 
## Tips
 
- Dash through bullet rings instead of trying to outrun them.
- Lure the Overlord into a wall to cut its charge short.
- Stay near your kills. XP is only pulled in from a short distance during a wave.
 
## Save data
 
Your best score and best wave are saved in `neon_brawl_save.json`, beside the script, when you die and when you exit. A run you quit before it ends does not count. Delete the file to reset your scores.
 
## How the code works
 
This game shares its design with the other Python game. See **How the Python games work** on the [[Home]] page.
 
## Add an upgrade
 
1. Write a function that changes the player, such as `def up_armor(p): p.max_hp += 50`.
2. Add a row to `UPGRADES`: name, description, colour, function and an optional limit.
 
## Add an enemy
 
1. Add an entry to `KINDS`.
2. Add a movement branch in `Enemy.update()`. This step is required, because any unknown type falls through to the boss behaviour.
3. Add it to the pool in `Game.start_wave()`.
 
---
 
[[Home]] · [[Starfall Defender]] · [[Terraforge]] · [[Tidewright]]