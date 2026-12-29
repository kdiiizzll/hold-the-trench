# Hold the trench

A WW2 zombie trench defense game that runs in the browser. Send soldiers into three trenches and hold off 15 waves of undead Germans. Each kind of zombie has a soldier who beats it, so you have to read the order of attack and call the right men in time. A boss who raises the dead arrives on waves 10 and 15. After wave 15 it carries on as an endless mode.

## Play

Download the repository and open `index.html` in a browser. There is nothing to install or build. The game saves in your browser after each wave.

## Controls

| Input | Action |
|---|---|
| `1` to `6`, or click a soldier | Send that soldier in |
| Click a trench flag | Choose where new soldiers go |
| Arrows beside a flag | Move that squad forward or back |
| `Q` / `E`, then click the field | Mortars / airstrike |
| `Space` | Pause |
| `F` | Game speed |
| `M` | Sound on, music off, or all sound off |
| `Esc` | Cancel aiming, or pause |
| `N`, or the Next wave button | Send the next attack early |
| Left / right arrow keys, or drag | Look around on small screens |

## Maps

- **Dawn field:** open ground and evenly spaced trenches.
- **Night woods:** soldiers can only shoot zombies that are close or lit up by a flare.
- **Snowy village:** deep snow slows everyone, and the front trench is a long way out.

## How a wave works

1. Before each wave you see its order of attack: which zombies come first, second, third and so on.
2. Call the soldier who beats each group before it arrives. The wrong soldiers do about a tenth of the damage.
3. Supplies are tight, and each soldier type needs a few seconds before you can call it again, so you cannot fix a bad line-up at the last moment.
4. Not in the mood to wait? **Next wave** brings the next group on right away and pays the supplies you would have earned meanwhile. Once every group is out, it starts the next wave on top of this one.
5. Your men stay in their trenches between waves and patch up a little. If every trench is full, the next man you call replaces one of your most common type.

| Soldier | Beats |
|---|---|
| Rifleman | Shamblers, howlers, gas zombies |
| Assault | Runners, diggers |
| Gunner | Shamblers |
| Sniper | Bombers, dead gunners, officers |
| Bazooka | Brutes, the Iron General |
| Medic | Heals the men around him |

On Recruit, the card to call next is outlined in yellow.

## Zombies to watch for

- **Runners** (wave 1) are fast and weak.
- **Bombers** (wave 4) explode. Shoot them early and the blast hits their friends.
- **Diggers** (wave 5) tunnel under gunfire and come up at your trenches. Mortars and airstrikes hit them underground.
- **Officers and gunners** (wave 6). Officers make nearby zombies faster, and gunners shoot back.
- **Brutes** (wave 7) wear armor that stops most bullets.
- **Howlers** (wave 8) scream, which makes zombies sprint and rattles your soldiers.
- **Gas zombies** (wave 9) leave a poison cloud where they die.
- **The Iron General** (waves 10 and 15, then every fifth wave) turns bodies back into zombies and gets faster at half health.

## Changing the game

Everything is in `index.html`: the page, the drawing code, the sound, the music and the rules. The main settings are near the top of the script:

| Name | What it holds |
|---|---|
| `MEN` | Soldier stats and costs |
| `FOE` | Zombie stats |
| `VS`, `BEAT` | Which soldier beats which zombie |
| `CALL` | Mortars and airstrike |
| `UPS` | Upgrades for the whole army |
| `SQ` | Upgrades for each soldier type |
| `MAPS` | Trench positions, colours and special rules for each map |
| `DIFF` | Difficulty levels |
| `BAL` | Horde size, zombie health and speed, income, and how much the wrong soldier does (`off`) |

Each pose of a soldier or zombie is painted once by `bake()`, then reused, which keeps big waves smooth. The light, shadows, clouds and fog for each map are set just below `MAPS`. If the game runs slowly, `pace()` lowers the picture resolution by itself.

Falls are posed by the key frames in `FALLS`, reloading by `reload()`, and the lean from a hit by a small spring in `tick()`. These only change how things look, never the outcome of a fight.

Opening `index.html#dev` adds a `dev` object to the browser console for testing.
