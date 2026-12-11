---
title: How terrain actually works
part: The land
order: 210
summary: Heightmaps, the tile system, and why editing the file you think is the terrain often changes nothing.
---

Terrain in Expeditions is a grid of heights. The editor turns that grid into the
ground you drive on. That part is simple. What catches people out is *which* copy
of the grid the editor actually reads, *when* it reads it, and how precisely a
height can be stored at all.

This page covers those three things. Get them wrong and you can spend a day
editing a file the editor never looks at.

For where the ground's *shape* should come from, see [using real-world
terrain](real-terrain.html). For when terrain work falls among the other jobs, see [the
order to build a map in](../00-start/building-order.html).

## Size and height are fixed when you create the map

A map is measured in **blocks**. Each block is 79 ft (24 m) square.
<span class="prov prov-doc">documented</span> You set the number of blocks and
the **Max height** when you create the terrain, and both are read-only in the
terrain properties afterwards.

| setting | value |
|---|---|
| block size | `24 m` |
| maximum blocks per axis | `84`, so a full-size map is `2016 m` square |
| minimum recommended | `5 x 5` blocks, because the edges carry an invisible wall |
| drone no-fly zone | `150 m` from the edge by default, so very small maps are a poor fit |

The level name must start with `level_`. <span class="prov prov-doc">documented</span>

Choose Max height with care, because you cannot change it later. A value of `512`
has been used on maps that load and drive in game.
<span class="prov prov-unver">measured</span> Whether values above `512` work has
not been tested.

## Where the heights live

A map keeps its height in more than one place. Only one of them is what the editor
builds from.

```
Media\prebuild\<map>.xml                  descriptor: blocks, Max height, materials
Media\prebuild\<map>\_height_source.png   a height image you can import (see below)
Media\prebuild\<map>\data\<col>_<row>\    16 TILES, each with its own _height.dds
Media\levels\<map>\height_map.dds         the BUILT result
```

