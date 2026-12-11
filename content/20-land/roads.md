---
title: Roads are not carved terrain
part: The land
order: 230
summary: Roads are Overlay objects laid on top of the ground, and two of the defaults are backwards for a usable road.
---

This is the biggest single time sink for a new map maker: sculpting roads into the
heightmap by hand when the editor has a road tool.

A road in Expeditions is an **Overlay**: a curve you draw across the map, carrying
a road surface that drapes over the ground underneath.
<span class="prov prov-doc">documented</span> The same tool lays railway track,
pipes and wires. You do not dig a road. You lay one, and then decide how much it
should reshape the ground it sits on.

Expeditions is an off-road game, and Saber notes that ordinary road overlays are
used much less here than in SnowRunner. The game does ship Expeditions-specific
ones such as `animal_tracks`, `cracked_mud` and `log_road`.
<span class="prov prov-doc">documented</span>

!!! warning "Digging roads by hand goes badly"
    Excavating a road into the heightmap produced a bare scar on a sidehill.
    Forcing a drivable gradient across `492 ft (150 m)` of relief moved
    `98 ft (30 m)` of earth, which leaves a cliff wherever the cut meets untouched
    ground. <span class="prov prov-unver">measured</span>

## Route by the ground, then draw

A real road is where the ground lets a truck climb, and a real creek is where the
ground drains. Lines drawn before the topography have no reason to be where they
are, and they look fake however much they wiggle.

Work in this order:

1. **Ground first.** Ridges, valleys and drainage. A real elevation survey is the
   best base; see [real-world terrain](real-terrain.html).
2. **Water second.** Creeks fall out of the drainage.
3. **Roads third**, routed over that ground by grade, crossing water at as few
   places as you can.
4. **Places last**, sited where the land and the roads suit them.

Draw every route plan over contours or a hillshade, never on a blank square, and
turn the plan the way the editor shows the map. Which file axis is "north" in
the editor differs from what a script's picture assumes by default, and a plan
drawn the other way round gets built in the wrong place.

A road layout woven from sine curves on a blank map was rejected on sight as
random scribbles, and hand-drawn lines on invented terrain measured `101%` and
`160%` grade at their worst. <span class="prov prov-unver">measured</span>

## Keep road marks out of the ground

**The ground itself should carry no road marks.** A road exists only as an
overlay; the overlay's own Flatten does the ground work under it.

- Do not cut a road bench into the heightmap ahead of the overlay. A bench
  fixes the route before you have chosen it, and any stretch you later move
  the road off is left as a "road stain" that ends at nothing.
- Real survey terrain contains its real roads, pads and campgrounds. Unless your
  road follows the real one exactly, those are stains too. Look at a hillshade
  of the **whole** map, not only the spots you already suspect, and smooth them
  out before you lay anything.
