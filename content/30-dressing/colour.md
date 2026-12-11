---
title: Color and textures
part: Dressing the map
order: 330
summary: Terrain texture layers, wetness, tint maps, where each is stored, and getting the ground of a real place right.
---

The color of a map comes from four separate systems, and it helps to know which one
you are looking at before trying to change it:

| What you see | Where it comes from | Painted with |
|---|---|---|
| the ground's texture: sand, gravel, grass, rock | **PBR materials** and their layers | the PbrMaterials brush |
| dark, shiny, wet-looking ground | **wetness** | the Wetness mode of the Geometry tool |
| a color cast over that texture | **tint** | the Colorization brush |
| roads and tracks | **overlays**, which carry their own texture | the Overlay tool |

Water color is a fifth, set per river. See
[Rivers, lakes and waterfalls](../20-land/water.html).

!!! note "How much of this is tested"
    Materials, layers, the Colorization brush and the overlay limit are from Saber's
    guides. The painting habits credited to remoh667 are from his video lessons and
    were not measured here. The file layouts were read from real maps: the wetness
    file was proven by painting one stroke in the editor and comparing the files
    before and after, and ground paint and wetness written by script were seen in
    the editor after a rebuild. The tint files, the second-material layout and
    custom ground textures were read from files only, and each says so where it
    appears. None of the file-level findings was checked by driving on the result
    in a running game.

## When to paint

Paint comes after the ground has stopped moving and before the water goes in. The
order that works:

1. terrain, erosion, and the carved beds of streams and lakes
2. roads, because an overlay with Flatten reshapes the ground under it
3. **PBR materials**, including the beds and banks of every water body
4. **wetness**
5. water objects, then mud
6. models, then plants

Paint laid before the roads gets buried or stranded when the road flattens the
ground. Water laid before its bed is painted leaves grass showing under the surface,
and a stream is not finished until its bed is painted along its whole length.

## Terrain texture layers

Ground textures are painted with **PBR materials**. <span class="prov prov-doc">documented</span>

Right-click the terrain (or the **PbrMaterials** section of the Scene View) and choose
**Add PbrMaterial**. Each material has **4 layers**, and a map can have at most
**4 materials**. Each layer is a texture: sand, gravel, rock, grass and so on.

### Two levels of painting

This is the part that is easy to miss. <span class="prov prov-doc">documented</span>

1. **Opacity mode** paints which **material** a terrain block uses. It works per
   79 ft (24 m) block, and each block can use **one** material only.
2. Then the **layer** modes paint that material's layers within the blocks.

With more than one material, do the Opacity painting first. Because a block holds
one material, the boundary between two materials falls on a block edge and can show
as a hard line. Saber's fix: use the **same textures** as layers on both sides of a
boundary, so the blocks blend across it. The map maker remoh667 does the same thing
as a habit: the first two layers are identical in every material on the map, and
only the later layers differ.

As with the other brushes, holding the right mouse button paints; a Value above
`0.50` adds the layer and below `0.50` erases it.

**The brush window's dropdown is where you choose between the two levels:** the
material's layers (`L1` to `L4`) for layer painting, and `Opacity` at the bottom for
the material itself. Here a snow layer is being painted over the ground layer.

