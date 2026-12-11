---
title: The objective system map
part: Missions
order: 505
summary: Every kind of objective, stage, lock and reward in one place, with how far each has been proven, for planning a story.
---

This page lists everything a story can be built from, and how sure we are that it works
on a custom map. Each part has its own page in this section with the detail.

!!! note "How to read the Status column"
    Every row says how far that part has been taken, as of December 2026. Only
    PROVEN means it was seen working in a running game on a custom map. Build a
    story's spine from PROVEN parts, and test anything else on a small map
    before a whole campaign depends on it. "Failed in test" and "Do not use"
    are results too: those were tried, or are ruled out by Saber.

| Status | Means |
|---|---|
| PROVEN | run in game on a custom map |
| ON A CUSTOM MAP | written into a custom map, but not re-tested for this page |
| DOCUMENTED | Saber's Expeditions guide describes it; not tried on a custom map |
| ENGINE ONLY | in the engine's schema but missing from Saber's guide; unknown if mods can use it |
| Failed in test | tried in game on a custom map and it did not do what the field promises |

## 1. The shape of a story

```
Region (optional)
  Map
    Objective            Expedition | Contract | Task
      Lock               blockerObjectives, requirements
      Stage [0]          stages run in order
        Substage         substages in one stage run in any order
        Stage reward     fires when this stage closes
      Stage [1] ...
      Final rewards      fire when the objective finishes
```

Three ideas carry every story:

- **Order** comes from stages. Same stage means any order; next stage means after.
- **Gating** comes from locks. One objective opens another.
- **Change** comes from rewards. A reward can change the world mid-story.

## 2. Kinds of objective

| Kind | Where it lives | How the player starts it | Status |
|---|---|---|---|
| Expedition | `contractsSettings`, `contractType` 1 | Expedition selection menu | PROVEN |
| Free Roam | an Expedition with one stage holding only `freeRoamInfo` | Menu | PROVEN |
| Contract | `contractsSettings`, `contractType` 0 | On the map | PROVEN, paying part rewards |
| Task | `tasksSettings`, needs `taskGiverZone` | Driving to a giver zone | PROVEN |
| Contest | `contestSettings` | Not used in Expeditions, says Saber | none |
| Regional contract | region file, zones from all maps | Described for SnowRunner only | Not needed: see below |

A normal Expedition stored on one map already spans maps, so a separate regional
contract hasn't been needed. PROVEN, November 2026.

Every map needs one Expedition and one deploy zone. Give every map a Free Roam too.
Objective names must be unique across all kinds.

## 3. Things a stage can ask for

### Documented substages

