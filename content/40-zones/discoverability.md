---
title: Hiding and revealing zones
part: Zones
order: 450
summary: Fog of war, hint markers for climbs, fords and shortcuts, and the setting that will accidentally hide a zone you wanted available.
---

Most zone props carry a `zoneDiscoverability` block. It decides whether the player
can see the zone when the expedition starts, and if not, how they get to find it: by
driving there, by flying a drone over it, or by spotting it through binoculars.

Used on purpose it is one of the best tools a map has, because finding things is the
point of an expedition. Used by accident, it hides a zone you meant to be open and
gives you no hint why.

!!! note "What on this page has been tested"
    **Proven in a running game, on custom maps:**

    - a zone with **no** discoverability block is simply available: deploy zones
      set up that way load and deploy
    - a deploy zone that starts `NOT_EXPLORED` (saved as state `0`) stays off
      the map until the player finds it, and then works as a camp
    - `discoveryMessage` is shown when the zone is found

    **From Saber's guides and the settings of working maps, not tested:** the
    other four states, switching single discovery methods off, the specialist
    requirements, the discovery reward, and hint zones for climbs, fords and
    shortcuts. Each is marked where it appears.

## Leave it empty unless you mean it

**A zone with no discoverability settings is simply available.** Its marker is
there from the start, and nothing has to be found. This is the right answer far more
often than people expect: a deploy zone, a store, a delivery target the briefing
already tells the player about.

In Zone Settings an unused block is `null`. On the working maps this guide was built
from, every main deploy zone has it `null`.

## The states

`state` is where the zone stands at the moment it spawns.
<span class="prov prov-doc">documented</span>

| State | What the player sees |
|---|---|
| `NOT_EXPLORED` | nothing. The zone is not on the map |
| `SEEN_BY_OPTCS_QUESTION_MARK` | a question mark on the map. Partly discovered |
| `SEEN_BY_OPTCS_DISCOVERED` | the full marker, as if found with binoculars |
| `EXPLORED_BY_DRONE_FLIGHT_IN` | the full marker, as if found by drone |
| `EXPLORED_BY_TRUCK` | the full marker, as if found by truck |

`SEEN_BY_OPTCS` is Saber's spelling, and the one the game uses.

In the saved file the state is a number. `0` is `NOT_EXPLORED`: a deploy zone
saved with `0` was hidden until found, in a running game. The numbers of the
other four states have not been confirmed, so pick those in the Zone Settings
plugin, which shows the names.

## A block that hides a zone and lets every method find it

This is the block behind the proven hidden camp, as it sits in
`zone_settings.json` inside the zone's prop:

```json
"zoneDiscoverability": {
    "$type": "ZoneDiscoveryState",
    "state": 0,
    "discoverableByTruck": true,
    "discoverableByDrone": true,
    "discoverableByBinocular": true,
    "requiredSpecialistDrone": 6,
    "requiredSpecialistBinocular": 6,
    "discoveryMessage": "Camp found.",
    "discoveryRewardMoney": null
}
```

`6` is how the editor saves `NONE` for the two specialist fields. The toolkit's
`build_objectives.py` writes this block for a "hidden camp" in its plan.

**To check it in game:** deploy somewhere else on the map, open the map view and
confirm the zone has no marker; drive to it and confirm the message appears and
the marker stays.

## The trap: copying a block

The block is easy to copy from another zone, and that is where the trouble starts.
On the working maps examined, **every** zone that has a discoverability block at all
has the same state value, `0`, and it belongs to zones the player is meant to find.
That is `NOT_EXPLORED`.

So copying a block from a typical existing zone onto one you want open usually
copies "not explored", and **hides** it. The zone works perfectly and the player
never sees it.

If a zone you expected on the map is missing, look at its `zoneDiscoverability`
before anything else. Delete the block if the zone should simply be available.

!!! warning "Do not strip discovery from someone else's design"
    The reverse is also a mistake. A secondary deploy zone left `NOT_EXPLORED` is one
    of Saber's two documented ways to open an outpost later, and it is meant to be
    found. <span class="prov prov-doc">documented</span> Removing the block to "fix"
    a missing outpost destroys that design.

## How a zone can be found

Three switches say which methods can discover the zone:

| Field | Discovered by |
|---|---|
| `discoverableByTruck` | driving to it |
| `discoverableByDrone` | the drone |
| `discoverableByBinocular` | binoculars |

<span class="prov prov-doc">documented</span> Turn off the ones you do not want.
A zone the player must physically reach, for example, would keep only the truck.

### Requiring a specialist

Two more fields require a particular kind of specialist for a method to work:

| Field | Meaning |
|---|---|
| `requiredSpecialistDrone` | the specialist type needed to discover this zone by drone |
| `requiredSpecialistBinocular` | the specialist type needed to discover it with binoculars |

The value **`NONE`** switches the requirement off. <span class="prov prov-doc">documented</span>

In the saved file these are stored as numbers, not names. `NONE` is saved as `6`.
Which number is which specialist type is not documented, and has not been worked
out here. Choose the value in the Zone Settings plugin, which shows the names,
rather than typing a number.
<span class="prov prov-unver">unverified</span> how either requirement behaves in game.

