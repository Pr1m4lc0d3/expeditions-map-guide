---
title: Skid steering
part: Vehicles
order: 677
summary: How a truck can turn on the spot like a tracked carrier, what the game's files can and can't do for it, and how the Skid Steer tool and plugin add it to a truck mod.
---

# Skid steering

A skid-steer vehicle never turns its wheels. It turns by driving the wheels on one side forward and the other side
back, like a tracked carrier, a skid loader or an eight-wheeled amphibious ATV. Standing still, it pivots on the
spot.

The game has no skid steering. Its files can lock a truck's wheels straight, but no setting drives the left and right
wheels against each other. The [Skid Steer tool](https://github.com/Pr1m4lc0d3/expeditions-tools/tree/main/skid-steer)
adds both parts:

| You want | Use |
|---|---|
| a truck from a mod that can switch to skid steering in the garage | the tool's **add Skid Steer to a truck mod** |
| the driving itself | the **Skid Steer plugin**, which the same tool installs next to the game |

> **Verified in game on one four-wheel truck mod** (2026-12-20): pivots standing still, turns while driving and
> backing up, stops when you let go. The tool applies the same method to any truck mod, and its add and remove were
> tested on a copy of a third-party truck mod, file by file. A third-party truck hasn't been driven in game yet.
> PC only.

## Why the files alone can't do it

A truck's wheels steer through `SteeringAngle` on each `<Wheel>`. Set it to `0` and the wheels stay straight, but the
truck then can't turn at all. The game splits the engine's torque between the wheels through its differentials and
sends both sides the same way: nothing in the truck, engine, gearbox or suspension files reverses one side. Driving
one side against the other needs a change to the game's drivetrain while it runs. That's what the plugin does.

## The garage option: a truck copy per suspension

A suspension set can swap in a whole different truck with `TruckReplacement`. The game uses this itself: one stock
truck's High and Crawler suspensions load a copy of the truck from `classes/truck_replacements/`. The tool uses the
same mechanism:

```xml
<!-- added to the truck's suspension file, a copy of its default set -->
<SuspensionSet _template="Normal" Name="..._suspension_default_skid" TruckReplacement="<truck>_skid">
    ...
    <GameData Price="6000">
        <UiDesc UiName="Skid Steer" UiDesc="Locks every wheel straight and drives them all. ..." />
    </GameData>
</SuspensionSet>
```

`classes/truck_replacements/<truck>_skid.xml` is a full copy of the truck with two changes on every `<Wheel>`:

- `SteeringAngle="0"`: the wheels never turn;
- `Torque="default"`: every wheel is always driven (full-time 4x4).

The truck's other suspensions and its normal steering stay as they were. You switch in the garage like any
suspension.

### Which `Torque` value means "always driven"

<span class="prov prov-meas">measured in game 2026-12-17</span>

| `Torque` | Driven in 2WD | Driven with AWD on |
|---|---|---|
| `default` | yes | yes |
| `full` | no | yes |

A truck copy with every wheel on `"full"` started and ran but never moved in 2WD, because no wheel was driven. On a
truck whose front wheels were `"full"`, a skid-steer turn in 2WD failed: only the rear wheels were driven.

### Keep the handbrake, skip the lockers

- **Handbrake:** leave `ConnectedToHandbrake` as the author set it. A test copy without it rolled freely when idle:
  all four wheels kept turning for about 6 seconds with no throttle and no push.
- **Lockers:** a diff lock makes the left and right wheels on an axle turn together, which is the opposite of
  skid steering. A real skid steer has no axle differential; each side has its own drive.

## The plugin

The plugin is a `version.dll` that sits next to `Expeditions.exe` in `Sources\Bin`. The game loads a `version.dll`
from its own folder before the one in Windows.
- The plugin forwards Windows' 17 version functions to the real DLL.
- It patches one spot in the drivetrain step, after checking that the game's bytes there are what it expects. On any
  other build it changes nothing and says so in `SherpSkid.log`.
- It works only on a truck whose wheels never turn under full steering. Every other truck drives as usual.

For each wheel of such a truck, while you steer:

```
push = side x steer x K x reference torque / number of driven wheels
```

`side` is +1 for one side of the truck and -1 for the other. The two sides get equal and opposite pushes, so the
total adds no forward push and the truck pivots. The reference torque is fixed (`TorqueRef`, 125000), because a push
that followed the engine's own torque was strongest in 1st gear and weakest at speed. In reverse, the direction swaps
so the truck turns like a car backing up.

- **Speed limit:** a wheel that runs too far ahead of the truck's average gets no more push, so one side can't spin up
  and roll the truck. The limit is 2.5 rad/s standing still and rises to 5 as the truck speeds up.
- **Hold:** during a turn on the spot, the plugin slows the wheels' shared roll so the truck turns about its middle.
  When you let go, it brakes the wheels for a moment so the turn stops there. Any throttle cancels it.
- **Only the truck you drive:** a parked skid steer truck ignores your steering while you drive something else.

### Why a fixed push, not a speed controller

<span class="prov prov-meas">measured in game 2026-12-17, per-wheel traces</span>

The obvious design measures each wheel's speed and corrects it toward a target many times a second. Four versions of
that failed:

- **A strong correction overshot.** Each wheel's push flipped direction every tenth of a second, and the wheels
  swung forward and back for a second or two after a turn.
- **A gentle one was too weak.** Standing still with full steering, the wheels reached about 1.1 of the 5 rad/s
  asked for.

A fixed push, sized by how far you steer, has no loop to overshoot. It was the first version that drove cleanly. The
hold came later, and it only slows wheels down.

### Read your input, not the wheels

The game keeps a truck's steering position and only re-centers it as the truck rolls. A stopped truck can hold 77%
steering for seconds after you let go. A plugin that reads that position keeps turning a truck nobody is steering.
The plugin reads your actual input instead: the keyboard (A/D and arrow keys) and an Xbox-style gamepad's left stick.
A racing wheel and rebound keys aren't seen.

## Step by step

1. **Close the game.** The tool won't write while it runs.
2. Download **SkidSteer-for-Expeditions.exe** from the
   [release](https://github.com/Pr1m4lc0d3/expeditions-tools/releases/tag/skid-steer-1.0.0) and double-click it.
3. Choose **install the skid steer plugin**. It puts `version.dll` and `SherpSkid.ini` in the game's `Sources\Bin`.
   It refuses to overwrite a `version.dll` that belongs to something else.
4. Skip this step if the truck already comes with a Skid Steer suspension. Otherwise, run it again and choose **add
   Skid Steer to a truck mod**. Pick the mod and the truck. It prints the two
   files it will write and asks before changing anything. It keeps one backup of the pak (`*.skid_bak`).
5. Start the game, open the truck in the garage and pick **Skid Steer** under Suspension.
6. Drive:
   - Steer to turn. Standing still, the truck pivots.
   - **F10** stronger, **F11** weaker, **F9** on/off.
   - **F8** flips the direction if left turns right. To keep that, set `Flip` in `SherpSkid.ini`.

**By hand:** the release also has **SkidSteer-plugin-only.zip**. Copy its two files into `Sources\Bin`, next to
`Expeditions.exe`. If a `version.dll` is already there, stop: it belongs to something else.

**Remove:** the same program has **remove Skid Steer from a truck mod** and **remove the skid steer plugin**.

**Refused:** a truck from the game itself, a truck with no suspension slot, or a truck whose suspension file comes
from the game or another mod. The tool only changes the mod's own pak.

**After a mod.io update** of the truck, its paks are replaced: run the tool again.

## When it goes wrong

Set `Trace=1` in `SherpSkid.ini` and drive for a minute. Each drive then writes `SherpSkidTrace.csv`: for every
wheel, 10 times a second, it records your input, the game's own torque, the plugin's push, the wheel's spin and its
brake. `SherpSkid.log` says whether the hook went in and which trucks it treats as skid trucks.

| You see | Look at |
|---|---|
| Nothing happens, log says the bytes don't match | another game build: the plugin stays off on purpose |
| Truck creeps off on its own | `ConnectedToHandbrake` on the copy's wheels |
| Won't turn in 2WD | `Torque` on the copy's wheels: all must be `"default"` |
| Turns the wrong way | F8, then `Flip` in the ini |
| Too slow or too wild | F10 / F11, then `K` in the ini |
| A turn on the spot wanders or keeps going | raise `Hold` in the ini a little |
