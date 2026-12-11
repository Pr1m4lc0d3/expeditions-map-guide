---
title: Built places - homes, farms, shops and towns
part: Dressing the map
order: 312
summary: Where buildings may stand, level lots, clearances, how yard props really sit, farms that follow the land, and the dirt and clutter that make a place look lived in.
---

A cabin on a hillside is one model. A place where people live is fifty to several
hundred: the building, its lot, a drive, a vehicle, and all the things people leave
lying around. This page is about making that read as a real place instead of
buildings dropped on grass.

It builds on [Models, rocks and cliffs](models.html), which covers how to find a
model's real size and facing and how to set one on the ground. Ground paint is on
[Color and textures](colour.html).

!!! note "How much of this is tested"
    Almost every rule here comes from a fault that was seen in the editor on a town
    and three farms placed by script on a mountain valley map, and on a small
    community on a flat test map, in December 2026. The yard-prop habits were
    measured from Saber's own reference scenes. The corrected placements were
    verified in the map's files (clearances, level lots, distances from water); most
    of them had not yet been reviewed in the editor when this was written, and none
    of it has been driven in a running game. Where a method is only a reading of
    someone's criticism and not a confirmed fix, the text says so.

## Before any building goes down

Built places come late. Terrain, erosion, water beds, roads and ground paint should
be settled first, because each of them moves or recolors the ground a building
stands on. A road overlay with Flatten reshapes the ground beside it, and a building
placed before the road ends up buried or hanging.

Then choose sites on firm, nearly level ground, and measure how much of it there is
before promising yourself a town. On one map the largest fields that fit near the
town site were a fraction of what was wanted, and the lake-shore site had almost no
firm flat ground at all. That is information: move the site, shrink the plan, or
change the terrain as a deliberate step. Do not bend a lake or its shoreline to make
room. One attempt to harden a shore for a lodge warped and dug a corner of the lake
itself, and 12 acres (5 ha) had to be restored from a backup.

## Stay out of the water

**Load the water before you place anything.** Buildings, lots, lanes and props all
stay clear of every creek, pond and lake.

The trap is that a creek is often not an object. A bed carved into the terrain and
painted with pebbles, with no River object on it, is invisible to any check that
looks at models, roads and fences. A town placed with exactly those checks put four
homes, their sheds and a lane across a creek, and the lot leveling that followed
filled the creek bed under them. Every check had passed.

So build the water outline from everything that can hold water:

- River objects and lakes
- the carved beds, if you have them as a height difference or a saved mask
- **bed paint**: the pebble layer in each tile's `mtrl_base_blends.tga`
  (see [where the paint is stored](colour.html#where-the-paint-is-stored)), which is
  often the only record of where a creek runs

Then:

1. Keep lots about **20 ft (6 m)** or more from that outline, and lanes about
   16 ft (5 m).
2. Never level or fill ground inside a bed.
3. Do not invent a ford, culvert or bridge to reach a site that water cuts off. A
   crossing is a design decision. Build the property, leave the side toward the road
   open, and let the crossing be placed on purpose, where the banks are narrow and
   level.
4. **Draw the plan over the water outline and look at it** before writing anything.
   A list of passed checks is not a look.

!!! warning "Do not reuse the bed layer for anything else"
    If you paint driveways with the same pebble layer that marks the creek beds,
    every tool that finds water by its paint will find water in the driveways too.
    Use a different layer for gravel (see
    [Ground that looks used](#ground-that-looks-used)), or keep a saved mask of the
    real beds.

## A flat, level lot for every property

**The ground under a building and its lot is cut flat and level.** The building's
footprint, its yard, its parking and its pads share one height.

A check that only limits the fall under a building does not do this. A town placed
under a rule of "no more than 3 ft (0.9 m) of fall across a footprint" had a building
standing on 2.4 ft (0.73 m) of fall: one edge buried and the opposite edge showing
its underside.

**Level one property at a time, and nothing else.** The instruction that corrected
the town was to build into the land, not to build the land into a town:

- each property gets **its own** level, cut into the slope where it stands, so lots
  step up and down with the land
- never one grade for a whole town
- never touch the ground between properties; natural slope everywhere else

The method that produced level lots:

1. Take the target height from the natural ground under the main building (the
   median works: about as much cut as fill).
2. Set the whole lot to that height, out to a margin of about 5 ft (1.5 m) past the
   building and its yard.
3. Blend back to the natural ground over about 13 ft (4 m), so the lot has a bank
   and not a wall.
4. Prefer sites that need little earthwork. In the town above, the largest cut was
   2.4 ft and the largest fill 2.8 ft (0.7 and 0.9 m) across 23 properties; treat
   about 10 ft (3 m) as the limit and move the building instead.
5. Keep the leveling off the roads and out of the water.
6. Write the heights to the terrain tiles with the editor closed, then set the
   buildings on the new height.

**How to check it.** Sample the ground under every corner of every building after
leveling. The fall should be close to zero; the worst lot after a correct pass
measured 0.05 ft (0.6 in, 1.5 cm). Then check the building itself: all four corners
touch soil, and it is not sunk so far that the bottom of a door or a stair is lost.

!!! warning "The saved height map is stale until you save in the editor"
    After a scripted leveling, `height_map.dds` still holds the old ground until the
    map is opened and saved. Anything seated from it, fence sections included, sits
    on ground that has moved. Seat on the tiles, or save first. See
    [Setting a model on the ground](models.html#setting-a-model-on-the-ground).

## Clear the building's full outline

A building has two outlines, and each has a use:

| Outline | What it is | Use it for |
|---|---|---|
| wall lines | where the walls stand, inside the eaves | leaning or stacking things **against** a wall |
| full box | everything the model includes: eaves, steps, porch posts, door frames, bollards | keeping vehicles and loose props **out** |

Parked vehicles tested against the wall lines ended up with a pickup's nose in the
bollard at a warehouse corner, because the bollards stand outside the walls. Test
vehicles and loose props against the **full box**:

- about **3 ft (1 m)** between a vehicle and any building's full outline
- about 2 ft (0.6 m) between two vehicles
- about 1 ft (0.3 m) between a vehicle and a prop
- **never in front of a bay door.** A car parked nose-in at a garage door blocks the
  one thing the building is for
- nothing on a road. Measure against the road's true curve and its real width, not
  straight lines between its nodes; see [Roads](../20-land/roads.html)
- nothing through a fence line

Run the same test for every new item against everything already on the map near it,
not only against the other things your script placed. A prop that clears your own
buildings can still stand inside a porch that was placed by hand last month.

To fix an offender, back it straight away from what it touches until it clears, then
test it again against everything else.

## Every building needs a visible reason

Two garages side by side, both unsigned and both on grass, were a parts store and a
recovery shop in the script that placed them. On the ground they were the same
building twice, and the question they raised was the right one: is there a reason for
two shops next to each other?

**A reason that exists only in your notes is not a reason.** Before placing two
buildings of one kind near each other, make each one show its purpose on the ground:
a sign, different yard contents, an apron, a different building type. If you cannot,
move one of them somewhere else.

The same test applies to a whole town. A layout that held up to review:

- shops along the main road, facing it, with one end clearly the business end
- a back street behind the shops, and short lanes between homes
- homes on the far side of the back street, not on the highway
- a few places worth a visit that a player will remember

Look at the finished place the way a visitor arriving by road would, before you call
it done.

## How yard props really sit

These numbers were measured from Saber's own work. The `editor.pak` of both
Expeditions and SnowRunner holds reference scenes as plain XML model lists, under
`[prebuild]/references/<group>/<name>.xml`, each with its own small height map. 211
of them are dwelling scenes, with 44,816 models between them. They are the best
placement study there is, and they can be read without decoding anything.

**Height.** A prop's **pivot is its ground line**, even when the mesh goes below it.
Legs and bases are meant to bite into the soil: `rus_seedbed_01` reaches 6 in
(0.16 m) under its pivot and `rus_table_01` 4 in (0.10 m). Setting every prop by its
lowest point floats those. Only models whose pivot is at their center (tires, some
boxes and concrete blocks) are set by their lowest point.

**Rotation.** Big and boxy things stand **square to the nearest building**. Small
loose things are turned any way.

| Prop | Share standing square to the nearest building |
|---|---|
| seedbeds | 98% |
| firewood stacks | 92% |
| benches | 86% |
| grills | 81% |
| tanks | 78% |
| buildings to each other | 77% |
| tables | 70% |
| wheelbarrows | 30% |
| cans | 28% |
| chairs | 14 to 21% |

**Seats.** Chairs face the table or the fire, backs to the outside. Which way a
chair model faces is in the table on
[Models](models.html#facing-which-way-dir-points).

**Tilt.** Most things stand upright, but not all:

- `tire_3_us07` lies flat; `tire_2_us07` stands, leaning about 10 degrees
- 10 to 20% of drums lie on their side
- 22% of pallets lean against something
- about 30% of the big `wheel` models lean

**Scale.** Varied a little on most props, for example chairs from 0.87 to 1.3 and
seedbeds from 0.45 to 1.1.

**Against the wall or out in the yard.** 35 to 45% of drums, boxes and cans stand
within 3 ft (1 m) of a wall. Tables and grills stand out in the yard. Dumpsters
stand clear of everything.

**Groups.** About half of all props stand alone, a fifth in pairs, and a fifth in
groups of three to five. The median dwelling scene has 29 loose props.

Two things follow that are easy to get wrong:

- **Dress the backs and sides.** Many building models carry a porch and their own
  built-in clutter on the front (+z). Props piled on top of that collide with it.
- **Half-buried only when you mean it.** Yard props sit on the soil, not in it. An
  old drum with grass grown over it can be sunk, but it has to read as intended at a
  glance.

A first pass that was judged "somewhat random", with rotation and height not quite
right, had set every prop by its lowest point and turned everything freely. Those
are the two habits the numbers above correct.

## Ground that looks used

Placing the buildings is half the job. Buildings on untouched grass with a few props
beside them read as fake, however well they are seated. Do the ground in the same
pass.

**Homes and businesses are painted differently.** The first paint pass on the town
above put a ring of bare dirt about 8 ft (2.4 m) wide around every home, ran each
drive as a straight 11 ft (3.4 m) stub to the middle of the road with nowhere to
park, and left nine buildings 174 to 368 ft (53 to 112 m) from any road with no
drive at all. It was rejected. The rules that replaced it:

| Place | Ground |
|---|---|
| around a home | **grass or weeds, right up to the walls.** No dirt ring |
| a home's drive | **gravel**, wide enough to park two or more vehicles side by side, joined to the road by a drive that goes around buildings, fences and water |
| the door | a concrete walk, for some homes and not all |
| a garage | a concrete slab in front of the doors |
| a home with no road | a shared lane to the nearest road |
| a business | a dirt or gravel apron and a parking lot |
| a working yard (lumber yard, shop yard, barnyard) | dirt |
| where vehicles leave the pavement | dirt, on the shoulder and across the verge |

Notes on doing it:

- **Gravel is the crushed-stone road layer, not river pebbles.** See
  [Plan the four layers](colour.html#plan-the-four-layers-before-you-paint). If the
  map's four layers are already spoken for, the gravel needs a second material on
  the blocks that hold it.
- **Clear the plants where you paint.** Dirt paint with grass and bushes still
  growing through it looks like nothing happened. Set the plant distribution maps to
  zero over every apron, drive, lot and working yard.
- **Paint under the model too.** Dirt under paths, decks and the foot of stairs
  keeps grass from poking through them, a habit from remoh667's lessons.
- **Use slab models for concrete.** A walk or a garage apron made of concrete slab
  models reads better than any paint. Look through the model packs you already have
  before reaching for a stand-in.
- **Route drives, do not rule them.** A drive follows the easy line to the road. A
  straight line from the door to the centerline is the mark of a script.

**Then clutter, by the hundreds.** The same review asked for much more of it: more
wood and more boxes at the lumber yard, shipping crates, outhouses, old tires, and
drums stacked behind the shop. What works behind and beside working buildings:

- drum stacks behind shops
- tire stacks, flat tires on the ground and a few leaning on a wall
- pallets, crates and shipping containers
- lumber and firewood
- an outhouse or portable toilet at a work site
- a trash bin by every dwelling

Use the counts and habits in [How yard props really sit](#how-yard-props-really-sit),
and check every base-game model's textures first: several of the obvious cargo
models draw glowing red in this game. The list is on
[Models](models.html#models-that-draw-glowing-red).

The gravel drives, the dirt lots and the clutter described here were written to a
map by script and verified in its files. They had not been reviewed in the editor
when this was written.

## Farms follow the land

A farm laid out by finding the largest level rectangles and filling them was
described, by someone who grew up on plains farms, as a game of pin the farm on the
map. The faults were specific: furrows ran straight up and down a 28 ft (8.5 m)
fall, one field crossed the shoulder of a hill, and the yard had no reason to be
where it was. Farmers plot their fields by the landscape and place their house and
shop for ease of access and for protection from the weather.

**Read the land first, and say what it is:** hill, nose, bench, bottom, wet spots.
Then:

- **Fields take the shape of the tillable ground.** Their edges are the breaks of
  slope, the setback from water, and the draws. No straight clipped edges that
  ignore the ground.
- **Rows follow the contour,** across the fall, with turning passes at the ends.
- **Steep, lumpy or wet ground stays in grass** as pasture.
- **The yard goes on a dry rise, near the access road, and sheltered:** in the lee
  of a hill or behind a shelterbelt of trees on the windward sides. The house stands
  upwind of the barn. The shop and the barn share one open yard.
- **A plowed field has a fence all the way around it.** Never fence empty ground.
- **The yard is fenced off from the field, with a swing gate between them,** because
  sooner or later a truck has to be pulled out of the mud. A second swing gate
  stands where the road enters the yard.
- **The entrance comes from where the creek is easy to cross:** far upstream, narrow,
  with level banks, even if that makes the farm road long.
- **Stock gets its own fences:** pasture, a corral at the barn, and a fence between
  pasture and crop.

Draw the plan over contour lines, label it, and have it looked at before writing
anything to the map. People who know farms see what is wrong at once, and it is
cheaper to hear it about a drawing.

The contour rows, the shelterbelt and the wind direction used on the farms above are
readings of that criticism, supported by aerial imagery of real valley farms and by
windbreak guidance for farmsteads. The rules on fencing fields, the gates and the
entrance are the reviewer's own.
The rebuilt farms had not been reviewed in the editor when this was written.

**A plowed field,** as written to one map and not yet seen in the editor: furrows
8.2 ft (2.5 m) apart and 8 in (0.20 m) from ridge to trough, turning rows at both
ends, dirt paint over the whole field, the plant distribution maps cleared, and quick
mud on top. A farm field is also a good place for driving trouble: all mud with a
few deeper spots, and a fence a player can break through as a shortcut.

**Farm props the base game lacks.** Expeditions has no hay bale, and its `tractor`
class has no mesh, so a farm needs custom models for both. For bales, a few single
bales are enough if you also build **stacks as single props**: rows, pyramids and
bricks assembled from the single bales, each bale given a small random roll, turn
and offset so the stack looks a little haphazard. Size a stack to the deck it will
sit on; the game's truck flatbeds are 8.5 ft (2.6 m) wide and 9.2, 17.3 or 25.8 ft
(2.79, 5.27 or 7.87 m) long, read from their mesh headers. When you roll a bale in
a stack, turn it about its center; rolling about a bottom origin pushed one set of
rows 11 ft (3.4 m) wide.

## Writing a built place by script

The file rules are on
[Models](models.html#where-placed-models-are-stored). The ones that matter most
here:

- **Bare LF line endings** in every subgroup file, or the whole group is ignored
  without a warning.
- **Under about 3,000 models per group.** A town with its clutter passes that
  quickly. Split by place: one group per property or per street.
- **No backup files in `subgroups\`.** The editor loads every file there.
- **Custom models are `Brand="<name>\Media"`,** or each one is a red box.
- **Only add.** Put everything new in groups of its own, named for the place, and
  never move or delete a model that was already on the map.
- **Once the map has been saved in the editor with your groups in it, they are no
  longer yours to regenerate.** Running the builder again erases every hand
  correction made since. Make later changes as new groups.
- **Stage first.** Build the files to a staging folder, run the checks, draw the
  plan, and write to the map only with the editor and the game closed.

The checks worth automating, each from a fault above:

| Check | Fails when |
|---|---|
| water | any lot within 20 ft (6 m) of the water outline, any lane within 16 ft (5 m) |
| level | the ground falls measurably under any building footprint |
| floating | a model's lowest corner is clear of the ground |
| buried | a prop is sunk more than you set it, or a building's door bottom is under ground |
| overlap | two footprints intersect, including models that were already on the map |
| clearance | a vehicle is within 3 ft (1 m) of a building's full outline, or in front of a bay door |
| road and fence | a footprint is on a road band or across a fence line |
| names | a custom `Brand` without `\Media`, or a base-game model with a missing mesh or texture |
| line endings | any CRLF in a file you wrote |

Then draw the result from above, over the water and the roads, and look at it.

## What is not known yet

- how the corrected town, farms, paint and clutter look in the editor and in a
  running game; they were verified in the files only
- whether the contour-row, shelterbelt and wind readings match what a farmer would
  lay out
- whether a second ground material written by file, used here for gravel, is
  accepted by the editor (see [Color and textures](colour.html#where-the-paint-is-stored))
- the plowed-field recipe in the editor and under a truck
