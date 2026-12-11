---
title: The brushes
part: The land
order: 220
summary: Size, falloff and strength, and why a soft brush where a hard one belongs turns a road into a row of domes.
---

A brush is how you change the ground by hand in the editor. You pick one in the
Scene View, set three numbers, and paint. Almost every brush in the editor works
the same way, so learning one teaches you most of them.

## How painting works

Select a brush by selecting its node in the Scene View. The Geometry node and its
sub-nodes are the terrain brushes. <span class="prov prov-doc">documented</span>

- **Hold the right mouse button** and move to paint.
- **Click the left mouse button** to apply what you painted.
- **Undo Current Changes** in the brush dialog throws away everything since your
  last right-click.
- Then **rebuild** to see the result: right-click the scene and choose Rebuild
  Terrain, or Rebuild visible / Selection for part of it. The toolbar's
  **Enable autorebuild terrain** rebuilds each time you switch brushes.

<span class="prov prov-doc">documented</span>

## The three controls

Every brush has the same three controls. <span class="prov prov-doc">documented</span>

| control | what it does |
|---|---|
| **Size** | the brush's size, in meters |
| **Value** | how hard each pass pushes, and in which direction. Negative values are allowed: on the height brush, positive raises and negative digs |
| **Falloff** | how soft the brush's edge is. `0` is a completely hard edge. `1` starts fading straight from the center |

Two more appear on many brushes:

- **Autofade** weakens the stroke depending on the direction you draw. Saber
  suggests it for ruts and mud.
- **Randomize** varies the strength randomly within a range, for rough,
  chaotic ground.

!!! warning "Some brushes do nothing at their default value"
    On brushes whose Value runs from `0` to `1`, a value above `0.50` paints and
    a value below `0.50` removes. The default is usually `0.50`, which does
    nothing until you move it. <span class="prov prov-doc">documented</span>

### Falloff is the control that matters most

**Falloff 0 is a hard brush.** It changes the whole circle by the same amount,
so it leaves a flat top with steep sides. That is what you want for a bench, a
wall, a step or a road bed.

**Falloff 1 is a soft brush.** The effect fades from the center outwards, so each
dab leaves a rounded dome. That makes bumps and mounds.

!!! danger "A soft brush on a road makes a row of domes"
    Dragging a soft brush along a road leaves one rounded dab after another, and
    the road comes out as a line of humps rather than a bench. If you are
    building something with a flat top, use a hard brush.

    On the same stretch of road, a hard brush removed 42% of the roughness and a
    soft one 32%. <span class="prov prov-unver">measured</span>

**Size** has its own trap: too big, and it erases the shape of the land along
with the defect you were aiming at. **Value times the number of passes** is how
thorough the job is. More gentle passes give you more control than one strong
one.

## The main Geometry brush

Select the Geometry node itself and the brush has three modes.
<span class="prov prov-doc">documented</span>

| mode | what it does |
|---|---|
| **Height** | raises the ground, or lowers it with a negative Value |
| **Flatten** | levels the area to the height **under the center of the brush** when you click |
| **Smooth** | evens out height differences. Saber recommends Falloff close to `0` |

### What Smooth actually does

Smooth sounds like a blur. It is not. One hand stroke of the Smooth brush along
`203 m` of road was saved and compared with a copy taken seconds before:
<span class="prov prov-unver">measured</span>

- **It only cut.** `9,174` pixels were lowered and **none** were raised. That
  is not a one-sided filter. On a road that slopes across, the
  average height inside a round brush sits below the crown, so the brush pulls
  the road down into the hill. On a sidehill, that benches the road, which is
  what a real road is.
- **It removes a narrow band of bumps.** The strongest effect was on bumps
  `2.4` to `2.9 m` long. Anything longer than about `5 m` came through intact.
  So it takes the washboard off a road and leaves the road's shape alone.
- **The brush was small**, a radius of about `1` to `1.5 m`.
- Roughness fell from `27.3 cm` to `17.6 cm`, and the worst step from `62.5 cm`
  to `37.5 cm`.

!!! note "Smooth cannot fix a hump"
    Because Smooth leaves anything longer than about `5 m` alone, it will not
    touch a hump that is tens of meters long. That needs a deliberate cut. See
    [roads](roads.html).

Smooth also cannot take the ground below the smallest step the height format can
store. See [how terrain works](terrain.html).

## Sculpting is iterative

Real terrain work is a sequence: raise a shoulder, flatten its top, smooth where
it meets the hill, then lower part of it because the first pass overshot.

**Measure between strokes.** In one recorded sequence, the third stroke made the
road rougher (`5.7` to `6.3 cm`), and only measuring caught it.
<span class="prov prov-unver">measured</span>

## When a script is genuinely the only option

Use the editor's brushes. Do not rewrite them in a script. Script only what the
hand tools structurally cannot do.

The clearest case: **Flatten levels to one horizontal height.** A road down a
hillside needs a bench that *descends* at a steady grade, and there is no hand
brush for that. You can only approximate it with many short flat steps.

Other cases where a script earns its place:

- switchbacks laid at a constant gradient
- anything whose target height changes continuously along a path
- the same operation over a whole road network

The toolkit's `sculpt_roads.py` runs the three-stroke sequence measured from hand
work over a whole network: flatten to a target that descends along the road,
then a small hard cut-only smooth, then a wider soft smooth to blend the
shoulder into the hill. On one road it took roughness from `26.0` to `9.5 cm`
with about `1.7 m` of cut, measured in the map files. Nobody has yet driven the
result in game. <span class="prov prov-unver">not checked in game</span> It
protects water, takes no-go circles for hand-sculpted ground, and limits how far
it moves the ground (`--max-move`, default `3 m`).

