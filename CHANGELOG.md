# Changelog

## 1.8.11 (1 January 2027)

- **Fixed: flames trailing behind the car.** On CNF's newest build (ee424ca0e9) the Realistic flame could trail behind the car while the camera moved, like when braking or turning. CNF shows its picture sooner than other builds, and the flame now keeps up with it.
- **CNF's newest build (ee424ca0e9) is now tested in game and working.**

Nothing changed on other builds or on Linux. The settings are the same.

## 1.8.10 (30 December 2026)

- **Fixed: no flames at all on Linux.** The mod couldn't connect to the game's backfire sound in PengVIn, so it never heard a pop. That was a mistake in the mod.
- **Fixed: shop exhausts not found on Linux.** Flames now come out of the exhaust you fitted in the mod shop there too, side exhausts included.

Nothing changed on Windows. The settings are the same.

## 1.8.9 (30 December 2026)

- **Fixed: side exhausts.** Fire now comes out of the side pipes, pointing outwards, and no longer out of the back as well. Works for single, double and triple side exhausts from the mod shop, with or without a flame kit.
- **Fixed: flames where there's no pipe.** Only the exhausts that are really on your car shoot fire. A single exhaust gives a single flame, and no exhaust gives no fire.
- **Fixed: side flames showing through the car.** The Realistic flame and its glow now stop at the edge of the body.
- **New: Linux version for PengVIn**, in the same zip. It doesn't need VISE. It passes the mod's own tests, but nobody has tried it in game yet.

The settings are the same as in 1.8.3. Versions 1.8.4 to 1.8.8 were never released.

## 1.8.3 (28 December 2026)

- **Fixed: crash at start on many CPUs** (`EXCEPTION_ILLEGAL_INSTRUCTION` in `vise.log`, no menu, no flames). Every version before this one needed AVX-512 by mistake, which many Intel and AMD CPUs don't have. The mod now runs on every 64-bit CPU.
- **Tequila support:** the installer finds Tequila by itself, and the exhaust sound works with its native version too. Not tried in game on Tequila yet.
- **New: `Get-Log.cmd`.** Something not working? Double-click it. It puts one report on your desktop that says what's wrong and is easy to send. Nothing is sent by itself.

The look and the settings are the same as in 1.8.2.

## 1.8.2 (27 December 2026)

- **Better flames in daylight:** in bright sun the Realistic flame is now a bit see-through, like real fire, instead of looking painted on. All colours stay the same.
- **Light that fits where you are:** the flame and the volumetric glow now follow the light around your car. The glow is weak in open sun, stronger in shade, clouds and rain, and strongest in tunnels and at night.
- **New setting: Daytime strength** on the **Lighting** page. 60% is the default and looks best. The menu warns you if you pick something else.
- **Flame and light timing** adjusted again. **Picture delay** on the **Details** page now starts at 3.

## 1.8.1 (26 December 2026)

- **Fixed:** the Realistic flame now stays on while you drive. Before, it switched to another flame above about 20 km/h. In a fast spin the afterburner still takes over.
- **Flame and light timing:** the Realistic flame should now show together with its light. If it's early or late on your PC, change **Picture delay** on the **Details** page of the menu.
- Volumetric air glow now works while driving too.

## 1.8 (26 December 2026)

- **New flame look: Realistic.** Hot core, blue root, torn edges and a few embers, different every pop. Turn it on in the menu: **Flames**, **Look**.
- **New flame look: Afterburner.** A hot jet with shimmering air, fire and smoke. Settings: Smoke, Heat core.
- **Light type setting**, for every look (**Lighting** page):
  - **Performance** (the default): the same light as in 1.0 and 1.1, easiest on your PC.
  - **Volumetric**: the fire lights up the air and smoke around it, with more light on the car and lights that move with each flame. **Air glow** sets how strong.
- **Fire light setting** for the realistic look: the game's own fire glows inside the flame.
- **Wind setting**: Off (the default), Light or Strong. On some revs the flame sways and ripples as if a gust catches it.
- **Quality setting** for the realistic look: Low, Medium, High or Ultra (full screen resolution, the default).
- **New in-game menu:** press **Shift + L** to change flame length, size, colour, burn time, glow, pops and more while you play. Everything is saved.
- **Pick any flame colour**, whatever kit your car has. Includes rainbow and a custom colour.
- **Presets:** **Classic** sets everything the way it was in 1.0 and 1.1. **Realistic** gives you the new flame with volumetric light. Your own settings are kept, so you can switch back.
- **Styles:** Subtle, Normal or Wild in one step.
- **Changed: only cars with a flame kit from the mod shop shoot flames now.** Want it like before? Set **Cars** to **Sporty cars** in the menu. There's also **Every car**.

**Known issue:** with the Realistic look, the flame can show a split second before its light hits the car.

Tested in game on VODKA. Larp More Better was tested with 1.1. The other builds run the same game version and support VISE, so it should work there too. If you try one, please [say how it went](https://github.com/dtrack2/better-exhaust-flames/issues).

## 1.1 (25 December 2026)

**Now made for more PC builds, not just VODKA:** Larp More Better, LarpCity, CNF-Larp, Clancy, VIctory, ReVIctory, Vesper and LARPSLOP. One download for all of them.

- **New installer:** double-click `Install.cmd` and pick your build. It finds the right folder, keeps your settings when you update, and turns off older versions of the mod.
- **Clear reason when it can't run:** `vise.log` now says why, for example the wrong game version or a VISE that's too old.
- **New installation guide** with the right folder for each build.

Flames, sounds and settings are the same as in 1.0.

Tested in game on VODKA (before this update) and Larp More Better. The other builds run the same game version and support VISE, so it should work there too. If you try one, please [say how it went](https://github.com/dtrack2/better-exhaust-flames/issues).

## 1.0

First release.
