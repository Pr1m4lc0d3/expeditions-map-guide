---
title: Streams, ponds and drainage
part: The land
order: 245
summary: Build a whole water system that drains, with one unbroken bed per stream, ponds that spill into their outlets, road crossings that do not break the water, and checks that catch what a passing test misses.
---

[Rivers, lakes and waterfalls](water.html) covers the water object itself. This
page is about the system: which water exists, where it comes from, where it goes,
and what the ground has to do so the answer looks like nature and not like a
drawing.

Every rule here came from a failure on a real map, mostly a mountain valley map
built with an AI agent in November and December 2026. Each one says what to do,
how to check it, and what went wrong without it. The numbers were measured in
the maps' files. Most results were then judged in the editor. Unless a section
says otherwise, they were not confirmed by driving the map in the game.

## Work in this order

1. **Ground.** The channel, the pond basin, the outlet.
2. **Bed paint.** Pebbles, rock or dirt along the bed.
3. **Wetness.**
4. **Water objects, last.**

Water laid before its bed exists has nothing to sit in, and a pond laid on bare
grass with no bed paint and no wetness reads as a stain, not a pond. On one map
four ponds were plain water sheets on grass and four more were half painted;
every one had to be revisited. <span class="prov prov-unver">measured</span>

A water feature is finished only when it has a visible channel, bed paint, and
water, and the paint of anything you undid nearby has been cleared. Do not call a
stream "written" with one of the three missing.

## Decide which water exists

Do this before you cut, paint or place anything.

- One main creek or river, and a few tributaries that drain enough land to run
  all year.
- Lakes, and only the ponds that **something feeds**. A hollow with almost no
  land draining into it stays dry.
- Pools only on a stream you are keeping.
- No scraps. A piece of water as wide as it is long, strung along a line, is a
  row of squares in the editor.

One rule of thumb that worked: keep a tributary that drains about 30 acres
(12 ha) or more, or that leaves a kept lake; keep a pond whose catchment is at
least 3.7 acres (1.5 ha) and twelve times the pond's own area.
<span class="prov prov-unver">measured</span> These are one map's thresholds, not
engine limits. The point is to have a rule and apply it before building.

Look for the **natural source** first: a closed hollow that makes a pond with an
outlet, or a real gully. A spring placed from a plan, on ground that gives no
reason for it, is the feature most likely to be rejected on sight.

!!! warning "A drainage trace on a smooth slope is not a stream"
    A flow-routing tool will draw a line straight down any hillside. Drop a
    reach that has no valley: if the ground on both sides is less than 1 ft
    (0.3 m) above the line at 33 to 66 ft (10 to 20 m) out, on a slope steeper
    than about 4 percent, nothing holds water there. One generated stream ran
    straight down an open mountainside out of a lake; the valley test removed
    2.5 mi (4.1 km) of such lines and kept 1.9 mi (3.0 km).
    <span class="prov prov-unver">measured</span>

## Land falls the way water flows

Before shaping ground near water, ask whether it would happen in nature, and
how. Then measure it.

- Ground beside a creek only goes **down** in the direction the creek flows.
- Mountains stand beside a valley, never across it.
- Water goes around a rise. It does not climb it, and it does not start from
  nothing.

**How to check.** Print the ground height along the **whole** line, source to
mouth, and along both rims of a canyon. Find the one thing that cannot be
natural and say it in a sentence before you change anything. Repeat the check on
every waterway after any pass that builds hills or mountains.

**What goes wrong.** A ridge from a mountain-building pass lay across a canyon,
1,100 to 1,500 ft (340 to 460 m) inside the map border and roughly 670 to 810 ft
(205 to 247 m) above the canyon floor. Five rounds of fixes reshaped the first
1,000 ft (300 m) at the border instead, because nobody had measured along the
whole canyon. <span class="prov prov-unver">measured</span>

To remove a hill that should not be there, **scale its height** above a smooth
trend surface. That keeps every spur and makes no new edge. Digging new slopes
left straight scarps, and smoothing left bald patches.

