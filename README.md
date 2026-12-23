# Better Exhaust Flames

**Real exhaust flames for GTA VI, timed to every pop.** Replaces the weak vanilla backfire puffs. No game files changed.

![Before and after](media/before-after.gif)

### [⬇ Download the latest version](https://github.com/dtrack2/better-exhaust-flames/releases/latest) · [Installation guide](#installation-guide)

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

You need **GTA VI build 1.0.2.1** in **story mode**, running on Windows through **VODKA**. That's the only launcher tested so far.

### Step 1: Make sure the game runs

Start the game through VODKA once without any mods. If you don't have VODKA yet, get it only from [vodka.build](https://vodka.build/) and set it up first.

Then **close the game**.

### Step 2: Find your VODKA folder

This is the folder that has `vodka.exe` in it. You'll need it in the next steps.

Can't find it? In the VODKA launcher, open **Mods → Folders** and select **Open folder**. That opens a folder called `mods`. Go **up one level** and you're there.

### Step 3: Install VISE

VISE is the mod loader. This mod can't run without it. **Already have VISE 0.7.1 or newer? Skip to step 4.**

1. Open the [VISE download page](https://github.com/letilav0/VISE/releases/latest).
2. Under **Assets**, download `VISE-Runner-Bundle-...-windows-x64.zip`. Don't pick the Linux, Kelvaroq or Developer SDK files.
3. Right-click the zip and choose **Extract All**. Don't run anything from inside the zip.
4. In the extracted folder, double-click `Install-VISE.cmd`. It should find VODKA by itself. If it asks for a folder, choose the one with `vodka.exe`.
5. If it asks about a trainer or menu, pick what you like. This mod doesn't need one, so **None** is fine.
6. Start the game once, wait until you're in story mode, then close it.

**Check that it worked:** your VODKA folder now has a file called `vise.log` and a folder called `plugins`.

### Step 4: Install Better Exhaust Flames

1. Open the [Better Exhaust Flames download page](https://github.com/dtrack2/better-exhaust-flames/releases/latest).
2. Under **Assets**, download `BetterExhaustFlames-1.0.zip`. Don't pick "Source code".
3. Right-click the zip and choose **Extract All**.
4. Copy the `plugins` folder from it into your VODKA folder. If Windows asks about merging or replacing, say yes.

It should look like this:

```text
your VODKA folder
├─ vodka.exe
├─ xinput1_4.dll           (from VISE)
├─ vise_core.dll           (from VISE)
└─ plugins
   ├─ BetterExhaustFlames.asi
   └─ BetterExhaustFlames.ini
```

Use the `plugins` folder, **not** the `mods` folder.

### Step 5: Try it

1. Start the game and load story mode. The mod is on by default.
2. Get in a **sports, super or muscle car**. Ordinary cars stay clean on purpose.
3. Press **Shift + K**. You should see "Better Exhaust Flames: OFF" at the top of the screen. Press it again to turn it back on.
4. Rev the engine high and let off the gas, or drive hard and shift at high revs.

## It's not working

| Problem | What to do |
|---|---|
| There's no `vise.log` in the VODKA folder | VISE isn't installed in the right place. Do step 3 again. |
| Shift + K shows nothing | Check that both BetterExhaustFlames files are in `plugins`, not in `mods` or in a second `plugins` folder inside it. Then restart the game. |
| Shift + K works, but there are no flames | Use a sports car and rev it high. Calm driving gives no fire. |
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

The mod was tested in game with VISE 0.7.1. Newer versions support the same plugins, but if something breaks after a VISE update, please open an issue.

## Found a bug?

Open an [issue](https://github.com/dtrack2/better-exhaust-flames/issues) with a short clip with sound, the car, and the flame colour. If you add `vise.log`, look through it first: it can show folder names from your PC.

## Credits

Built on [VISE](https://github.com/letilav0/VISE) by letilav0 (MIT, see [THIRD-PARTY.txt](THIRD-PARTY.txt)). Fan-made, not affiliated with Rockstar Games or Take-Two.
