# Better Car Flames

**Real exhaust flames for GTA VI, timed to every pop.** Replaces the weak vanilla backfire puffs. No game files changed.

![Before and after](media/before-after.gif)

### [⬇ Download the latest version](https://github.com/dtrack2/better-car-flames/releases/latest)

## What it does

- **Real flames:** long exhaust flames shoot out of the pipes instead of the tiny vanilla puff.
- **Fires with the pops:** flames only come with an actual backfire you can hear. Calm driving stays clean.
- **Every burst is different:** sometimes one short pop, sometimes a long crackle.
- **All flame colours:** uses the exhaust flame colour you picked in the mod shop.
- **Only on cars that fit:** sports, super, muscle, classic sports, coupes and bikes, plus any car with a flame kit from the shop.
- **Night ready:** flames and glow are toned down at night, and no light leaks inside the car in first person.
- **Shift + K:** turn the whole mod on or off any time while playing.

## You need

- GTA VI build **1.0.2.1**, story mode, running through **VODKA** on Windows (the only launcher tested so far)
- [VISE](https://github.com/letilav0/VISE/releases/latest) **0.7.1** or newer

## Install

1. Close the game.
2. Download `BetterCarFlames-1.0.zip` and copy its `plugins` folder into the folder that has `vodka.exe`.
3. Start the game. The mod is on by default.

**Used the AfterFire Jet test version?** Delete `AfterFireJet.asi` and `AfterFireJet.ini` from `plugins` first, or both will run.

**Remove:** close the game and delete `BetterCarFlames.asi` and `BetterCarFlames.ini` from `plugins`.

## Settings

Open `plugins\BetterCarFlames.ini` in Notepad, then restart the game.

| Setting | What it does |
|---|---|
| `pop_volume` | How loud the pops are (1.0 = full, 0.3 = quiet) |
| `pop_rate` | How often it pops (0.5 = about half, up to 2.0) |
| `pop_length` | How long the flames burn |
| `night_size`, `night_glow` | Flame size and glow at night |
| `every_car` | 1 = flames on ordinary cars too |
| `toggle_key` | 0 = turns the Shift + K key off |

## Known issue

You may notice a tiny hitch (about 0.1 s) the first time you get into a car.

## Found a bug?

Open an [issue](https://github.com/dtrack2/better-car-flames/issues) with a short clip with sound, the car, and the flame colour. If you add `vise.log`, look through it first: it can show folder names from your PC.

## Credits

Built on [VISE](https://github.com/letilav0/VISE) by letilav0 (MIT, see [THIRD-PARTY.txt](THIRD-PARTY.txt)). Fan-made, not affiliated with Rockstar Games or Take-Two.
