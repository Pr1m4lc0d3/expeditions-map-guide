---
title: Drone abilities, floating and submersible drones
part: Vehicles
order: 675
summary: How to give a drone of your own a metal detector or the truck radar, and how to make drones that float across water or drive along the bottom of it. All of it confirmed in game.
---

# Drone abilities, floating and submersible drones

These are drones the size of the game's own: a detector drone, a radar drone, floating copies of the
stock scout, cargo and anchor drones, and a cargo drone that crosses rivers on the bottom. All of
them were driven in game and did their jobs (2026-11-23 to 2026-11-28).

Any drone that ships in a mod first needs the game to accept it as a drone at all. That is step 1 of
[Small RC drones](rc-drones.html), and it applies here too.

## A metal detector on a drone

Build the detector as an add-on on the drone, the same way the stock `addon_detector` is built: a
`Rotator` with `IsMetalDetectorRotator="true"`, the four colored `Flare`s for what it finds, and
`HasMetalDetector="true"` on its `<TruckData>`.

**It still won't run on an electric drone until you change one more thing.** The detector menu item
checks the vehicle's **own** fuel tank and battery, and refuses unless both are above zero. Fuel or
charge on an add-on doesn't count. A drone has no tank, so the game says "Insufficent fuel" (the
game's spelling), even with a full battery.

The fix that works:

- `FuelCapacity="5"` on the drone's own `<TruckData>`.
- `ElectricChargeCapacity="10"` on the detector add-on.

When an ability refuses with a reason that doesn't make sense, read that item's
`unavailabilityReasons` in `initial.cache_block` before guessing. The real condition is there.

Measured with the drone detector: its range is 490 ft (150 m), and trees don't block it.

## The truck radar on a drone

The radar that uncovers the map around a parked truck runs on a drone too. It needs three things on
the add-on:

1. `HasRadar="true"` and `RadarElectricChargeCost="5.0"` on its `<TruckData>`.
2. A hinged part that moves: a `Body` with a `Hinge` constraint and a position `Motor`.
3. A `<PoweredConstraints>` chain named **exactly** `Watchpoint_Trailer`, driving that hinge. The
   game's radar script looks for that name.

```xml
<PoweredConstraints>
  <Chain Action="1" LocaleUid="UI_SCAN_WATCHPOINT" Name="Watchpoint_Trailer"
         ParentBodies="BoneAddon_cdt" ResetOnLoad="true">
    <Group FoldingDelay="0.2" Id="anim_part_01" UnfoldingDelay="0.2">
      <Constraint InitialFix="true" Name="RadarPanel" SpeedMult="0.5"
                  TerminalFix="false" Position="85" />
    </Group>
  </Chain>
</PoweredConstraints>
```

In game the panel rises, the HUD says "Area Scanned", and the map opens up in a circle with a
1,150 ft (350 m) radius. In a cave it reaches 0.45 of that.

!!! warning "Strip `MeshFrame` from any add-on with moving parts"
    If an add-on's `PhysicsModel` names a `MeshFrame`, the game draws only that one frame. A dish,
    a radar panel or a rotator under it then doesn't draw at all. The stock detectors name no
    `MeshFrame`. See [Add-on slots](addon-slots.html#meshframe-draws-one-frame).

## Floating drones

The easiest water drone is the game's own. Copy the stock scout, cargo or anchor drone class
unchanged, give it its own name, and change one thing: the wheel set, to a large balloon tire with
`IsBuoyant="true"`. The drone keeps its model, its job and its carrier, then floats high and paddles
across water.

The carrier needs copying too. Every stock carrier for that drone (each truck's own roof rack or
bed version) is an add-on with `WheelDroneType="drone_scout"` or similar. Copy each one, point
`WheelDroneType` at your floating drone's name, and give it its own name. The meshes stay the
game's.

## A drone that drives on the bottom

A cargo drone that ignores the current and drives along the riverbed crossed deep, fast-flowing
water in game without slowing down or washing away. It is the stock
`drone_cargo` class on its own mesh, with these changes:

| Setting | Stock cargo drone | On the bottom |
|---|---|---|
| Body `Mass` | 350 | 700 |
| Body `PushUpFactor` | the stock value | 0 |
| Tire `IsBuoyant` | true | false |
| Tire `PushUpFactor`, `RowingFactor` | 10, 20 | 0, 0 |
| Tire `BodyFriction`, `SubstanceFriction` | 2.5, 2.65 | 3.2, 3.4 |
| `Snorkel` origin | stock | about 20 ft (6 m) above the body |

Steel cleated wheels suit it. `ElectricChargeCapacity="40"` and `FuelCapacity="5"` gave it a
working range and kept its abilities available (see the detector rule above).

**What it can't do:** the game's camera never goes below the water surface, so you can't see the
drone while it is under.
