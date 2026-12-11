---
title: Vegetation and distributions
part: Dressing the map
order: 320
summary: Scattering plants and objects across a map without placing every one by hand, painting whole plant communities instead of single plants, and keeping the layers from bloating the map.
---

A **distribution** grows plants across an area you paint, instead of placing them
one at a time. It is how forests, grass, scrub and scattered stones get onto a map.
<span class="prov prov-doc">documented</span>

!!! note "How much of this is tested"
    Painting distributions with the game's own brushes is Saber's documented
    workflow and is how working maps are dressed. The file layout below was read off
    working maps. A custom brush built from the game's own plants, with a density map
    written by script, has been seen growing a forest **in the editor**. Sizes,
    spacing values and wind settings were measured in the game's files. Custom plant
    models have been converted and checked standing and swaying in the editor;
    whether a packed map carries everything a custom plant needs has not been tested.

## What a distribution is

A distribution joins two things: <span class="prov prov-doc">documented</span>

- a **map**, an image that records how dense the plants are everywhere on the level
- one or more **brushes**, which say which plants grow there

You paint the map; the brushes decide what appears. Brushes are not only plants.
Saber notes that stones and debris are planted the same way.

**Use a distribution** for anything there are many of and whose exact positions do
not matter: trees, grass, bushes, pebbles. **Place by hand** anything whose position
matters to the player, anything a truck should meet in one particular spot, or a
composed scene. See [Models, rocks and cliffs](models.html).

Small rocks belong here too. On one mountain map, moving 139,296 small stream-bed
rocks out of placed models and into a distribution took the placed-model count from
163,013 to 23,716 (November 2026). <span class="prov prov-unver">measured</span>

### The chain

Four links stand between a plant and a painted hillside. Knowing which link you are
looking at is most of the debugging.

