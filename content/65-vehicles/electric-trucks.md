---
title: Electric trucks
part: Vehicles
order: 674
summary: How to make a truck that runs on its battery alone, carries batteries instead of fuel, and shows Power and Motor on the HUD instead of a gas tank and an engine.
---

# Electric trucks

The game already knows how to run a vehicle on electricity, because its drones do. A truck can do it
too. A truck built this way was driven in game on 2026-11-28. It ran on its battery alone, refilled
with batteries, and showed its own HUD.

There are three parts to it. The first two are the truck's own class files. The third is a change to
the game's files that every player needs.

## 1. Make the truck run on its battery

On `<TruckData>`:

```xml
<TruckData EnergySourceType="Electricity" ElectricChargeCapacity="110"
           ElectricityWasteModifier="1.0" ... />
```

- **Delete `FuelCapacity`** from the truck.
- **Keep the `<FuelTank>` damage block.** It looks like the one thing an electric truck doesn't need,
  but without it the world freezes on load. The HUD reads its damage capacity. Add a `<Battery>`
  damage block beside it.
- **Remove `<Exhaust>`**, or the truck puffs smoke.
- **Don't set `IsWheelDrone`.** Drones have it, but a truck runs on electricity without it. This was
  measured on the running game: energy source electricity, fuel 0 of 0.
- **Sizing the battery.** `ElectricChargeCapacity` divided by `ElectricityWasteModifier` gives the
  same range as a fuel tank of that many liters, at the same engine consumption.

## 2. Batteries, not fuel

Every supply the truck can carry has to be a battery. Any `FuelCapacity` left anywhere on the
truck, including a tent, a rack, a cargo slot item or any other add-on, gets used.

The first test truck seemed to "use both fuel and battery". The cause was its refill. It was
drawing from fuel slot items, and the truck itself never burned fuel. Before you ship, search the
whole mod for `FuelCapacity`. There must be none.

Swap each fuel slot item for a battery twin that carries `ElectricChargeCapacity` instead. Keep the
class names the same: saves record fitted add-ons by class name, and a renamed class drops off the
player's truck.

## 3. The HUD

Without a patch, an electric truck still shows the game's gas-tank slot and engine slot in its
repair ring. The stock HUD has no electric version for trucks.

The working patch changes three of the game's script modules (the HUD view, the HUD controller and
the store card) and one HUD graphics file. It works off `EnergySourceType` alone, so once it is
installed, every electric truck gets:

| Repair ring slot | Shows |
|---|---|
| Gas tank | a battery icon, **Power**, the battery gauge and battery damage |
| Engine | a motor icon and **Motor**. It still takes damage and can still be repaired |
| Tires, gearbox, suspension | the same as on any truck |

The store card shows a battery icon too. Fuel trucks and drones are not changed.

Facts measured on the way, so nobody has to find them again:

- The repair-part list in the game's scripts runs `ENGINE 0`, `WHEELS 1`, `SUSPENSION 2`,
  `GEARBOX 3`, `FUELTANK 4`, `BATTERY 5`, `VISUAL 6`, `ALL 7`, `REFUEL 8`, `UNKNOWN 9`.
- **New text keys don't load.** A key added to the game's `[strings]` files shows up as the raw key.
  A value the game doesn't recognize is shown as written, so the word "Motor" itself is stored. It
  is English in every language.
- Hiding a row of the left panel through its clip field does nothing.

!!! warning "PC only, and every player needs the patch"
    The HUD change edits `initial.pak` and the HUD graphics pak. A mod on mod.io can't carry it,
    and consoles can't run it. Ship it as a separate one-click fixer next to the truck. Replace the
    changed pieces in place and never rebuild `initial.pak` as a new zip; a rebuilt one crashes
    the game on load ([Step 6 of the quest item page](../60-custom/quest-item-pipeline.html#step-6-patch-the-game)).
    The patch tool isn't released yet. This page will link it when it is.

Without the patch the truck still works. It runs on its battery and refills with batteries, but the
HUD calls its battery a gas tank.

## Optional

- Give the engine classes an electric name and description, for example a dual-motor drive.
