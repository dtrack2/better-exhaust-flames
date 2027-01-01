# Better Exhaust Flames

**Real exhaust flames for GTA VI, timed to every pop.** Replaces the weak vanilla backfire puffs. No game files changed.

![Before and after, version 1.8](media/before-after-1.8.webp)

*Left: the game's own flames at their best. Right: version 1.8 with the Realistic look and volumetric light.*

### [⬇ Download the latest version](https://github.com/dtrack2/better-exhaust-flames/releases/latest) · [Installation guide](#installation-guide) · [What's new](CHANGELOG.md)

## What it does

- **Real flames:** long exhaust flames shoot out of the pipes instead of the tiny vanilla puff.
- **Fires with the pops:** flames only come with an actual backfire you can hear. Calm driving stays clean.
- **Every burst is different:** sometimes one short pop, sometimes a long crackle.
- **All flame colours:** uses the exhaust flame colour you picked in the mod shop.
- **Only on modded cars:** a car needs an exhaust flame kit from the mod shop. Want it on all sporty cars, or every car? Change it in the menu.
- **Night ready:** flames and glow are toned down at night, and no light leaks inside the car in first person.
- **In-game menu (Shift + L):** change flame length, size, colour, glow, pops and more while you play.
- **Three looks:** Classic, **Realistic** (hot core, blue root, torn edges) or **Afterburner** (hot jet with shimmering air). Pick one in the menu.
- **Two light types:** **Performance** for the best frame rate, or **Volumetric**, where the fire lights up the air and smoke around it.
- **Shift + K:** turn the whole mod on or off any time while playing.

## See it in action