| Link | What it is | Where it lives |
|---|---|---|
| 1. **Brand** | one plant the engine can draw many times | `Media\{meshes,classes,textures}\plants\` for your own; the game's are in its paks |
| 2. **Brush** | a named group of brands with a count and sizes | the game's `brushes.xml`, plus `Media\classes\editor\brushes_custom.xml` |
| 3. **Distribution** | binds a list of brushes to one density map | the level's files, see [Where it is all stored](#where-it-is-all-stored) |
| 4. **Density map** | where it grows, one image per terrain tile | `Media\prebuild\<level>\data\<col>_<row>\dstr_<map>.tga` |

The first three are text. The fourth is a plain image file per tile, which is why
plants can be placed by script as well as by brush. See
[Writing the density map by script](#writing-the-density-map-by-script).

## Making one

<div class="step"><div class="n">1</div><div>

### Add it

Right-click the terrain (or the **Distributions** section of the Scene View) and
choose **Add Distribution**. An empty one appears.

</div></div>

<div class="step"><div class="n">2</div><div>

### Create its map

Click the **Map** field, then its browse button, and name a new file. The name must
start with `dstr_` and end with `.tga`, for example `dstr_aspens_1.tga`. Opening it
creates the file and shows the painting brush.

</div></div>

<div class="step"><div class="n">3</div><div>

### Choose its brushes

Click **[press]** next to **Edit** in the Brushes section, move the brushes you want
from **Available Brushes** to **Selected Brushes**, and click OK.

</div></div>

<div class="step"><div class="n">4</div><div>

### Paint, then rebuild

Paint the map (see below). Nothing appears until you rebuild: right-click
**Terrain** in the Scene View and choose **Rebuild Terrain**.

</div></div>

<span class="prov prov-doc">documented</span>

After the rebuild, read the editor's **Output** panel. A brush the distribution
cannot use is reported there and nowhere else, as `Brush <name> not found for
distribution`. Three grass brushes that are listed in the game's own `brushes.xml`
were refused this way on one map, so a brush being in the list is not proof it will
grow. <span class="prov prov-unver">measured</span>

## Painting density

The brush has three modes. <span class="prov prov-doc">documented</span>

| Mode | What you paint |
|---|---|
| **Density** | how many plants grow. Value above `0.50` adds, below `0.50` erases |
| **Scale** | how big they are. Value sets the size |
| **Density subgroup** | density for every distribution in a group at once. Expeditions only, and Saber calls it new and not very stable |

!!! warning "A value of exactly 0.50 paints nothing"
    In Density mode the brush adds above `0.50`, erases below it, and does nothing
    at exactly `0.50`. A brush that "does not work" is often sitting on the middle.
    <span class="prov prov-doc">documented</span>

Other brush settings are **Size**, **Value**, **Falloff** (how softly the strength
drops off from the center), **Autofade**, **Randomize** (plants unevenly) and
**Update Material**, which Saber says not to use for distributions.

### Saber's recommended values

<span class="prov prov-doc">documented</span>

| Painting | Density Value |
|---|---|
| plants | `1` |
| rocks and debris | `0.7` |
| canes | `0.6` |

Keep **Falloff** close to `0`. For more chaotic rocks, paint Scale with Size `0.6`,
Value `1.0`, Falloff `0.07`, Autofade off and Randomize on.

**The higher the mountain, the smaller the trees.** On distant high ground Saber
suggests mature trees at a lower scale, so they drop out at a greater distance and
the mountain's silhouette stays visible longer.

## Paint habitats, not plants

**One painted layer should be a complete plant community: every layer of it, mixed,
in one stroke.** A real aspen grove is not aspens. It is aspens, young aspens between
them, shrubs, ferns and flowers, grass, leaf litter, fallen trunks and a few stones.
Paint only the trees and the result is a park: trunks standing on bare texture.

The editor's brush list works against this. It is alphabetical and has no pictures,
so picking single plants one at a time is guesswork, and each single-plant layer you
add to cover the gap costs disk space (see
[Every layer costs space](#every-layer-costs-space-painted-or-not)). One
distribution can carry as many brushes as you like, so build the community once and
paint it as one layer.

### The layers of a habitat

| Layer | What goes in it | Shipped brushes of this kind |
|---|---|---|
| Trees | the canopy species | `Aspens`, `Birches`, `Pines`, `Firs`, `Spruces` |
| Small trees | saplings and understory trees | `SmallTreesDry`, `SmallTreesAriz` |
| Shrubs and ground plants | bushes, ferns, flowers | `Ferns` |
| Grass | the ground layer between everything else | `GrassTallSummerB`, `GrassTallSpringA` |
| Logs and debris | fallen trees, stumps, wood chunks | `WindthrowMossy`, `LyingSpruces`, `Stumps`, `WoodChunk` |
| Rocks | loose stone | the rock and pebble brushes |

Not every habitat has all of them. A desert wash has no canopy; a closed spruce
forest has almost no shrubs.

## Assembling a habitat by hand

<div class="step"><div class="n">1</div><div>

### Pick a real place and a season

Decide what the ground is: a cattail marsh, an alpine meadow, a burn scar, a
beetle-killed pine stand, a desert wash. Find a photograph of a real one and work
from it. The photograph tells you which layers exist and roughly how thick each is.

</div></div>

<div class="step"><div class="n">2</div><div>

### Choose one brush per layer

Go down the table above and pick the brush for each layer the photograph shows. To
see what a shipped plant looks like without painting it, open its billboard picture:
`editor.pak` holds one for every shipped plant as
`[textures]/dds/billboard_plants_<name>__d_a.dds`, a ring of views of the real
model.

</div></div>

<div class="step"><div class="n">3</div><div>

### Put them all on one distribution

Add one distribution, give it one map named for what it is (`dstr_aspen_grove.tga`,
not `dstr_trees_3.tga`), and move every chosen brush into **Selected Brushes**. In
the file that is one entry with a comma-separated list:

```xml
<Distribution Seed="511" IgnoreOverlays="false" IgnoreWater="false"
              IgnoreMud="false" Map="spruce_creekside"
              Brushes="Spruces,Ferns,GrassTallSpringA,WindthrowMossy,Stumps" />