- Draw the line, lay the overlay with Flatten on, Rebuild Terrain, and look.
  Sculpt only what the overlay cannot do, under the overlay; see
  [When to sculpt as well](#when-to-sculpt-as-well).

This is a rule learned by looking at finished ground in the editor: benches cut
by script and benches inherited from survey data both read as scars once the
road went somewhere else.

## Laying an overlay

1. Right-click the terrain, or the Overlays node in the Scene View, and choose
   **Add Overlay**.
2. Double-click a road type in the window that opens. The overlay appears with
   two points, numbered from `0`.
3. To add points, select one, right-click it and choose **Add after** or **Add
   before**.
4. Move a point with the arrows, or type its **Position X** and **Position Y**.
5. Set the width at each point: drag sideways from the point's center, or type a
   **Width**.
6. Rebuild Terrain to see the final result. Parts of an overlay outside the
   camera's view may not update until you do.

<span class="prov prov-doc">documented</span>

The toolbar's **Hide all nodes of rivers and overlays** hides the red point
markers when they get in the way. Keep **Change rotation basis** off while you
work on points: Saber warns that it blocks selecting individual overlay points.
<span class="prov prov-doc">documented</span>

!!! warning "Roads that draw only ruts: check the Hide Overlays switch first"
    With the toolbar's **Hide Overlays** switch on, every road loses its surface
    but keeps its shape: the leveled bed and the ruts are still there. It looks
    exactly like a broken road class or a missing texture. A day went into
    chasing classes, paint and textures before the switch was found.
    <span class="prov prov-unver">measured</span>

## What an overlay is on disk

The editor saves each overlay as its own file,
`Media\prebuild\<map>\data\Overlay\Overlay_<ID>.xml`. This one was written by the
editor itself: <span class="prov prov-unver">measured</span>

```xml
<Overlay Type="dirt_road_rus_pbr" Flatten="false" ApplyOffset="true"
         Brushes="" Id="2753CAF01DF1" isInvisible="false">
    <Curve>
        <Node Position="(413.9551; 349.81213)" Width="7" EraseSnow="true" />
    </Curve>
</Overlay>
```

Details that matter if you ever write one with a script:

- The points sit inside a `<Curve>` element. River points do not.
- `Position` has **two** numbers, x and z. **There is no height.** The road
  follows whatever ground is under it, which is the whole reason it is the right
  tool.
- The `Id` is twelve hexadecimal digits, and the file name repeats it.
- A **custom** road type is written with `\Media` after its name:
  `Type="my_gravel_road\Media"`. A bare `my_gravel_road` written by a script
  showed in the Scene View as **BROKEN OVERLAY**, the log said `Prebuild data
  for overlay type ... not found`, the road vanished, and trees grew across
  where it had been. <span class="prov prov-unver">measured</span>
- The file has **bare `LF` line endings**, as the editor writes it. An overlay
  file saved with Windows `CRLF` endings is not loaded. Many text editors and
  most scripting languages switch to `CRLF` on Windows unless told not to.

Positions and widths are stored in meters. Positions count from the center of
the map, so on a full-size map, `6,614 ft (2,016 m)` across, they run from
`-1008` to `+1008`. x runs along the heightmap's columns and z along its rows.
<span class="prov prov-unver">measured</span>

## The road is a curve, and as wide as its class says

**The points of an overlay are spline points.** The editor draws a smooth curve
through them, not straight lines from one to the next. On one map, measured in
December 2026, the drawn road sat up to `31.7 ft (9.7 m)` off the straight line
between its points. <span class="prov prov-unver">measured</span>

**Its width comes from the road type's class**, the `DefaultWidth` in
`classes\overlays\<type>.xml` (your own types are in your `Media` folder, the
game's are in its paks). A class with `IsClampV="true"` is locked to that width.
On a class without it, each point's own `Width` applies.
[Making your own overlays](making-overlays.html#the-class) shows the class file.

This matters to anything that asks "is this on the road?": a script that places
buildings, scatters rocks, clears trees, or draws a plan picture.

1. Read the overlay's points and its type.
2. Run a smooth curve through the points and sample it every foot or two. A
   Catmull-Rom spline through the points is close to what the editor draws. The
   editor's exact formula has not been confirmed.
3. Read the width from the class, strip `\Media` from a custom type's name to
   find its file, and take half to each side of the curve.
4. Add a shoulder: `20 ft (6 m)` for buildings, `5 ft (1.5 m)` for loose things.
5. Test each object's **whole outline** against that band, not its center point.

How to check it: draw the band from the curve and the class width over your
placement plan and look at it. If the plan picture is drawn from the same wrong
data as the placement, it cannot show the fault.

What goes wrong if you don't: a placement script that took the road as straight
lines between its points, and guessed a `36 ft (10.97 m)` highway as `30 ft
(9 m)` wide, stood a workshop in the middle of that highway, and its own plan
picture showed nothing wrong.

## Two defaults are backwards

A fresh overlay comes with two settings that suit an abandoned track, not a
road you mean to drive.

| setting | default | what it does | for a graded road |
|---|---|---|---|
| **Flatten** | `false` | when true, levels the ground **across** the road's width | set `true` |
| **ApplyOffset** | `true` | deliberately **adds** ruts, bumps and rises, depending on the road type | set `false` |

<span class="prov prov-doc">documented</span>

Leave ApplyOffset on where you want a rough, rutted track. Turn it off where you
want a road.

Both need a **Rebuild Terrain** before you see their effect.
<span class="prov prov-doc">documented</span>

### What Flatten does and does not do

Flatten removes **cross-slope**: no more road tilted from one edge to the other.
It does **not** level the road along its length. Saber is explicit that the road
may stay uneven lengthwise. <span class="prov prov-doc">documented</span> A
Flatten road laid by script down a scarp kept its grade and came out at `31%`.
<span class="prov prov-unver">measured</span>

Flatten also does not change the heightmap tiles. The leveling is applied when
the terrain is built, so your height tiles are untouched.
<span class="prov prov-doc">documented</span>

The built ground is saved somewhere else. After **Rebuild Terrain and Save**, the
editor writes the leveled heights to `Media\levels\<map>\height_map.dds`; the
copy under `prebuild` stays as it was. Rebuild alone does not write it.
<span class="prov prov-unver">measured</span> So anything a script seats on a
road (rocks, signs, a bridge) should read that file, and only after you have
rebuilt and saved with the roads in their final places. Seat them earlier and
they stand on ground the road has yet to move.

That has a practical side effect. Once the camber is gone, the only thing left
varying is the lengthwise profile, so any hump along the road becomes easier to
feel. <span class="prov prov-unver">measured</span>

### Flatten works on everything under the road

Flatten does not know what the road is crossing. Carry a Flatten road across a
gap, such as a stream channel where a culvert or a ford will go, and it levels
that ground across the road's width like any other. Over a culvert that is what
you want: the road bed closes over the pipe. At a ford it is not: end the road
at each bank instead, as in [Crossing water](#crossing-water). After joining two
roads across a gap, Rebuild Terrain and look at the gap. This follows from how
Flatten works and from roads joined across a culvert in the files; the result
has not been driven in a game.

Two more things measured about Flatten:

- Where two Flatten roads cross, the leveling does not add up. One overwrites
  the other. <span class="prov prov-unver">measured</span>
- On a side slope, a very wide Flatten road throws up a ridge along its low
  edge. A `171 ft (52 m)` class with ditches built into it did this, and was
  replaced by a narrower one with the ditches drawn by hand.

## One road surface per terrain block

The engine can draw only **one** textural overlay, a road painted onto the
ground, in each `79 ft (24 m)` terrain block. Put two road types in one block
and part of one of them can vanish. <span class="prov prov-doc">documented</span>

Left-click the terrain and a red cube marks the block's border. Textural and
non-textural overlays can share a block, so a road plus wires is fine.

To join two road types:

- keep the main run of each road in its own blocks
- in the junction, paint the ground with a terrain material that uses a similar
  texture as one of its layers
- or hide the junction under mud or snow

<span class="prov prov-doc">documented</span>

The rule does bite. On a test map, one road dragged into another type's block
drew fine in the editor, which looked like proof the rule could be ignored. Then
every mixed junction was rebuilt with the joining road run in under the other,
and every one of them broke. <span class="prov prov-unver">measured</span> Two
roads of the **same** type crossing draw clean, with the lane paint of each
running straight through the other.

The simplest answer is often one road type for the whole map.

### Where a road ends

A painted road fades out over about `13 ft (4 m)` at each end, and the end
itself is a hard point. No setting in the overlay or its class changes that;
the game's 35 overlay classes and both programs were searched for one.
<span class="prov prov-unver">measured</span>

- End a road on ground painted in a matching material, so the fade has
  something to fade into. A road ending on grass shows its end.
- On a class that is not width-locked, narrowing the last point or two toward
  nothing lets the soft edges close in. How the surface looks narrowed has not
  been tested.
- Do not paint a rough terrain material **under** a road's edge. The road
  blends into the ground by height, so a bumpy layer pokes through and the
  edge line goes wavy. Start any apron paint outside the road's width.
  <span class="prov prov-unver">measured</span>

## Where the humps come from

On a road network that drove in game, the driver reported large humps, worst on
the switchbacks. Every overlay already had Flatten on and ApplyOffset off, so
neither setting was the cause. Measuring them found
<span class="prov prov-unver">measured</span>:

- **12 of 16 humps sat within 50 ft (15 m) of the end of an overlay**, six of
  them right on the end point.
- The likely reason: Flatten levels each overlay to its own center line. Where
  two overlays meet, the two leveled surfaces are worked out separately, do not
  agree, and the join is a step.
- On a later test, a new road laid across an existing one left a step of
  `2.1 ft (0.65 m)`, `40` to `52 ft (12` to `16 m)` from the crossing, where
  its leveling met the older road's leveled strip.

That suggests drawing a continuous road as **one overlay where you can**, and
inspecting every place two overlays meet. <span class="prov prov-unver">unverified</span>
The link between the joins and the humps is a measured pattern; the mechanism
has not been confirmed. [Joining two overlays into one](#joining-two-overlays-into-one)
shows how to merge roads that were drawn in pieces.

**What the humps look like.** An overlay road through forest on real terrain; the ripples across it are the humps a driver feels.

![An overlay dirt road with visible humps across it in the editor](../assets/land/overlay-road-humps.jpg)

### Where a join is allowed

Sometimes a road has to be two overlays: the surface changes, or a bridge sits
between them. Put the join where it does the least harm.
<span class="prov prov-unver">measured</span>

- **On level ground.** Measure the side slope `26 ft (8 m)` to each side of the
  road and join only where it is `10%` or less. Joins left on hillsides of
  `14` to `52%` are where the steps were.
- **On a straight stretch, in the middle of a segment.** Two pieces that butted
  end to end on a bend of `27` to `45` degrees left a gap like a landslide on a
  steep slope. The game's own maps join where the road bends `4` degrees or
  less.
- **One road per stretch.** Do not build a mountain road out of short pieces.

!!! danger "Do not smooth a switchback with a round brush"
    The two legs of a hairpin are close together on the map and far apart along
    the road. Averaging the ground inside a circle mixes them. Measured on one
    descent: 42 points had other road within `46 ft (14 m)` that was more than
    `138 ft (42 m)` away along the road, with up to `46.6 ft (14.2 m)` of height
    difference inside one circle. Smoothing that way doubled the humps from 16
    to 34. <span class="prov prov-unver">measured</span>

    Smooth **along the road**, point by point down its length.

!!! warning "Grade once, not repeatedly"
    A grading pass that works out its target from the ground it just moved
    chases its own output. Repeated passes went from 9 humps to 18, 27 and 31.
    Take one pass, measure, stop. Take one untouched snapshot before you start,
    because a tool that overwrites its own backup each pass loses the original.
    <span class="prov prov-unver">measured</span>

The humps that remained matched real features in the original survey data,
already about six times smoother than the raw hillside. Those need a
deliberate cut at each spot, not more smoothing.
<span class="prov prov-unver">measured</span>

## Joining two overlays into one

The editor has no join command. Two roads become one by editing their files.

**With the toolkit.** `merge_overlays.py` does it and refuses when it should:

```
python merge_overlays.py <level> plan <IdA> <IdB>
python merge_overlays.py <level> write <IdA> <IdB>
```

`<level>` is the map's folder name under `Media\prebuild`, such as
`level_my_map`. The Ids are the twelve digits in the two file names. `plan`
reports and writes nothing; read it first. `write` needs the editor closed.

**What a correct merge is**, whether the tool does it or you do:

1. **Save the map and close the editor.**
2. Copy both `Overlay_<Id>.xml` files somewhere safe.
3. Compare the two `<Overlay ...>` opening tags. Everything but the `Id` must
   match: `Type`, `Flatten`, `ApplyOffset`, `Brushes`, `isInvisible`. Two roads
   with different settings cannot be one overlay; change one in the editor
   first.
4. Find the **nearest pair of ends**. Each road has two; the pair with the
   smallest gap is the join. Reverse the order of one road's `<Node>` lines if
   that is what it takes for the first road's last point to be followed by the
   second road's nearest point. Move nothing and add nothing.
5. **Drop a start point the first road has already passed.** If you dragged one
   road's end onto the other road's first stretch, the two overlap. Joined as
   they stand, the road runs to its end, doubles back to the other's start, and
   comes forward again. When the first road's end lies along the second road's
   first segment, within `10 ft (3 m)` of it, leave out the second road's first
   point.
6. Put all the `<Node>` lines, in order, inside the first file's `<Curve>`.
   That file keeps its name and `Id`. Delete the second file.
7. Save with bare `LF` line endings.
8. Open the map, Rebuild Terrain, and look at the stretch between the two old
   ends. With Flatten on, the road has leveled it.

How to check it: the merged file holds as many `<Node>` lines as the two
together, less any you dropped, and contains no carriage-return bytes.

What goes wrong if you don't: two roads whose ends overlapped by `47 ft (14 m)`
would have folded back on themselves at the join, and a file written with
`CRLF` endings does not load at all.

## Splitting one overlay in two

The reverse, for a surface change or a bridge. No public tool does this; it is
a short edit by hand.

1. Pick the cut by the rules in [Where a join is allowed](#where-a-join-is-allowed):
   level ground, straight stretch, middle of a segment. If the best spot has no
   point, add two in the editor first, one each side of the cut, and save.
2. Save the map and close the editor. Copy the file somewhere safe.
3. Copy `Overlay_<Id>.xml` to a new file with a new twelve-digit hexadecimal
   `Id` that no other overlay on the map uses. Put the same `Id` in the file's
   name and in its `Id` attribute.
4. In the first file, delete every `<Node>` after the cut. In the second,
   delete every `<Node>` before it. Each file needs at least two points.
5. Change the `Type` of one of them if the surface is changing. Remember
   `\Media` on a custom type.
6. Save both with bare `LF` line endings, open the map, Rebuild Terrain.

## Edit overlay files only with the editor closed

The editor keeps the whole map in memory. Change a file while it is open and its
next save writes its own copy back over yours. This has been seen with rocks
scattered by script while the editor was open: the save put the old rocks back.
`merge_overlays.py` refuses to write until the editor is closed. Save, close,
edit, reopen.

## Crossing water

**Never route a road down a creek bed, and never let it wander across one.** A
road meets water at a deliberate crossing: a ford or a bridge.

Creek beds are easy to miss, because on many maps they are not objects. The bed
is terrain plus a pebble paint, and a script that checks roads, fences and
models sees none of it. Before laying any road, lane or lot:

1. Load the water: every River object, and where the creeks are only shaped
   ground, the bed outline you cut them from plus the bed paint in each tile's
   `mtrl_base_blends.tga`.
2. Keep lanes `16 ft (5 m)` or more off that outline and building lots
   `20 ft (6 m)` or more.
3. Never level or fill ground inside a bed.
4. Draw the plan **over the water outline** and look at it before you write
   anything.

What goes wrong if you don't: a town laid out with every numeric check passing
put four homes and a lane on the creek, and the lot leveling then filled the
bed under them.

The same care runs the other way. Before shaping any stream, pond or ditch, load
every road overlay: start no stream head within `100 ft (30 m)` of a road,
change no ground under a road's band, and put no bed paint or wetness on it. A
stream head started on a dirt road and cut through a highway on a map where
every check on the water alone had passed.

### A ford

A ford is shaped ground, not a setting. This is the plan that was drawn up and
checked against the saved map for a dirt road crossing a mountain stream in
December 2026; it has not been confirmed in a game.

1. **End the road at the bank.** Carry its last segment's line straight on
   across the stream as the crossing line.
2. Make a **level shelf** where that line crosses the channel, `13 ft (4 m)`
   each way from the middle along the road line and as wide as the road. Its
   level is the stream bed at that spot, with the shelf's low side filled up
   to it. Do not set it lower: a shelf `1 ft (0.3 m)` lower made a
   `7 ft (2.1 m)` cut in the bed above the ford.
3. **Cut the bed above the shelf down to meet it**, so the water arrives level.
   Cut only; stop where the cut meets the bed as it is.
4. **Ease only the foot of each bank** along the crossing line. Full-length
   ramps cut `10 ft (3 m)` into the side hill.
5. Paint the shelf gravel and wet.
6. Lay the water as **one unbroken strip** over the shelf. If your water plan
   marks this crossing as a culvert, remove the mark, or the water stops each
   side of it and the stream looks broken where the road crosses.

Draw the before and after, with a profile along the road and one down the
stream, and look at both before writing. No public tool builds a ford.

A culvert is the other answer where the road should stay dry; see
[When the channel goes under a road](water.html#when-the-channel-goes-under-a-road).

### A bridge

- **The road ends at one end of the deck and a new overlay begins at the
  other.** Never run a road overlay on across a bridge. If one already does,
  split it at the deck; see [Splitting one overlay in two](#splitting-one-overlay-in-two).
- Give trucks room: `16 ft (5 m)` or more clear between the rails and
  `15 ft (4.5 m)` of headroom. The widest truck in the game has its wheel
  centers `3.8 ft (1.15 m)` out from the middle and is about `10 ft (3.0 m)`
  over its tires. <span class="prov prov-unver">measured</span>
- Keep scattered rocks `20 ft (6 m)` back from each end of the deck.
- Check the deck's collision before you trust it; see the next section.

## Checking that a truck can drive it

A route is ground plus whatever models it crosses. Check both.

**The ground.** `road_profile.py` measures the humps along every road; see
[With the toolkit](#with-the-toolkit) and [Measuring grade](#measuring-grade).

**Every model a truck drives on**: a bridge, a deck, a slab, a ramp, a tunnel
floor. The converter passing a model says nothing about where its collision
sits. A part with no collision boxes of its own gets one box around the whole
model, so its top is the top of the rails, not the deck.

1. Along the model's driving direction, take three lines: the center, and one
   `3.8 ft (1.15 m)` to each side, where the widest truck's wheels run.
2. Every `4 in (0.1 m)` along each line, look straight down and record two
   things: the height of each upward-facing surface that is **drawn**, and the
   highest upward-facing **collision** surface.
3. Plot them: drawn surfaces as gray dots, the collision top as a red line.
4. Red must sit on gray, all the way out to the model's ends. Red above gray:
   the truck rides on air. Red below gray: it sinks. Gray with no red: it falls
   through. A difference over `4 in (0.1 m)` is a fault. Gaps between planks
   and a drawn step at an abutment are not.

For a tunnel, start looking from below the roof, or the roof is all you find.

What goes wrong if you don't: a truck floated `11 in (0.28 m)` above the planks
of a covered bridge deck, seen in a running game, because the deck's one
collision box reached the top of its wheel guards. The same check then found
decks with no collision for their last `20` to `31 in (0.5` to `0.8 m)`, a hole
at every joint between two decks. This check is done in Blender on the model
before it is installed; no public tool does it.

## Blocking a road

**Never leave rock on a road that a player cannot get past.** If the story
needs a rockfall, build it from the game's own removable objective rocks, which
a task clears with a sound and a puff of smoke:

`rock_03_objective`, `rock_03_rus_objective`, `rock_03_rus_objective_true`,
`rock_06_objective`, `rock_rus_ter_01_objective`, `arizona_rock_03_objective`,
`arizona_rock_ter_01_objective`

Each has a visible stage and a hidden one. [Construction
zones](../40-zones/construction-zones.html#making-something-appear) covers
models with stages. These are the game's own classes, read from its files;
clearing them with a task on a custom map has not been tested for this page.

The other way a road gets blocked is by accident. Boulders and trees stay off a
road only because their distribution leaves **Ignore Overlays** off; see
[Keeping it out of roads, water and mud](../30-dressing/vegetation.html#keeping-it-out-of-roads-water-and-mud).
That protection is gone the moment an overlay fails to load.

- After any change to overlays, search the editor's log for `Cant load Overlay
  Brand` and `Prebuild data for overlay type`.
- In any distribution you build by script, cut the road's band out of the
  trees' and rocks' maps yourself, using the curve and class width, as a
  backup.

What goes wrong if you don't: road overlays written with a bare custom type
name failed to load, and a boulder distribution with no mask of its own grew
across the road and made it impassable.

A road that runs off the edge of the map needs a reason to stop before the
border warning. A wreck parked across it does that without a wall.

## When to sculpt as well

The overlay paints the road and, with Flatten on, levels it across. It does not
build a bench into a hillside, and it does not even out the length of the road.
Lay the overlay first, then sculpt under it when:

- **the road crosses a sidehill.** It needs a cut-and-fill bench, or it drapes
  over the slope. Real survey terrain has the bench already where your road
  follows the real one; see [real-world terrain](real-terrain.html).
- **there is a hump along the road.** A Smooth brush will not touch it, because
  Smooth leaves anything longer than about `16 ft (5 m)` alone. Cut it
  deliberately. See [the brushes](brushes.html).
- **the road descends steadily.** The hand Flatten brush levels to one height,
  so a graded bench down a hill is a job for a script.

Keep any reshaping small: capped near `10 ft (3 m)`, as in [how terrain
works](terrain.html). And route roads low on the map, where the height format is
most precise.

## Measuring grade

Measure grade over about `50 ft (15 m)` of road. Over `20 in (0.5 m)`, the
height format's smallest step alone reads as a steep slope.
<span class="prov prov-unver">measured</span>

A line drawn on a map cannot see the slope it crosses. Check a road's profile
before you drive it.

## Look at the whole thing before you call it done

Every numeric check can pass on the pieces while the result is nonsense. Before
you open the editor to admire a road network:

- Render one overview of everything that changed: hillshade, water, roads as
  bands of their true width, buildings as outlines.
- Look for a road in a creek, a building on a road, a road that ends at
  nothing, a stream that crosses a road with no crossing.
- If the same spot fails twice, stop tuning it and ask whether the feature
  belongs there at all.

## Planning routes you do not want to show

Set **IsInvisible** to true on any overlay and, after a rebuild, it disappears
from the game and the editor. It still exists. The toolbar's **Show all
overlays** highlights it in blue so you can edit it. This is useful for marking
planned routes through forests or rivers on a map with no visible roads.
<span class="prov prov-doc">documented</span>

## Other overlay settings

- **Brushes** places objects along the overlay, such as lamp posts. Spacing comes
  from the brush definitions in `initial.pak`, at
  `[media]\classes\editor\brushes.xml`. <span class="prov prov-doc">documented</span>
  It is a poor way to put rocks on a trail: it lays one pile per stretch and
  cannot sink them into the ground.
- Do not put points very close together on overlays that are 3D geometry rather
  than a road surface. Saber warns this can crash.
  <span class="prov prov-doc">documented</span> Hand-built roads that load were
  measured with points about `36` to `66 ft (11` to `20 m)` apart.
  <span class="prov prov-unver">measured</span>

Road types seen in the editor include `arizone_dirt_road_01`, `dirt_road_can`,
`dirt_road_rus_pbr`, `dirt_road_snowy`, `log_road`, `log_road_narrow`,
`cracked_mud`, `animal_tracks_rus_01` to `03`, `asphalt_road_double_pbr` and
`iron_road_abandoned`. <span class="prov prov-unver">measured</span>

## With the toolkit

`make_overlays.py` writes a road network as overlay files with Flatten on,
ApplyOffset off and one road type. `fetch_trails.py` does the same from real
trails mapped in OpenStreetMap. `road_profile.py` measures the humps along every
road, so a fix can be checked. Each one dry-runs unless you add `--apply`.
`merge_overlays.py` joins two overlays; see
[Joining two overlays into one](#joining-two-overlays-into-one).

```
python make_overlays.py level_<name> --type dirt_road_rus_pbr --width 7
python fetch_trails.py level_<name> <lat> <lon>
python road_profile.py <name>
```

`--width` is in meters, as the file stores it: `7` is `23 ft`.
`road_profile.py` takes the map name without the `level_` prefix. Close the map
in the editor before a script writes files; see
[Edit overlay files only with the editor closed](#edit-overlay-files-only-with-the-editor-closed).

To make your own road, fence or guardrail type, with its own picture in the overlay
list, see [Making your own overlays](making-overlays.html).

Read Saber's pages first; this returns all nine of them:

```
python wiki.py howto road
```

## Not yet known

- The steepest grade a loaded truck can reliably climb on a custom map has not
  been measured.
- Whether overlay joins can be made seamless in the editor alone, without a
  grading script.
- The exact curve the editor draws through an overlay's points. A Catmull-Rom
  spline is close; it has not been matched point for point.
- How a Flatten road joined across a culvert or stream gap drives in a game.
- Whether narrowing a road's last points hides its hard end.