A requirement on the zone is only half of the arrangement. The specialist the
player brings must also carry the `MayDiscoverZones` modifier, which has one
switch for binoculars and one for the drone. Many of the game's own specialists
have it. Two more modifiers widen how far a specialist discovers:
`BinocularRadius` and `DroneScoutRadius`, each with a full radius and a partial
(question mark) radius. See
[the modifier list](../64-specialists/modifiers.html#maydiscoverzones) and
[Custom specialists](../60-custom/specialists.html).
<span class="prov prov-doc">documented</span>

So a zone gated to a specialist class is a reason for the player to bring that
specialist, and a custom specialist with `MayDiscoverZones` is only useful on
maps that gate zones this way.

## Climbs, fords and shortcuts: hint zones

The base game marks its Climbs, Fords and Shortcuts with zones that carry
`ZonePropertyHiddenHint`. Its only setting is a `zoneDiscoverability` block, so
this is discoverability used for its own sake: a marker that tells the player
"there is a way through here" once they have scouted it.
<span class="prov prov-doc">documented</span>
<span class="prov prov-unver">unverified</span> on a custom map by this guide.

What Saber documents:

- a hint zone shows **no locator in the world**. It is seen through binoculars,
  from the drone, and in Map mode
- its name and icon are set on the zone locator in the editor, as for any zone
- the game's own icons are:

| Hint | Icon 30 x 30 | Icon 40 x 40 |
|---|---|---|
| Climb | `exMountainAccess30` | `exMountainAccess40` |
| Ford | `exRiverFord30` | `exRiverFord40` |
| Shortcut | `exShortWay30` | `exShortWay40` |

To set one up:

1. Place a zone locator at the foot of the climb, on the ford, or at the mouth
   of the shortcut. Give it a name the player will read on the map and the
   matching pair of icons.
2. Give the zone `ZonePropertyHiddenHint`.
3. In its `zoneDiscoverability`, set the state to `NOT_EXPLORED` and leave on
   only the methods you want. A ford the player should spot from the air keeps
   `discoverableByDrone`; a climb visible from the valley floor keeps
   `discoverableByBinocular`.
4. Optionally set `requiredSpecialistDrone` or `requiredSpecialistBinocular`,
   so that only a scouting specialist identifies it, and a `discoveryMessage`.
5. Pack, deploy on a test save slot, and scout the spot by each method you
   left on.

Use hints to reward scouting: the passable line up a slope, the one shallow
place in a river, a marsh crossing, a way around a hard section. Mark only
routes you have driven, because a hint that leads to an impassable place reads
to the player as a promise broken.

Before a hint zone carries anything else, remember that it is a zone like any
other: its Id has to match between the editor and Zone Settings, and a block
copied onto a zone that should be open hides that zone.

## Messages and rewards for finding it

| Field | What it does |
|---|---|
| `discoveryMessage` | text shown when the player discovers the zone |
| `discoveryRewardMoney` | a reward paid on discovery |

`discoveryRewardMoney` offers two reward classes. Use `ObjectiveRewardMoney`. Saber
says the other, `ContestResultRewards`, should not be used here, and elsewhere in
Expeditions it never pays out. <span class="prov prov-doc">documented</span>
<span class="prov prov-unver">unverified</span> in game.

## Other ways a zone becomes visible

Discoverability is not the only thing that reveals a zone.

- **Deploying.** Trucks arriving at a deploy zone uncover the ground around it:
  `fogOfWarUnlockRadius` fully, `fogOfWarUnlockRadiusTransparent` partly. See
  [Deploy zones and FOBs](deploy-zones.html).
- **Rewards.** `ObjectiveRewardOpenZoneProperties` opens a zone with new props as an
  objective reward. The locator has to be on the map already; the reward reveals it,
  it does not create it. See [Building a story](../50-missions/building-a-story.html).
- **Exploration persists.** Ground the player has explored stays explored in later
  expeditions on the same map. <span class="prov prov-doc">documented</span>

## Scouting objectives

A `scoutingInfo` assignment asks the player to explore an area around a target
zone. In current versions that target zone hides itself automatically; older guides
said to add a `ZonePropertyHiddenHint` with discovery switched off, and that is no
longer needed. <span class="prov prov-doc">documented</span>

The catch Saber points out: do not use the same zone in another objective that could
make it visible, or the hidden center of the search area appears on the map. Give a
scouting target its own zone. The assignment itself is covered on
[The assignment types](../50-missions/assignment-types.html#scoutinginfo).

To show the player a search circle rather than an exact marker on any assignment, use
`radiusSett` on the target. See
[Stages and substages](../50-missions/stages.html#hiding-the-target).

## What has not been tested

- the stored numbers of the four states after `NOT_EXPLORED`, and of each
  specialist type other than `NONE`
- whether the question-mark and the three "found" states behave as Saber
  describes when a zone starts in them
- a zone with one or two discovery methods switched off
- the specialist requirements, and `MayDiscoverZones` against them
- whether `discoveryRewardMoney` pays out
- a `ZonePropertyHiddenHint` zone on a custom map: that it shows, with which
  icon, and through which of binoculars, drone and Map mode
