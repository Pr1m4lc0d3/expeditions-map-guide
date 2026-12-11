---
title: Rivers, lakes and waterfalls
part: The land
order: 240
summary: Give water somewhere to go, hide the edges, and keep the result editable whether you build it yourself or with AI.
---

A river is not a blue road. Putting a strip of water across a valley does not make
that strip fit the valley. It gives you a water surface. The ground still has to
provide the bed and the banks.

Get those three things to agree first. Foam can wait.

This page is about the water object: its settings, its fit, lakes, waterfalls,
flow and repair. Building a whole system of streams and ponds that drains, with
outlets, fords and unbroken beds, is on the next page,
[Streams, ponds and drainage](streams-and-ponds.html).

## What a water object is

All water in a map, flowing or still, is a **River** object.
<span class="prov prov-doc">documented</span> It is a line of points, like a road
[overlay](roads.html), with one important difference: **every point has a
height**, and that height is the level of the water surface there.

A River is a **surface, not a channel.** It lays water over whatever is beneath
it. It does not cut a bed. Saber's own order of work starts with "prepare a
deepening of the terrain" before you add any water.
<span class="prov prov-doc">documented</span>

On disk a point looks like this: <span class="prov prov-unver">measured</span>

```xml
<River Flow="0" NeedFlowMapLoading="false" Clean="emerald" Muddy="brown" ...>
    <Node Position="(x; y; z)" Width="16.17662" />
</River>
```

The middle number, `y`, is the water height. Unlike an overlay, the points are
direct children of `<River>`, with no `<Curve>` around them. The numbers in the
file are meters.

!!! warning "Write river files with plain LF line endings"
    If a script writes a river's subgroup file, end its lines with a bare LF. A
    subgroup file saved with Windows CRLF line endings was silently ignored: no
    error, no water. <span class="prov prov-unver">measured</span>

### The settings that matter

| setting | what it does |
|---|---|
| **UseFlowMap** | `false`: water flows from point `0` towards the last point. `true`: you paint the direction with the Water brush |
| **AvoidEffectOpacity** | `false` (default): shallow water runs slower and with smaller waves. `true`: shallow but wild, for mountain streams |
| **Clean Type** | the water's color where it is clean |
| **Muddy Type** | the color where you paint it muddy with the WaterMud brush |
| **AboveReferences** | keeps this river's colors from being overridden by imported references |

<span class="prov prov-doc">documented</span>

To reverse a river's flow, right-click it in the Scene View and choose
**River ... Invert**. <span class="prov prov-doc">documented</span> In the saved
file, UseFlowMap appears as `NeedFlowMapLoading`.
<span class="prov prov-unver">measured</span>

The color types are classes in the game files, such as `emerald`,
`emerald_deep`, `green`, `brown`, `clay-orange`, `clay-red`, `blue`,
`blue_shallow`, `turquoise`, `dark` and `black`. They differ in how far down you
can see: `emerald` shows about `6.2 ft (1.9 m)` deep, `green` about
`1 ft (0.3 m)`. <span class="prov prov-unver">measured</span>

Check the color against the bed it lies on. `blue_shallow` was invisible over a
gray stone stream bed in the editor; `emerald` read clearly on the same bed.
<span class="prov prov-unver">measured</span>

!!! warning "Rivers in the same block must match"
    Two rivers inside one `79 ft (24 m)` terrain block must have the same settings. You
    cannot merge a river that uses a flow map with one that does not, and merged
    rivers need the same Clean and Muddy types. Otherwise one takes the other's
    colors and a hard color edge appears at the block border.
    <span class="prov prov-doc">documented</span>

### Connected water keeps one type and color

Pick **one** water look for each connected system: everything that drains into
the same open water gets the same Clean type, Muddy type and flow setting. Only
separate systems, with no water joining them, may differ.

Blue water flowing into murky water does not look natural. Where two joined
rivers or a river and a lake carry different color settings, the join shows as a
seam. So choose the look per system, never per piece, and check it at every
mouth and outlet after adding a river. The warning above is the same rule at the
scale of one terrain block.