```

That brush list shows the form. It is built from shipped brush names and has not
been painted as written.

</div></div>

<div class="step"><div class="n">4</div><div>

### Paint a test patch and look at it from the ground

Paint a patch at Value `1`, rebuild, and look at it from truck height, not from
above. Full strength shows the mix exactly as the brushes define it.

</div></div>

<div class="step"><div class="n">5</div><div>

### Fix proportions with your own brushes

Each brush places its own count, and you cannot change a shipped brush's count from
the distribution. If the shrubs swamp the trees, copy that brush into
`brushes_custom.xml` under a new name with a lower `PlantsPerBlock`, and use your
copy. The editor reads the brush files when it starts, so restart it after editing.

</div></div>

A custom brush made only of the game's own plants, painted through its own
distribution, has grown a forest in the editor. <span class="prov prov-unver">seen in the editor</span>

### What must not be mixed

- **Plants from different habitats.** No cactus beside cattails, no desert scrub
  under hemlocks. Give each plant you use a note of what it needs (wet or dry,
  region, elevation) and check the list of a habitat against itself before painting.
- **Seasons.** Many plants ship in a green and a fall version, and the names do not
  always say which. Of the game's cattails, `cane_a` and `cane_b` are orange fall
  reeds and `cane_c` and `cane_d` are summer green. Tan, cured grasses read as fall
  beside green trees. One fall plant in a summer marsh is what makes it look wrong.
  <span class="prov prov-unver">measured</span>
- **Live and dead, unless you mean it.** A dead stand is its own habitat. The game
  has no dead fir; its dead conifers are a dry pine, dry larches, a dry hemlock and
  the windthrown dead trees, and the `TreesDryAz` brush is dead aspen and sugar
  maple.

Some shipped winter brushes also name plants left over from SnowRunner that are not
in Expeditions (`grass_winter_a`, `grass_winter_b` and `us_tsuga_dry_02`), so a
brush from the list can come up short. <span class="prov prov-unver">measured</span>

### Keeping layers in proportion

**The editor does not balance layers for you.** No brush setting keeps shrubs out
from under trees; that was checked against every shipped brush. A closed canopy over
thick shrubs over a carpet of flowers is a stand that could not exist, and the only
way to avoid it is to set the counts yourself. <span class="prov prov-unver">measured</span>

Two things the game does provide:

- **A forest floor linked to the trees.** A tree brush can carry
  `LinkedGrassBrush`, a grass brush tied to it. The game's own tree brushes use it
  for what lies under the trees: `Birches` links `GrassTallSummerB`, `Pines` and
  `Firs` link `LeavesFirs`, `Aspens` links `LeavesAutumn`. It is on 100 shipped
  brushes and is not documented, so copy the shipped pattern: needles under
  conifers, the season's leaves under broadleaf trees, nothing under desert trees.
  <span class="prov prov-unver">measured</span>
- **Grass thinning under trees.** See [Grass under trees](#grass-under-trees).

For a sense of scale: `PlantsPerBlock` counts plants in one 79 ft (24 m) square at
full density, about a seventh of an acre. The game's ordinary tree brushes run 13 to
32 per block (`Pines` 13, `Birches` 28, `Spruces` 32), which is about 90 to 225
trees per acre. Its dense forest brush, `PinesFirsHighDensity`, is 300. On one map a
custom conifer brush at 60 looked sparse and at 300 read as a forest.
<span class="prov prov-unver">measured</span>

## Tree sizes and spacing

### The game's trees are not to scale with each other

Measured from the models themselves (December 2026):
<span class="prov prov-unver">measured</span>

| Model | Height as modeled |
|---|---|
| `conifer_01` to `conifer_05` (hemlock type) | 77 to 117 ft (23.5 to 35.7 m) |
| the aspens | 28 to 37 ft (8.5 to 11.3 m) |
| the sugar maples | 26 to 32 ft (7.9 to 9.8 m) |
| `spruce_01` | 36 ft (11 m) |
| `spruce_04` | 13 ft (4 m) |

A real aspen stand is 40 to 70 ft (12 to 21 m) tall and a real sugar maple 60 to
100 ft (18 to 30 m). Put the models in one brush at size 1 and the maples are
shrubs under conifers three times their height.

Saber corrects this inside each brush, one plant at a time. `MinSize` and `MaxSize`
sit on each `PlantType`, and they **multiply the model's own size**:

| Shipped brush | Plant | Size | Result |
|---|---|---|---|
| `TsugasBig` | `us_tsuga_02` | 2.5 to 3.3 | 130 to 171 ft (40 to 52 m) |
| `FoliarSpringMaine` | `aspen_01_rus` | 1.5 to 2.0 | a real aspen's height |
| `Conifers` | the `conifer_0x` models | 0.7 to 1.2 | held near their modeled height |

Across every shipped brush the sizes run from 0.2 to 4.0.

**So size each plant, never the layer.** For every tree in a brush of your own:

1. Look up the species' typical mature height. Use a forestry source, not record
   trees.
2. Get the model's height. A converted plant mesh carries its bounding box, and the
   billboard picture shows its shape.
3. Divide. A 30 ft (9 m) aspen model that should stand 45 to 60 ft (14 to 18 m)
   gets `MinSize="1.5" MaxSize="2.0"`.
4. Stay inside 0.2 to 4.0, the range the game's own brushes use. If a model needs
   more than that, it is the wrong model for the species.

One size range for a whole layer is what goes wrong: every tree is scaled alike, so
the models' mismatch goes straight onto the map. Fitting sizes per plant took one
library of habitats from 84 wrong-height trees to none.

### Spacing lives on the plant, not the brush

Every plant class carries `PlantingMinSpacing` (in meters) and `PlantingGroups`,
either its own or from its template in the game's `_templates\environment.xml`.
<span class="prov prov-unver">measured</span>

| Kind of plant | `PlantingMinSpacing` | Group |
|---|---|---|
| big trees (template) | 8.2 ft (2.5 m) | |
| conifers with their own value | 7.9 to 17.7 ft (2.4 to 5.4 m) | |
| small trees, including birch and aspen | 8.2 ft (2.5 m) | |
| ferns and wood chunks | 3.1 ft (0.95 m) | `Bush,SmallTree` |
| flowers | 8 in (0.2 m) | `Flower` |

Plants that share a group keep that distance from each other. What this means for
painting:

- **There is a ceiling on density.** Ask a brush for more trees than fit at 8.2 ft
  (2.5 m) apart and you do not get them. Raising `PlantsPerBlock` past that point
  changes nothing you can see.
- **You cannot pack trees tighter with a brush.** The limit is on the plant class.
- Whether the editor drops a plant that lands too close or tries another spot has
  not been watched.

## Keeping it out of roads, water and mud

Each distribution has three switches: <span class="prov prov-doc">documented</span>

| Setting | `false` (the default) |
|---|---|
| Ignore Overlays | plants do not grow on roads |
| Ignore Water | plants do not grow under water |
| Ignore Mud | plants do not grow in mud |

**With the defaults left alone, the forest stops at the water.** A forest distribution
painted over a whole real-terrain hill leaves the river channel bare, and a clearing
erased on the summit stays open.

![A hill covered in autumn forest in the editor, with the river channel and a summit clearing left bare](../assets/dressing/forest-kept-out-of-river.jpg)

Leave them `false` unless you really want grass through a road. This only covers the
distribution. Rocks and objects placed individually are not kept off roads by it;
see [Models, rocks and cliffs](models.html#scattering-by-script).

### What the switches do not clear

The switches know about road overlays, water and mud. They know nothing else, so
these places keep their plants until you erase them yourself:

- **Lots, yards, driveways and building aprons.** A parking lot is not an overlay. A
  building set down in a painted forest has trees through its walls and brush across
  its apron. Erase every plant layer over the whole footprint of each built place,
  building and lot together, with a margin to drive around it.
- **A road with no overlay under it,** and the verge of a road that is wider on the
  ground than its overlay.
- **Banks and bars beside water.** The water switch stops at the water's edge. A
  rocky stream bed and its gravel bars need their own clearing, or reeds and
  saplings grow out of bare stone.
- **Fallen-tree and deadfall layers on open roads.** A log brush painted across a
  trail is an obstacle the player did not expect. Keep deadfall on the courses meant
  to have it and erase it along ordinary roads.
- **Plants placed one at a time.** A hand-laid log is not part of any distribution.

To erase by hand, paint Density with a Value below `0.50` and rebuild. To erase by
script, set the same area to zero in every `dstr_*.tga` (see below); the toolkit's
`clear_roadway.py` does this along a road. Either way, do it again after a road, a
lot or a stream moves: the old clearing stays bare and the new ground is still
planted.

**Order matters.** Paint plants after the terrain, water, roads and buildings are
settled. Flora painted first has to be cleared and repainted every time something
under it moves.

## Making it look natural

**Nothing in nature is evenly spaced, and evenly spaced scatter reads as artificial
straight away.** Real vegetation clumps where conditions suit it, with gaps between.
A flat, even density across a hillside looks machine-made however good the plants are.

What helps:

- **Vary the density as you paint.** Denser in hollows, thinner on ridges and dry
  ground, gaps around rock and clearings. Use **Randomize** for unevenness at small
  scale.
- **Mix brushes on one map.** See [Paint habitats, not plants](#paint-habitats-not-plants).
- **Use several variants of a plant.** A brush picks among its plant types for each
  instance, so four variants read far better than one repeated.
- **Change the Seed to reshuffle.** Each distribution has a `Seed`. A new one
  rearranges the plants without repainting.
- **Follow the ground's aspect.** Many vanilla brushes come in a green and an autumn
  version: names ending `_g` are the green variant, so `MaplesGreen` is the green
  form of `Maples`. On one map, green maple and hemlock on cool north slopes against
  gold oak on dry south slopes matched what those hills look like in autumn.
- **Cover enough of the map.** One mountain map looked barren because only about
  11% of it grew trees and bare rock texture covered half of it. Painting forest
  over 41 to 70% of each tile, rock only on the steep faces and grass on gentle dry
  ground is what made it read as a mountainside.
  <span class="prov prov-unver">seen in the editor</span>

### Fallen trees and logs

Deadfall is what makes a forest floor and a stream bank look old. Use the natural
fallen-tree brushes: `WindthrowMossy`, `LyingSpruces`, `LyingFirs`, `LyingPinesBig`,
`Stumps`, `PineStumps` and `WoodChunk`. The model `rus_log_lying_1` is a hewn log, a
cut timber, and looks wrong lying in a creek.

A log whose position matters can be laid by hand as a plant. It goes in its own file
in `subgroups\` as a `<Plant Brand="...">` with a position and a
`<Placing Perpendicularity="0" Land="false"/>` child. Lying trees lie along their
own x axis with the origin near the middle. This form was read from a working map;
logs written this way by script have not been checked in the game.
<span class="prov prov-unver">unverified</span>

The best-looking shipped trees are in no brush at all. `yew_tree_01` and
`arizona_methuselah_tree_01` and `_02` are gnarled desert trees placed by hand on the
stock maps. A brush of your own can name them. Find trees like these by looking, not
by name: a search for "cedar" returns three straight northern conifers and misses
every one of these.

### Density is also drivability

A truck cannot push through trees. A forest painted uniformly dense is a map with no
offroad route through it. Thin the canopy where a player should be able to pick a
line, and keep it closed where they should not.

### Slope

No slope limit is documented for a distribution. Two things are available:

- in a brush, `Perpendicularity` sets how far a plant tilts with the ground, and
  `Divergence` adds random lean. Going by the shipped brushes, a low value stands
  upright and a high one lies with the slope: `Aspens` use `0.1`, `Ferns` and
  `Stumps` `0.5`, and `WindthrowMossy` and the huge rocks `1.0`. This was read from
  the shipped values and has not been watched in the game.
  <span class="prov prov-unver">unverified</span>
- the density map is a plain image, so it can be written from a slope or elevation
  band rather than painted. See the next section.

### Grass under trees

Expeditions' Terrain Properties have an **Obstructed grass persistence multiplier**,
which affects grass planted by distributions inside large groups of trees.
<span class="prov prov-doc">documented</span>

## Writing the density map by script

The density map is one uncompressed 32-bit TGA per terrain tile, 1008 by 1008
pixels, with the last row and column of tiles one pixel larger for the shared edge.
That is 48 pixels per 79 ft (24 m) block, the same grid as the height tiles.
<span class="prov prov-unver">measured</span>

Anything that can make a mask can therefore plant a map: a slope band, an elevation
band, distance from water, a vegetation index from aerial imagery.

How to do it:

1. **Close the editor.** It holds the tiles and writes over your changes when it
   closes.
2. Make sure the distribution exists and note its `Map` name.
3. Build the mask for the whole map, then cut it into tiles.
4. Write values above the middle (128 of 255) where plants should grow and zero
   where they should not. The middle is the same `0.50` the brush uses, and the
   density is the red channel.
5. **Write the file into every tile folder,** including tiles where nothing grows.
   One missing tile makes the editor fail to load that map on all of them
   (`Cant open file ... dstr_<map>.tga` in the Output panel), and nothing in the
   layer grows.
6. **Merge, do not replace.** Take the larger of your value and what is already
   there, or hand painting on that layer is lost.
7. Open the editor, **Rebuild Terrain**, and look.

A forest layer written this way across a whole mountain map has been seen growing
in the editor.
<span class="prov prov-unver">seen in the editor</span>

Array rows in these files run down the map, so a picture drawn from them is
upside down north to south unless you flip it. Check a script's output against a
landmark before trusting it.

## Every layer costs space, painted or not

**Each density map costs about 65 MB on a 16-tile map whether it grows a forest or
nothing at all.** It is an uncompressed 4 MB image in every tile, so the cost comes
with the file, not with the paint. <span class="prov prov-unver">measured</span>

Layers pile up without anyone meaning them to: a distribution added to try a brush,
a layer a script created and then cleared, a map name retyped. In November 2026 one
map carried 21 layers that grew nothing, 1.37 GB of it, and six maps together gave
back 3.0 GB when their empty layers were removed. Copying a map without its plant
layers made a 415 MB project where the full copy was 5.3 GB.

What to do:

- **Do not add a distribution until you are about to paint it.** This is the other
  reason to paint habitats: seven layers of a community in one density map cost
  65 MB, and the same seven as single-plant layers cost 455 MB.
- **When you clear a layer for good, remove it,** the distribution entry and its
  `dstr_` files together.
- **Check after every dressing pass.** The toolkit's `clean_dead_layers.py` does it:

```
python clean_dead_layers.py plan <level>       report only
python clean_dead_layers.py build <level>      remove the empty layers (backs up first)
python clean_dead_layers.py restore <level>    put every file back
```

Run it with the editor closed. A layer counts as empty when no pixel on any tile is
above the middle value, so it places nothing. Read the `plan` report before you run
`build`: a layer you added and mean to paint tomorrow is empty too, and the tool
cannot tell the difference. See [The toolkit](../80-ai-tools/toolkit.html).

## Where it is all stored

| Piece | Where |
|---|---|
| a brush | the game's `brushes.xml` (124 plant and 88 grass brushes), plus your own in `Media\classes\editor\brushes_custom.xml`. The editor lists both together |
| a distribution | `Media\prebuild\<level>\subgroups\Distribution_<name>.xml`, or the `<Distributions>` block of the level XML |
| its density map | `Media\prebuild\<level>\data\<col>_<row>\dstr_<map>.tga`, one image per terrain tile |

Things here that mislead people:

- **Distributions can be in two places. Check both.** The shipped reference maps
  keep them in `subgroups\`, one `<SubGroup>` per file, and leave the level XML with
  an empty `<Distributions/>`. But on one map the editor wrote four distributions
  into the level XML's `<Distributions>` block, with nothing in `subgroups\`.
  Looking in only one place reads as "the editor lost them".
  <span class="prov prov-unver">measured</span>
- **The map name is free-form, and nothing checks it.** A typo paints into a map no
  distribution reads, which looks exactly like "the plant does not work".
- **Close the editor before touching any of these files.** It holds them and writes
  over your changes when it closes. Subgroup files must also keep LF line endings,
  and a backup left in `subgroups\` is loaded as an empty group. See
  [Models, rocks and cliffs](models.html#where-placed-models-are-stored).
- **A packed map does not carry brushes or density maps.** A stock map pak holds the
  compiled scene and nothing of either, so painted plants are baked in when the
  editor packs the map. The editor's packer adds `brushes_custom.xml` to a mod map's
  pak by itself. There is nothing extra to ship for plants that come with the game.
  <span class="prov prov-unver">measured</span>

A subgroup file holds as many distributions as you like:

```xml
<SubGroup Name="canyon cover">
  <Distribution Seed="511" IgnoreOverlays="false" IgnoreWater="false"
                IgnoreMud="false" Map="trees"
                Brushes="TreesDryAz,SmallTreesDry" />
  <Distribution Seed="437" IgnoreOverlays="false" IgnoreWater="false"
                IgnoreMud="false" Map="grass1"
                Brushes="GrassWildAriz,GrassWildBigAriz,AtriplexAmnicolaAriz" />
