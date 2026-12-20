---
title: Track units in place of wheels
part: Vehicles
order: 678
summary: How a truck can run on triangular rubber track units with its steering kept, what the game's files can and can't do for it, and how the Doc's TRAXX tool and plugin add them to stock scouts, scout-class truck mods and your own scout.
status: draft
---

# Track units in place of wheels

A track conversion swaps each wheel for a triangular rubber track unit: a drive sprocket on the hub, a frame with
idler and bogie wheels, and a rubber belt around them. The truck keeps its steering. Each unit swivels with the
knuckle, the way a wheel does. The real units are made for mud and snow, because the belt spreads the truck's weight
over a long, wide footprint.

The game has no track units. Its files can give a truck a big wheel that looks like one, but four things need more than
files. The [Doc's TRAXX tool](https://github.com/Pr1m4lc0d3/expeditions-tools/tree/main/docs-traxx) and its plugin add
them.

> **Draft.** Verified in game on one stock truck (2026-12-18): no spin, the mud footprint, tilting over rocks and the
> belt moving. Not yet checked in game: the inner wheels turning and the belt on the passenger side. PC only.
> **Not released yet:** the mod has no file on mod.io and the exe comes with the release. Don't run the tool on your game before then: a truck that names a wheel set the game can't find hides its other added wheel sets.

## What the files can do: one set, one part

A truck's wheel choices come from wheel sets (`classes/wheels/*.xml`). Each set holds tires and rims, and the garage
lets you mix any tire of a set with any rim of that set. To make the track and its frame one part:

- put the belt, the frame and the inner wheels in **one tire model**;
- give the set **one rim**, a tiny model hidden inside the hub.

There is then nothing to mix: picking the tire picks the whole unit.

A stock truck reaches a set in a mod through one line in its own file, `<CompatibleWheels Type="<set>_<mod id>" />`.
The line also carries `Scale` (the radius in meters, for a set drawn at radius 1) and `OffsetZ` (meters outward).
Stock truck files live in the game's `initial.pak`, so offering the set on a stock truck means adding that line there.
It's a PC-only change, and a game update puts the file back.

The 65 Series is a scout-class unit. The tool offers it only on trucks whose file says `TruckType="SCOUT"`: the 18
stock scouts, and scout-class trucks from mods. Bigger classes need bigger units of their own.

## What needs the plugin

| The real unit | In the game without help | What the plugin does |
|---|---|---|
| the frame stays upright while the belt drives | the whole model rolls with the wheel | draws the unit without the wheel's spin |
| a long footprint floats in mud | a round wheel sinks at one point | spreads the unit's weight over its length |
| the nose lifts over a rock | the model stays level | tilts the unit to the slope of the ground it just crossed |
| the belt crawls and the inner wheels turn | nothing moves | moves each belt link around the frame and turns each wheel by how far the belt moved |

The plugin finds track units by a marker in their tire: `SoftForceScale="0.117"` in `<WheelSoftness>`. No stock tire
uses that value.

## The rule for moving parts: no rotation of their own

The game draws a passenger-side wheel mirrored, so its outside faces out. It does this by flipping each part's own
axes. A part with no rotation of its own, like a frame, comes out right. A part that carries its own rotation, like a
belt link set at its angle around the loop, gets flipped along the wrong axis: the belt shows its inner face outward.

So build every moving part in the unit's own space, with no rotation of its own, and let the plugin move it each
frame. The tool's model build and plugin follow this rule.

## Step by step

1. Subscribe to **Doc's TRAXX** on mod.io, start the game once so it downloads, then close the game.
2. Run `DocsTraxx-for-Expeditions.exe` (from the
   [tool's page](https://github.com/Pr1m4lc0d3/expeditions-tools/tree/main/docs-traxx)) and choose **1**. It installs
   the plugin next to `Expeditions.exe`, lists the size it gives each stock scout, and asks before writing
   `initial.pak`.
3. In the garage, pick **Doc's TRAXX 65 Series** under Tires.

Each truck gets the unit at its own default wheel size × 1.118, the proportion that fits the Scout 800. Drones, the
raft and the ANK XM75 are left alone.

**Before you unsubscribe from the mod, remove the lines** (menu choice 3, or `--vanilla --remove`). When a truck names a
wheel set the game can't find, it also hides the other sets added to that truck.

## On a truck from a mod

Menu choice 2, or:

```
python docs_traxx.py --mod-dir "<...>\.modio\mods\<id>" --truck <truck>
```

This adds the same line to that truck's file in the mod's own pak, on your PC only, and keeps a copy beside the pak.
An update of that mod from mod.io undoes it.

## On your own truck, for everyone

Truck modders can offer the units on their own truck. Add the line to the truck's source XML before packing:

```
python docs_traxx.py --xml "<project>\Media\classes\trucks\<truck>.xml" --mod-id 6601686
```

Then list Doc's TRAXX as a dependency on the truck's mod.io page. Players still need the plugin for the unit to work.

## Keys

While the game window is in front: **Ctrl+F4** mud footprint on/off, **Ctrl+F5/F6** footprint stronger/weaker,
**Ctrl+F8** tilt on/off, **Ctrl+F9** belt and wheel movement on/off. The Skid Steer plugin uses plain F8 and F9, so the two
can be installed together.
