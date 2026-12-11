---
title: D's Nutz on mod trucks
part: Vehicles
order: 669
summary: How D's Nutz hang from a truck's rear hitch, and how to give a truck from a mod its own pair with the D's Nutz tool, checked by eye from a picture before anything is installed.
---

# D's Nutz on mod trucks

**Doc's Rocks D's Nutz** on [mod.io](https://mod.io/g/expeditions/m/docs-rocks-ds-nutz) hangs a pair of D's Nutz
off the rear hitch of every truck that came with the game: eight colors, each with its own perk, fitted from the
garage's **Rear** menu, swinging from a shackle on a tab under the hitch. A truck from a mod doesn't get them,
because the mod's author never gave it a slot for them. This page shows how a truck takes D's Nutz, and how the
[D's Nutz tool](https://github.com/Pr1m4lc0d3/expeditions-tools/tree/main/ds-nutz) gives one to a truck mod you
have installed.

| You want | Use |
|---|---|
| D's Nutz on the trucks that came with the game | **Doc's Rocks D's Nutz** on [mod.io](https://mod.io/g/expeditions/m/docs-rocks-ds-nutz). PC only, one installer |
| D's Nutz on a truck mod you have installed | The [D's Nutz tool](https://github.com/Pr1m4lc0d3/expeditions-tools/tree/main/ds-nutz), after you have installed the mod.io one |

> **Not yet checked in game on a third-party truck mod.** The tool's placement matches hand-placed hitch points on
> five of seven trucks to the millimeter, and its add and remove were tested on a copy of a truck mod, file by file.

## How a truck takes D's Nutz

A truck only offers the add-ons it has a **slot** for. The slot is an `AddonSockets` entry in the truck's class
file, and every add-on names the slot it fits with `InstallSocket`. For D's Nutz the slot also says **where** the
pair hangs, with `Offset`:

```xml
<!-- in the truck's class, inside <GameData> -->
<AddonSockets>
    <Socket Names="DsNutsFJBruiserM3814860" Offset="(-2.6122; 0.4206; 0)" ParentFrame="BoneChassis_cdt" />
</AddonSockets>

<!-- in each of the eight pairs' classes -->
<InstallSocket Type="DsNutsFJBruiserM3814860" />
```

Two things about that slot are easy to get wrong:

- **`Offset` is in the truck's model space**, meters, x forward, y up, z to the truck's left. It is *not* added to
  the `ParentFrame`'s position. `ParentFrame` only decides what the pair moves with (the chassis, so it rides with
  the frame, not the cab).
- **The name carries the mod's id** (`M3814860`). Vanilla trucks use plain names like `DsNutsDon71`; without the id,
  a mod truck that reuses a vanilla truck's name would list the vanilla pairs too.

The point in `Offset` is the **shackle pin**: the mesh of every pair starts there, with the tab above it (welded
to the steel) and the pair hanging 8.8 in (0.224 m) below it. The pair swings on two hinges, the shackle on its
pin and the pair on the shackle's bow, so the slot only has to be right where the tab meets the steel.

## How the tool finds the hitch

The tool reads the truck's converted mesh out of the mod and looks for the lowest solid underside near the back of
the truck, on its centerline:

1. It shoots rays straight up from under the truck, every 0.2 in (5 mm) along the centerline, starting at the very back.
2. A spot counts only if five rays across the tab's 0.31 x 0.47 in (8 x 12 mm) footprint all hit within 0.47 in (12 mm) of each other: the
   tab needs flat steel to sit on.
3. Of those spots, it takes the lowest one nearest the back (a hitch, a crossmember or a bumper's underside), and
   puts the shackle pin 0.81 in (20.5 mm) under it.

Some truck builders store the whole body relative to the chassis bone rather than where the game draws it. The
tool catches that: if the steel would reach far below the ground the truck's own wheels stand on, it adds the
chassis bone's placement. (The trucks built with the truck-builder sit exactly 1 m low without this.)

Some meshes use a layout the reader can't follow. For those the tool says it can't read the underside, and you
give the point yourself (below).

**Always look at the picture.** The tool draws the rear of the truck from the side and from behind: its steel in
gray, the wheels and the ground line in blue, and the pair in orange. If the pair is hanging from thin air, or
through the bumper, it is in the wrong place.

## Step by step

You need **Expeditions** on PC and **Doc's Rocks D's Nutz** installed from mod.io: the tool copies the eight pairs
(their classes, meshes and textures) from it. No Blender and no editor.

1. **Close the game.**
2. **Get the tool:** download **DsNutz-for-Truck-Mods.exe** from the
   [releases](https://github.com/Pr1m4lc0d3/expeditions-tools/releases), or run `add_ds_nutz.py` with Python.
3. **Run it.** Double-click the exe (or `python add_ds_nutz.py`). It lists your truck mods; pick the mod, then the
   truck.
4. **Look at the picture.** It opens on its own (and is saved as
   `Documents\My Games\Expeditions\DsNutz\<truck>_hitch.png`). The bottom line says how far the pair hangs above
   the ground.
5. **Say yes** if the pair hangs from the truck's steel. The tool backs up the mod's paks once (`*.dsnutz_bak`),
   adds the slot, and puts the eight pairs in the mod.
6. **Start the game,** open the truck in the garage, and look in **Rear**.

### When the spot is wrong

Run it from a command prompt and move the point, then look again:

```
add_ds_nutz.py --mod-dir "<...>\Mods\.modio\mods\<id>" --truck <name> --plan --nudge 0 0.05 0
```

`--nudge DX DY DZ` moves the hang point by that many meters (x forward, y up, z to the truck's left);
`--at X Y Z` sets it outright. Drop `--plan` to install once the picture is right. To start over:

```
add_ds_nutz.py --mod-dir "<...>" --truck <name> --remove
```

`--remove` takes out exactly what the tool added and leaves the rest of the paks as they were. The meshes and
textures go when the last truck in that mod loses its pairs.

**Using an AI assistant?** Point it at the tool's
[AGENTS.md](https://github.com/Pr1m4lc0d3/expeditions-tools/blob/main/ds-nutz/AGENTS.md) and say "put D's Nutz on my
truck". It runs the plan, shows you the picture, and installs only when you say yes.

## Sharing

Changing a truck on your own PC is yours to do. Uploading someone else's truck with D's Nutz added needs their
permission or their license. A mod.io update of that truck replaces its paks, so run the tool again afterwards.
