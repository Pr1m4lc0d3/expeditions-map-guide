---
title: The order to build a map in
part: Start here
order: 150
summary: Fourteen steps from bare terrain to play test, and why each one comes where it does. Most rework on a map comes from doing a later step before an earlier one.
---

A map is built in layers, and each layer sits on the ones before it. Paint lies on the
ground, so paint laid before the ground is final gets buried or stretched. Plants grow
around roads and water, so plants laid before the roads end up standing in them. Do the
steps out of order and you do the later ones twice.

This is the order to work in. It was settled in December 2026 from the failures named
under each step. It is an agreed plan, not the record of one map taken through all
fourteen steps in this order. Two changes were made to the
first draft of the list along the way, and both are worth knowing: **roads moved ahead of
ground materials**, and **water was split in two**, planning and carving the beds early
and adding the water objects later.

| step | job |
|---|---|
| 1 | terrain and map settings |
| 2 | weathering and erosion |
| 3 | water plan, and carving the beds |
| 4 | roads |
| 5 | ground materials |
| 6 | wetness |
| 7 | water objects |
| 8 | quick mud |
| 9 | mud |
| 10 | rocks, debris, models, fences |
| 11 | plants |
| 12 | sounds |
| 13 | zones, garages, fuel, gateways, objectives |
| 14 | drive test, pack, play test |

Check each step in the editor before starting the next. After any step that changes
heights, press Rebuild Terrain first: until then the editor draws the old ground under the
new paint. See [how terrain works](../20-land/terrain.html).

## 1. Terrain and map settings

Create the map, bring in or shape the ground, and set the things that belong to the whole
map: time of day, sky, weather and the far plane beyond the edge.

This comes first because everything else stands on it, and because two of its choices
cannot be changed afterwards: the number of blocks and the Max height are fixed when the
terrain is created. The shape of the land decides where water runs and where a road can
climb, so it has to exist before either is drawn. Lay out roads and creeks on a blank
square before there is ground under them and they have no reason to be where they are.
See [using real-world terrain](../20-land/real-terrain.html).

The far plane is listed here but is fitted to the map's edge rows, so it has to be
rebuilt if a later step changes the ground at the border.

## 2. Weathering and erosion

Add the fine shape that water and time give to ground: gullies, fans, rounded edges.

It comes straight after the landforms and before any water is planned, because erosion
moves the low paths that creeks will follow. It also comes before everything that is
fitted to the ground. One warning belongs to this step: erosion is detail, not repair. A
map with wrong landforms that was eroded, and then eroded again, only got worse and had
to be started over. Hold the result to figures measured on a real place, such as how many
closed hollows a square mile of real valley holds, because a weathering pass can leave
hundreds of times too many.

## 3. Water plan, and carving the beds

Decide where every creek, river, pond and lake goes, and cut their beds and basins into
the ground. No water objects yet.

Water is planned now because it follows the finished ground: a creek goes down the lowest
path, and a lake fills a hollow with an outlet. The beds are carved now because carving is
a height change, and all the height changes should be finished before anything is painted.
Planning the whole system at once is also the time to settle the things that are hard to
change later: every stream has to reach open water by a channel that never climbs, the map
has one background water height, and one connected body of water has one color and type
from end to end. See [rivers, lakes and waterfalls](../20-land/water.html).

## 4. Roads

Lay the roads as overlays that shape the ground.

Roads come after the beds so that crossings, fords and bridges are designed against real
channels. They come **before** ground materials because a road overlay with Flatten on
reshapes the ground across its width when the terrain is rebuilt, and whatever was painted
or placed there first is buried or left hanging. That is the reason roads were moved up the
list. Map maker remoh667 gives a second reason from his own builds for doing road
earthwork before water objects go in: the boundary lines of water overlays always draw
while you use the terrain brushes and get in the way. See [roads](../20-land/roads.html).

Route roads over the ground by grade. Do not cut road benches into the heightmap by
script and then lay an overlay on top.

## 5. Ground materials

Paint the ground: grass, dirt, rock, gravel, and the beds and banks of the water.

By now the ground has its final shape, so the paint can follow it: rock on the faces too
steep to hold grass, dirt running downhill where water washes, gravel or mud in every bed.
Beds and banks are painted in this step, before the water objects, so that the water
arrives on a finished bed. Nothing grows under water: what lies under a river is mud or
gravel, never grass. See [color and
textures](../30-dressing/colour.html).