## Every stream is one unbroken bed

A stream has **one bed and one ribbon of bed paint from its first point to its
last.** Not a bed where a channel happened to exist already.

**What goes wrong.** A tool kept only the reaches that already had a channel
able to hold water and dropped the rest as "left dry", 1.0 to 1.4 mi (1.6 to
2.2 km) of them. The terrain cut and the bed paint both followed the kept
pieces, so every dropped reach became a gap of plain grass between two bits of
bed. In the editor the streams looked cut to pieces and blocked by dams. The
flow test passed the whole time, because it only asked whether a downhill path
existed. <span class="prov prov-unver">measured</span>

**How to do it.**

1. Keep **one** list of stream lines and build everything from it: the cut, the
   paint and the water. On the map above, three tools held three different ideas
   of where a stream was, and the paint was drawn from a list two versions old.
2. Sample the ground along each line every 3 ft (1 m).
3. Fit the bed profile: the profile closest to the existing ground that **never
   rises** downstream. A pit gets partly filled and a rise partly cut, whichever
   moves less earth. This is an isotonic fit; a plain running minimum instead
   cuts a canal through every rise.
4. Ponds and lakes keep their level. The bed meets them at the water surface.
5. Cut the bed as a broad dip with banks that steepen away from it, and let the
   width wander. Cap the cut; 13 ft (4 m) was the cap used. Never drop a reach
   for having no channel. Make the channel.
6. Save the bed as one continuous ribbon per stream and paint from that ribbon.

**The two tests.** A stream is done only when both pass along the whole line,
and you print both numbers:

- **The bed never rises.** Test each run between ponds separately, since a
  stream may enter a pond below its surface. The result on 6.2 mi (9.9 km) of
  bed: no rise over 3 in (0.08 m).
- **The paint has no bare run.** Zero bare points on the same 6.2 mi.

<span class="prov prov-unver">measured</span>

!!! warning "A hollow on the line is a dam unless you asked for a lake"
    A drainage tool that classes every hollow deeper than some limit as a
    "lake" will leave a closed pit beside the creek and call the stream
    connected. One such pit was 14 ft (4.4 m) deep against a canyon wall. Cut
    the sill of a shallow hollow so the stream runs through; keep a deep one
    only as a real lake with an outlet at its spill point.
    <span class="prov prov-unver">measured</span>

Runoff lines painted as bare earth on hillsides read as old, abandoned creek
beds. Paint beds only along the streams you kept.

### Do not route on smoothed ground

Trace the course on the raw ground. A course traced on ground smoothed over
26 ft (8 m), with the water set to the running minimum along it, cut more than
3 ft (1 m) deep through the land on 39 percent of its length, 24 ft (7.4 m) at
worst: canals with walls. <span class="prov prov-unver">measured</span>

## Copy the channel from a surveyed creek

A channel made by a formula looks like a thumb dragged through mud: one
cross-section the whole way, the same on both sides, a flat floor 50 to 65 ft
(15 to 20 m) wide, full depth from the first yard, and a round end. Three
formula repairs in one day drew pads and comb lines and were all discarded.
<span class="prov prov-unver">measured</span>

Take the channel from a real creek instead. See [real-world
terrain](real-terrain.html) for getting lidar survey data at 3 ft (1 m)
resolution.

1. **Pick a source creek** in that lidar, on ground like your map's. The one that
   worked was about 0.7 mi (1,126 m) long at a 6 percent grade, with a channel
   about 4 ft (1.25 m) deep. A second creek at a 1 percent grade was too messy
   to use.
2. **Isolate the channel.** Stretch a "skin" over the survey that bridges
   anything narrower than about 52 ft (16 m): a morphological closing, lightly
   blurred. Skin minus survey is the channel's depth, with the hillside removed.
3. **Straighten it into a strip.** Walk the creek's line, slide each station onto
   the deepest point, and sample the depth across it, 72 ft (22 m) each side.
   The result is an image: distance along the creek by distance across it.
