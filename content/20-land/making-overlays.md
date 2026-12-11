---
title: Making your own overlays
part: The land
order: 235
summary: The files behind a road, fence or guardrail you draw like a road, how to write your own, and how to give it a picture in the editor's library.
---

Every road, track, fence line and guardrail line in the editor's overlay list is an
**overlay type**: a small class file that says how to draw it, plus its textures, and for
a fence, a mesh. The game's own types live inside its paks. Yours go in your own `Media`
folder, `Documents\My Games\Expeditions\Media`, and the editor lists them next to the
game's. [Roads are not carved terrain](roads.html) covers laying one; this page covers
making one.

There are two kinds:

| Kind | What it is | Example |
|---|---|---|
| **Painted** | A texture laid over the ground along your line, which can also reshape the ground under it | Roads, trails, tracks |
| **Geometric** | A short mesh repeated along your line and pressed onto the ground | Fences, guardrails, walls, pipes |

!!! note "How much of this is tested"
    Fourteen painted roads built this way have been laid and seen **in a running game**
    on a locally installed map. Geometric fence and guardrail lines built this way convert
    and draw in the editor. The library pictures were seen in the editor after the fix
    below. A map installed from mod.io has not been tested.
    <span class="prov prov-unver">measured</span>

## Names and where the files go

Pick a name of lowercase letters, digits and underscores that the game does not already
use, such as `my_gravel_road`. Every file carries it:

```
Media\classes\overlays\my_gravel_road.xml                the class
Media\textures\overlays\my_gravel_road__d_a.tga          color (painted)
Media\textures\overlays\my_gravel_road_relief__d_a.tga   relief and coverage (painted)
Media\prebuild\common\my_gravel_road__s.tga              ground shape, optional (painted)
Media\meshes\overlays\my_fence_line.fbx                  the mesh (geometric)
Media\meshes\overlays\my_fence_line.xml                  its materials (geometric)
Media\icons\overlays_my_gravel_road.dds                  the library picture
```

Save every class and mesh `.xml` with bare `LF` line endings. Restart the editor after
adding a type; it lists the name with `\Media` after it.

That `\Media` is part of the name on a map. The editor writes a laid road's type as
`Type="my_gravel_road\Media"` in its overlay file, and a script that lays roads must do the
same. A bare `my_gravel_road` showed in the Scene View as **BROKEN OVERLAY**, with `Prebuild
data for overlay type ... not found` in the log; the road vanished and trees grew across
it. <span class="prov prov-unver">measured</span>

## A painted road

### The class

This is a working two-lane highway's class, as shipped:
<span class="prov prov-unver">measured</span>

```xml
<OverlayBrand
	IsClampV="true"
	HeightMapBlendingContrast="0.9"
	BlendBorderMin="0.0"
	BlendBorderMax="0.4"
	IsAsphalt="true"
	IsExtrudable="false"
	GenerateDust="false"
	WheelTracks="0"
	Texture="overlays/my_highway__d_a.tga"
	TextureRelief="overlays/my_highway_relief__d_a.tga"
>
	<Prebuild
		DefaultWidth="16"
		FlattenPart="1"
		LandmarkColor="(110; 110; 110)"
		LandmarkPart="1"
		Layer="5"
		HeightmapOffset="my_highway__s.tga"
	/>
</OverlayBrand>
```

The paths in `Texture` and `TextureRelief` are relative to `Media\textures`; the one in
`HeightmapOffset` is a file in `Media\prebuild\common`. `DefaultWidth` is the width in
meters the road is drawn at: `16` is `52 ft`. The rest were copied from the game's own road
classes: `IsAsphalt`, `GenerateDust` and `IsExtrudable` (a road that can sink into mud) set
what the surface is like, `LandmarkColor` is its color on the navigation map, and `Layer`
decides which road draws on top where two cross. What each value does in detail has not
been measured. <span class="prov prov-unver">unverified</span>