## The mistake that looks wrong immediately

If you can see straight, square or saw-toothed edges floating over the ground,
you are seeing the edge of the water object instead of a shoreline.

The fix is not always more width, and it is not always less height. Measure both.
The visible water should meet soil on each side, with the outer edges hidden
inside the banks. Check from road height, not only from directly above.

Saber's rule for banks: the ground at the bank should be **a little higher** than
the water, not the same height. Where they are level, the join looks bad; the
usual fix is to raise the terrain slightly. <span class="prov prov-doc">documented</span>

Two measurements show what "contained" means in practice. On two custom maps
whose rivers look right, the water's edge sat `1.6 ft (0.48 m)` and
`12.1 ft (3.70 m)` **below** the bank (median per map). On a generated network
that looked wrong, one edge point in five floated more than `6 in (0.15 m)`
above the soil. <span class="prov prov-unver">measured</span>

Three numbers describe how badly a river misses its channel. Measure all three
along every river, not at the points only, because the water between two points
is a straight span and the ground under it is not:

- **bed above water:** the share of the centerline where the ground stands more
  than `6 in (0.15 m)` above the surface. The river is dry there.
- **bank below water:** the share where the ground just outside the edge is more
  than `6 in` below the surface. The water spills down a hillside there.
- **floating:** the share where the surface stands more than `1 ft (0.3 m)` over
  the ground at the center **and** at an edge. That is a slab of water in the
  air.

!!! note "The jagged edge is partly a resolution limit"
    The built water surface is stored much more coarsely than the ground: on a
    full-size map, one water sample for every 12 terrain samples. A shoreline
    cannot follow the ground more finely than that, so the edge steps. It is
    worst on **flat** ground, where a small height error moves the shoreline a
    long way, and disappears on a steep bank. There is no setting to raise the
    water resolution. Cut a defined bank where water meets flat ground.
    <span class="prov prov-unver">measured</span>

**The mistake, in the game.** River pieces that do not fit their channel render as a stepped sheet climbing the slope beside the road.

![River water rendering as a stepped, floating sheet beside a road in the game](../assets/land/river-stepped-sheet-in-game.jpg)

## Measure in two directions

**Along the channel**, measure the bed and the fall toward the outlet. A flowing
reach needs a connected downhill route. Do not stretch one horizontal sheet down
a steep ravine. Equally, do not force a pool to follow every bump in its bed.

**Across the channel**, measure from bank to bank, at right angles to the local
flow direction. The water surface is normally level across a section. Follow the
bend when choosing that direction; the map's X axis is not the river's
cross-section.

A steep channel is not itself a problem. A network built with an AI agent, with more than half
its length on ground steeper than `20` degrees, read correctly because the water
was contained by banks. Deleting steep reaches is the wrong fix; containing them
is the right one. <span class="prov prov-unver">measured</span>

A heightmap is a starting point, not a promise about underwater ground. Survey
data levels lakes and wide rivers flat by specification, so it describes a water
surface rather than the bed. See [real-world terrain](real-terrain.html) before
designing a lake around imported ground.

!!! warning "The road may not be the raw terrain"
    An overlay with Flatten on levels the ground under it when the terrain is
    built. Do not turn it off just to make a puddle show. You may uncover a much
    deeper hollow than intended.

## Give each piece a name

You should not have to click seventy objects to find one crossing.

One workable convention is `W00_R000_Name_ReachDescription`. `W00` identifies a
channel; `R000`, `R001` and `R002` run downstream within it. Tributaries get their
own channel codes and a recorded connection to the receiving reach. Lakes use
`L000`, road pools `P000`, and culverts `C000`.

Use the real drainage name when you can verify it against mapping of that actual
channel. Otherwise use a clearly descriptive name such as
`W01_R000_UnnamedDrainage_UpperChannel`. A named canyon nearby is not evidence that
its stream has the same official name.