</SubGroup>
```

A brush entry looks like this. `PlantsPerBlock` is the count per 79 ft (24 m) block
at full density, and `MinSize`/`MaxSize` **multiply** the plant's own size, they do
not normalize it:

```xml
<DistributionBrushes>
  <Plants>
    <Mullein PlantsPerBlock="700">
      <PlantType Brand="mullein_01" Divergence="0.08" MinSize="0.8"
                 MaxSize="1.2" MaxMapScale="0.5" Perpendicularity="1.0" />
    </Mullein>
  </Plants>
</DistributionBrushes>
```

That count is a small-plant count. A tree brush wants a tree count: the shipped
`SmallTreesAriz` is `PlantsPerBlock="24"` with sizes `0.6` to `1.0`, and carries
neither `MaxMapScale` nor `Perpendicularity`.

## Your own plants

A plant from outside the game can be added as a brand and given a brush. Start by
not needing one.

### Look at what ships first

The game ships 391 plants and their names mislead in both directions, so survey by
look, not by name. Every shipped plant has a billboard picture in `editor.pak`
(`[textures]/dds/billboard_plants_<name>__d_a.dds`). Decode the large ones into one
sheet and look at all of them before deciding a species is missing.

### What does not work

Two cheap ways to make a plant have both been built, converted, and rejected on
sight:

- **Image-to-3D generators.** A generator makes a solid lump with a photograph
  wrapped round it. One generated plant was 58,226 triangles and 18 times the size
  of the median shipped plant, larger than the biggest plant in the game. Generated
  trees look like toys next to the game's own. No prompt fixes it, because the
  output is the wrong kind of object.
- **Flat photo cards.** A plant assembled from a few alpha-cut rectangles is tiny
  (26 triangles for the same species) and converts cleanly, but up close each leaf
  is visibly a flat rectangle with a picture on it. It passes at a distance and
  fails exactly where the player parks.

A plant that looks wrong at arm's length spoils the habitat it is painted into,
because a distribution puts hundreds of copies beside the road.

### What to use instead

A **real 3D plant model**: one with leaves, fronds and branches that have actual
shape, modeled or scanned, under a license that lets you ship it.

- **CC0 or CC BY only.** Share-alike attaches to everything shipped beside it. A CC
  BY credit is a license condition, so it has to travel with the map.
- **Look at every model before using it.** Of the first eight picked by name from a
  model library, three failed on sight: one was in a plastic pot, one untextured,
  one a faceted blob. Render each one alone and judge it by eye.
- **Prefer models already under 65,534 triangles.** Cutting a model down to fit is
  what breaks it.
- **Stay realistic.** One cartoon palm among thirty photoreal plants is what makes a
  set look amateur. A library by one author shares a look.
- **If no good model exists for a species, do without it.** Build the habitat from
  the plants that do exist. A missing shrub is not noticed; a bad one is.

### Getting a plant model into the game

- **Export Z-up and rotate nothing.** The engine is Y-up, but the converter does the
  conversion itself, so give it Blender's native Z-up with no rotation on the nodes.
  Both obvious "fixes" laid plants on their sides. The tell is not a missing top: it
  is upright parts lying flat **and** flat parts standing up.
- **Name the mesh object `plant`**, and give it one more LOD distance than the same
  geometry would have as a model, because the billboard is generated as an extra LOD.
- **A tree needs bark.** Every shipped tree has a bark material on solid trunk
  geometry beside its foliage.
- **Declare real heights.** Downloaded models arrive at any scale: one philodendron
  measured 2 in (0.05 m) tall and one fern 26.8 ft (8.16 m) wide. Because
  `MinSize`/`MaxSize` multiply, a model at the wrong scale is invisible or absurd,
  and variants built at different sizes come out mismatched in one brush.
- **Only the converter's verdict counts, and then only the editor's.** Files being
  on disk proves nothing: eight plants were once installed, brushed and reported
  good while none of them had converted. And a model can pass the converter and
  still crash the editor.

### Billboards: two copies, and they go stale

A plant at distance is drawn as a billboard, a baked picture of the mesh. **Two
different things read it, from two different places:**
<span class="prov prov-unver">measured</span>

| Read by | File | If it is missing |
|---|---|---|
| the converter | `prebuild\billboard\plants_<name>__d_a.dds` | the mesh fails to convert at all |
| the editor and the game, at distance | `prebuild\textures\dds\billboard_plants_<name>__d_a.dds` | the plant looks perfect up close and turns into a **solid red cone** further away |

The converter bakes the billboard into `textures\billboard\` and puts it in neither
place, so both copies have to be made. The bake is already in the right format; only
the location and the name differ.

**A billboard is a picture of the mesh, so it is out of date the moment the mesh is
rebuilt.** Nothing warns you: an old billboard lets the conversion pass, the plant
reports good, and at distance it shows the old shape. Eight plants rebuilt to fix
their orientation went on showing eight sideways billboards. After any change to a
plant's mesh, delete its billboard and its converted mesh
(`prebuild\meshes\plants_<brand>`) and convert again.

**A custom plant in the editor, before and after its billboard was published.** The
same patch of a distribution first drew as red cones, then, rebuilt, as plants
standing with their flower spikes up.

![A cluster of red cones in the editor where a custom plant failed to draw](../assets/dressing/custom-plant-red-cones.jpg)

![The same patch with the custom plants standing upright in the editor](../assets/dressing/custom-plant-mullein-standing.jpg)

### Wind

**Sway is on by default and there is nothing to switch on.** Anything whose material
is marked `<PlantMaterial IsFoliage="true" />` sways.
<span class="prov prov-unver">measured</span>

`WindAnimation` is how the game switches sway **off**. Across the 391 shipped plants
and 103 grasses it is set `false` 159 times, on stones, chunks and debris planted
through the plant system, and `true` only 13 times, all of them fireflies and
glowing mushrooms. So:

- a plant that leaves `WindAnimation` out sways
- a rock, log or debris piece planted by a brush needs `WindAnimation="false"`, or
  it waves in the breeze

No file exposes wind strength for vegetation. The `WindFlutter` settings belong to
cloth on vehicles.

## What is not known yet

- whether a packed map carries a custom plant's model and billboard to players
- whether a season's plants draw for a player who does not own that season
- whether the editor drops or re-places a plant that lands inside another's
  `PlantingMinSpacing`
- what `LinkedGrassBrush` does beyond what the shipped brushes show
- which way `Perpendicularity` runs, as watched in the game
- how stable Density subgroup mode is in practice