4. **Close the old groove** on your map with a wider skin, about 92 ft (28 m),
   then put back the land's own fine roughness, copied from nearby ground, so
   the filled strip is not smoother than its surroundings.
5. **Lay the strip along each stream line** and subtract it from the ground.
   Start at a random place along the strip, and flip it left to right at random,
   so no two streams match.
6. **Scale small streams both ways.** A small stream gets the same channel
   narrower and shallower by the same factor.
7. **Grow the head from nothing.** At a stream's first point the channel has no
   depth. It reaches full size over 160 to 460 ft (50 to 140 m).
8. **Even the bed.** A real creek has pools, and a pool followed by a rise puts
   water under the ground. Run the never-rising fit from the section above, run
   by run between ponds.
9. **Clear old bed paint and wetness** on the ground you moved, then repaint from
   the new ribbon.

Leave ponds, lakes and any real surveyed canyon alone, and fade the cut to zero
as it approaches them.

!!! warning "Three traps in this method"
    - Close the **real ground** in a crop around the stream. Closing a masked
      copy draws a wall around the band.
    - On a **new** line there is no old groove to close. Skinning it anyway
      smoothed real gullies over by 10 ft (3 m).
    - Any per-station correction must be smoothed along the stream, or it draws
      tick marks across the bed.

Streams shorter than about 330 ft (100 m) came out as a smeared pad and were
left alone. <span class="prov prov-unver">measured</span>

A mouth follows the same principle: keep the real ground's shape. A mouth cut as a uniform trench with 32-degree
banks looks machine-dug. What read as natural: route along the lowest existing
ground, then **lower that ground** by a broad dip, so the real hummocks keep
their shape. The banks came out at a median of 3.8 degrees.
<span class="prov prov-unver">measured</span>

### Look at a real place beside yours

Numbers alone miss shape. A side-by-side of real plateau streams against a
generated set showed the real ones cut a median 7.5 ft (2.3 m) into the land and
157 ft (48 m) wide at 7 ft (2 m) above the bed. The generated ones sat 52 ft
(15.8 m) deep and 33 ft (10 m) wide: V-shaped trenches.
<span class="prov prov-unver">measured</span>

Reach type follows slope (Montgomery and Buffington, 1997): pool and riffle
below 1.5 percent, plane bed from 1.5 to 3, step and pool from 3 to 6.5, cascade
above 6.5.

## Stream heads start as a thread

A stream that does not leave a pond starts as a thread of water at the top of
its own valley.

- **Start at the top of the valley.** Six streams began 525 to 1,836 ft (160 to
  560 m) below the top of their valley, with empty streambed above the first
  water. <span class="prov prov-unver">measured</span>
- **Taper the paint.** The bed takes about 300 ft (90 m) to reach full width.
  The margins, the wet reach and the bank dirt, shrink with it, so nothing
  rounds off past the tip. A head that ended in a blunt 30 ft (9 m) pebble cap
  was rejected.
- **Taper the water.** About 3 in (0.08 m) deep at the spring, the full 1 ft
  (0.3 m) from about 660 ft (200 m) down.
- **Cap the width near the head.** On open ground a seep finds no bank, and a
  width measured "to the bank" came out 30 to 45 ft (9 to 14 m) wide.
- **A pond outlet does not taper.** It leaves the pond at full size.
- Keep heads at least 100 ft (30 m) from any road.

Draw every head close up and look at it before calling it done.

## Place water from the bed up