## 6. Wetness

Paint wetness along the beds, banks, marsh and seeps.

Wetness goes on the finished paint, and it goes before the water objects so that each
stream arrives in a bed that already reads as wet ground with a damp margin. Keep it off
road surfaces unless the road is meant to be soft: wetness makes ground hold a truck even
where no mud is painted.

## 7. Water objects

Add the rivers and lakes themselves and set each one's color, foam, flow and speed.

Water goes in only after its bed has been carved, painted and wetted. A stream written as
heights alone, with no visible channel, no bed paint and no margin, is not a finished
stream. Foam and flow are painted against the rocks, bends and
drops that already exist, which is the other reason to wait.

## 8. Quick mud

Paint the surface mud: ruts, tire tracks and loose soil on climbs and trails.

Quick mud follows the roads and the wet ground, so both have to be there first. The
agreed list does not record why quick mud comes before deep mud. The working reason is
that quick mud covers the wider area and marks where the soft going is, and the deep
holes are then placed inside it.

## 9. Mud

Paint the deep Mud layer in the holes, pits and swamp bottoms.

Deep mud is the layer a truck sinks into and the slowest one to get right. It goes down
last of the ground layers, after the water that decides where the swamp bottoms and
puddles are. Make each hole a round puddle of varying depth, never a box. When the mud is
down, go back over it with wetness: within a swamp remoh667 paints mud depth first and
wetness after, and says mud without wetness does not behave like mud. The list puts the
map-wide wetness pass at step 6 for the sake of the water, so treat this as a second,
local pass. See [mud and wetness](../20-land/brushes.html#mud-and-wetness).

Mud also comes before plants. A rebuild after mud respawns the plants, and the ground is
easier to see without them.

## 10. Rocks, debris, models, fences

Place the solid things: rock faces and outcrops, deadfall, buildings, props, and the
overlays that are decoration and not road, such as fences and wires.

Models are fitted to the ground and to the roads, so they wait until neither will move
again. A building placed before its road was flattened ends up buried or floating. Rocks
on steep faces are sunk deep and chosen by how far they are from water, which needs the
water in place. See [models](../30-dressing/models.html) and [fence
lines](../30-dressing/fence-lines.html).

## 11. Plants

Paint trees, bushes and grass, clear of roads and water.

Plants come after everything they have to avoid. Whether a plant spawns depends on the
material under it, on water, on mud and on overlays, so every one of those has to be final
first. Plants are also the heaviest thing on the map for frame rate and the worst for
getting in the way of the camera and of selecting things, which is one more reason to
leave them late. See [vegetation](../30-dressing/vegetation.html).

## 12. Sounds

Lay the sound domains and ambient sources.

Sound follows what is on the ground, such as water where the water is and forest where
the trees are, so it waits until those exist. See
[sound](../30-dressing/sound.html).

## 13. Zones, garages, fuel, gateways, objectives

Add everything the game logic needs: zones, garage and fuel points, gateways to other
maps, and the objectives. A Deploy objective and a Free Roam objective are required.

Zones are tied to places, and the places are only final now. A zone has no height of its
own and sits on whatever ground is under it, so a zone laid before the terrain work ends
up over the wrong spot or inside a hill. Objectives name zones and models by exact name,
so they come last of all. See [what a zone is](../40-zones/what-is-a-zone.html), [deploy
zones](../40-zones/deploy-zones.html), [gateways](../40-zones/gateways.html) and [the
objectives overview](../50-missions/objectives-overview.html).

## 14. Drive test, pack, play test

Drive the map, pack it, and play it from the start as a player would.

The editor does not show the map as the game does. Drops and hills feel bigger in the
game, mud and wetness can only be judged by driving them, and a script's edits can be
silently reverted on the way to a pack. Rebuild Terrain and save before packing. Then go
back to whichever step the test sends you to, and remember that everything after that
step may need another look. See [packing](../70-shipping/packing.html).

## When you have to go back

Going back is normal. What matters is knowing what a change disturbs:

- **A height change** (steps 1 to 4) disturbs the paint, wetness, mud, models and plants
  on that ground, and the far plane if it touches the border.
- **Moving a stream or a road** needs its old bed or bench filled in and its old paint
  cleared, not only the new one made.
- **Paint and wetness changes** (steps 5 and 6) disturb where plants spawn.

Keep a backup of the tiles before every scripted change, so going back means putting the
saved ground back and not rebuilding it.
