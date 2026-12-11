---
title: Construction zones
part: Zones
order: 440
summary: Zones where delivering materials makes something appear, which is how bridges get built.
---

A construction zone is a place the player delivers materials to, after which
something appears on the map: a bridge, a camera trap on a tree, a radio station.
There are two ways to set one up, and they share almost everything.

| | A construction **zone** | A construction **assignment** |
|---|---|---|
| What you add | `ZonePropertyObjectConstructionInZone` on a zone | an `objectConstruction` substage in an objective |
| Needs an objective | no. The player finds the zone, delivers, and it builds | yes |
| Where the delivery is set | `requiredItems` in the prop | each record of `zoneToFill` |

<span class="prov prov-doc">documented</span>

!!! note "What on this page has been tested"
    **Proven in a running game:** an `objectConstruction` assignment that takes
    a delivery of items, including a custom quest item, part deliveries, and a
    money reward on completion (November 2026). The recipe is under
    [A delivery that works](#a-delivery-that-works).

    **Written into a custom map, not re-tested for this page:** a model that
    changes state when the delivery is done (Model Building Settings), and
    construction zones that carry `ZonePropertyObjectConstructionInZone`.

    **Not completed in a test:** an item delivery to a construction *zone*, the
    version without an objective. One attempt is described
    [below](#without-an-objective-the-construction-property).

    Everything else is from Saber's guides. Several of the fields involved are
    marked by Saber itself as not implemented or not finished, and that is said
    where it applies. The full list of what is untested is at the
    [end of the page](#what-has-not-been-tested).

## Without an objective: the construction property

Give a zone `ZonePropertyObjectConstructionInZone` and it waits for a delivery. When
the **last** required item arrives, the model it is linked to changes state.
<span class="prov prov-doc">documented</span>

| Field | What it does |
|---|---|
| `requiredItems.repairsNum` | repair parts required |
| `requiredItems.fuelNum` | fuel required |
| `requiredItems.inventory` | required items. **Saber marks every field inside this as not implemented** |
| `model` | the model that changes state when the delivery is complete. See [below](#making-something-appear) |
| `modelPlacementZones` | zones that block the delivery while a truck is in them |
| `additionalConstructionZones` | other zones that accept the same delivery and build the same model. Saber marks this "TBD" |
| `zoneDiscoverability` | whether the player can see the zone yet. See [Hiding and revealing zones](discoverability.html) |
| `uiDesc` | does nothing. Saber says it will be removed |

So by Saber's own account, the property is only known to be usable for **fuel and
repair parts**. A construction that needs a specific item belongs in an objective.

The game's scripts do contain an item branch for this prop: reading them shows
the zone looping over `requiredItems` and calling the same delivery routine the
assignment uses. That is a reading of the code, not a result. In the one test
run in a game (November 2026), a zone requiring a named custom item showed the
requirement correctly in its popup, with the item's name, its icon and 0/1, but
counted none of that item on the truck, and the delivery was never made. The
cause was not found. Until someone completes one, plan an item delivery as an
assignment.

Do not confuse this with `ZonePopertyObjectConstruction` (Saber's spelling), its
parent. That one is an internal prop the game adds itself to the targets of
`objectConstruction` assignments. Do not add it by hand.

## With an objective: `objectConstruction`

The same idea, driven by an assignment, is covered on
[The assignment types](../50-missions/assignment-types.html#objectconstruction). In
short, each `zoneToFill` record names a target zone in `globalZoneId` and what to
deliver there:

- `repairsNum`, `fuelNum`, and `inventory` (a `Type` and an `Amount`). At least one
  must be set
- **Model Building Settings (Depend On Cargo)**, the model that appears when this
  delivery is done
- `additionalUnloadZones` and `modelPlacementZones`, described below

The item-id field inside `inventory` is marked by Saber as "currently not added".
In the saved file it exists, as `invId`, and what it does was worked out in
game; see the next section. The engine's schema also lists `electroNum`, a
power requirement, beside `fuelNum` and `repairsNum`; it has not been tried.

### A delivery that works

Tested in a running game in November 2026, on a task that collects three of an
item and delivers them to a zone.

<div class="step"><div class="n">1</div><div>

#### Choose the item

- **The stock quest item.** Leave `invId` blank and set `Type` to 14. A blank id
  means "the default item of this type", and type 14's default is `Quest_item`.
  This is how the base game writes its deliveries, and it works on any install.
- **Your own item.** Put its id in `invId`, with type 14. On an unpatched game
  the popup is correct and the key does nothing; it needs the small game patch
  described on
  [Delivering a custom item](../60-custom/items.html#delivering-a-custom-item),
  which makes it PC only.
- **Never a type with no default item.** Such a type faults the script on the
  key press.

</div></div>

<div class="step"><div class="n">2</div><div>

#### Put the take and the deliver in one stage

Make the `takeInventory` substage **optional** and the `objectConstruction`
substage **required**, both in the same stage.

A stage in which every substage is optional is prohibited, so a take cannot
have a stage to itself and be skippable. And a required take can become
impossible to close: a player who already emptied the pickup zone, or who holds
the items from earlier, has nothing left to take. With the take optional and
the delivery required, the stage closes when the delivery is complete however
the items were obtained.

</div></div>

<div class="step"><div class="n">3</div><div>

#### Name the zones without spaces

Both the pickup zone and the delivery zone pass items, so their Ids use
underscores; see the naming rule [below](#these-zones-move-items-so-the-naming-rule-applies).

</div></div>

<div class="step"><div class="n">4</div><div>

#### Pay with `ObjectiveRewardMoney`

On the stage, on the objective, or both. `ContestResultRewards` never pays.

</div></div>

**How to read the delivery popup.** The counter is *delivered so far / needed*,
not what is on the truck. Arriving with all three items it reads 0/3, with a
green "The resources are sufficient" line; that line is the truck check. After
delivering two of three it reads 2/3 and the key offers "Deliver 1". Part
deliveries work.

**What you will still see wrong.** The popup's header and the task's title show
the objective's raw saved name, `mod_level_<map>_<name>`. An objective has no
separate title field, and a strings file in the map pak did not change it.

**A message on completion** goes on the individual `zoneToFill` record. The
notification on the whole assignment does not fire for `objectConstruction`.

### Where the player gets the materials

Fuel and repair parts come from the truck. An item has to be somewhere the
player can load it:

- a storage or loot zone on the map; see
  [Loot, storage and airdrops](storage-zones.html)
- a zone opened as a reward with storage props on it,
  `ObjectiveRewardOpenZoneProperties`; see
  [Building a story](../50-missions/building-a-story.html)
- Headquarters, if the item has `canTakeInHq`

An objective **cannot** unlock an item for crafting at the Workshop. The
Workshop's craft list is built from each item's `craftRepairsCost` and never
consults an unlock; `ObjectiveRewardUnlock` writes a list that only the garage,
truck shop and trailer screens read. Read from the game's script tables in
November 2026, not tested in game. So do not design "finish the task, then
craft the part": hand the item over through a zone.

## Making something appear

Both versions use **Model Building Settings**: a model on the map switches from one
named state to another, playing its animation if it has one.
<span class="prov prov-doc">documented</span>

<div class="step"><div class="n">1</div><div>

### Pick a model that has states

Only models already set up with states can do this. Their names end in
`_objective`, so search for that suffix in the editor's Select Asset window. Saber's
example is `animal_tracking_camera_01_objective`.

</div></div>

<div class="step"><div class="n">2</div><div>

### Find the state names

Open the model's class XML in `initial.pak`, under `[media]\classes\models\` (or the
same path inside `[media]\_dlc\`). Each `<Subset Name="...">` is one state. For the
camera trap they are `build_stage_0`, the bare tree, and `build_complete`, the trap
installed.

</div></div>

<div class="step"><div class="n">3</div><div>

### Tag the model

Place the model and give it a **Tag** in its properties in the editor. The settings
find the model by that tag.

</div></div>

<div class="step"><div class="n">4</div><div>

### Fill in the settings

| Field | What to put |
|---|---|
| `levelName` | your map's name, without `.xml` |
| `modelTag` | the tag from step 3 |
| `stagesProgress` | two entries: the "not delivered" state at `0`, the "delivered" state at `1`. Names exactly as in the XML |
| `unloadBlockedZoneId` | optional zone that blocks unloading while a truck is in it |
| `modelType` | meant to pick a sound for the change. Saber says it does not work as intended |

</div></div>

!!! warning "State names cannot contain spaces"
    Saber's guide says names of model states must be written without spaces, or
    they will not work. <span class="prov prov-doc">documented</span>

!!! warning "One `_objective` model, one delivery"
    Do not use the same `_objective` model in two separate delivery stages. If a
    model should depend on two deliveries, link it to the objective's completed
    stages instead, with **Model Building Settings (Depend On Stages)** on the
    objective. <span class="prov prov-doc">documented</span>

A prop named `ZonePropertyModelAnimationTrigger` is also documented as a way to
change a model's state from a zone without any objective, set up "similarly to
`objectConstruction`". Saber gives no further detail.

## Bridges from either bank

A river crossing is the case these zones were built for. A player arriving from
either side should be able to build the bridge.

- In an **assignment**, list the zone on the far bank in `additionalUnloadZones`. A
  delivery to either zone counts. Saber says the base game used this for bridges.
  <span class="prov prov-doc">documented</span>
- In a **construction zone**, the matching field is `additionalConstructionZones`,
  which Saber marks "TBD". <span class="prov prov-unver">unverified</span>

## Keeping trucks out of the way

When the model appears, a truck parked where it appears would be clipped into it.
`modelPlacementZones` lists zones that block the delivery, and the build, while any
truck is inside one of them. Cover the footprint of the model with one, and the
player has to move clear before the bridge appears.
<span class="prov prov-doc">documented</span>

## These zones move items, so the naming rule applies

A delivery passes items through the zone, so its Id must not contain a space. The
space bug is proven in game for **taking** items out of a zone; that delivering
into one fails the same way is <span class="prov prov-unver">unverified</span>, but
there is no reason to risk it. Use underscores. See
[Where everything lives](../00-start/where-things-live.html#zone-names-spaces-in-the-source-underscores-in-the-pack).

## Clearing something away

The reverse of building is a blockage that disappears when the delivery is
made. The documented parts are an `objectConstruction` assignment followed by a
reward that takes props off a zone, `zoneSettingsToRemove` in
`ObjectiveRewardUpdateZoneProperties`; see [Rewards](../50-missions/rewards.html).
The two have not been run together on a custom map by this guide.

## Check it before and after the pack

- `python check_objectives.py <level>` before packing: it reports a stage with
  no required substage and a zone reference that points at nothing.
- `python check_pack.py <Level>` after packing: it lists the zones carrying
  `ZonePropertyObjectConstructionInZone` in the source and in the pak, and
  says so if the pack dropped them, in which case no bridge can be built. The
  pack has done that twice; see
  [Packing your map](../70-shipping/packing.html#zone-properties-can-come-back-empty).

## What has not been tested

- an item delivery to a construction zone (`requiredItems.inventory`),
  completed in game
- fuel or repair parts delivered to a construction zone
- `additionalConstructionZones` and `additionalUnloadZones`
- `modelPlacementZones` blocking a build while a truck is inside
- `electroNum`
- how `ZonePropertyModelAnimationTrigger` is configured
- a delivery of two different items of one type in the same stage
- a stock delivery on a game that has the custom-item patch installed
- a model changing state, re-run from delivery to built model for this page