Every map is split into **16 pieces**, `0_0` to `3_3`, whatever its size.
<span class="prov prov-doc">documented</span> Each piece has a folder under
`data\` holding that piece's height, masks and blends. The folder name is
**column first, then row**. <span class="prov prov-unver">measured</span>

!!! warning "The editor builds from the tiles, not from the big images"
    Editing a full-size master image, or `_height_source.png`, changes nothing
    in game on its own. The editor builds the terrain from the per-tile files in
    `data\<col>_<row>\`. The same is true of distribution masks: the editor reads
    the per-tile `dstr_*.tga`, not the master in `fullTexture\`.

    On one map, a road was graded in the master and the built terrain was then
    compared to both versions. It matched the old, ungraded master to `0.051 m`
    and the graded one to only `0.241 m`. The graded terrain sat on disk being
    ignored. <span class="prov prov-unver">measured</span>

!!! warning "Tiles are read when the map is opened"
    The editor reads the tiles **when you open the map**, not when you press
    Rebuild Terrain. If a script writes tiles while the map is open, the rebuild
    ignores them. Close the map, write, then reopen it.
    <span class="prov prov-unver">measured</span>

!!! warning "New paint on old ground until you rebuild"
    After a script writes new heights, the opened map still **draws the last built terrain**
    (`height_map.dds` and the `data*.stg` files in the map's level folder). Paint is rebuilt
    on open, so new paint lies on the old ground and looks like a mess. Press Rebuild Terrain
    and save before judging the ground. The built files are only rewritten then.
    <span class="prov prov-unver">measured</span>

## Opening a map after a script changed it

Those three warnings add up to a fixed routine. Follow it every time a script writes
heights, paint, overlays or models into a map.

1. **Close the map in the editor before the script writes anything.** The editor reads the
   tiles when the map opens and writes its own copy back when you save. Tiles written while
   the map is open are ignored by the rebuild and then overwritten by the next save.
   <span class="prov prov-unver">measured</span>
2. **Open the map and answer No to the backup prompt.** If the editor asks *"You have backup
   for this level, would you like to load it?"*, it is offering its own autosave of the
   map's overlays and subgroups, kept in
   `AppData\Roaming\Expeditions Editor\backup\<map>\<time stamp>\`. That autosave was made
   before the script ran and knows nothing about files written while the editor was closed.
   Answering Yes lays the old roads and old model groups back over the new ones.
   <span class="prov prov-unver">measured</span>
3. **Press Rebuild Terrain, then look.** Until you do, you are judging new paint on old
   ground.
4. **Save.** The built terrain in the map's level folder is only rewritten then.

!!! warning "The failure that taught step 2"
    On one map a script split a road at a bridge and replaced a group of rocks. The backup
    prompt was answered Yes. The unsplit road came back, the old rock files came back beside
    the new ones so there were two layers of rocks, and that reverted state was what got
    packed and driven. When a drive shows a script's edits "undone", search the editor's
    `Log.txt` for `backup for this level` before suspecting the script. Leave the backup
    folders alone; they belong to the editor. <span class="prov prov-unver">measured</span>

To tell how stale the built ground is, compare the tiles with the built
`Media\levels\<map>\height_map.dds`. On a full-size map that file is a 128-byte header
followed by `4033 x 4033` 16-bit integers, one row per z and one column per x, linear in
height. <span class="prov prov-unver">measured</span>

!!! note "\"Could not load terrain .STG file. Create it?\""
    The built `data_editor.stg` lists the models the map used when it was last built. If a
    script removes models that the file still lists, the editor shows this message on open.
    Back up the map's `prebuild` folder, answer **Yes**, and the editor rebuilds the terrain
    file from the source. That worked on one map in November 2026.
    <span class="prov prov-unver">measured</span>

### Tile resolutions

Different layers are stored at different resolutions. Measured on a full-size
`84 x 84` map: <span class="prov prov-unver">measured</span>

| layer | pixels per tile |
|---|---|
| height, blends, distribution masks | `1008` |
| water foam and speed (`_water.tga`) | `651` |
| water mud (`_water_mud.tga`) | `63` |
| quick mud | `147` |
| per-block material layout | `21` |

The deep Mud layer is not an image at this scale at all. It has its own file, described
under [the Mud layer file](#the-mud-layer-file) below.

The full-size master is four tiles plus one pixel: `1008 x 4 + 1 = 4033`. At
`2016 m` across that is `0.5 m` per height sample.

## Bringing in a heightmap from another tool

If you build terrain elsewhere, from real survey data or a terrain generator, you
import it with **Copy Source Heightmap**. Right-click the Geometry node in the
Scene View to find it. <span class="prov prov-doc">documented</span> It reads
`Media\prebuild\<map>\_height_source.png`.

Three things about that file are not what the name suggests:

- Saber describes it as a one-channel 16-bit image. On disk the editor's own copy
  is a **DDS file holding 16-bit floats**, despite the `.png` extension.
  <span class="prov prov-unver">measured</span>
- The editor creates it at **tile size**, a quarter of the master's width: `1008`
  pixels for a `4033` master, `48` for a `193` master.
  <span class="prov prov-unver">measured</span> Write it at the same size the
  editor made it.
- Copy Source Heightmap **replaces the whole terrain**. The file must carry every
  part of the map, including the parts you did not change.
  <span class="prov prov-unver">measured</span>

!!! warning "A baked terrain file beats everything"
    A map folder copied from another map carries that map's baked `data.stg`,
    `data_editor.stg` and `data_nx.stg`. The editor loads the old baked terrain
    and never looks at your new heights; the symptom is the previous map's ground
    with an empty Scene View. Move the three `.stg` files aside, reopen the map,
    and answer **Yes** when it offers to create the terrain file.
    <span class="prov prov-unver">measured</span>

## How precisely a height can be stored

This is the fact that most changes how you build roads.

Height tiles store each height as a **16-bit float**, a fraction of Max height.
<span class="prov prov-unver">measured</span> A 16-bit float has only about
three significant figures, and its precision is **relative**: the higher a point
is above zero, the coarser the smallest step it can take. The step doubles each
time the elevation doubles.

The steps for a map with Max height `512`, calculated from the format and
matching what was measured on real tiles:
<span class="prov prov-unver">measured</span>

| elevation | smallest possible height step |
|---|---|
| 52 to 105 ft (16 to 32 m) | 0.6 in (`1.6 cm`) |
| 105 to 210 ft (32 to 64 m) | 1.2 in (`3.1 cm`) |
| 210 to 420 ft (64 to 128 m) | 2.5 in (`6.3 cm`) |
| 420 to 840 ft (128 to 256 m) | 4.9 in (`12.5 cm`) |
| 840 to 1,680 ft (256 to 512 m) | 9.8 in (`25 cm`) |

On an upland road at about 656 ft (200 m), the profile measured as a literal staircase:
median tread `1.5 m`, median riser `12.5 cm`, the exact step size. That is a
washboard. <span class="prov prov-unver">measured</span>

!!! note "Older figures"
    Earlier notes gave the step as a smooth `elevation / 2048`. That is the best
    case, not the rule. The real step jumps at each doubling of elevation and
    sits between `elevation / 2048` and `elevation / 1024`.

### What follows from that

**No filter can go below the step.** Smoothing, by hand or by script, lands at
one and a half to three times the step and no lower.
<span class="prov prov-unver">measured</span>

**Flattening a road makes the stepping more visible, not less.** The length of
each flat tread is the step divided by the grade. A gentler road has longer
flats and the same-height ledges between them. On rough ground the steps hide in
the noise; grade the road smooth and they are the only thing left. A grade above
roughly 4 degrees hides them. <span class="prov prov-unver">measured</span>

**Changing Max height does not help.** The step follows the real height of the
ground above zero. Rescaling cancels out.
<span class="prov prov-unver">measured</span>

**So route roads low.** Valley floors and creek bottoms have the finest
precision on the map. Below about 210 ft (64 m) the step is `3 cm` or less.

!!! tip "Measure grade over a sensible distance"
    A `0.2 m` step is a 40% grade over half a meter. Measure grade over about
    `15 m` of road, or you will chase slopes that no truck can feel.
    <span class="prov prov-unver">measured</span>

The built `levels\<map>\height_map.dds` is a 16-bit **integer** image at about
`0.39 cm` per step, 32 times finer. The engine can draw smooth ground; the source
format cannot feed it. <span class="prov prov-unver">measured</span>

## Writing heights back into the tiles

If a script edits heights in a master and then pushes them into the tiles, the
push must be a **merge**, never a straight copy.

The tiles hold hand sculpting done in the editor after the master was written.
On one map a rebuilt pond existed in one tile alone, and a road corridor ran
through it: almost every pixel near the pond was inside the area a road script
wanted to write, differing by up to `4.25 m`. A wholesale copy would have erased
it. <span class="prov prov-unver">measured</span>

A safe push:

- writes only pixels that the edit changed **and** that lie inside the area it
  meant to change
- protects water channels and their banks, plus a margin
- takes explicit no-go circles for ground you reshaped by hand
- caps how far it moves the ground. Keep it near 10 ft (`3 m`). Forcing a gradient onto a
  bad alignment once produced 100 ft (`30 m`) embankments, and ground that differs from
  its surroundings by that much has a cliff at every edge.
  <span class="prov prov-unver">measured</span>
- keeps a backup of the tiles it is about to change, and a record of the change itself, so
  the edit can be taken back exactly

**Ground shaped by hand is the level its maker wants.** A hand Flatten or a hand-cut pond
is a decision, not noise. Build on it; never "restore" over it from an older copy or a
design file. On one map an erosion pass that was meant to touch only the hand-edited
areas moved mountains elsewhere by as much as 180 ft (`55 m`).
<span class="prov prov-unver">measured</span> A tool that finds "the hand edits" by
comparing the tiles with a design file also has a trap: run it a second time and it treats
its own first write as hand edits.

**Undo by putting the saved cells back, not by rebuilding.** Rebuilding the old shape from
a formula never gives the same ground. Copy the backed-up cells back. An undo also has to
clear what was painted on the undone ground: on one map a ditch was taken back out but the
rock paint from its walls stayed on a dirt road. <span class="prov prov-unver">measured</span>

The toolkit's `push_heights.py` works this way for a road network: it writes
only inside the road corridor, protects water by default, and takes no-go
circles. It dry-runs by default and only writes with `--apply`. See [the
toolkit](../80-ai-tools/toolkit.html).

```
python push_heights.py level_<name> --protect-circle <x,z,radius>
python push_heights.py level_<name> --protect-circle <x,z,radius> --apply
```

!!! warning "Sometimes the tiles are the stale copy"
    The rule "the editor builds from the tiles" held for small edits to a built
    map. It did not hold everywhere. On one map, a whole column of four tiles
    disagreed with the master by `40 m` on average while the master was
    continuous across that boundary: the editor had rewritten the other tiles
    that morning and never touched those four. Pushing them back would have
    reverted the night's work. <span class="prov prov-unver">measured</span>

    Before treating either copy as the truth, compare the tiles against the
    built `height_map.dds`.

## Look at the whole result before you call it done

A scripted terrain change can pass every number you check and still be nonsense. On one
map a set of new streams passed "the bed never climbs" and "nothing is cut under a road",
and four gross faults were found in the editor within minutes: a stream that started on a
dirt road and cut a highway, two channels running sideways along a lakeshore, a stream
turned away from its old mouth with the old groove half filled, and a roadside ditch
rebuilt three times that looked worse each time. Every check had looked at one piece.
<span class="prov prov-unver">measured</span>

Before any terrain or water write:

1. **Read the roads first.** Load every road overlay
   (`prebuild\<map>\data\Overlay\*.xml`; widths come from `DefaultWidth` in
   `Media\classes\overlays\*.xml`) and keep clear of them: no stream head within 100 ft
   (`30 m`) of a road, no ground change under a road band, no paint or wetness on it.
2. **Run a drain check.** Fill every closed hollow to its spill level and measure how deep
   the fill is. A canyon that passed every other check turned out to be a dead-end box: a
   floor that ran level for 0.8 mi (`1.3 km`) and then met a wall, a closed pit 145 ft
   (`44 m`) deep that water could not leave. <span class="prov prov-unver">measured</span>
3. **Draw a fine-relief picture of the whole map.** Subtract a blurred copy of the ground
   from the ground (a blur of about 20 ft (`6 m`) works), clip the result to about 4 ft
   (`1.2 m`) either way, and look at all of it. Ruler-straight lines, patch edges, stripes
   and steps under 3 ft (`1 m`) high are invisible to height statistics and obvious in this
   picture. A straight line, a square corner or a perfect circle is never natural.
4. **Render ground-level views.** A top-down hillshade flatters a wall and exaggerates
   gentle relief. Two fake rock horns beside a map edge passed every number and were caught
   only in a view from the ground. After a fill or a ramp, look at it from behind and from
   both ends, not only from the front. <span class="prov prov-unver">measured</span>
5. **Render an overview of the whole changed area** with flow arrows on the water, and ask
   of each feature: would water or rock do this here?
6. **Then open the editor, Rebuild Terrain, and look yourself** before anyone else judges
   it. Shaded pictures exaggerate: channels 3 to 6 ft (`1` to `2 m`) deep that stood out in
   a hillshade were invisible in the editor from 330 ft (`100 m`) up.
   <span class="prov prov-unver">measured</span>

Three habits go with that list:

- **A fault you list as "still there" is a fault a player will find.** A straight trench
  that had been noted and left turned out to be the first thing seen in the editor. Fix it
  or do not write.
- **A second failure at the same spot means the feature does not belong there.** Stop and
  question it. Do not tune it a third time.
- **A water feature is finished when it has a visible channel, bed paint, and clean
  surroundings**, not when its heights are written. See [rivers, lakes and
  waterfalls](water.html).

The checks above are described as a method; no public tool in this guide runs them as one
gate.

## The Mud layer file

The editor's Geometry > **Mud** brush paints the deep mud a truck sinks into. It is stored
per tile in a file with no extension, `prebuild\<map>\data\<col>_<row>\mud`. The format
below was decoded in December 2026: 303 hand-painted blocks from one map were read and
written back byte for byte, the editor loaded files written this way and saved them again,
and the result was driven in the game. <span class="prov prov-unver">measured</span>

```
mud file      uint32 count, then `count` records of 264,685 bytes, sorted by (bx, bz)

