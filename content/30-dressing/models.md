---
title: Models, rocks and cliffs
part: Dressing the map
order: 310
summary: Placing objects, knowing their real size and facing, setting them on the ground, and telling a deliberately buried rock apart from a mistake.
---

A model is any single object you place on the map: a rock, a cabin, a fence, a
wreck. This page covers placing them by hand, the physics types that decide how they
behave when a truck hits them, how to find a model's real size and which way it
faces, how to set it on the ground, rock and cliff work, and bringing in models of
your own.

For scattering thousands of plants or stones at once, use a distribution instead.
See [Vegetation and distributions](vegetation.html). For homes, farms, shops and
towns, read this page first and then
[Built places - homes, farms, shops and towns](built-places.html).

!!! note "How much of this is tested"
    Placing, physics types and the Freeze Physics option are from Saber's guides.
    The rock and cliff rules, the subgroup traps and the custom model recipe come
    from work on real maps and are measured. The mesh-header size, the facing rule
    and the texture check were read from the game's files and checked against
    hand-placed models on real maps. A custom model has been loaded **in a
    running game** on a map installed locally, after the brand fix described in
    [Custom models in a map](#custom-models-in-a-map-the-step-after-every-pack).
    Maps installed from mod.io have not been tested.

## Placing a model

Right-click the terrain (or the **Models** section of the Scene View) and choose
**Add Model**. The Select Asset window opens; search by name and double-click to
place. <span class="prov prov-doc">documented</span>

!!! warning "Skip anything with a red warning sign"
    In Expeditions the Select Asset window marks many models with a red warning
    sign. Saber says these are broken and will be removed. Do not use them.
    <span class="prov prov-doc">documented</span>

Move and rotate with the arrows and circles drawn around the model. To scale, drag
the yellow rhomb at the center of its axes. The same values can be typed into
**Position**, **Rotation** and **Scale** at the bottom of the Scene View panel.

**Local transform** mode lines the gizmo up with the model's own axes; turn it off
and the axes follow the map's grid. <span class="prov prov-doc">documented</span>

### When selection or snapping seems broken

Three things in the editor look like bugs and are not:

- **The orientation settings and the Snapping panel only appear once something is
  selected.** If neither shows, nothing is selected. "No settings" and "snap is
  broken" are one problem, not two.
- **Freeze Model is on.** The toolbar has Freeze Plants and Freeze Model buttons,
  next to the Hide buttons, that Saber's toolbar page does not list. A frozen model
  still renders but cannot be picked: clicking it selects the terrain block behind
  it, and no gizmo appears. The setting is saved, so it survives a restart and reads
  like corruption. It is also on the scene right-click menu as **Freeze Models**.
- **Change rotation basis** only moves the gizmo's pivot. With it on, river and
  overlay nodes can all appear stacked in one spot. Keep it off for node work.

These come from reading the editor itself, not from Saber's guides.

### Where placed models are stored

Placed models are saved as plain XML in two places:

| Where | Holds |
|---|---|
| `Media\prebuild\<level>\subgroups\Model_<group>.xml` | one file per named group |
| `Media\prebuild\<level>\data\<col>_<row>\Model.xml` | the editor's main group: every model that is in no named group, one file per terrain tile |

A check or a script that reads only `subgroups\` misses every ungrouped model. Read
both. The editor writes each model's position on one line,
`<Position Org="(x; y; z)" Dir="(...)" />`, and leaves out `Up` and `Scale` when they
are the defaults.

Three limits matter if you ever touch those files:

- **They must use LF line endings.** A subgroup file with Windows (CRLF) line
  endings is ignored without any warning. Over eleven thousand models once vanished
  from a map this way. Every file the editor writes itself is LF.
- **Keep a subgroup under about 3,000 models.** The largest one proven to load here
  held 3,852. That is a measured working limit, not a documented one.
- **A group the map maker has saved in the editor is theirs.** If a script wrote a
  group and the map has since been opened, edited and saved, do not run the script
  over it again: it throws away every hand correction. Put changes in a new group.

!!! danger "Never put a backup inside a folder the editor scans"
    The editor loads **every** file in `subgroups\`. Backup copies left there were
    loaded as seventeen empty groups. The symptom was models with no settings that
    would not highlight, and snapping that seemed broken, so it presented as a
    selection bug, not as a stray file. Keep backups outside the map's folders.

## The three physics types

Every model is labeled with its collision type in the Select Asset window and in
its properties. <span class="prov prov-doc">documented</span>

| Label | Type | Behavior |
|---|---|---|
| `STATIC` | static | never moves, never breaks. Trucks collide with it |
| `DYN` | dynamic | trucks can push it. Disappears a while after it has been hit and the truck has moved on |
| `DESTR` | destructible | dynamic, and breaks into chunks. Pieces disappear later |

Physics only runs near the truck, and a dynamic model has no physics until the first
hit. That is why a badly placed one misbehaves: a fence post buried in snow or mud,
or overlapping another model, can leap up the moment a truck touches it.

**Freeze Physics** makes a dynamic or destructible model behave as static. Trucks
still collide with it but cannot move it, and it never disappears. Use it for any
dynamic model you placed only for its looks, such as part of a composed scene.
Frozen models are drawn with a black box instead of a gray one.

**Collision Notification** on the toolbar highlights bad placements: a **violet**
box where a dynamic model or hand-placed plant cuts into terrain, snow or mud, and a
**red** box where it cuts into another model. <span class="prov prov-doc">documented</span>

## Real size and facing

Two numbers decide every placement: how big the model really is, and which way its
front points. Neither is shown in the Select Asset window, and guessing either one is
what puts a truck's nose through a wall.

### Size: read it from the mesh header

The exact box of any base-game model is stored in its mesh file. The meshes are in
the game's paks (`preload\paks\client`, ordinary zip archives) under the name
`[meshes]/models_<name>`. Each file opens with a readable XML header that ends
`</CombineXMesh>`, then a line break and one zero byte. Skip the next 8 bytes; the
6 little-endian floats after them are the box: minimum x, y, z, then maximum x, y, z,
in meters, with y up.

That gives the model's width, length and height, and also where its pivot sits: the
minimum y is how far the mesh reaches below the pivot. Checked on `pickup_rusty_01`,
whose box bottom is 0.8 in (0.02 m) under the pivot: the pivot is the bottom of the
wheels, and a pickup placed with its pivot on the ground stands on the ground.

For a custom model, open the installed FBX in Blender and read the bounding box
there, leaving out the `cdt` collision object. Game x is Blender X, game z is Blender
Y, and game up is Blender Z.

!!! warning "Do not guess a size from the vertex data"
    An earlier reader that guessed where the vertices start was right on the rocks
    it was tested on and wrong elsewhere: it called one rock 426 ft (130 m) long and
    turned a rusty pickup into a 14 ft (4.3 m) cube. A pickup seated from that size
    ended up 5 ft (1.6 m) in the air. Use the header box, and compare every size
    with the real object before trusting a placement made from it.

### Facing: which way Dir points

`Dir` in the `<Position>` line is the direction the model's own **+z** axis points.
The model's +x axis is then `(Dir.z, 0, -Dir.x)`. A `Dir` of `(0; 0; 1)` is the
unturned model.

Game z is Blender Y. So a building modeled with its front, the side with the door,
toward Blender +Y has its front on model +z, and `Dir` is the way the front door
looks. Check your own models once; a pack built facing another way needs its own
rule. This was proven against a gate and an arch placed by hand in the editor:
the arch only sits on the middle of the gate under this rule.

Small props have no such convention. Measured from the mesh silhouettes of the
base-game chairs and benches:

| Model | Which way it faces |
|---|---|
| `chair_01` | a sitter faces -x |
| `chair_us07` | a sitter faces -z |
| `folding_chair_01` to `_03` | a sitter faces +x |
| `rus_bench_01` | front is -z |
| `rus_wood_boards_01` to `_03` | the side that leans on a wall is -x |
| `tire_2_us07`, `tire_3_us07` | axle along x, pivot at the center |

For any other prop, draw its vertices from above and look, or place one in the
editor and note which way it points before placing fifty.

!!! warning "One picture that fits is not proof"
    A facing rule worked out from two screenshots that happened to agree was a
    quarter turn wrong, and a third picture disproved it. Before trusting a facing,
    look for the placement that would break the rule: a part that must meet
    something else, such as an arch on a gate or a shoreline on a map edge.

## Setting a model on the ground

**The ground is the saved height map**, `Media\levels\<level>\height_map.dds`
(16-bit, value times the level's `MaxHeight`, rows running along z). It is the
built terrain, including what road overlays with Flatten did to it. On a test map
the prebuild height tiles matched it with a median difference of zero.

Three rules, each learned from a model left floating or buried:

1. **Sample the whole footprint, never one point.** Take the ground height under
   every corner of the model's box (and across it for a large building), not only
   under the pivot. One point under the pivot says nothing about the corner that
   hangs over a bank.
2. **Know where the pivot is.** A base-game prop's pivot is its ground line, even
   when the mesh reaches below it: table legs and bed frames are meant to bite a few
   inches into the soil. Only models with the pivot at their center, such as tires
   and some boxes and concrete blocks, are set by their lowest point instead. A
   rule of "lowest point on the ground" for everything floats the first kind.
3. **Test the final position.** Run the footprint check again on what you actually
   wrote, after every sink, tilt or nudge. Report a model as floating when its
   lowest corner is clear of the ground and as buried when it is sunk deeper than
   you intended, and read the list before you call the work done.

The best reference of all, when one exists, is a placement already proven right.
The height of a model's pivot above its own ground on a map where it stands
correctly carries over to any other map.

!!! warning "The saved height map goes stale"
    If you change the height tiles by script, `height_map.dds` keeps the old ground
    until the map is opened and saved in the editor. Anything seated on the saved
    map in between sits on ground that is no longer there. After a terrain write,
    seat on the tiles; after a save in the editor, either works.

**When the terrain moves, models do not follow.** A model stores an absolute height.
The toolkit's `reseat_models.py` reports models in the named groups that are buried
or floating against the height tiles and, with `--apply`, moves them back to the
ground. It checks the height at the pivot only and does not read the per-tile
`Model.xml` files, so treat it as a first pass, not as the footprint check above.

**Move only what floats.** A model that touches the ground somewhere was usually
placed that way on purpose. Forcing every model down to the lowest ground under it
buried a log 4 ft (1.3 m) into a bank in a dry run. Rocks heaped around a built
thing move with it, not separately.

Buildings need more than seating: the ground under them has to be cut level first.
That is on [Built places](built-places.html#a-flat-level-lot-for-every-property).

## Sitting rocks on a slope

A model's orientation is stored as an `Up` and a `Dir` vector. For a rock, **`Up`
should be the surface normal**. Placed with a straight-up `Up`, a rock keeps its flat
base level while the ground falls away beneath it, so its downhill edge lifts and its
underside shows. Measured on one map before fixing it: at the median slope of 26
degrees, 46% of rocks showed more than 20 in (0.5 m) of underside. Tilt it to the
ground and settle it in by about half the fall across its footprint.

Living things are the opposite. A tree grows straight up on a hillside, so give
trees and plants a vertical `Up`.

If you place by script, check the **final** position. Sinking a model along the
surface normal moves it sideways on steep ground, sometimes far enough to carry it
past whatever slope limit you placed it under.

## Cliffs, talus, and the rock that is meant to be buried

On a cliff, a large share of the rocks will look wrong to any automatic check, and
most of them are right.

**A model set deep into a rock face is usually correct.** Bluff and talus pieces are
sunk into the cliff on purpose, by as much as 49 ft (15 m), so that only their face
shows.
On one map, a check found 2,761 "buried" models. That was not 2,761 mistakes. It was
the cliff.

So the rule is:

- **natural rock** may be sunk as deep as it needs to be
- **man-made objects** (buildings, wrecks, fences, crates) should sit exactly on the
  surface. These are the only ones worth re-seating

Two more lessons from building rock walls:

- **Scale means nothing without the mesh.** A scale of 3 on one rock and on another
  can give wildly different sizes. Copying a set of scale values onto a different mix
  of rocks once turned a 22 ft (6.84 m) boulder into a 745 ft (227 m) lump stuck to a
  cliff. Read each model's real size from its
  [mesh header](#size-read-it-from-the-mesh-header) before choosing a scale, and
  work out the placed size (box times scale) for every piece.
- **Steep walls want faceted rock, not boulders.** A hand-built reference wall used
  mostly one sandstone face piece, and placed no rounded rock or rock pile on ground
  steeper than 55 degrees.

### Linings and outcrops are built differently

Measured on a mountain map where 134 large rocks were placed by hand, and confirmed
by the person who placed them. There were two jobs, done two ways:

| | Cliff lining | Outcrop |
|---|---|---|
| purpose | cover a steep face with rock | a feature that stands out of the slope |
| models | **one** model per stretch | many pieces |
| scale | one or two scales | many scales, here 3.5 to 26 times |
| rotation | the **same face** turned out, every time, all the way down the slope | varied turns, most pieces tilted |

Both kinds were sunk deep, a median of about 43 ft (13 m), scaled 2.5 to 26 times,
and stood on faces of 30 to 85 degrees. Most were within 130 ft (40 m) of the road
and uphill of it, where the player sees them.

A lining works because each rock model has one face that covers well. Find it, turn
it out, and repeat it; a lining of randomly turned rocks reads as a pile. An outcrop
is the opposite, and repeating one pose there reads as copies.

**Pick the stone by the water.** Mossy green rock stood near water and plain rock on
the mountainsides: the mossy pieces were a median of 82 ft (25 m) from a water edge
(60 of 64 within 164 ft (50 m)), the plain ones a median of 223 ft (68 m).

**Weather rocks in.** Around a rock or outcrop set on open ground, raise the soil a
little against it so it looks like the ground formed around it, and bring grass and
trees up to where they would grow. A rock set on top of unchanged ground looks
dropped there.

**The game's flat rock slabs are sandstone only.** `arizona_sandstone_01`
(13.1 x 11.8 ft and 5.3 ft thick; 3.99 x 3.61 x 1.63 m) and `arizona_sandstone_02`
(15.4 x 12.6 ft and 5.0 ft thick; 4.70 x 3.84 x 1.51 m) are flat on top and bottom
with their detail on the edges, which makes them good ledges and steps. There is no
gray granite equivalent among the Russian-style rocks, so a gray mountain map needs
custom plates for the same job.

**The difference faceted rock makes, on one real canyon wall.** On the left, the bare
terrain cliff with its texture stretched down the face; on the right, the same wall
built from stacked sandstone models.

![A canyon wall in the editor: stretched bare terrain cliff on the left, cliff built from sandstone rock models on the right](../assets/dressing/cliff-terrain-vs-rock-models.jpg)

## Scattering by script

If you place rocks or debris with a script rather than a distribution, two things
make the difference between natural and artificial.

**Nothing in nature is evenly spaced.** Rocks, debris and plants arrive in clumps with
bare ground between, because whatever put them there acted at a place. Uniform random
placement gives an even wash that looks machine-made however good the models are. Use
clusters: a large one with a few smaller companions around it, never a lone object
and never a grid.

**Keep scatter off the roads.** Taking the road out of a distribution's density map
does nothing for individually placed models. On one map, 269 placed objects sat in a
road before the placement masks were fixed.

**Write custom models as `<name>\Media`.** In a map's model XML, only the game's own models
use the bare name. A custom one is `Brand="<name>\Media"`. A script that writes a bare custom
name gets a red missing-model box for every placement, and the editor never even tries to convert
the model: there is no rebuild log entry and nothing in `Media\prebuild`. After writing, count
the custom `Brand`s and check that each one ends in `\Media`. A check that only asks whether
each named model is installed does not catch this; it passed a file in which all 20 placements
were red boxes.

**Label a test layout on the map itself.** When you lay out test variants for someone to
inspect in the editor, put a readable marker at each one: a lettered sign (the toolkit's
`make_sign.py` makes them), or a named model or zone that the Scene View lists, and name the
groups by station. A plan picture with coordinates is useless to a person flying around the
editor; fourteen unlabeled test stations read as one mess.

## Models that are not really there

Expeditions ships the class files for a lot of SnowRunner content whose meshes are
missing. A class file under `classes\models\` is **not** proof a model is usable. The
editor accepts the placement, then logs `Prebuild data for model brand 'X' not found`
once per instance and stops on a dialog for each. 1,250 placements produced 3,016
dialogs.

Counted in December 2026: the Expeditions paks hold 1,876 model meshes and the
SnowRunner paks 5,009. Class files with **no mesh at all** in Expeditions include
`sedan_01` and its color versions, `suv_01` and its versions, `car_crashed_01` and
`_02`, `rus_autojunk_01` to `_07`, `caravan_01`, `tractor`, `us_airplane_01` and
`vhc_excavator_01`. The base game also has no hay bale. To say a model exists in this
game, find its mesh, `[meshes]/models_<name>`, in the paks. Comparing class names
proves nothing.

### Models that draw glowing red

A second group has a mesh but not all of its textures. The parts whose textures are
missing draw flat red and bloom like a light, glass included, while parts whose
textures are present draw normally. It is easy to mistake for a stray light source.

Found this way: `chevrolet_ck1500_menu` (a SnowRunner menu leftover that names 25
truck textures no Expeditions pak holds), `ford_ltl9000_base_01` (7 missing),
`cargo_unit_big_drill_4`, cargo models that use `semitrailer_sideboard_4`, and
`cargo_unit_barrels_1_static`, `cargo_unit_bricks`, `cargo_unit_crate_large_1_static`,
`cargo_unit_vehicles_spare_parts` and `cargo_unit_bags_1` (3 missing each).

**How to check before placing.** The readable header of the mesh file (see
[Size](#size-read-it-from-the-mesh-header)) names every texture as
`Map="folder/name.tga"`. Each must exist in the game's texture paks as
`[textures]/pct/folder_name.pct`: the path with its slashes turned into underscores
and `.tga` dropped. One missing name means a red part. The check takes a second per
model and the fault cannot be fixed from the map side, so run it on every base-game
model you have not used before.

Checked clean with this test:

| Kind | Models |
|---|---|
| parked vehicles | `pickup_rusty_01` to `_03`, `ru01_abandoned_aro244_car_01` to `_03`, the `caravan_01..._short` models |
| containers and crates | `container_01`, `container_04`, `cargo_unit_container_large`, `cargo_unit_container_small_2_static`, `fob_box_big`, `rus_woodenbox_02`, `rus_woodenbox_05`, `portable_toilet_01_lr` |
| seating and tables | `chair_01`, `chair_us07`, `folding_chair_01` to `_03`, the `folding_table_` models, `table_benches_01`, `table_us07`, `rus_table_01`, `bbq_01` |
| drums and cans | `barrel_02` to `_06`, `barrel_bb_01`, `fob_barrel_oil`, `fob_barrel_fuel`, `can_01`, `can_02`, `gas_cylinders_us07` |
| tires and wheels | `tire_2_us07`, `tire_3_us07`, `wheel`, `wheels_01`, `wheels_shelf_us07` |
| wood | `rus_wood_boards_01` to `_03`, the `cargo_unit_wooden_planks_..._static` models, `us_pallet_03`, `forest_house_stump`, `forest_house_axe`, `forest_house_firewood` |
| yard odds and ends | `us_wheelbarrow`, `us_trash_small`, `us_dumpster`, `rus_autojunk_08`, `toolbox_03_us07`, `generator_only_us07`, `antenna_01`, `rus_seedbed_01`, the `campfire_` models |

These were checked in the files. Not every one has been looked at in a running game.

### Models that fail with a dialog

Check new models by placing one before placing hundreds. From one test, these vanilla
models failed: `icelandic_mossy_rock_06` to `_12`, `rock_04`, `rock_08`. These
worked: `boulder_small`, `boulder_medium`, `boulder_large`, `rock_01` to `_03`,
`rock_05` to `_07`, `rock_09` to `_12`, `icelandic_mossy_rock_01` to `_05`,
`log_long_a`, `log_medium_a`, `log_short_a`, `rus_log_lying_1`, `campfire_stones_01`,
and every wildlife model tried. Distribution brushes are a separate system and did
not fail.

### Models with something extra

Saber points out some naming patterns worth searching for.
<span class="prov prov-doc">documented</span>

| Pattern | What it is |
|---|---|
| `_objective` | animated models with states, used for building things. See [Construction zones](../40-zones/construction-zones.html#making-something-appear) |
| `farplane` | far-distance scenery |
| `animal` | animal figures |
| `totem` | totems |
| `ufo` | UFO-themed objects |

Some creature models are visible only between certain distances, for example 164 to
492 ft (50 to 150 m). Those ending `_notshy` do not vanish up close. Saber documents this for
SnowRunner's creature list; whether every Expeditions creature behaves the same is
<span class="prov prov-unver">unverified</span>.

## Your own models

A model from outside the game can be placed in the editor. It needs four files,
under `Media\`:

```
Media\meshes\models\<name>.fbx      the mesh, its LODs, and its collision
Media\meshes\models\<name>.xml      mesh settings: LOD distances and materials
Media\classes\models\<name>.xml     the model's class: instancing and physics
Media\textures\models\<name>_<material>__d.tga   textures
```

The name uses lowercase letters, digits and underscores only. In Select Asset,
search for the **bare name**. Custom models list with a `\Media` suffix, and
searching for the suffixed name finds nothing.

**Check what the game already has before making a model.** Search the class names in
the game's `initial.pak`, and then confirm the mesh exists as described under
[Models that are not really there](#models-that-are-not-really-there). The game
already carries a bonfire, braziers, torches, campfires and several fences; a
near-copy of one of those is wasted work and clutters the library. A campfire pit
concept was scrapped for exactly that reason.

The rules that cost the most to learn:

- **Keep the hierarchy flat.** FBX already has a root node called `RootNode`. The
  collision object (named exactly `cdt`) and the visual meshes (`mesh`, `mesh_lod1`
  and so on) must be its **direct** children. Adding your own root as Saber's
  guide seems to ask crashed the editor three times, with `no cdt` in the log.
- **65,534 vertices and faces per mesh**, and Blender's vertex count is not the
  file's: the exporter splits vertices at UV and normal seams, so a mesh Blender
  calls 41,559 vertices reached 77,486 in the file. Prefer models that fit without
  decimation; decimation is what leaves the degenerate faces behind the converter's
  `IsValidIdx` crash.
- **Textures at most 2048, power of two.** Larger ones fail, and the model renders
  untextured.
- **The converter is a syntax check, not an acceptance test.** One model passed it
  three times and crashed the editor three times. Only the editor is the final word.
- **Delete the converted cache after a rebuild.** `Media\prebuild\meshes\models_<name>`
  is reused if it is newer than your fix, and reproduces the old failure exactly,
  which reads as "the fix did nothing".
- **Dark triangles or a scrambled-looking texture are usually faces seen from behind.**
  Turn the camera: a flaw that stays fixed on the model from every angle is geometry,
  not shading. Compare against the original file before trying texture fixes.
- **Imported models arrive at any scale.** One downloaded plant measured 2 in
  (0.05 m) tall, another 27 ft (8.16 m) wide. Set the real height when converting.

**A custom model shows pure white in the editor until the editor has converted it
itself.** This cabin was white with every file in place. Click **Rebuild terrain** and it
comes up textured; there is no need to close and reopen the editor.

Three things keep a model white, in the order to check them:

1. **Converted files left in `Media\prebuild` by your own converter run.** The editor
   will not convert a model while they exist, and they render white. Delete them and
   let the editor convert the model itself. It writes one rebuild log entry per model
   when it does.
2. **Not rebuilt yet.** Click **Rebuild terrain**.
3. **Converted during this editor session and still white after several rebuilds.**
   The editor's log then says `Cant open find file [textures]\dds\models_<name>_*.dds`
   for files that are on disk. Save, close and reopen the editor. This was needed
   once, after five rebuilds had changed nothing.

Before calling a white model a broken asset, compare its files with those of a model
that shows textured. If they match, the model is fine and the editor is behind.

!!! warning "Many new models at once look like a frozen editor"
    The editor converts every new model on the next level load. 262 new models took
    12 minutes, with no progress shown. Install large packs in batches, or expect the
    wait.

![A custom log cabin selected in the editor, rendered completely white](../assets/dressing/custom-model-white-in-editor.jpg)

![Seven custom cabins on a slope in the editor, all textured](../assets/dressing/custom-models-textured-in-editor.jpg)

The toolkit's `import_model.py` does the conversion and these checks in one command; see
[Making and importing your own models](making-models.html). Saber's own instructions are in the PDF
*Custom Level Entities: Models, Overlays and PbrMaterials*.

Saber's PDF was written for SnowRunner, and its Expeditions page says only that the
setup is "very similar". Two things it does not tell you:

- **Don't test with Saber's sample model as it ships.** Every name in it
  (`oil_pump_01`, its textures, its landmark, and the bundled `landmark__d.tga`) is
  already a stock Expeditions resource. Packing it ships duplicates of things the game
  already has. Rename the model and its textures to unique names first.
- **`NeedPreload="true"` is for base modules, not map models.** Saber requires it on
  the models of custom base modules. Seven custom buildings without it loaded in a
  running game, so a model you only place on a map does not need it.

## Custom models in a map: the step after every pack

!!! danger "Without this step, any map with a custom model never loads"
    The map starts loading and drops straight back to the main menu. There is no error
    message, no crash dump and nothing in the logs. This happens even when every file
    is exactly as Saber's guide describes, Saber's own sample model included.

**What goes wrong.** This is a defect in the game, read out of a running game and its
code. The editor stores a custom model in the map as `<name>\Media`. When the map
loads, the game registers the model's class from your map's pak under one name and
then looks it up under another:

| | name the game uses |
|---|---|
| registers the class as | `my_model_level_<map>.pak` |
| looks the model up as | `my_model\mod_level_<map>.pak` |

The two can never match: the game treats `/` and `\` as the same character, but
never `_` and `\`. The lookup fails, the game logs `Cant load Model Brand` to a log
that retail builds throw away, and it abandons the load. Nothing in your Media files
changes either name, which is why no fix to the model itself helps.

**The fix.** A model name without a backslash is looked up exactly as written, the
way every stock model is. So, after packing, rename each custom model in the packed
map to the name the game registers:

```
my_model\Media   ->   my_model_level_<map>.pak
```

The toolkit does this with one command, which only renames models whose class your
map's pak actually ships:

```
python fix_map_model_brands.py <Level>            report what it would change
python fix_map_model_brands.py <Level> --apply    rename (close the game first)
```

It also reads the texture names out of each packed mesh and warns about any texture
that neither your map nor the game carries, because such a model renders untextured
on every machine except yours.

**Packing again erases the fix.** The pack rebuilds the map from the editor's data,
so run the command after **every** Pack terrain. The toolkit's `after_pack.py` (in `map-models`) runs
it for you.

Tested: a renamed copy of Saber's sample, and then seven custom buildings on one map,
loaded and rendered fully textured in a running game, on a map installed locally.
Loading the same pack before running the fix dropped back to the menu.

**Saber's sample oil pump, renamed, in a running game after the fix.** Before it, this
map never got past the loading screen.

![Saber's sample oil pump standing textured on a test map in a running game](../assets/models/custom-model-in-game_sample.jpg)

**Seven custom log buildings on one map, in a running game.** None of them carries
`NeedPreload`. Every texture loaded, from the map's own pak.

![Custom two-story cabin, woodshed and workshop in a running game](../assets/models/custom-models-in-game_cabins-1.jpg)

![Three weathered custom cabins in a running game](../assets/models/custom-models-in-game_cabins-2.jpg)

![Custom cabins seen from the workshop in a running game](../assets/models/custom-models-in-game_cabins-3.jpg)

**Red boxes on the deploy screen are a different thing.** The deploy and preview
screen looks up a map's custom classes before the game has registered them; the
classes register only when Deploy is pressed. Measured in a running game in November
2026: the lookups failed for about half a minute on the preview, the classes
registered on Deploy, and the map then loaded correctly. So missing custom models or
roads on the preview are not a naming fault, and no rename fixes them.

!!! warning "Not yet known"
    - **Maps installed from mod.io.** Locally, the game names a map's archive
      `mod_level_<map>.pak`. For a map installed from mod.io it may use the numeric
      mod id instead, as it does for truck mods. If so, the name to rename to changes.
      `--archive <name>` sets it once it is known. <span class="prov prov-unver">unverified</span>
    - **The landmark.** The fix leaves the landmark reference alone. Whether a custom
      model's landmark then shows on the navigation map has not been checked.

!!! warning "Licenses travel with the model"
    Use only CC0 or CC BY models. CC BY requires the credit to go wherever the model
    goes, so a map that ships one needs its credits shipped too. Avoid CC BY-SA,
    which would attach its terms to everything around it, and NonCommercial.

## Before and after cleaning up installed models

Custom models live in your own `Media` folder, and every map that places one needs it
to stay there. Deleting unused models to free disk space is reasonable. Deleting by
"what I am working on" is not: a cleanup that kept only the models of two maps left
three other maps with 16 missing models between them, and it was ten days before
anyone opened one of those maps and found out.

Run this check **before** the cleanup, to build the keep list, and **again after**,
to prove nothing was lost:

1. For every map under `Media\prebuild\level_*`, read every file in `subgroups\` and
   every XML under `data\` (the per-tile `Model.xml` files hold the ungrouped
   models).
2. Collect every `Brand="..."` and `Type="..."` value that ends in `\Media`. Those
   are the custom models and custom overlays the map places. Drop the suffix.
3. For each name, check that `Media\classes\models\<name>.xml` or
   `Media\classes\overlays\<name>.xml` exists.
4. List every miss by map. A miss after the cleanup means a model to reinstall from
   its package before that map is opened.

The toolkit's `list_installed_models.py` lists what is installed; the per-map
comparison above is the part to do by script or by hand. Remember that the installed
library is not a record of what you own: keep each model's source package somewhere
else, so that a model can be put back.

Models converted once can be kept converted. Saving a model's files from
`Media\prebuild` along with its package, and copying them back when the model is
reinstalled, lets the library open without converting them again. Do this only with
files the editor converted itself.

## What is not known yet

- whether a map with custom models works after being installed from mod.io
- whether every model in the checked-clean table draws correctly in a running game
- whether a custom model's landmark shows on the navigation map
- grouping and selection tools in the editor's interface beyond what is above
- whether Saber's distance-visibility rules apply to every Expeditions creature