With the bed in place, the water is one River per stream, from its first point
to its last. Only a real waterfall splits it; see
[waterfalls](water.html#waterfalls-are-two-rivers).

1. At each point along the line, read the **lowest ground across the channel**
   from the saved terrain.
2. Add the water depth; 1 ft (0.3 m) is a good stream depth.
3. Fill from downstream so the level **never rises** going down and a pool
   stands at the level of its own sill.
4. At a lake the level meets the lake's level.
5. Find the bank on each side: where the ground first stands 6 in (0.15 m) above
   the water. Put the point midway between the banks and make it as wide as
   bank to bank, plus a little to tuck under the shore.
6. A point about every 20 ft (6 m) is enough on even ground. Where the level
   drops more than 3 ft in 20 ft (1 m in 6 m), add points about every 7 ft
   (2 m), so the sheet follows the steps.

Report two numbers per stream: the length with **no bank** in reach, and the
length where the **bed is not under the water**.

!!! warning "Width is to the shore, not to the far shore"
    The water must touch the shore on both sides; a point narrower than the
    channel leaves dry ground inside the banks. But a strip sized to the
    *farther* shore came out 72 to 82 ft (22 to 25 m) wide on creeks 3 to 10 ft
    (1 to 3 m) wide and hung in the air on every cross-slope. Set the level from
    the bed up, then the width from that level.
    <span class="prov prov-unver">measured</span>

Never carry an old water profile onto a new line. It stood 13 to 30 ft (4 to
9 m) over the new bed. <span class="prov prov-unver">measured</span>

A long steep reach is a cascade, not a waterfall. Cutting one out as a "fall"
left a stream dry for 310 ft (95 m), with the water starting abruptly below.
<span class="prov prov-unver">measured</span> Keep water on it with closely
spaced points, or treat it as described under
[repairing rivers](water.html#repairing-rivers-that-are-already-there). Which
reads better in the game is not settled.

## A stream joins a lake only through deep water

A stream, channel, delta branch or pond outlet is connected to a lake only when
water **at least about 1 ft (0.3 m) deep** joins it, cell to cell, to the open
lake.

"The line reaches lake level" is not the same thing. A film of water over a rim
reads as a dam.

**The test.**

1. Compute water depth everywhere: water level minus ground.
2. Mark every cell at least 1 ft (0.3 m) deep.
3. Take the connected group of marked cells that holds the lake's deepest cell.
4. Every channel line, from the point where its own bed is 1 ft under the
   surface, must lie inside that group all the way to its end.

Carry channels **through** shore fingers and delta fronts into water deeper than
their own bed.

**What goes wrong.** Twice in one hour, stream mouths and then delta branches
stopped short of a lake. The first ended at the tips of thin lake-level shore
fingers, 190 to 550 ft (57 to 168 m) from open water, in 0 to 4 in (0 to 10 cm)
of water. The second ended behind a rim up to 1.3 ft (0.4 m) high across every
branch. Both passed a "touches lake level" check.
<span class="prov prov-unver">measured</span>

## No hanging streams: shelves that spill

A short stream that starts and ends within about 100 ft (30 m) on a slope,
touching no other water, does not exist in nature unless it seeps out of the
ground and back in. Judge a stream by **where both ends go**, not only by its
own bed.

Real landscapes are often a series of weathered shelves, each dropping into the
next. So the fix is in the ground:

- **Fill shallow pits.**
- **Breach low lips** with a cut that has a depth cap.
- **Keep deep hollows as lakes** that spill over their lip onto the next shelf
  down.

Reading the ground is not enough. A water tool has to be allowed to make the
ground drain.

!!! warning "Count closed hollows before and after any erosion pass"
    On one map, 186 rivers had a median length of 148 ft (45 m); 80 were under
    100 ft (30 m), and the low end of 51 touched no water and not the map edge.
    The ground under them held 1,771 closed hollows deeper than 1 ft (0.3 m),
    147 of them deeper than 10 ft (3 m), the deepest 78 ft (24 m). Before an
    erosion and weathering pass there had been 538: the pass tripled them. Run
    a drainage check after every such pass and report both counts.
    <span class="prov prov-unver">measured, December 2026</span>

## Ponds and their outlets

### The level is the spill level

A lake or pond stands at the level of the lowest point on its rim. On one map 21
of 39 lakes had been set below their hollow's rim, by up to 19 ft (5.7 m), so
every outlet had to be cut through a rim; another lake stood 2.3 ft (0.7 m)
*above* its own spill point. <span class="prov prov-unver">measured</span>

- A pond with an outlet: water a couple of inches (0.05 m) under the spill
  level.
- A closed pond with no outlet: about 1.3 ft (0.4 m) under it.

### Give a pond its obvious outlet

If a stream head sits just below a pond, the pond drains into it. A drainage
model will miss this when a low sill lies between them: one pond was left as
"overflows only in a wet spring" with a stream starting 377 ft (115 m) below it,
because of a 5 ft (1.6 m) sill. <span class="prov prov-unver">measured</span>

1. **Start where the drainage route last leaves the water.** Of 23 outlets
   started at the first rim crossing, 19 ran back through their own lake.
2. **Take the direct line** from the pond's near edge to the stream head, and
   let it settle into the lowest ground within about 26 ft (8 m) either side. A
   least-cost route dipped into a second hollow and climbed 5 ft (1.5 m) out of
   it.
3. **Notch the sill, and only the sill.** The bed starts 1 ft (0.3 m) below the
   pond's water and keeps falling, at least 0.4 percent. Cut only where the
   ground stands above that line. Past the sill the ground falls by itself.
4. **Cut the channel at full size** from the pond, paint its bed, and join it to
   the stream so the two are one line.
5. **Keep the pond's water where it stood.**

Skip an "outlet" whose receiving water is higher than the lake; that is an
inflow. An outlet with a mean grade over 25 percent needs a designed waterfall,
not a channel. <span class="prov prov-unver">measured</span>

### Water sheet mistakes

A pond is a flat River: one plain rectangle at one level, as in
[A lake is a bowl](water.html#a-lake-is-a-bowl-not-a-wide-river).

!!! danger "After you cut an outlet, the pond's outline has a hole in it"
    "All ground below the pond's level" used to be the pond. With a notch cut,
    that ground runs out through the notch and down the whole valley. One pond
    came out at 858 acres (347 ha): a sheet of water over the map. Separate the
    pond from its notch before sizing the sheet. The notch is narrow, so
    eroding the mask by about 20 ft (6 m) and growing it back parts them.
    Refuse to place any pond whose mask is several times its planned area.
    <span class="prov prov-unver">measured</span>

- **Stray water.** A rectangle over an irregular pond also covers other low
  ground nearby and shows water where there is no pond. Count the cells inside
  the rectangle that are under the pond's level but outside the pond. If there
  are many, split the pond along its long axis into two rectangles at the same
  level and check again. Whether overlapping sheets at one height always draw
  cleanly in the game was assumed, not tested.
- **The lake sheet over the outlet.** A flat lake sheet reaches past the shore.
  Lower the ground under it for a channel head and the lake "overflows" there.
  Never cut under a lake or pond sheet; trim the stream's head to the edge of
  the sheet.
- **Moats.** Because the sheet is drawn past the shore, shaping banks measured
  from the sheet's edge digs a moat around the lake. Measure from the real
  shoreline, where ground meets the water level.
- **Bare ponds.** Every pond gets a wet dirt bed and a pebble rim. Only add
  paint; do not wipe what is there.

## Where a road crosses a stream

Load every road before planning any water. Roads are overlay files, and their
points are spline points; see [roads](roads.html). No stream head within 100 ft
(30 m) of a road, no ground change under a road band, no bed paint or wetness on
it.

**What goes wrong.** A channel-carving tool with no road check cut a stream
10 ft (3.1 m) deep through a road. A stream head was started on a dirt road and
ran across a highway. A roadside ditch and "culvert" was rebuilt three times and
looked worse each time. <span class="prov prov-unver">measured</span>

Decide at each crossing: culvert, ford, or bridge. Then build that one.

### Culvert

- Under a road, the "lowest ground across the channel" is the road itself. Read
  as a sill, it backed water up 5.7 ft (1.7 m) over a roadside ditch, above the
  highway surface. Through a culvert, run the bed level **straight from inlet to
  outlet** and ignore the road between.
- Lay no water under the road. The stream becomes two Rivers, one ending at the
  inlet and one starting at the outlet.
- Place the culvert model. A culvert that exists only as a note in a plan leaves
  the water stopping on each side of the road for no visible reason.

See [the culvert notes on the water page](water.html#when-the-channel-goes-under-a-road).

### Ford

A ford is the road dipping to a wide, shallow crossing with the stream running
over it as **one unbroken strip of water**.

1. Find where the road's line crosses the channel, and the bed height there.
   That height is the shelf level. Setting it lower cut 7 ft (2.1 m) into the
   bed above the ford.
2. Build a **level gravel shelf** along the road line across the channel, about
   26 ft (8 m) wide.
3. Fill the shelf's low side level.
4. Cut the stream bed **above** the shelf down to arrive level with it. Cut
   only, and stop where the cut meets the existing bed.
5. Ease **only the foot of each bank** along the road line. Full-length approach
   ramps cut 10 ft (3 m) into the side hill; in a ravine a ford ramp cut an
   11 ft (3.4 m) step into the ravine wall.
6. Paint gravel and wetness on the shelf.
7. Remove the crossing's culvert entry from your stream list and place the water
   again as one strip. Check the water depth over the shelf and the steepness of
   both approaches.

<span class="prov prov-unver">measured in files; not driven in the game</span>

## Keep buildings and props out of creek beds

A creek bed made this way is terrain and paint. It is not a model or an overlay,
and a map can have beds where no River object has been placed. No object check
sees it.

Before placing any building, lot, road, fence or prop:

1. Load the bed outline: the bed ribbon you saved, plus the pebble paint near it.
   On a map without a saved ribbon, find the equivalent water layer first.
2. Keep lots 20 ft (6 m) or more from that outline and lanes 16 ft (5 m).
3. No fords or crossings unless you planned one or a bridge model is placed.
4. Never level or fill ground inside a bed.
5. Draw the placement plan **over the water outline** and look at it.

**What goes wrong.** A generated town put four homes, sheds and two lanes on a
creek along the edge of its terrace, and the lot leveling then filled the bed
under them. The checks covered roads, fences and models and all passed.
<span class="prov prov-unver">measured, December 2026</span> See also
[placing models](../30-dressing/models.html).

## Look at the whole result before calling it done

Numeric checks on pieces pass while the whole is nonsense. On one day every
check passed and four gross faults were found in the editor within minutes: a
stream head on a road, two "connectors" running sideways along a lakeshore so
they read as one river bypassing the lake, a stream turned away from its old
mouth with the old groove half filled, and a roadside ditch rebuilt three times.
<span class="prov prov-unver">measured, December 2026</span>

- **Render an overview of the whole changed area**, with flow arrows, the roads
  and the water outline, and look at it. Ask: would water do this?
- **Draw close-ups** of every head, mouth, outlet and crossing.
- **Judge terrain and paint in the built editor view.** Rebuild the terrain
  first; an orange checker pattern means it has not been built. Try one small
  sample before a map-wide run.
- **A second failure at the same spot means stop.** Ask whether the feature
  belongs there. Do not tune it a third time.
- **Moving an existing stream's course or mouth** is a decision about that exact
  spot. Look at it close up before and after.
- **Undo restores the saved cells from a backup.** Do not rebuild. An undo must
  clear the paint too, not only the heights: rock paint from an undone ditch
  stayed on a dirt road.
- **Anchor every repair on clean ground.** A limit, fade or smoothing measured
  from damaged ground lets the damage through. Use the ground from before the
  bad pass.
- **Some passes must not be run twice.** A step that cuts or extends will cut or
  extend again. Know which of your steps converge and which do not.

## Tools

The public toolkit has `paint_river.py` and `shape_river.py`, described on the
[water page](water.html#ask-ai-for-measurements-not-reassurance). The methods on
this page, the unbroken-bed fit, the surveyed channel, the deep-water join test,
the pond outlet and the ford, were done with scripts written for one map and are
not in the public toolkit. The steps above are complete enough to rebuild them.