**`DefaultWidth` is the road's real width, and tools must read it.** Anything that tests
whether a building, rock or tree is on a road has to take the width from this file, not a
guess; see [The road is a curve, and as wide as its class
says](roads.html#the-road-is-a-curve-and-as-wide-as-its-class-says).

**`IsClampV="true"` locks every laid road to `DefaultWidth`.** The editor then cannot
widen or narrow it at a point. <span class="prov prov-doc">documented</span> The game sets
it on one of its 35 overlay classes, the painted asphalt. Use it for a road with lane
lines, where a stretched texture would show. Leave it out for dirt, gravel and trails, so
each point's own **Width** works and a road's end can be narrowed.

These are all the settings the two programs read, found by searching both:
<span class="prov prov-unver">measured</span>

| Where | Settings |
|---|---|
| `<OverlayBrand>` (the game) | `Texture`, `TextureRelief`, `IsClampV`, `HeightMapBlendingContrast`, `BlendBorderMin`, `BlendBorderMax`, and the surface flags above |
| `<Prebuild>` (the editor) | `DefaultWidth`, `Texture`, `MaskPlants`, `MaskGrass`, `Layer`, `RemoveTint`, `FlattenPart`, `LandmarkColor`, `LandmarkPart`, `HeightmapOffset`, `SnowmapMask` |

None of them shapes the **end** of a road. A painted road fades over about `13 ft (4 m)`
at each end and stops at a hard point; see [Where a road ends](roads.html#where-a-road-ends).

To paint with **one of the game's own road textures**, point `Texture` at it, for example
`overlays/dirt_road_pbr__d_a.tga`, and ship only your relief and shape. The game supplies
the color.

### The textures

Measured on the game's own roads: <span class="prov prov-unver">measured</span>

- **Color** (`__d_a`) and **relief** (`_relief__d_a`): `2048 x 1024` TGA. The long side
  (columns) runs **along** the road and repeats; the short side (rows) runs **across** it,
  from one edge to the other.
- The **alpha of the relief** is the coverage: `255` draws the road, `0` shows the map's
  own ground. Fade it at the edges, or leave a grass strip down the middle of a two-track.
  It is a height, not a cutout: the road and the ground under it are blended by which is
  higher, so a rough terrain material painted under a road's edge pokes through and bends
  the edge line. For a soft, feathered edge the game's `arizone_dirt_road_01` uses
  `BlendBorderMax="0.9"`; the `0.4` of the asphalt class gives a ruled edge. How the
  feathered edge looks in a running game has not been checked.
- **Ground shape** (`__s`, optional): `256 x 128`, 24-bit TGA, rows across the road again.
  Gray `128` leaves the ground alone; each gray level up or down moves it in a straight
  line. It is applied on top of Flatten only when the overlay's **Apply Offset** is on.
  A crown is lighter in the middle; ruts are two darker bands.

### The ground shape scales with the map's height

One gray level is not a fixed distance. It follows the map's MaxHeight:
<span class="prov prov-unver">measured</span>

| Map's MaxHeight | One gray level moves the ground |
|---|---|
| `64` | `0.6 in (1.5 cm)` |
| `512` | `4.6 in (11.7 cm)` |

On a MaxHeight `64` map, gray `12` dug `5.4 ft (1.65 m)` and gray `192` raised
`3.1 ft (0.96 m)`. The scale was then measured again in the saved heights of a taller map,
in November 2026, and it had grown in step: one gray level is `0.6 in (1.5 cm)` times
MaxHeight over `64`.

So work out a rut or a crown **in gray levels for the map it will be laid on**. Two gray
levels gave `9 in (23 cm)` ruts on a MaxHeight `512` map, and those were confirmed in the
editor.

What goes wrong if you don't: a two-track whose `4 in (10 cm)` ruts were drawn as seven
gray levels for a MaxHeight `64` map became a pair of `2.7 ft (0.82 m)` trenches on a
MaxHeight `512` map.

Trails are not graded, so give them ruts and no crown. Rock does not rut; a rocky trail
needs no ground shape at all.

The editor converts the textures the first time it loads a map that needs them. It may
stop responding for a minute while it does; leave it. After you change a texture of a type
the editor has already converted, delete its converted copy so the editor converts the new
one.

## A geometric overlay

### The mesh

Model **one section**, such as one fence bay, running along Blender's **Y** axis and
**centered on its origin both ways**: a `9.8 ft (3 m)` section runs from `y = -1.5` to
`y = +1.5`, about `x = 0`. Every geometric overlay the game ships is centered along the line
like this. The editor repeats the section along your line and bends it to the ground.
<span class="prov prov-unver">measured</span> Saber's guidance asks for a section symmetrical
about X, one material, welded, in an object named `overlay`, with its collision in an object
named `cdt`. <span class="prov prov-doc">documented</span>

Four rules, each learned from a line that came out wrong:
<span class="prov prov-unver">measured</span>

- **Nothing may pass the section's two ends.** The game lays sections by their bounding
  box. A post that sits wholly past an end shows up twice at every join, and a rail that
  bows past an end leaves a gap at every join. Put half a post at each end, flat side on
  the join, and the two halves close into one.
- **Keep sections `9.8 ft (3 m)` or longer.** A `6.25 ft (1.9 m)` guardrail section
  dropped a whole section at a point of the line. At `9.8 ft (3 m)` with a post in the
  middle the gap was gone.
- **A line stops on its last whole section**, so the run can end up to one section short
  of your last point. No class setting changes that.
- **Cut the collision into rows.** A line whose collision was one box, on a section that
  started at its origin, was driven straight through in the game. Centered, and with the
  collision cut into rows about `20 in (0.5 m)` apart as the game's `asphalt_border` has
  it, the same line stopped a truck.

A shape that needs a whole round piece at both ends of every section, such as the crossed
legs of a buck-and-rail fence, cannot be a clean overlay: the pieces double at every join.
Draw it as a line and let [Fence Lines](../30-dressing/fence-lines.html) replace it with
models.

Export it as `Media\meshes\overlays\<name>.fbx` and write its material file beside it:

```xml
<CombineXMesh Type="Overlay">
	<Material Name="fence" AlbedoMap="overlays/my_fence_line__d.tga"
	          NormalMap="overlays/my_fence_line__n_d.tga"
	          ShadingMap="overlays/my_fence_line__sh_d.tga" />
</CombineXMesh>
```

**`Name` must be the material's own name inside the FBX.** A name that matches nothing drew
the whole fence plain white. For wire or mesh with see-through parts, use a `__d_a` texture
and add `AlphaKill="true" TwoSided="true"`. <span class="prov prov-unver">measured</span>

### The class

```xml
<OverlayBrand NoVeryFar="true" WithTailOffset="false">
	<Prebuild OverlayType="GeometricConform" />
</OverlayBrand>
```

`GeometricConform` makes it a mesh pressed onto the ground. Leave out
`WithTailOffset="false"` and both ends of every run sink into the ground, so the top rail
slopes down and two runs cannot be joined. The game's own `racetrack_fence_us07` sets it
the same way. <span class="prov prov-unver">measured</span>

A geometric overlay stops a truck but **never breaks**: it is one mesh with no parts.
[Breakable fences and guardrails from a line](../30-dressing/fence-lines.html) explains why
and how to swap a line for sections that do.

## A picture in the editor's library

Without a picture, the editor draws its own: a painted road shows its texture, and a
geometric overlay shows an empty gray square. You can give it a picture, but the editor
needs a fix first.

### Why your picture never shows

The library looks for `Media\icons\<kind>_<name>.dds`. For a custom piece the name it uses
ends in `\Media`, so it asks for `icons/overlays_my_road\Media.dds`. The editor's file
system only splits paths on `/`, so that file is never found, wherever you put it. This
was traced in the running editor: the same check finds `icons/overlays_my_road.dds` and
`icons/overlays_my_road/Media.dds`, but never the path with `\`.
<span class="prov prov-unver">measured</span>

**Editor Pictures Fix** changes 41 bytes of `ExpeditionsEditor.exe` so a path ending in
`\Media.dds` is looked up as `.dds`, which loads your picture. The game's own pieces are
untouched. It keeps a backup beside the exe and can put it back. A game update replaces the
editor, so run it again after one. Run it with the editor closed:

```
python editor_pictures_fix.py            apply (asks first)
python editor_pictures_fix.py --check    only say whether it is applied
python editor_pictures_fix.py --undo     put the backup back
```

It is in [overlay-tools](https://github.com/Pr1m4lc0d3/expeditions-tools/tree/main/overlay-tools),
and every road, fence, guardrail and model package on the [Downloads](../00-start/downloads.html)
page installs it as an app. A placed model's picture works the same way, under the name
`models_<name>.dds`.

### The picture file

`128 x 128`, uncompressed 32-bit `A8R8G8B8` DDS, with a see-through background, the same
as the game's own pictures. **The library ignores the alpha and shows the color under it.**
The game's pictures are light gray `(200, 200, 200)` where they are see-through; a picture
with black there shows as a black square. <span class="prov prov-unver">measured</span>

`make_icon.py` (same folder) writes one from any image, over the right gray:

```
python make_icon.py overlays my_gravel_road my_gravel_road__d_a.tga --square
python make_icon.py overlays my_fence_line my_fence_render.png
```

For a road, `--square` takes the middle of its own color texture, as the game's roads do.
For a fence, render one section at three-quarter view on a transparent background.

The editor reads library pictures **the first time a list is opened** in a session. To see a
new picture, restart the editor.

## After every Pack terrain

A packed map draws a custom road as bare, leveled ground with no surface, for the same
reason a custom model drops a packed map to the main menu: the game registers it under one
name and looks it up under another. Run the after-pack fix after **every** pack, as
described in [Making your own models](../30-dressing/making-models.html#after-every-pack-terrain).

## Not yet known

- What each class value (`Layer`, `IsExtrudable`, `HeightMapBlendingContrast`,
  `BlendBorderMin` and `Max`) does in detail.
- How a feathered road edge (`BlendBorderMax="0.9"`) looks in a running game.
- Why a long guardrail line once lost large stretches after a Rebuild Terrain and then drew
  whole again. The cause was never found.
- Whether custom overlays on a map installed from mod.io draw on other players' machines.
