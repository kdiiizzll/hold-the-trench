# Hold the trench

A WW2 zombie trench defense game that runs in the browser. Send soldiers into three trenches, hold off 15 waves of undead Germans, and spend medals on upgrades between attacks. After wave 15 it carries on as an endless mode.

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
| `M` | Sound on or off |
| `Esc` | Cancel aiming, or pause |
| Left / right arrow keys, or drag | Look around on small screens |

## Maps

- **Dawn field:** open ground and evenly spaced trenches.
- **Night woods:** soldiers can only shoot zombies that are close or lit up by a flare.
- **Snowy village:** deep snow slows everyone, and some zombies come out of a ruined house behind the front trench.

## Changing the game

Everything is in `index.html`: the page, the drawing code, the sound and the rules. The main settings are near the top of the script:

| Name | What it holds |
|---|---|
| `MEN` | Soldier stats and costs |
| `FOE` | Zombie stats |
| `CALL` | Mortars and airstrike |
| `UPS` | Upgrades for the whole army |
| `SQ` | Upgrades for each soldier type |
| `MAPS` | Trench positions, colours and special rules for each map |
| `DIFF` | Difficulty levels |
| `BAL` | Horde size, zombie health and speed, and income |

Opening `index.html#dev` adds a `dev` object to the browser console for testing.