| Section | Player does | Key fields | Status |
|---|---|---|---|
| `visitAllZones` | Reach zones | `zones[].globalZoneId`, `uiDesc` | PROVEN, also across maps |
| `freeRoamInfo` | Nothing: Free Roam only | `map`, `uiDesc` | PROVEN |
| `takeInventory` | Collect items from zones | `zoneToTakeInvFrom[].zoneGlobalId`, `inventoryToTake` | PROVEN |
| `objectConstruction` | Deliver items, fuel, repairs, power; can build a model | `zoneToFill[].globalZoneId`, `inventory`, `fuelNum`, `repairsNum`, `electroNum`, `model` | PROVEN for a quest item, part deliveries included; see Traps and [Construction zones](../40-zones/construction-zones.html#a-delivery-that-works). Fuel, repairs and power: DOCUMENTED |
| `truckDelivery` | Drive a placed truck to a zone; on a custom map the parked truck's Id needs the map prefix ([unlocking trucks and parts](vehicle-unlocks.html)) | `globalZoneDeliveryId`, `afterStageFinished` | PROVEN |
| `scoutingInfo` | Explore an area to a percentage | `scoutingsProp[]`: `zoneGlobalId`, `radius`, `winCondition`, offset | DOCUMENTED |
| `minigameInfo` | Play minigames | `minigames[]`: `zoneGlobalId`, `name`; settings sit on the zone | DOCUMENTED |
| `makeActionInZone` | Seismic prospecting at hidden zones | Same shape as `visitAllZones` | DOCUMENTED |

### In the engine, missing from Saber's guide

| Section | Looks like | Zone prop | Status |
|---|---|---|---|
| `objectInteraction` | Interact with a placed, animated model | `interactionZoneId`, `modelPlacementZoneId`, `animModelName`, `animStagesProgress` | ENGINE ONLY |
| `puzzleInfo` | A puzzle at a zone | `ZonePropertyPuzzleZone`; 2 in the vanilla dump | ENGINE ONLY |
| `cutsceneInfo` | Play a cutscene | `ZonePropertyCutscene`; 29 in the vanilla dump | ENGINE ONLY |
| `otherMapGatewaySelectionSettings` | Unknown, tied to gateways | Hidden from mods | ENGINE ONLY |
| `tutorialViewsOnCompleteStage` | Shows a tutorial when a stage ends | None | ENGINE ONLY |

### Minigames

Settings go on a `ZonePropertyMinigame` zone. The count is how many sit in the vanilla game dump.

| Type | Saber's page | Vanilla count | Status |
|---|---|---|---|
| `CAMERA` | Taking photos | 195 | DOCUMENTED |
| `VISUAL_INSPECTION` | Visual inspection | 118 | DOCUMENTED |
| `PROCESS_POINTS` | Probably scanning with a drone (unconfirmed) | 52 | DOCUMENTED |
| `ECHOLOT_SCAN` | Echo sounder | 44 | DOCUMENTED |
| `LOOK_AT_OBJECT` | None found | Not counted | ENGINE ONLY |

## 4. Locks and requirements

| Field | Effect | Status |
|---|---|---|
| `blockerObjectives` | Locks until listed objectives finish. Use the full saved name `mod_<id>_<name>`. Hidden in the editor; see [Gateways between maps](../40-zones/gateways.html) | PROVEN |
| `blockerMap` | Saber: locks until a map is opened. Did not lock a menu row | Failed in test |
| `zoneDiscoverability` | Hides a zone until found by truck, drone or binoculars | PROVEN on a deploy zone starting `NOT_EXPLORED`; other states and the specialist requirements DOCUMENTED. See [Hiding and revealing zones](../40-zones/discoverability.html) |
| `requiredInventory` | Items needed | DOCUMENTED |
| `requiredSpecialities` | Specialists needed | DOCUMENTED |
| `requiredTruckAddons` | Truck addons needed | DOCUMENTED |

## 5. Rewards

Rewards go on the whole objective, or on one stage to fire mid-story.

| Reward | Gives | Status |
|---|---|---|
| `ObjectiveRewardMoney` | Money | PROVEN |
| `ObjectiveRewardOpenZoneProperties` | Opens a zone with new props, such as a base | PROVEN |
| `ObjectiveRewardUpdateZoneProperties` | Adds props to a zone; `zoneSettingsToRemove` takes them off | DOCUMENTED |
| `ObjectiveRewardUnlock` | Unlocks a truck, a custom one included | PROVEN |
| `ObjectiveRewardItem` | Gives a truck or upgrade; unlocks a custom truck's parts | PROVEN |
| `ObjectiveRewardBaseUpgrade` | Unlocks an FOB module | DOCUMENTED |
| `ObjectiveRewardSpecialist` | Unlocks a specialist | DOCUMENTED |
| `ObjectiveRewardSticker` | Gives a sticker | DOCUMENTED |
| `ObjectiveRewardAddItemsToZone` | Puts items in a zone | ENGINE ONLY |
| Unlocking an item for Workshop crafting | No reward does this. The craft list never consults an unlock | Not possible: read from the game's scripts, not tested in game |
| `ObjectiveRewardOverlayState` | Changes an overlay's state | ENGINE ONLY |
| `ObjectiveRewardZoneInventoryRandModifier` | Changes a zone's random loot | ENGINE ONLY |
| `ContestResultRewards` | Nothing: it has never paid out on our maps | Do not use |
| `ObjectiveRewardsUpgradeGarage` | Not used in Expeditions | Do not use |

**Bonus rewards**, Expeditions only: extra money for how the player did it. Conditions
include little damage, no recovery, few engine stalls, not using an item, and few
minigame failures. DOCUMENTED.

## 6. Presentation

| Field | Effect | Status |
|---|---|---|
| `description`, `uiDesc` | Listing and objective text, plain text only | PROVEN |
| `name` | The objective's id and also its title. A task's title and the delivery popup's header show the raw saved name, `mod_level_<map>_<name>` | Seen in game; no way found to replace it |
| `employer` | Name and logo | PROVEN |
| `notification` on a zone | Message when reached | PROVEN |
| `zoneDiscoverability.discoveryMessage` | Message when found | PROVEN |
| `difficulty`, `wayLength`, `tips` | Details; not shown on the selection screen we tested | Unknown |
| `prepayment` | Money up front | ON A CUSTOM MAP |
| `radiusSett` | Shows a search area, not the exact zone | ON A CUSTOM MAP |
| Fake zones | Wrong spots with their own message | ON A CUSTOM MAP |
| `uiMinimapScreenshot` | Nothing: No Signal stays | Failed in test |
| `UI_` keys with `texts\strings_english.str` | Showed the raw key on a map | Failed in test |
| `texts\strings_english.str` in the map pak, keyed by an objective's full saved name | Title stayed the raw name | Failed in test |

Zones that tell a story without an objective:

| Zone prop | Effect | Status |
|---|---|---|
| `ZonePropertyHiddenHint` | A map marker for a Climb, Ford or Shortcut, found by binoculars, drone or in Map mode. See [Hiding and revealing zones](../40-zones/discoverability.html#climbs-fords-and-shortcuts-hint-zones) | DOCUMENTED |
| `ZonePropertyNotification` | A message when the player enters | DOCUMENTED |
| `ZonePropertyObjectConstructionInZone` | A delivery that builds something with no objective. See [Construction zones](../40-zones/construction-zones.html) | ON A CUSTOM MAP; an item delivery was tried and not completed |
| `ZonePropertyWatchpoint` | Saber describes it for SnowRunner only | Not tried |

## 7. Traps

1. A lock needs the full saved name. A plain name never clears.
2. Start the chain from the region group, or its saved name differs.
3. The pack rewrites references to another map as `level_<name>`. They must read `mod_level_<name>` in the `.pak`; run `after_pack.py` after every pack and it corrects them. See [Packing your map](../70-shipping/packing.html#after-every-pack-the-fix-then-the-check).
4. Every stage needs one required substage.
5. A dangling zone reference hangs the Deploy screen.
6. A null `localOffsetScoutingAreaRelativeZone` crashes.
7. Opening a module zone before its base exists breaks every popup after it.
8. Finishing an Expedition keeps the player on the map.
9. Hidden editor fields survive a pack, so they can be written in the JSON.
10. **A delivery checks the item type, and a blank id means the type's default item.** A
    plain `Quest_item` (type 14) completes with a blank `invId`, as vanilla writes it. A
    custom item needs its id in `invId` and a small game patch, which makes it PC only.
    Proven in game in November 2026: a task delivering three of a custom item finished,
    with part deliveries, and paid its stage reward.
    See [Delivering a custom item](../60-custom/items.html#delivering-a-custom-item). The
    zone it is collected from needs the item's id to spawn it. A type with no default
    item faults the script on the key press.
11. **A Task inside a region saves under both names**, `mod_level_<name>_<task>` and
    `mod_<regionId>_<task>`. A lock on the map name is proven. An Expedition saves under the group it
    was started from.
12. Schema enum listings repeat the first value, so a saved number is the listed index
    minus one: `contractType` 1 is EXPEDITION.
13. **Collect and deliver belong in one stage, with the collect optional.** A stage of
    only optional substages is prohibited, and a required collect cannot close for a
    player who already holds the items. One stage, optional `takeInventory`, required
    `objectConstruction`: proven.
14. **The delivery popup counts delivered / needed, not what is on the truck.** It reads
    0/3 on arrival with all three items aboard. That is correct.
15. **An objective cannot make an item craftable.** Hand a story item over through a
    zone: storage opened by `ObjectiveRewardOpenZoneProperties`, or a loot zone.
16. **Test on a spare save slot.** A finished objective is finished in that save, so
    a retest needs a save from before it; and a new game started in the first slot
    replaces your real one. See
    [Testing without losing your save](../70-shipping/packing.html#testing-without-losing-your-save).

## 8. Story patterns

| Pattern | Built from | Status |
|---|---|---|
| Unlock a map | Expedition, then `blockerObjectives` on its Free Roam | PROVEN |
| Journey across maps | One Expedition with stages on each map | PROVEN |
| Earn a base | Stage or final reward with `ObjectiveRewardOpenZoneProperties` | PROVEN |
| Hidden camp | Deploy zone starting `NOT_EXPLORED` | PROVEN |
| Clear a blockage | `objectConstruction`, then `zoneSettingsToRemove` | Documented parts |
| Rebuild something | `objectConstruction` with Model Building Settings | ON A CUSTOM MAP |
| Find the site | `radiusSett` plus fake zones | ON A CUSTOM MAP |
| Survey an area | `scoutingInfo`, then a reward | DOCUMENTED |
| Investigate | `minigameInfo`: photos, inspection | DOCUMENTED |
| Rescue | `truckDelivery` with a placed truck, custom trucks included ([how](vehicle-unlocks.html)) | PROVEN |
| Barn find | The same, then `ObjectiveRewardUnlock` so the hauled truck goes on sale | PROVEN |
| Fetch quest | One stage: optional `takeInventory`, required `objectConstruction`, money reward | PROVEN; a custom item needs the game patch |
| Scouted route | `ZonePropertyHiddenHint` zones on climbs, fords and shortcuts | DOCUMENTED |
| Side jobs | Tasks at giver zones | PROVEN |
| Earn a specialist | `ObjectiveRewardSpecialist` | DOCUMENTED |

## 9. What the objective tool can write

The toolkit's `build_objectives.py` (in `map-tools`) writes a story from one plan file:
Expeditions, Contracts, Tasks with giver zones, Free Roam, `visitAllZones`,
`takeInventory`, `objectConstruction` deliveries, `truckDelivery`, several jobs in one
stage, locks, hidden camps, and money, base, truck and part rewards, on the objective or
on one stage.

It does not write `scoutingInfo`, `minigameInfo`, seismic stages, Model Building
Settings, fake zones, search areas or the remaining rewards. Those are set in the
editor's objective plugin. Run `check_objectives.py` on the result either way.