All filmed in game. The full video with sound is on the [1.8 release page](https://github.com/dtrack2/better-exhaust-flames/releases/tag/v1.8).

**Any colour, changed while you play**

![Changing the flame colour in the menu](media/colours-1.8.webp)

**Performance and Volumetric light**

![Performance light, then volumetric light](media/light-1.8.webp)

**Wind: Off, Light and Strong**

![Wind off, light and strong side by side](media/wind-1.8.webp)

**Quality: Low to Ultra**

![Low, Medium, High and Ultra quality side by side](media/quality-1.8.webp)

<details>
<summary><b>Older version: before and after 1.0</b></summary>

![Before and after, version 1.0](media/before-after-1.0.gif)

This look is still in the mod. Set **Preset** to **Classic** in the menu.

</details>

## Installation guide

Never installed a mod before? Follow these steps in order.

You need **game version 1.0.2.1** in **story mode**, on Windows, with any 64-bit Intel or AMD CPU, running through one of these PC builds. On Linux? See [Linux](#linux).

| PC build | Status | Where VISE and `plugins` go |
|---|---|---|
| **VODKA** | Tested in game | next to `vodka.exe` |
| **Larp More Better** | Tested in game with 1.1 | `bin` |
| **Tequila** | Should work (VISE 1.1.0 or newer) | next to `tequila.exe` |
| **LarpCity** | Should work | `Larp\bin` |
| **CNF** | Tested in game with 1.8.11 on CNF's newest build (ee424ca0e9) | `bin` |
| **Clancy** | Should work | `mods\vise` |
| **VIctory**, **ReVIctory** | Should work | next to `victory.exe` or `revictory.exe` |
| **Vesper** | Should work | next to `vesper.exe` |
| **LARPSLOP** | Should work | next to `larp.exe` |

"Should work" means it runs the same game version and supports VISE, but nobody has tried this mod on it in game yet. If you do, please [say how it went](https://github.com/dtrack2/better-exhaust-flames/issues). Other builds with VISE may work too. On Linux only PengVIn is supported, see [Linux](#linux).

### Step 1: Make sure the game runs

Start the game once without any mods, then **close it**.

### Step 2: Install VISE

VISE is the mod loader. This mod can't run without it. **Already have VISE 0.7.1 or newer? Skip to step 3.** Tequila needs VISE 1.1.0 or newer.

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

1. Open the [download page](https://github.com/dtrack2/better-exhaust-flames/releases/latest) and get `BetterExhaustFlames-1.8.11.zip`. Don't pick "Source code".
2. Right-click the zip and choose **Extract All**.
3. Double-click `Install.cmd`. Pick your build from the list, or choose its folder. You can also drop your build's folder onto `Install.cmd`.

**Tequila:** use `Install.cmd`, not the **Mods** page of the Tequila launcher. That page puts mods in the `mods` folder, where VISE doesn't look.

Updating? Do the same. Your settings are kept.

**Prefer to do it by hand?** Copy the `plugins` folder from the zip into the folder from the table, so both files end up in `plugins` right next to `vise_core.dll`.

### Step 4: Try it

1. Start the game and load story mode. The mod is on by default.
2. Get in a car and press **Shift + L**. The menu should open. Press **Enter** to try a flame.
3. By default only cars with a **flame kit from the mod shop** shoot flames. To change that, set **Cars** in the menu.
4. Rev the engine high and let off the gas, or drive hard and shift at high revs.

## Linux

The same zip has a version for **PengVIn**. It doesn't need VISE. You need game version 1.0.2.1 and a PengVIn with mod interface 1.6 or newer.

1. Close the game and extract the zip.
2. Open its `Linux` folder and copy the folder `better-exhaust-flames` into the mods folder you picked in **PengVIn Launcher**, **Mods**.
3. Switch the mod on in that list and start the game. The keys are the same.

Use 1.8.10 or newer: 1.8.9 gave no flames on Linux. This version was tested in game by a Linux player. Something wrong? Please open an [issue](https://github.com/dtrack2/better-exhaust-flames/issues) and add `BetterExhaustFlames.log`. The log and your settings are in `.pengvin/data/better-exhaust-flames/` inside your mods folder.

## It's not working

| Problem | What to do |
|---|---|
| There's no `vise.log` | VISE isn't installed in the right place. Do step 2 again. |
| The installer says VISE was not found | Choose your build's main folder, not the game's folder. If that doesn't help, do step 2 again. |
| Shift + L and Shift + K show nothing | Check that both BetterExhaustFlames files are in the `plugins` folder right next to `vise_core.dll`. Then restart the game. |
| The menu opens, but there are no flames | Your car needs a flame kit from the mod shop, or set **Cars** in the menu to **Sporty cars** or **Every car**. Then rev it high: calm driving gives no fire. |
| `vise.log` says `EXCEPTION_ILLEGAL_INSTRUCTION` | You have a version older than 1.8.3. Those crash on many CPUs. Update to the latest one. |
| `vise.log` says "NOT RUNNING" | The same line says why: wrong game version, or VISE is too old. |
| Still stuck | Double-click `Get-Log.cmd` from the zip. It puts `BetterExhaustFlames-report.txt` on your desktop, and the top of it says what's wrong. If that doesn't help, open an [issue](https://github.com/dtrack2/better-exhaust-flames/issues) and drag the file in. |

## Remove

Close the game and delete the `BetterExhaustFlames` files (`.asi`, `.ini` and `.log`) from `plugins`.

## Settings

Press **Shift + L** in the game. Changes work right away and are saved when you close the menu.

| Key | What it does |
|---|---|
| Arrow keys | Move and change |
| Tab | Next page |
| Enter | Try a flame |
| Backspace | Close |

On an Xbox controller: hold both shoulder buttons and press down on the d-pad to open it. A tries a flame, B closes.

| Page | What you can change |
|---|---|
| **Main** | On/off, which cars, preset (Classic, Realistic, My own), style (Subtle, Normal, Wild), pop amount and volume, reset |
| **Flames** | Look (Classic, Realistic or Afterburner), quality (Low to Ultra), colour (shop colour, 12 fixed colours, rainbow or your own), size, length, burn time, wind |
| **Lighting** | Light type (Performance or Volumetric), air glow, brightness, reach, glow and flame size at night, fire light, smoke, daytime strength |
| **Details** | Angle, spread, and the size of each part of the flame |

Everything is also in `plugins\BetterExhaustFlames.ini`, including `menu_key` if you want another letter than L, and `toggle_key=0` to turn off Shift + K.

### Recommended settings

| Page | Setting | Value |
|---|---|---|
| **Main** | Preset | Realistic |
| **Flames** | Quality | Ultra |
| | Size | 85% |
| | Length | 60% |
| | Wind | Strong |
| **Lighting** | Air glow | 90% |
| | Reach | 4 m |
| | Daytime strength | 60% |

Choose the preset first, then change the rest. Low frame rate? Set **Quality** to **Medium** and **Light type** to **Performance**.

### Light type

On the **Lighting** page, for every look:

- **Performance** (the default): the same light as in 1.0 and 1.1, one for the whole car.
- **Volumetric**: the fire lights up the air and thin smoke around it, the car gets about a third more light, and each side gets lights that move and flicker with its flame. **Air glow** sets how strong the air lights up. It follows the light around the car: weak in open sun, stronger in shade, clouds and rain, strongest in tunnels and at night.

### The looks

**Wind** (Off, Light or Strong) makes the flame sway and ripple on some revs, as if a gust catches it. The faster you drive, the straighter it stays. It is off by default.

**Fire light** (Lighting page) sets how much of the game's own fire burns inside the realistic flame. That gives the bloom, the lit smoke and the light on the bumper.

**Afterburner** is made inside the game: layered fire, a hot jet with shimmering air, and smoke. It hangs on the car, so it stays on the pipes at any speed. **Smoke** and **Heat core** set how much of each. The **Realistic** look is painted on the screen, and follows the pipes while you drive. In a fast spin the afterburner takes over.

**Daytime strength** (Lighting page) sets how solid the realistic flame is in bright sun. 60% is the default and looks best: more can look fake in daylight, less is hard to see. In darker places it goes to full strength by itself.

**Quality** goes from Low to Ultra. Ultra is the default and draws the flame at full screen resolution. Lower it if your game stutters when a flame is burning.

It is drawn on top of the game picture, so it does not show in mirrors or puddles; the glow on the road does.

## Good to know

You may notice a tiny hitch (about 0.1 s) the first time you get into a car.

**Realistic flame shows before or after its light?** Change **Picture delay** on the **Details** page: higher if the flame is early, lower if it's late.

Version 1.8.11 was tested in game on CNF's newest build (ee424ca0e9), 1.8.9 on VODKA, 1.8.10 on Linux with PengVIn (1.8.11 changes nothing for those two), and the CPU fix of 1.8.3 on VODKA with an Intel i5-10400F and VISE 1.1.0. Larp More Better was tested with 1.1. Newer VISE versions support the same plugins, but if something breaks after a VISE update, please open an issue.

## Found a bug?

Open an [issue](https://github.com/dtrack2/better-exhaust-flames/issues) with your PC build, a short clip with sound, the car, and the flame colour. Please add the report from `Get-Log.cmd`. Folder names and your user name are hidden in it, but have a look before you post it.

## Credits

Built on [VISE](https://github.com/letilav0/VISE) by letilav0 (MIT, see [THIRD-PARTY.txt](THIRD-PARTY.txt)). The Linux version uses the mod interface of PengVIn (MIT). Fan-made, not affiliated with Rockstar Games or Take-Two.