The label is for people. The object ID is for the files. Keep both, and keep a
small index linking labels, IDs, source files and upstream/downstream neighbors.

!!! warning "A name in a spreadsheet is not a name in the editor"
    Confirm that the editor displays your label and lets you select its nodes.
    If individual rivers cannot retain labels, test a named group containing one
    river. Save and reopen it before adopting the method. The exact
    serialization has not been verified; do not invent a River XML attribute.
    <span class="prov prov-unver">unverified</span>

## Build the first reach by hand

1. Back up a map that already rebuilds and deploys. Work on a separate copy.
2. Choose a short, uncomplicated channel. Measure its bed and both banks.
3. Use **Add River** from the terrain's context menu, or from the Rivers node in
   the Scene View. Add points with **Add after** and **Add before**, as on an
   overlay. Set each point's height in **Position Y** and its width in
   **Width**. <span class="prov prov-doc">documented</span>
4. Rebuild and inspect the whole reach from both banks. Check between points and
   around bends, not just where the handles sit. Lower, narrow, widen or reroute
   where needed. If no banks exist, design the channel before adding more water.
5. Inspect both ends. Connect them to another reach, a pool or a deliberately
   concealed endpoint. Do not leave a visible square cap.
6. Give the reach its label and test that you can find its points after
   reopening.
7. Pack and drive it. Then extend it.

In hand-built work the width changes from point to point to fit the channel.
On two custom maps whose rivers look right, the median width was about
`18 ft (5.5 m)` and `59 ft (18 m)`, with points about `16 ft (5 m)` and
`39 ft (12 m)` apart. A small mountain stream is about `16` to `20 ft` (`5` to
`6 m`) wide; a `108 ft (33 m)` desert-wash width used on an alpine map turned
streams into corridors covering almost a quarter of the ground.
<span class="prov prov-unver">measured</span>

!!! warning "Use few points"
    A river with a point every few feet cannot be edited by hand. One generated
    network had 4,304 points on 186 rivers, a median `7 ft (2 m)` apart; a
    single `620 ft (189 m)` stream had 190. The rivers at five hand-built
    waterfalls that work have points a median `42.5 ft (13 m)` apart. Keep a
    point only where the course bends, the level changes or the width changes.
    A repair that refitted that network with about 1,500 points improved every
    fit measure. <span class="prov prov-unver">measured</span>