```
python sculpt_roads.py level_<name>
python sculpt_roads.py level_<name> --protect-circle <x,z,radius> --apply
```

Like every toolkit script it dry-runs unless you pass `--apply`. Close the map in
the editor before writing, because the editor reads the terrain tiles when the
map opens. See [the toolkit](../80-ai-tools/toolkit.html).

!!! tip "Turn a hand stroke into a tool"
    The most reliable way to script a brush is to copy one. Snapshot the tiles,
    make one stroke by hand, save, and compare the two. That gives you the
    footprint, the strength and whether it cut or filled. Build the tool from
    that, and keep the hand stroke as its test: the tool must reproduce it.

## The other Geometry brushes

The sub-nodes under Geometry work the same way and paint other layers.
<span class="prov prov-doc">documented</span> A few are easy to confuse:

- **Water** does not create water. It paints foam, speed and flow on water you
  have already added. See [rivers and lakes](water.html).
- **WaterMud** only changes the color of a river, blending its clean and muddy
  colors. It does not make ground muddy.
- **Mud** and **Wetness** are separate brushes. Saber says the wetter a surface,
  the more a vehicle gets stuck, even where no mud is painted. They get their own
  section below.

## Habits from hand work

These come from the tutorial videos of remoh667, who builds SnowRunner and Expeditions
maps in this editor. They are his stated practice. None has been measured for this guide.

- **Click for height; do not hold.** A single click of the Height brush applies its full
  lift. Holding and dragging adds little after the first moment, so hills are built with
  repeated clicks. Hold-and-drag is useful for a small change over a wide area.
- **Flatten is the fastest earth-mover.** Pick up a height, drag it across, then pick the
  target height again and rough it back in. The stepped edges Flatten leaves are useful:
  a Smooth pass over them gives natural variation in the ground.
- **Let moved ground settle before smoothing it.** Release the stroke and let the editor
  draw the result first.
- **Erosion is rounded.** Leave no sharp, abrupt transitions. Go back with a small
  negative Height brush and cut ditches where water would have washed down.
- **The editor makes everything look smaller.** A drop beside a road and a hill both feel
  much bigger in the game than they look from editor height. Go back and forth between
  the editor and the game to judge scale.
- **Paint brushes have a midpoint.** His figures are on the editor's `0` to `100` scale,
  where above `50` adds and below `50` removes. That is the same midpoint as the `0.50`
  described above, and his Falloff figures are on the same `0` to `100` scale.

## Mud and wetness

The editor has two kinds of mud, and they do different jobs.
<span class="prov prov-unver">measured</span>

| layer | what it is | where it belongs |
|---|---|---|
| **Quick Mud** | surface mud: ruts, loose soil, tire tracks | slopes and climbs, with wetness |
| **Mud** | the depth a truck sinks into | mud holes, pits and swamp bottoms |

A wet climb wants Quick Mud and wetness and no deep Mud. A pit or a hole needs thick deep
Mud. That split was driven in the game in
December 2026 on a test map whose holes carried Mud depth values of `165` to `185`, and it
drove well. The Mud layer's file is described in [how terrain
works](terrain.html#the-mud-layer-file).

!!! warning "A mud hole is a puddle, not a box"
    Deep mud laid in from a plan of rectangles comes out as rectangles. Round the corners
    of every deep patch, let its outline wander, and let the depth shelve down from the rim
    with no step at the edge.

The Mud brush itself has modes. As remoh667 describes them:

- **Automatic** paints visible mud at the surface and depth with it. It is how he draws
  tire tracks along a mud road, at about Size `1.1` and Value `60`, wiggling off the line
  because not everyone drives straight.
- **Extrude** paints **hidden** mud: the ground looks normal and the wheels sink. He paints
  it at about Value `70` with a brush Size of `3` to `8`. A Value below `50` takes depth
  back out.
- **Quick Mud** spreads random tracks over a wide area. He prefers painting by hand for
  control.

His rules for depth, which match what the white depth bars on the editor's mud markers
show (one bar is easy, two bars is about half a wheel and stops most trucks, three bars is
hood-deep and stops everything):

- **Never one depth everywhere.** Uniform mud is boring to drive. Put a two- or three-bar
  spot beside a one-bar spot, so one tire finds grip while the others spin. Paint a base
  with a larger brush, then vary it with a very small one.
- **Mud goes where mud would be, not only on the trail.** Mud on the trail alone leaves the
  ground beside it suspiciously clean, and players drive there in place of the trail. Water
  spots are muddier than the dry humps between them.
- **Leave the exits firmer** so a truck can climb out, and plan at least one recovery where
  the middle can stop a truck dead.
- **Budget the time.** He gives about an hour and a half of small-brush work to the mud
  depth of one swamp.

**Wetness is what makes mud behave like mud.** It gives the wet look and it makes the mud
thicker; without it, he says, mud does not act like mud. His order inside a swamp is mud
depth first, then wetness. Keep the Value at the edges no higher than about `56` to `58`,
with a wide brush, Falloff of `75` or more and single clicks, then turn it up for the
middle. A hard edge to the wet area is, in his words, the most common failure, though
grass and plants hide some of it once they spawn.

**WaterMud at `100` over a swamp** makes the water opaque in the game, so the player
cannot see how deep it is. Under all standing water, paint a mud or gravel material, never
grass. Do mud before plants: a rebuild after mud respawns the plants anyway.

Where mud and wetness fall among the other jobs is on [the order to build a map
in](../00-start/building-order.html).

Saber's pages cover each one. With the toolkit:

```
python wiki.py howto terrain
```