![The editor's Brush window with its layer dropdown open, listing L1 to L4 and Opacity, over a painted snow patch](../assets/dressing/brush-layer-dropdown-painting-snow.jpg)

### Settings

Saber recommends nearly the same settings on every material of a level, so that
painting is predictable and boundaries do not jump. <span class="prov prov-doc">documented</span>

| Setting | What it does | Saber's suggestion |
|---|---|---|
| `AlbedoWetnessMult` | how much wetness darkens the ground | `2` summer and autumn, `1` winter |
| `RoughnessWetnessMult` | how much wetness changes its roughness | `0.5` summer and autumn, `1` winter |
| Tiling scale (per layer) | how often the texture repeats | grass, earth, sand `5`; gravel `3`; snow `2.2`; rock `1` |
| HM blending contrast (per layer) | how sharp the border is where layers blend | soft surfaces `0.7` to `0.8`; hard `0.8` to `0.9` |

The tiling scale is the one people leave alone and should not. A new layer starts at
`1`, which looks blurry and low-resolution from the driver's seat. remoh667 sets
grass and dirt to `5` and gravel to about `3.5`, which he says gives stones of a
natural size.

On snowy maps the third layer should always be `snow_layer`, and materials ending
`_snowy` are made for winter.

### What a ground layer carries besides color

Each layer texture is backed by a class under `classes\terrain_layers\`, and that
class does more than look like gravel. The shipped `arizona_gravel` names the grass
brush that grows on it, its driving sound, its impact and skid sounds, and whether it
takes wheel tracks; `arizona_sand` adds drag and dust. So choosing a layer also
chooses how the ground sounds and behaves.

It also chooses what grows. Many plants will not spawn on a mud texture and almost
nothing spawns on a rock texture, so pick layers with the plant result in mind, and
click **Rebuild terrain** after a texture change so the grass respawns to match.

### Plan the four layers before you paint

Four layers is not many, and each one has a job that is hard to change later. A set
that covered a mountain valley map was: a grass base, a pebble layer for stream and
lake beds, a rock layer, and a dirt layer. Decide the set first, then use all of it
across the whole terrain. A map painted with the base layer and one other reads as
unfinished however good the terrain is.

Where each goes, from a pass on a mountain map that turned a barren-looking map
around:

- **rock** only on ground steeper than about 30 to 40 degrees
- **bed pebbles** in the water and within about 39 ft (12 m) of it
- **grass** on gentle, dry ground
- **dirt** on ground too steep to hold grass but not rock, in gullies and dried
  hollows, and wherever people drive or work

Before that pass, the rock layer covered 51% of the map at full strength. Rock paint
grows nothing, so the paint alone left half the map bare before a single plant brush
was considered.

Two rules about which texture to choose:

- **Under water is always mud or gravel, never grass.** Grass does not grow under
  water, and it shows through the surface.
- **Driveway gravel is not river rock.** The game's `gravel_road_rus` layer is small
  crushed stone and reads as a driveway or a lot. `washington_river_pebbles` is
  rounded creek-bed stone; laid on a driveway it looks like a dry stream running up
  to the house. Keep bed pebbles for beds. There is a second reason on
  [Built places](built-places.html#stay-out-of-the-water): bed paint is often the
  only record of where a creek is.

How homes, shops and farm yards should be painted is on
[Built places](built-places.html#ground-that-looks-used).

### Painting a natural edge

From remoh667's lessons:

- **Falloff rarely under about 50.** Below about 30 the edge comes out hard and
  angular. Even the edge of asphalt needs some feather.
- **A high falloff acts as a smaller brush.** Use it for fine work such as the grass
  strip down the middle of a two-track.
- **Click, don't drag,** when feathering grass or wetness onto an edge or an island.
  Single clicks give a more natural, uneven boundary.
- **Paint dirt under paths, decks and the bottoms of stairs,** so grass does not
  poke up through the model.
- **Paint dirt down steep slopes and into drainage lines,** running downhill, so it
  reads as erosion; keep trees on the grass side of it.

### Where the paint is stored

Read from the files of real maps. Layer paint is one image per terrain tile:

```
Media\prebuild\<level>\data\<col>_<row>\mtrl_base_blends.tga
```

One pixel covers about 20 in (0.5 m) of ground. The material's first layer is the
base: it shows wherever nothing else is painted and has no channel of its own. On the
maps read, the red channel held the second layer and the blue channel the fourth,
which puts the third in green. A value of 0 is none of that layer and 255 is full
strength.

Three things to know before reading or writing these files by script:

- **Read each file's own size.** Tiles on the map border can be a different size
  from the rest; on one map their images had 1,009 rows.
- **Close the editor first,** and click **Rebuild terrain** after opening the map
  again. Paint written this way showed in the editor after a rebuild.
- **An undo must restore paint as well as heights.** A terrain change that is taken
  back while its paint stays leaves a painted stripe across unchanged ground.

Which material a block uses is a second image, `mtrl_layout.tga`. In Saber's own
reference scenes (plain files inside the game's `editor.pak`), every material of a
map shares the single `mtrl_base_blends.tga`, and a `mtrl_layout.tga` pixel of
(255, 0, 0, 0) marks material 0 and (0, 255, 0, 255) marks material 1, with the
second material declared as `<PbrMaterial MaskIndex="1">` in the level's XML. A
second material was written to a map this way, by file, in December 2026. Whether
the editor accepts it has **not been confirmed**; adding the material in the editor
is the proven route.

### Your own ground textures

Saber documents custom materials in the PDF *Custom Level Entities: Models, Overlays
and PbrMaterials*. Once installed correctly and the editor restarted, a custom texture
appears in the layer's file picker with a `\Media` suffix.
<span class="prov prov-doc">documented</span>

Read from the shipped files, a custom layer needs a diffuse and a relief texture in
`Media\textures\tiles\` (`<name>__d_a.tga` and `<name>_relief__d_a.tga`), a class at
`Media\classes\terrain_layers\<name>.xml`, and a layer entry in the map's
`PbrMaterial`. This has not been built and tested as a finished workflow.
<span class="prov prov-unver">unverified</span>

## Wetness

Wetness is painted with the **Wetness** mode of the Geometry tool. It darkens the
ground and makes it shine, by the amounts set in `AlbedoWetnessMult` and
`RoughnessWetnessMult` above, and it works on any material.

It is not only a look. From remoh667's lessons: wetness makes mud thicker, and mud
without wetness does not behave like mud. His rules:

- **Mud depth first, then wetness.**
- **Feather the edge.** Keep the Value at about 56 to 58 at the edge of a wet area,
  with a wide brush, a falloff of 75 or more, and single clicks instead of drags.
  Then turn it up for the middle. He calls a hard wet edge the most common
  map-maker's mistake.
- **Test it in the game.** Too little wetness shows quickly when you drive it.

Wet ground belongs where water is or was: lake bottoms, the shore band just above
the waterline, stream beds and their banks, mud holes and soft spots. One scripted
pass that was seen working in the editor painted lake bottoms at full
strength, shores fading out about 4 ft (1.2 m) above the water, and stream beds
with their banks about 5 ft (1.5 m) out.

### Where wetness is stored

Wetness is the **alpha channel of `_base_tints.tga`** in each tile's `data` folder:
0 to 255 for a brush Value of 0 to 1, one pixel per 20 in (0.5 m) of ground.

This was proven by painting a single Wetness stroke in the editor, saving, and
comparing every file in the tile before and after: 12,388 pixels of that alpha
channel changed and nothing else did. A file named `_merge_mud_wetness.tga` sits in
the same folder and looks like the obvious place; it was all zeros on that map and
the stroke did not touch it.

The same file's red, green and blue channels hold the tint color (below). So:

!!! warning "Wetness and tint share one file"
    A script that writes wetness must leave RGB alone, and a script that writes tint
    must leave alpha alone. Rewriting the whole image for one erases the other.
    When adding wetness by script, keep the larger of the old and new value at each
    pixel, so strokes painted by hand survive.

## Tint

The **Colorization** brush (under Geometry) paints a color cast onto the terrain.
Pick the color with **Set**; the slider sets the strength. Right of center paints,
left of center erases, dead center does nothing. <span class="prov prov-doc">documented</span>

On disk, tint lives in each terrain tile as two images that work together:

| File | Holds |
|---|---|
| `_tint.tga` | the **strength** of the tint. R and G carry the same value; B is unused |
| `_base_tints.tga` | the **color** applied at that strength, as RGB. Its alpha channel is wetness |

On one map read for this page, on which no Colorization stroke had been painted,
`_base_tints.tga` was a neutral 127 in all three color channels and `_tint.tga`
held 76.

That the Colorization brush writes these two files is
<span class="prov prov-unver">unverified</span>, though it is the only tint brush.
The test that settled wetness, one stroke and a file comparison, has not been done
for Colorization, so the meaning of the strength values is not calibrated.

### Color and lightness are separate

A tint is a color, and color has two parts: how light it is, and how much hue it
carries (its **chroma**). Brightness alone only makes the same color lighter or
darker.

That matters when you derive a tint from imagery. On one map, a pasture tint made by
subtracting the image's **average** came out a neutral gray, (153, 155, 146), because
removing the average removed the hue along with the lightness. Subtracting each
pixel's own lightness instead, keeping the direction of its color, and re-centering
on 128 gave (121, 170, 92), which reads as grass.

So when a tint looks washed out or gray, check that the hue survived, not just the
brightness.

## If the whole ground turns black

Seen once, after a Rebuild and Save on a large map: the entire terrain rendered
black in the editor.

What was measured: the three images the editor composes for the level,
`tint_map__cmp.dds`, `blend_map__cmp.dds` and `map.dds` in `Media\levels\<level>\`,
were zero in every channel of every pixel. The per-tile source images were intact,
with consistent headers and none cut short, and the wetness painted just before
still worked. So the paint was not lost; the editor's composing step produced empty
textures.

The cause was **not found**. If it happens to you, check those three files first,
keep a copy of the editor's Output panel from the rebuild, and do not repaint: the
source tiles are the real data.

## Road overlays carry their own color

A road is an **Overlay** object laid along a curve, not a change to the terrain's
layers. Its look comes from its own texture, so repainting the ground under a road
does not change the road. <span class="prov prov-doc">documented</span>

**Seen on a real map:** the ground here went black during a color pass, and every road
overlay kept its own gray or dirt color.

![Terrain rendered black in the editor while the asphalt and dirt road overlays keep their colors](../assets/dressing/road-overlays-keep-colour-on-black-ground.jpg)

Saber notes that Expeditions uses ordinary road overlays much less than SnowRunner,
and has its own: `animal_tracks`, `cracked_mud` and `log_road`.

!!! warning "Only one road texture shows per terrain block"
    The engine renders only **one textural overlay per terrain block**. Put two road
    types in one block and part of one becomes invisible.
    <span class="prov prov-doc">documented</span> A textural overlay and a 3D one,
    such as a road and wires, can share a block.

    To join two road types, keep each type's main stretch in its own blocks, and at
    the junction paint the ground with a PBR material that uses a similar texture as
    one of its layers. Or hide the junction under snow or mud.

remoh667 joins roads the same way: fill the junction with painted dirt, then feather
grass back in over its edges, and make sure no distribution plants were painted
across it.

Click the terrain to see a block's border as a red cube. How to lay roads is covered
on [Roads are not carved terrain](../20-land/roads.html).

## What is not known yet

- whether the Colorization brush writes `_tint.tga` and `_base_tints.tga`, and what
  the strength values mean
- whether a second material added by editing `mtrl_layout.tga` and the level XML is
  accepted by the editor
- custom ground textures as a finished workflow
- why the composed ground textures came out empty in the black-ground case
- how the script-written paint and wetness described here look and drive in a
  running game; they were checked in the editor or in the files

Two points are left out because nothing was measured for them: a general rule that
two neighboring surfaces should differ in chroma and not only in brightness, beyond
the tint example above; and how far satellite imagery from different providers
disagrees on hue when matching a real place.