record        int32 bx, int32 bz      block index. A block is 24 m; x = bx * 24 - half the map
              49 x 49 bytes           DEPTH, 0-255, one value per 0.5 m node, [z][x]
              uint32 262,272          size of the picture that follows
              DDS, 256 x 256, BGRA    the painted mud picture, [z][x]:
                                      bytes 128, 128, 155, then COVER, 0-251
```

- A block is the map's own 79 ft (`24 m`) block, and depth is stored at nodes 1.6 ft
  (`0.5 m`) apart. Node 48 of one block is node 0 of the next, so neighbors must carry the
  same values along their shared edge. On the reference map every neighboring pair did.
- **Depth** is how far the truck sinks. **Cover** is how strongly the mud is drawn. At the
  rim of a brush stroke on the reference map, depth followed cover as roughly
  `55 * (cover / 251) ^ 2.76`; under full cover, depth keeps rising with more strokes.
- A block belongs to the tile that holds its **center**. On a map whose block count is not
  a multiple of four, a block whose center falls exactly on a tile line goes to the higher
  tile. The editor loaded such blocks from the lower tile and saved them back into the
  higher one.
- A tile with no mud has no `mud` file.
- A companion file `mud_meta` holds a magic number and the map's block counts in x and z.

What is not known: how deep one depth unit is in the game. For scale, the hand-painted mud
on the reference map had a median depth value of `34`, a 90th percentile of `90` and a 99th
of `173`, and holes written at `165` to `185` drove well.

For what to put in this layer and where, see [mud and wetness](brushes.html#mud-and-wetness).
No public tool in this guide writes the file.

## Not yet known

- Why some tiles were left stale in the case above, and how to predict it.
- Whether a full-resolution `_height_source.png` (`4033` pixels instead of
  `1008`) imports correctly. One set of notes says it scales a quarter of the map
  over the whole; another says a full-size file loaded. This has not been
  settled by a clean test.
- Whether Max height above `512` is accepted.
- Whether neighboring tiles share an edge pixel. Two measurements disagree.
- How deep one unit of Mud depth is in the game.

## Before you build

Read Saber's own pages for the topic first. With the toolkit:

```
python wiki.py howto terrain
```