See [Saber's river
instructions](https://expeditions-guides.saber.games/map_modding/creating_a_map/rivers_and_water_objects/adding_rivers_and_water_objects/)
for the controls in your editor version.

## A lake is a bowl, not a wide river

Pick a water elevation and inspect the entire shoreline. The surrounding terrain
must contain that level. A low saddle is an outlet, not a bank you can ignore:
read the level off that **spill point**, and dig the basin before you add water.

In maps that load, a lake or pool is a River with **3 or 4 points, the same
height on every point**, and a large width, for example 3 points at
`183 ft (55.8 m)` wide. <span class="prov prov-unver">measured</span> Shape it to cover the basin
and hide its outside edges under the surrounding terrain. Check the bed depth
separately from the surface height, especially anywhere a truck can enter.

!!! warning "A hole is not a lake"
    A basin cut into ground that falls further across its own width than the cut
    is deep cannot hold water. In one generated map, seven of eleven basins
    failed this way. <span class="prov prov-unver">measured</span>

Set the level at the spill point and give the lake an outlet that really drains
it. [Streams, ponds and drainage](streams-and-ponds.html#ponds-and-their-outlets)
has the outlet procedure and the water-sheet mistakes that go with it.

### Water beyond the map edge

The terrain properties have a **Background Water** section that extends a flat
water surface past the edge of the map, for a coast or a lakeshore.
<span class="prov prov-doc">documented</span>

1. Make a flat River at the map edge, the same height on every point.
2. In the terrain's Background Water fields, set **Height** to that river's Y
   and **Type (Clean)** to its Clean type, and enable the edge or edges it
   should extend from.
3. Keep the river's edge more than `210 ft (64 m)` from the map edge, or the player sees
   the "No entry" signs.
4. Hide the corners, where the surface looks odd, behind rocks or terrain, or
   enable the neighboring edge too.

## When the channel goes under a road

Mark a planned culvert explicitly. Do not let an automatic watershed tool treat
the road embankment as the end of the channel.

For a crossing designed with matching mouth levels, connect water on both sides
at that specified elevation, beneath the roadway. Keep the exposed inlet and
outlet contained by banks. The covered section is allowed to disappear into the
road terrain; raising it to become visible would defeat the crossing.

The culvert model and its opening still need placement and collision checks.
Drawing water through solid ground does not cut a tunnel. A ford or washout is a
different design, not an excuse to apply this exception everywhere.
<span class="prov prov-unver">unverified</span> This crossing method was not
confirmed in the game as of December 2026.

Three things learned from generated crossings:
<span class="prov prov-unver">measured</span>

- **The road is not a sill.** A tool that sets the water level from the lowest
  ground across the channel finds the road embankment at a crossing and backs
  the water up behind it; one roadside ditch filled `5.7 ft (1.7 m)` deep, above
  the road surface. Through the crossing, take the bed level in a straight line
  from the inlet to the outlet.
- **A simpler layout than water under the road:** end one River at the inlet and
  start the next at the outlet, with no water inside the road band.
- **Build the culvert you planned.** A crossing marked "culvert" in a plan, with
  no model ever placed, showed up as water that stopped on both sides of a dirt
  road for no reason. If there is no culvert, build a ford. The steps are in
  [Streams, ponds and drainage](streams-and-ponds.html#where-a-road-crosses-a-stream).

**Culvert pipes placed where a wash crosses a road**, in the editor. Not confirmed in the game, as the note above says.

![Two culvert pipe models set under a road where a wash crosses, in the editor](../assets/land/culverts-under-road-editor.jpg)

## Waterfalls are two rivers

A single River cannot be made to fall. A waterfall is built from **two**:
<span class="prov prov-unver">measured</span>

- an **upper** River whose last point sits at the lip of the drop
- a **lower** River whose first point sits at the base, close by **on the map**

The engine joins two rivers whose ends are close together horizontally and
ignores the height between them, pulling the water down as a fall. On five
hand-built falls that work in the game:

| | range |
|---|---|
| horizontal gap between the two ends | `8.5` to `45 ft` (`2.6` to `13.8 m`), median `20 ft (6.0 m)` |
| drop | `49` to `142 ft` (`15` to `43 m`) |

The gap and the drop are **unrelated**: the tallest fall had the tightest gap.
Do not scale one with the other. Other things those falls had in common:

- both rivers sit in **one** subgroup file, as two `<River>` elements
- both have `AvoidEffectOpacity="false"`, `Flow="0"` and
  `NeedFlowMapLoading="false"`, with the same Clean and Muddy type
- their points are far apart, a median `42.5 ft (13 m)`
- the lower river often **starts flat** for a few points, a plunge pool, and
  only then descends
- the widths do not have to match across the break
- several upper rivers can feed one lower river

!!! danger "A waterfall needs a cliff"
    Two generated falls dropped the water two to four times further than the
    ground fell, `102 ft (31 m)` of water over `23 ft (6.9 m)` of ground, and
    rendered as water pouring down an open hillside. Build the drop in the
    terrain first, and check it, before you build the water.
    <span class="prov prov-unver">measured</span>

### When generated falls do not work

A generated network had 294 pairs of rivers meant as falls, and they did not
work. Compared with the five working falls, they differed in three ways:
<span class="prov prov-unver">measured, December 2026</span>

| | working falls | generated falls |
|---|---|---|
| upper and lower river in one subgroup file | 5 of 5 | 0 of 294 |
| `AvoidEffectOpacity` | `false` | `true` |
| point spacing, median | `42.5 ft (13 m)` | `7 ft (2 m)` |

Which of the three the engine needs is **not known**. Until someone tests them
one at a time, copy all three.

To find the falls a map already has, pair the end of each River with the start
of every other: a horizontal distance under about `100 ft (30 m)` and a drop of
more than `10 ft (3 m)` found all five working falls with no false matches.

Where the fall belongs is read from the ground, not chosen. A steep pitch up to
about `165 ft (50 m)` long is a real fall on surveyed mountain streams; a longer
one is not a fall but a cascade.

!!! warning "No straight span down a curved chute"
    Water between two points is a straight, flat-sided span. Down a steep chute
    that curves in a ravine, a long span leaves the bed and stands in the air
    as a slab. One repair left 127 such spans. Either end the upper river at the
    top of the steep run and start the lower one at its foot, or keep the water
    and put a point about every `7 ft (2 m)` so the sheet follows the steps.
    The longest gap proven in the game is `45 ft (13.8 m)`; longer gaps were
    written but not seen working.
    <span class="prov prov-unver">measured</span>

Another map maker, remoh667, reports a second way to join the two rivers: run
the upper river a little past the lip so it **overlaps** the lower one, and the
higher water snaps down. Both joins, a `13 ft (4 m)` gap and a `7 ft (2 m)`
overlap, were written to a test map side by side. Which one reads better was not
decided. <span class="prov prov-unver">unverified</span>

Foam and effects at a fall are covered below under flow; a tested recipe for
them does not exist.

## Make it move after it fits

Flow direction, speed and foam are not the same setting. Neither are brown water,
wet ground and deep mud. Check each one independently.

The **Geometry > Water** brush does not create water; it paints three things on
water you have already added. <span class="prov prov-doc">documented</span>

| mode | stored in | notes |
|---|---|---|
| **Foam** | green channel of `_water.tga` | paint where water is disturbed, such as against rocks |
| **Speed** | blue channel of `_water.tga` | Value `1` is the fastest |
| **Flow** | `_water_flow.tga` | only used if UseFlowMap is true |

The **WaterMud** brush blends a river between its Clean and Muddy colors. It is
color only; it does not make anything muddy to drive.
<span class="prov prov-doc">documented</span>

!!! warning "Turn Autofade off for Flow"
    Painting flow with Autofade on corrects your strokes automatically and gives
    a wrong flow map. Set the main direction with a very large brush first, then
    add detail near obstacles and banks with a smaller one.
    <span class="prov prov-doc">documented</span>

The water masks exist **only as tiles**, one per map piece. There is no
full-size master to edit. <span class="prov prov-unver">measured</span> In
`_water.tga`, the red channel is not the water's extent: it holds the same grid on
every tile, including tiles with no water. The River object is the only record of
where water is. <span class="prov prov-unver">measured</span>

Use the editor's brushes and verify a small painted sample before asking a script
to write masks.

### How the flow map is encoded

For anyone writing `_water_flow.tga` with a script:
<span class="prov prov-unver">measured</span>

| channel | holds |
|---|---|
| R | the flow direction's +x part: `128 + 127 × component` |
| G | the flow direction's +z part, same scale |
| B | `0` |
| A | `255` |

`128, 128` is no movement. A blank tile is `0, 0`, which decodes as a
full-strength vector pointing toward -x and -z, not as "no data". So once a
river uses the flow map, paint or write **all** of its water.

This encoding was decoded from one hand-painted river by comparing the paint
with the river's point order: it agreed at +0.57 for this reading and at 0.11 or
less for the other seven axis and sign combinations. It was **not** confirmed by
watching generated water move in the game. If water written this way runs
backwards, flip the sign: `128 - 127 × component`.

A `_water.tga` tile is 651 pixels across, about `2.5 ft (0.77 m)` per pixel on a
full-size map.

In the River's XML, the flow map is switched on by `NeedFlowMapLoading="true"`.
The one hand-made river found using it also had `Flow="3"` where every other
river has `Flow="0"`. What `Flow` means is unknown; copy the pair from a river
that works. <span class="prov prov-unver">unverified</span>

A still lake has no reason to use a flow map. But a flow-mapped stream meeting a
lake without one is the mixed-settings case from the warning near the top of
this page, and may show a seam at the mouth. Check every mouth.
<span class="prov prov-unver">unverified</span>

### Generating flow, speed and foam from the river's shape

One recipe, written to a mountain valley map's files in November 2026 and not
seen in the editor or the game:

- **Flow:** the channel's direction at each pixel, turned inward where the water
  narrows and outward where it widens.
- **Speed:** from the slope of the water surface, as the square root of the
  grade divided by 0.15, and faster in mid-channel than at the edges.
- **Foam:** on the first `46 ft (14 m)` below a fall, where the grade is over 10
  percent, below steps higher than `1.3 ft (0.4 m)`, and faintly along fast
  edges.

The toolkit's `paint_river.py` writes speed, foam and mud masks from the river's
slope by its own method. It deliberately writes no flow map: with the flow map
off, the water already follows the river's points, and a generated flow map can
only replace that with something worse. Turn the flow map on for a river only
where you need water to move differently from its point order.

**A river built in the editor, driven through in the game.** The surface fits its channel and moves.

![A truck driving through flowing river water among sandstone rocks in the game](../assets/land/river-drivable-in-game.jpg)

### Foam comes from somewhere

Put foam where water is disturbed, then carry it downstream. Real foam starts at
a **source**, a rock, a drop or a kink in the bank, and streaks away downstream
with the flow. Nothing makes foam across a whole cross-section at once.

Foam computed from position along the river alone came out as matching white
bands on both banks, which look painted on. Measured, it varied `52.3` along the
river against only `3.2` across it. <span class="prov prov-unver">measured</span>

### Two helper images

From the Geometry node's context menu: <span class="prov prov-doc">documented</span>

- **Create Water Heightmap** writes `_water_height.png`, the height of every
  water surface. The editor does not use it, but with the terrain heightmap it
  shows where water is and how deep, for generating bank vegetation or wet
  ground elsewhere.
- **Create Default Flowmap** writes `_default_water_flow.tga`, a flow map the
  editor works out from each river's points and curvature. Edit it, rename it to
  `_water_flow.tga`, and set UseFlowMap to true to use it.

## Repairing rivers that are already there

A map can end up with rivers that do not sit in their beds: generated streams,
or hand-built ones whose ground was changed afterward. One such map had 186
rivers; the bed stood above the water on 8 percent of the stream length, the
bank sat below it on 10 percent, and 9 percent floated.
<span class="prov prov-unver">measured, December 2026</span>

Check first that the ground under the rivers is what changed. On that map the
terrain under every river was identical before and after the suspected pass; the
rivers themselves had been wrong from the day they were generated.

Work on a copy of the map, back up the river files and the height tiles
together, and repair one stream at a time, receiving water first:

1. **Join the pieces of each stream into one course.** A piece continues the one
   whose end lies within about `100 ft (30 m)` of its start.
2. **Sample the course every `3 ft (1 m)`.** Take the bed as the lowest ground
   across the channel and the bank as the lower side just outside it.
3. **Find the falls in the ground:** a run of bed steeper than 40 percent that
   drops at least `3 ft (1 m)`. The upper river ends at the top of the run, the
   lower starts at its foot, at least `8.5 ft (2.6 m)` away, and no water is
   drawn down the run.
4. **Fit the surface between falls.** It never rises downstream. It pools over a
   rise in the bed, as water fills a hollow until it spills. It stays about an
   inch (0.03 m) under the lower bank. A tributary ends at the level of the
   water it runs into.
5. **Cut the bed only where water cannot pass:** at a rise the surface cannot
   top, or where the channel floor tilts sideways. Cap the cut at `5 ft (1.5 m)`
   and never cut on a road. A spring head that would have to climb more than
   `5 ft` is trimmed back to the top of the rise instead.
6. **Fit again on the cut ground.** A cut lowers the banks too. Checking the
   surface against the banks as they were before the cut left 46 spans standing
   above their new banks.
7. **Set the widths** to where the ground rises out of the water on each side.
8. **Hillsides get a thin film.** Where one side has no shore at all, the course
   is on an open slope and no level can be right. Draw the water no more than
   `4 in (0.10 m)` deep and narrow, and list that stretch for rerouting.
9. **Lay the points as far apart as the ground allows,** up to about
   `130 ft (40 m)`. Every straight span between two points must stay wet over
   the ground under it, stay inside the channel, and never stand above the
   fitted surface.
10. **Write one subgroup file per stream,** holding every reach and fall of it,
    with `AvoidEffectOpacity="false"`.
11. **Leave lakes and ponds at their level.** Thin their points only.

Measured result on the copy: floating `9.2` to `1.6` percent of stream length,
bed above water `8.0` to `5.3`, bank below water `10.3` to `5.2`, and 4,304
points down to 1,496, with 109 falls each in one file with its stream. The copy
was not judged in the editor or the game. Twenty-six of the falls have gaps
longer than `45 ft (13.8 m)`, beyond any gap proven to work. Lake levels were
not repaired: lake arms still spilled on about half their length.
<span class="prov prov-unver">measured, unverified in game</span>

!!! warning "The first version passed its tests and stood in the air"
    The first repair drew water down long chutes, and in the editor slabs of
    water stood in the air. Its tests used straight ramps and tilted floors,
    which never reproduce the fault. A **curved chute in a ravine** does. Test a
    river tool against the shape that fails, and measure the floating share
    before writing. <span class="prov prov-unver">measured</span>

What did not work: nudging each course up to `20 ft (6 m)` sideways onto the
lowest line. Smoothing the nudged course dragged it onto ravine walls, and the
share spilling down a side slope went from `13.9` to `22` percent. Most courses
were already on the low line. What is left after a repair is courses that cross
true hillsides, and those need a new route, not a better fit.
<span class="prov prov-unver">measured</span>

## Ask AI for measurements, not reassurance

A useful request looks like this:

> Survey this channel along its bed and across both banks. Name every reach,
> preserve my edits, and show where the proposed water has no enclosing bank.
> Export one short test reach only. Do not change the road. Mark this crossing
> as a planned culvert with matching mouth levels.

Ask for the measurements, a connectivity index, a change list and a rollback
copy. Then inspect the result yourself. A script passing its tests is not the
same as the editor rebuilding, and neither proves the packed map deploys.

The toolkit has scripts for the parts that are measurement rather than taste.
`paint_river.py` writes speed, foam and mud masks from the river's slope, learns
its scale from any reach you have already painted by hand, and never overwrites
your paint. `shape_river.py` changes only the heights of a river's points, to
give it a riffle-and-pool profile, and leaves everything else in the file
untouched. Both dry-run unless you add `--apply`.

```
python paint_river.py level_<name>
python shape_river.py level_<name>
```

Neither is an automatic river designer. Generated waterways have been reviewed
well on short reaches and badly on whole networks: each rule on the
[Streams, ponds and drainage](streams-and-ponds.html) page is a fault found in a
generated network after its own checks had passed. Render the whole result and
look at it before you accept it.
<span class="prov prov-unver">unverified</span>

!!! tip "Keep the change small enough to blame"
    Build one reach. Check it. Save a known-good version. Add the next reach.
    If a build fails, undo that last isolated change before collecting more
    guesses. A crash at a step labeled plants does not, by itself, prove that
    the plants caused it.

## Not yet known

- How to label a single river so the editor shows the name.
- Whether the culvert crossing above works in game.
- Which of the three waterfall differences the engine needs: one file, the
  `AvoidEffectOpacity` setting, or point spacing.
- Whether a waterfall gap longer than `45 ft (13.8 m)` works, and whether a gap
  or an overlap reads better.
- Whether the flow map encoding above moves water the right way in the game,
  and what `Flow="3"` does.
- Foam and effects at a waterfall.
- How bends and junctions behave when generated by a tool.

Read Saber's pages first:

```
python wiki.py howto river
```
