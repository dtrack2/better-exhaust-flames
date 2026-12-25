# Better Exhaust Flames

**Real exhaust flames for GTA VI, timed to every pop.** Replaces the weak vanilla backfire puffs. No game files changed.

![Before and after](media/before-after.gif)

### [⬇ Download the latest version](https://github.com/dtrack2/better-exhaust-flames/releases/latest) · [Installation guide](#installation-guide) · [What's new](CHANGELOG.md)

## What it does

- **Real flames:** long exhaust flames shoot out of the pipes instead of the tiny vanilla puff.
- **Fires with the pops:** flames only come with an actual backfire you can hear. Calm driving stays clean.
- **Every burst is different:** sometimes one short pop, sometimes a long crackle.
- **All flame colours:** uses the exhaust flame colour you picked in the mod shop.
- **Only on cars that fit:** sports, super, muscle, classic sports, coupes and bikes, plus any car with a flame kit from the shop.
- **Night ready:** flames and glow are toned down at night, and no light leaks inside the car in first person.
- **Shift + K:** turn the whole mod on or off any time while playing.

## Installation guide

Never installed a mod before? Follow these steps in order.

You need **game version 1.0.2.1** in **story mode**, on Windows, running through one of these PC builds:

| PC build | Status | Where VISE and `plugins` go |
|---|---|---|
| **VODKA** | Tested in game | next to `vodka.exe` |
| **Larp More Better** | Tested in game | `bin` |
| **LarpCity** | Should work | `Larp\bin` |
| **CNF-Larp** | Should work | `bin` |
| **Clancy** | Should work | `mods\vise` |
| **VIctory**, **ReVIctory** | Should work | next to `victory.exe` or `revictory.exe` |
| **Vesper** | Should work | next to `vesper.exe` |
| **LARPSLOP** | Should work | next to `larp.exe` |

"Should work" means it runs the same game version and supports VISE, but nobody has tried this mod on it in game yet. If you do, please [say how it went](https://github.com/dtrack2/better-exhaust-flames/issues). Other builds with VISE may work too. Native Linux builds don't.

### Step 1: Make sure the game runs

Start the game once without any mods, then **close it**.

### Step 2: Install VISE

VISE is the mod loader. This mod can't run without it. **Already have VISE 0.7.1 or newer? Skip to step 3.**

**Larp More Better:** open `larp-launcher.exe`, go to the **Mods** tab and click **Install VISE**.

**Clancy:** open the **Mods** page in the Clancy launcher and install **VISE** from the mod catalogue. Clancy starts it by itself. Don't copy `xinput1_4.dll` next to `clancy.exe`.

**All other builds:**

1. Open the [VISE download page](https://github.com/letilav0/VISE/releases/latest).
2. Under **Assets**, download `VISE-Runner-Bundle-...-windows-x64.zip`. Don't pick the Linux, Kelvaroq or Developer SDK files.
3. Right-click the zip and choose **Extract All**. Don't run anything from inside the zip.
4. Double-click `Install-VISE.cmd`. If it asks for a folder, choose the one with your build's `.exe` (see the table).
5. If it asks about a trainer or menu, **None** is fine for this mod.

Start the game once, wait until you're in story mode, then close it. There should now be a file called `vise.log` in the folder from the table.

### Step 3: Install Better Exhaust Flames

1. Open the [download page](https://github.com/dtrack2/better-exhaust-flames/releases/latest) and get `BetterExhaustFlames-1.1.zip`. Don't pick "Source code".
2. Right-click the zip and choose **Extract All**.
3. Double-click `Install.cmd`. Pick your build from the list, or choose its folder. You can also drop your build's folder onto `Install.cmd`.

Updating? Do the same. Your settings are kept.

**Prefer to do it by hand?** Copy the `plugins` folder from the zip into the folder from the table, so both files end up in `plugins` right next to `vise_core.dll`.

### Step 4: Try it

1. Start the game and load story mode. The mod is on by default.
2. Get in a **sports, super or muscle car**. Ordinary cars stay clean on purpose.
3. Press **Shift + K**. You should see "Better Exhaust Flames: OFF" at the top of the screen. Press it again to turn it back on.
4. Rev the engine high and let off the gas, or drive hard and shift at high revs.

## It's not working

| Problem | What to do |
|---|---|
| There's no `vise.log` | VISE isn't installed in the right place. Do step 2 again. |
| The installer says VISE was not found | Choose your build's main folder, not the game's folder. If that doesn't help, do step 2 again. |
| Shift + K shows nothing | Check that both BetterExhaustFlames files are in the `plugins` folder right next to `vise_core.dll`. Then restart the game. |
| Shift + K works, but there are no flames | Use a sports car and rev it high. Calm driving gives no fire. |
| `vise.log` says "NOT RUNNING" | The same line says why: wrong game version, or VISE is too old. |
| Still stuck | Open `vise.log` in Notepad and search for "Better Exhaust Flames". Then open an [issue](https://github.com/dtrack2/better-exhaust-flames/issues) and say what you found. |

## Remove

Close the game and delete `BetterExhaustFlames.asi` and `BetterExhaustFlames.ini` from `plugins`.

## Settings

Open `plugins\BetterExhaustFlames.ini` in Notepad, then restart the game.

| Setting | What it does |
|---|---|
| `pop_volume` | How loud the pops are (1.0 = full, 0.3 = quiet) |
| `pop_rate` | How often it pops (0.5 = about half, up to 2.0) |
| `pop_length` | How long the flames burn |
| `night_size`, `night_glow` | Flame size and glow at night |
| `every_car` | 1 = flames on ordinary cars too |
| `toggle_key` | 0 = turns the Shift + K key off |

## Good to know

You may notice a tiny hitch (about 0.1 s) the first time you get into a car.

The mod was tested in game on VODKA (with VISE 0.7.1) and on Larp More Better. Newer versions support the same plugins, but if something breaks after a VISE update, please open an issue.

## Found a bug?

Open an [issue](https://github.com/dtrack2/better-exhaust-flames/issues) with your PC build, a short clip with sound, the car, and the flame colour. If you add `vise.log`, look through it first: it can show folder names from your PC.

## Credits

Built on [VISE](https://github.com/letilav0/VISE) by letilav0 (MIT, see [THIRD-PARTY.txt](THIRD-PARTY.txt)). Fan-made, not affiliated with Rockstar Games or Take-Two.
