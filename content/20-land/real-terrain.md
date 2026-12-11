---
title: Using real-world terrain
part: The land
order: 250
summary: Importing real elevation data, and the surprising amount of design work it does for you.
---

You do not have to invent your landscape. Public survey data gives you the height
of real ground, and a real place has already solved problems that are hard to
solve by hand: where the valleys drain, how steep the slopes sit, and where a road
can climb a hillside.

This page covers where that data comes from, what it does and does not contain,
and the checks that catch the mistakes it makes easy. The second half is about
using real ground as raw material for a map of your own design: laying out the
land, borrowing a waterfall or a canyon from a real place, matching a neighboring
map, and the scenery past the edge.

## Where the data comes from

| source | coverage | resolution | notes |
|---|---|---|---|
| **USGS 3DEP** | United States | `1 m` | bare-earth lidar, no API key. Best by far |
| global terrain tiles (AWS terrarium set) | worldwide | roughly `10` to `30 m` | too coarse for roads to show up |

<span class="prov prov-unver">measured</span>

**Bare-earth** means the survey has had trees and buildings removed, leaving the
ground itself. At `1 m` that is finer than the map's own height grid, which on a
full-size map is `0.5 m` per sample in the built terrain and `2 m` per sample in
the import file.

The 3DEP service refuses very large requests, so a full map is fetched in
pieces of about `2000` pixels each and stitched.
<span class="prov prov-unver">measured</span>

### Fetching it with the toolkit

`fetch_terrain.py` fetches 3DEP for a point, crops it to the map's size and
writes the import file at the size the editor expects. It also reports the Max
height to use and the height step that results.

```
python fetch_terrain.py <lat> <lon> --span 2016 --blocks 84
python fetch_terrain.py <lat> <lon> --span 2016 --blocks 84 --level level_<name> --apply
```

Then open the map in the editor and use **Copy Source Heightmap** to import it.
Read [how terrain works](terrain.html) first: the import replaces the whole
terrain, and a baked terrain file left from a copied map will hide the result.

Outside the United States the toolkit's `expeditions/dem.py` uses the global
tiles instead. That route has not been tested on a map in this guide.

**A real heightmap straight after import.** No roads, paint or plants yet: the shape of the land is all from the elevation data.

![Bare real-world terrain in the editor right after the heightmap import](../assets/land/real-heightmap-imported.jpg)

### Precision follows real elevation

The height format's smallest step grows with height above zero, not with the
map's relief. A map whose ground sits at `1,600` to `1,977 m` above sea level
would be stored with far coarser steps than a valley near sea level if those
heights were kept as they are.
**Lower the floor** so the lowest point of the map sits near zero. That is what
buys precision. <span class="prov prov-unver">measured</span>

## Real terrain already contains its roads

A road is a physical thing: a cut-and-fill bench in the hillside. Bare-earth
lidar measures the ground, so it measures the road as part of it.

That means **the road's design comes with the data.** Its gradient, where the
switchbacks go and how deep it cuts were solved on the ground by whoever built
it. You do not need to invent an alignment for a real place.

It was checked on the Moki Dugway in Utah, by looking only at the elevation for
flat ribbons hemmed in by steep ground (slope under `10` degrees, with more than
`20 m` of relief within `41 m`): <span class="prov prov-unver">measured</span>

| found from elevation alone | documented |
|---|---|
| about `4,065 m` of road | `4,800 m` (3 miles) |
| benches spanning `311 m` of climb | `366 m` (1,200 ft) |

Both within about 15%.

!!! warning "The terrain contains the road, but cannot say which bench it is"
    The same test on a canyon road in Canyonlands, Utah, reported `23,518 m` of road
    against `7,193 m` actually mapped, three times too much. Canyonlands *is*
    benches: mesa tops and rim ledges are natural flat ground between cliffs,
    and they pass the test perfectly. <span class="prov prov-unver">measured</span>

    On benched or mesa country, take the route from mapped road data and use the
    elevation only for height. Detecting benches is a way to find candidates,
    not a way to route.

Road center lines as lines on a map are available from OpenStreetMap or the US
National Map. The toolkit's `fetch_trails.py` pulls tracks from OpenStreetMap and
lays them as [overlays](roads.html), with Flatten on and ApplyOffset off. The
line comes from the mapping, and the height comes from the terrain, because an
overlay has no height of its own.

```
python fetch_trails.py level_<name> <lat> <lon> --span 2016
python fetch_trails.py level_<name> <lat> <lon> --span 2016 --apply
```

**The real switchbacks, driven in the game.** The shelf road and the hairpins below it came with the elevation data; nothing here was sculpted by hand.

![A truck on a narrow shelf road above real switchbacks in the game](../assets/land/real-switchbacks-in-game.jpg)

### Erase the road marks when the roads are yours

Everything above is for **recreating a real place**, where you want its real road. It
turns into a fault when you borrow real ground as the base for a map of your own design.
The survey's road benches, building pads, parking lots, campgrounds, railway cuttings and
logging tracks come along with it. They read as stains in the ground: benches that end at
nothing, in places where you have no road, and they fix a route before you have chosen
one.

For a map with its own road plan:

1. **Scan the whole map for marks before anyone judges the ground.** Use a hillshade and a
   fine-relief picture of all of it (see [look at the whole
   result](terrain.html#look-at-the-whole-result-before-you-call-it-done)), not only the
   places you already suspect.
2. **Erase each mark** by replacing the bench with ground that carries the slope on either
   side across it, and check the patch against its neighbors. A patch that is smoother than
   the ground beside it is its own stain.
3. **Never cut a road bench into the heightmap by script.** Lay roads as
   [overlays](roads.html) on the lines you choose, and let the overlay's own Flatten shape
   the ground at Rebuild.

Skip the first step and the marks get found later, one at a time, by whoever drives the
map. On one mountain valley map the marks were pointed out several times, one place at a
time, before all of them were erased in a single pass over the whole map.
<span class="prov prov-unver">measured</span>

No public tool in this guide finds or erases the marks. When you copy ground from a
neighboring map of your own, a blur of about 40 ft (`12 m`) takes that map's road bench and
pads off the copy. <span class="prov prov-unver">measured</span>

## Getting the orientation right

It is easy to import a real place mirror-imaged, and hard to notice. A valley
looks like a valley either way round. What gives it away is that two layers built
from the same place stop agreeing: the roads no longer sit on the benches in the
ground.

That exact failure happened. The terrain fetch skipped the step that turns a
north-up survey image into the map's frame, while the road fetch applied it, so
terrain and roads were mirror images of each other. Every check on the map passed,
because **each check looked at one layer on its own**. A check of one layer cannot
see a disagreement *between* layers. <span class="prov prov-unver">measured</span>

The check that caught it scores how many road points land on benches found in the
terrain:

| reading | road points on a bench |
|---|---|
| chance | `14.7%` |
| broken map, as built | `10.6%`, worse than chance |
| broken map, flipped east to west | `53.5%` |
| after the fix, as built | `53.7%` |

<span class="prov prov-unver">measured</span>

So: after importing a real place, **overlay the roads on the terrain and confirm
they agree.** In the toolkit:

```
python check_new_map.py <name> --relief <meters>
```

It takes the map name without the `level_` prefix and the relief reported by the
fetch.

!!! warning "Do not trust a compass guess"
    Work out which way round a map is from evidence, such as where a change you
    made shows up in the files, never from an assumption like "west is on the
    left". On one map, the side that had just been edited was at the high-x end,
    the opposite of the obvious guess. <span class="prov prov-unver">measured</span>

## Water is never in the elevation data

The survey gives you the valley, the banks and the full cross-section. It does
not give you a riverbed or a lake bed.

- USGS **hydro-flattening** levels every body of water of `0.8 ha` (2 acres) or
  more to a flat, level surface, by specification.
- The infrared lidar used does not see through water anyway.

On the Buffalo River in Arkansas, the valley came through `142 m` deep with both
bluffs. The water surface varied by `0.092 m` across a `35 x 36 m` patch: a
plane, not a channel. <span class="prov prov-unver">measured</span>

For the water's *course*, the US **National Hydrography Dataset (NHD)** gives
stream center lines, flow direction, connections and lake outlines, which is what
a river object needs. It gives no depth.

For the *bed*, sources exist but cover only some waters:

- USGS inland bathymetry, for selected lakes, rivers and reservoirs
- existing combined land-and-water surveys for a few large lakes, including Lake
  Powell, Lake Tahoe and Crater Lake
- US Army Corps of Engineers sonar surveys
- state natural resource departments, several of which publish lake depth data
- for a reservoir, maps made before the dam. The drowned valley floor is the bed

None of these has been imported into a map in this guide yet. See [rivers, lakes
and waterfalls](water.html) for building the water itself.

## Start from the ground, not from lines

A map layout that starts as roads and creeks drawn on a blank square looks fake however
much the lines wiggle. Real creeks are where the ground drains. Real roads are where the
ground lets a truck climb. A line drawn before the topography has no reason to be where it
is.

The order that works:

1. **Ground.** Ridges, valleys and the fall of the land. A real elevation model is the
   best base.
2. **Drainage.** Creeks fall out of the ground: route them down the lowest path and they
   end up where water would run.
3. **Roads**, routed over that ground by grade and cost. On one climb a least-cost search
   over the real ground gave a 784 ft (`239 m`) road at a 12% mean and 17% steepest grade
   with no cut or fill; the same climb drawn by hand as straight legs was a ruler ramp
   that needed 79 ft (`24 m`) of fill. <span class="prov prov-unver">measured</span>
4. **Places**, sited where the land suits them.

Three rules keep that order honest:

- **Every plan picture shows the topography under every line**, as contours or a
  hillshade. A plan on a blank background cannot be checked.
- **A sketch is a rough draft, not a trace.** Height labels on a painted concept sheet are
  a check on the result, not data: on one sheet the colors contradicted the labels by as
  much as 1,430 ft (`435 m`), and a surface fitted through the labels tilted the whole
  valley until its ponds sat on 50 to 70% slopes.
  <span class="prov prov-unver">measured</span>
- **Erosion is never the fix for bad landforms.** Build the landforms deliberately, then
  the drainage, then the detail, and check each stage in the editor before the next. A
  map that was eroded, then eroded again in place of fixing the landforms, then eroded a
  third time over hand repairs, had to be started over.

The full sequence, from terrain to play test, is on [the order to build a map
in](../00-start/building-order.html).

!!! tip "Make plan pictures that explain themselves"
    Anyone who will draw on or judge a plan works on the image, not on your notes. Put
    everything on the image: two maps side by side (a pale black-and-white one to draw on,
    and one colored by height), every mark labeled with its name and not a letter, a grid,
    and the legend in a strip on the picture. Name a place by its map side and corner
    first ("on the north edge, in the northeast corner, about 1,000 ft in from the east
    edge"); an offset from some other feature is easy to misread as a new location.

## Borrow landforms from real ground

When the map needs a landform its base ground lacks, such as a waterfall, a gorge, a
cliff, a canyon or an island, **transplant one from real 3.3 ft (1 m) lidar.** Do not build it from
a formula.

Shapes made from smooth ramps, noise and lines with a width read as made, however much
noise is added. Every formula landform tried on one mountain valley map was rejected on
sight, in renders or in the editor: a slab cliff with a straight trench for a falls, a bench that came
out as a mesa and then as a quarry scoop, hills with one even profile from toe to ridge,
a flat-topped drum for an island, canyon walls like organ pipes, and a carved canyon that
was a straight sheer ditch. A coarse design grid makes it worse: a landform designed at
13 ft (`4 m`) and enlarged to the map's 1.6 ft (`0.5 m`) grid leaves stair-steps on every
steep wall. The same turned out to be true of lowland: formula valley floors, channels and
leveled yards failed exactly as formula hills did.
<span class="prov prov-unver">measured</span>

The method:

1. **Find real places that have the landform.** Fetch each at `1 m` with
   `fetch_terrain.py`. Large requests are refused, so big areas come in pieces.
2. **Make a candidate sheet**: one panel per place at the same scale, with its name inside
   the panel, and pick from that.
3. **Lay the chosen patch in rigid, at true scale**, without stretching, then blend the
   seam into the map's ground.
4. **Check it** as described under [look at the whole
   result](terrain.html#look-at-the-whole-result-before-you-call-it-done), from the ground
   as well as from above, **before writing it to the tiles**.

Real gorges that have served as sources include the Lower Falls of the Yellowstone in
Wyoming, Palouse Falls in Washington and Malad Gorge in Idaho.

An **island** needs no real island. Cut a real knoll at one contour line and sink it so
that contour becomes the shoreline. **Shores** slope gently into shallow water by default
and are steep only where a steep bank really meets the water.

### What the survey brings along with it

Each of these cost a rejected write. <span class="prov prov-unver">measured</span>

- **Human marks.** The plateau beside a real gorge is often farmland, highway and parking
  lots. Take only the part you need: on one gorge the cut was limited to about 380 ft
  (`115 m`) from the river line, and 180 ft (`55 m`) at the falls, to leave a highway's
  cuttings behind. A railway cutting that a patch edge chopped off square became a
  straight "canal" 50 ft wide and 525 ft long (`15 m` by `160 m`) on the map.
- **Survey seams.** Where two surveys meet, the data can carry a straight scarp, and part
  of an area may hold only coarse 33 ft (10 m) data that comes through as a flat plateau. Blurring
  a seam does not hide it.
- **Flattened water.** A hydro-flattened river above a falls arrives as a dead-flat plate.
- **Row order.** Some stored elevation arrays run south to north. Reading one north-up put
  a river 460 ft (`140 m`) from where it belonged. Check against a known feature, as under
  [getting the orientation right](#getting-the-orientation-right).

### Blending a patch in

- **Match the patch to the map's level at its edge.** A patch that sits high leaves a
  levee along its outline.
- **No hard mask edges.** A patch or a fill cut off along a straight line, a square window
  or a circle leaves exactly that shape in the ground. End a fill on an irregular line, and
  run it back until real ground rises out of it. Smoothing only inside a mask leaves the
  mask's outline as a ring.
- **Blend a large block on one long ramp.** Short fades wobbled with noise made
  worm-shaped ridges along the join.
- **Tie a covering surface to the ground at its rim.** A smooth skin stretched over a
  closed-up canyon left a step 3 to 10 ft (`1` to `3 m`) high along the mask edge until it
  was eased into the ground over about 33 ft (`10 m`).
- **A smooth skin alone is not ground.** A fill made only of a relaxed surface reads as a
  smooth patch and sags at the map border. Adding real small relief borrowed from a clean
  stretch of the same survey (the detail finer than about 65 ft (`20 m`)) made a fill of
  about 77 acres (`31 ha`) read as ground in the plan pictures. Tiling one small patch of relief leaves
  kaleidoscope patterns.
- **Unroll a real channel along a drawn creek only close to the line.** Within about
  230 ft (`70 m`) it worked. Unrolling a whole valley floor around the line folded it into
  radial streaks and rings.
- **Remove a wrong hill by scaling its height above the broad trend of the land.** That
  keeps every spur and makes no new edge. Digging new slopes left straight scarps.
- **Any splice gets a drain check.** One place's canyon laid into another place's ground
  will happily end at a wall.

These are methods, not a public tool: no script in the public repository transplants a
landform.

## Scale a transplanted canyon both ways

A real canyon almost never has the depth your map needs. If you keep its real width and
stretch only the depth to reach your rim, every slope in it is multiplied.

A heightmap draws a wall steeper than about 60 degrees as a stretched, striped curtain.
On one map a real gorge 177 to 240 ft (`54` to `73 m`) deep was cut into ground whose rim
stood much higher, so the same 130 to 230 ft (`40` to `70 m`) slot came out 330 to 660 ft
(`100` to `200 m`) deep, and the walls were striped curtains from end to end.
<span class="prov prov-unver">measured</span>

**Widen the canyon by the same factor you deepen it:**

1. At each point along the river, work out `q = depth needed on the map / real depth`.
2. Smooth `q` along the river. Left raw, it draws straight lines across the gorge. Where
   there is a waterfall, smooth it separately above and below the falls; smoothed across
   the falls it put a hump 33 to 49 ft (`10` to `15 m`) high at the lip.
3. For each map cell, read the survey at a position pulled **toward the river line** by
   `q`. A cell 300 ft from the river on the map reads the survey 300 / `q` ft from the
   river. The canyon comes out `q` times wider and `q` times deeper, with its slopes as
   surveyed.
4. Cap `q` at about `1.5`. If you need more than that, the gorge is the wrong one for the
   site; pick a deeper one.

The same rule runs the other way. A real gorge that is the right depth can be far too wide
for the game: one 370 to 590 ft (`113` to `180 m`) across from rim to rim was far too wide
for the crossing the map was designed around. Measure the width where the player must
cross before choosing the source.

## Ask whether it would happen in nature

Before shaping ground, and whenever something looks wrong, ask: would this happen in
nature, and how would you explain it?

- **Ground beside a creek only goes down the way the creek flows.** Mountains stand beside
  a valley, never across it. On one map a ridge lay across a canyon 1,100 to 1,500 ft
  (`340` to `460 m`) inside the border, 670 to 810 ft (`205` to `247 m`) above the canyon floor on
  both sides. It read as "a mountain cut in half", and five rounds of reshaping the ground
  at the border did nothing, because the fault was never there.
  <span class="prov prov-unver">measured</span>
- **Measure along the whole feature before changing any of it.** Print the ground height
  on both sides of a canyon from its source to its mouth, find the part that cannot be
  natural, and say what it is in one sentence. Then change that.
- **Every cliff needs a cause**: water that cut it, or a shelf of harder rock. A cliff that
  curls round into a second basin with no stream feeding it has none.
- **A step has no end wall.** A bench under a cliff carries on and ramps down, at 20
  degrees or gentler, until it settles onto the hillside.
- **Check this on every waterway after any pass that builds mountains.**

Saber-editor map maker remoh667 teaches the same thing for hand work: the ground beside a
river is a small valley that slopes to the channel, erosion is rounded and never sharp,
nature is not symmetrical, and a road needs a reason for every bend, such as a cliff or a
swamp it has to go round.

## Pick one real reference site and measure it

Numbers for natural terrain should come from a real place you have measured, not from
memory and not from what looks about right. Choose one site that has the kinds of ground
your map needs, fetch it, and measure it. Then hold your own ground to those figures.

One site that suits mountain valley maps is the Beaverhead River and Ruby Valley country
northeast of Dillon, Montana, around `45.2797, -112.5809`: rocky mountainsides, foothills
built by runoff, moraines, fast creeks, and meandering rivers through flats that turn to
marsh. First figures from it, from a 7.5 mile square of 33 ft (10 m) 3DEP data measured in
December 2026: <span class="prov prov-unver">measured</span>

| what | measured |
|---|---|
| valley floor grade along the river | `0.35%`, 18 ft per mile |
| slope of the valley floor, median | `0.5%` |
| slope of the benches and fans, median | `3.1%` |
| grade of gullies on the fans, draining 2 to 600 acres | `2.2` to `2.8%` |
| the same gullies past about 900 acres | `1.5%` |
| closed hollows deeper than 1 ft, valley floor | `3.5` per square mile |
| closed hollows deeper than 1 ft, benches | `6.3` per square mile |

The last two rows are the useful kind of result. A test map that had been through a
scripted weathering pass held about `1,100` closed hollows per square mile. Even allowing
that 33 ft (10 m) data undercounts small hollows, that is ground that does not drain, and nobody
would have known it without the real figure beside it.

Use the site to set how steep a fan is, where creeks begin, how tightly a river meanders,
how flat a marsh is, and how much erosion and deposition a weathering pass is allowed to
do. For chains of lakes joined by streams and water finding its way across bare rock, the
Beartooth Plateau on the Montana and Wyoming line, around `44.9555, -109.5700`, is a
second site worth measuring. No figures from it are in this guide.

## Where two maps meet

When a map joins a neighbor through a gateway, the ground on your side of the shared
border has to be the same country as the ground on theirs.

!!! warning "Never a flat-topped plateau where mountains belong"
    It is easy to read screenshots of the neighbor's entrance as a canyon cross-section,
    build that cross-section, and set it in a shelf or a plateau. If the neighbor's
    entrance is mountains, yours must be mountains. Match the whole landform, not one
    profile through it.

**Measure the neighbor's edge before building anything.** Take the figures from its
terrain, and produce the same figures for your new ground:

| measured on one neighbor's entrance | value |
|---|---|
| share of ground flatter than 6 degrees | `3%` |
| share steeper than 25 degrees | `69%` |
| mean slope | 29 degrees |
| relief within 980 ft (`300 m`) | 540 ft (`165 m`) |

<span class="prov prov-unver">measured</span>

Then build from the edge inward:

1. **Read the neighbor's height profile on its very edge row** and lay the same profile on
   your edge row. Done this way, two edges agreed to within 5 in (`0.12 m`) along the
   1,230 ft (`376 m`) they shared. <span class="prov prov-unver">measured</span>
2. **Build your ground out from that row.** Past the end of the shared stretch, carry on
   with the profile of the neighbor's next edge, folded round the corner.
3. **The continuation across a shared border is a mirror image across the border line.**
   It is not a half turn. Turning the neighbor's ground half round put its tall
   mountainside on the wrong side of the creek and left the gateway spot 240 ft
   (`74 m`) higher than it had to be. <span class="prov prov-unver">measured</span>
4. **Before and after any change near a gateway, print the gateway spot's height** and
   which side of the creek each landform is on.
5. **Read the neighbor's creek level and its tunnel or gate height at the border** so the
   water and the road arrive at the right heights. On one pair of maps the tunnel sat
   117 ft (`35.6 m`) above the creek and 300 ft (`91 m`) to one side of it.

The two maps need not share a zero. On one pair the neighbor's heights were carried across
with a fixed offset of 753 ft (`229.5 m`). Ground copied from the neighbor can also run
out of room: a neighbor's edge that climbs high will pass your map's Max height if you
carry it far enough along your border.

None of the matched borders above has been driven through in the game.
<span class="prov prov-unver">not checked in game</span>

## The map's own edge, and the land beyond it

**Ground climbs toward the border, never falls away.** A map whose edge is lower than its
interior shows the player a low skyline and the end of the world. Raise the edge into
foothills with a broad, uneven rise. remoh667 does the same by hand with a berm round the
whole outside edge: the red boundary markers then spawn inside the hill where no one sees
them, and no one drives up to the line.

Beyond the border the game can draw scenery with **far plane** models: ordinary models
flagged to draw in the background. The base game's sets are four large pieces each, for
example `ariz_farplane_tile_0` to `ariz_farplane_tile_3` and `farplane_sk_01_01` to
`farplane_sk_01_04`, each a mesh of `0.4` to `1.3 MB` with one texture.
<span class="prov prov-unver">measured</span>

!!! danger "A far plane is four models, like the game's own sets"
    The first custom far plane built for a map here was 20 pieces: twelve in a fine band
    by the border and eight beyond, each with its own color texture. Every pack then
    converted 20 textures for every platform at 40 to 75 seconds each, and one pack took
    27 minutes. The base game does the same job with four. **Before designing any set of
    assets, count and measure the base game's equivalent and match its scale.**

A far plane that worked as four models: <span class="prov prov-unver">measured</span>

- **One model per side of the map, mitered at the corners.**
- **A graded grid.** Points 13 ft (`4 m`) apart at the border, widening to about 1,000 ft
  (`300 m`) apart at 1.9 miles (`3 km`) out. That came to `505 x 38` points a side and
  782 KB converted. Splitting into many pieces to keep a fine grid everywhere, under the
  limit of 65,534 vertices a mesh, is what produced the 20.
- **One `4096 x 1024` texture per model**, with its rows following the grid's rows.
- **A class like the game's own**: `<ModelBrand InBackground="true"
  NightLightingShadowsAllowCap="true">` with `Collisions="Dynamic"` on the body, a mesh
  with one material (albedo, normal, shading), no LOD levels, and a `cdt` box collider.
- **Built in map coordinates**, so every piece is placed at position `(0; 0; 0)` with
  direction `(0; 0; 1)` and up `(0; 1; 0)` and needs no fitting.

The ground for it comes from real elevation data covering a much larger area than the map:
33 ft (10 m) data over about 8.7 miles (`14 km`) was enough.

1. Find the map's own window inside the larger scan by matching heights, then cut the map's
   square out of the middle.
2. **Bend the far ground so that on the border it equals the map's edge row exactly.** Take
   the difference between the map's edge and the real ground and carry it outward, fading
   to nothing over about 3,000 ft (`900 m`). Let the fine detail of that difference fade
   within about 160 ft (`50 m`); carried further, every bump on the edge becomes a long
   stripe.
3. Where a neighboring map lies beyond the border, put its real terrain there, in its true
   position.
4. **Background Water** (the terrain properties, one height for the whole map) fills a lake
   that continues past the edge. Turn it on only for the sides the lake touches. Carry the
   shoreline across the border in the direction it has inside the map. Lift any outside
   ground that is lower than the water to just above it, except the lake's own bowl, and
   leave the shore at its real height. Squeezing all low ground upward put a cliff round
   the lake.

!!! warning "Rebuild the far plane whenever a border row changes"
    The far ground is fitted to the map's edge at one moment. After some hand shaping near
    a gateway, one map's edge had risen by up to 105 ft (`32 m`) along 2,375 ft (`724 m`)
    and the far plane no longer met the terrain. Compare the saved edge rows with the far
    ground's edge after any terrain change at the border.

Models of this kind passed the converter and were drawn in the editor. The four-model set
has not been confirmed in a packed map in the game.
<span class="prov prov-unver">not checked in game</span> No public tool in this guide
builds a far plane. For placing models and the `\Media` suffix a custom model needs, see
[models](../30-dressing/models.html).

## Walls a heightmap cannot draw

The heightmap stores one height per point, so a near-vertical wall is a few samples
stretched over a long drop and draws as a plain curtain. A transplanted canyon with the
right shape still needs rock on its walls. That rock is models.

How one map's steep faces were dressed by hand with 134 of the game's large rock models,
measured afterwards: <span class="prov prov-unver">measured</span>

- **Buried deep.** The rocks were sunk a median of about 43 ft (`13 m`) and scaled `2.5`
  to `26` times, on faces of 30 to 85 degrees, so that only faces show.
- **A cliff lining repeats one model.** One or two scales, the same face turned out all
  the way down the slope: `rock_05`, `mossy_rock_02`, `mossy_rock_04`.
- **An outcrop is built up from many pieces** at many scales and rotations, most of them
  tilted: `rock_02_roof`, `rock_03_roof`, `rock_01`, `mossy_rock_01`.
- **Mossy stone near water, plain stone on mountainsides.** The mossy rocks sat a median
  of 82 ft (`25 m`) from a water edge; the plain ones a median of 223 ft (`68 m`).

When a real outcrop is rebuilt as a custom model from photographs, three rules came out of
a pilot in November 2026:

1. **Pinpoint the outcrop on the map first.** A model generated from one photograph at a
   guessed spot and a guessed size of 39 ft (`12 m`) was wrong on both counts: the real
   rock stood elsewhere and was about 89 ft (`27 m`).
2. **Use real photographs from several directions**, not one.
3. **A bend may need several models.** Plan the pieces so neighboring ones overlap and
   share their joining edges, then check on the lidar that the seams meet.

Making and importing the models themselves is covered in [making
models](../30-dressing/making-models.html).

## Terrain generators

A terrain generator's erosion can add believable fine detail to ground that already has
the right landforms. It cannot supply the landforms, as noted above. What was found with
the free editions in November 2026: <span class="prov prov-unver">measured</span>

- **Gaea 2.3.1 Community** builds from a project file written by a script and exports at
  up to `1024` pixels. Larger builds exit with no output. A height image went in and an
  eroded height came out, with flow, wear and deposit maps, in about two seconds.
- **Gaea 3 Community**, then in early access, refused every export.
- **World Machine Basic**: command-line scripting is a paid feature and its project files
  are binary, so it could not be driven from a script.
- An erosion node's mask can hold a valley floor in place. A strong strata-and-erosion
  setting ate the valley floor where a gentle one kept it.
- Check which way up the image goes in. The first guide image sent was flipped north to
  south.

`1024` pixels over a full-size map is about 6.5 ft (`2 m`) a pixel, coarser than the map's
own grid, so a generator pass at that size is for broad weathering only.

## Matching the color of a real place

Satellite imagery providers disagree with each other, a lot, about color. Over
one desert map, four sources gave: <span class="prov prov-unver">measured</span>

| source | hue | reads as |
|---|---|---|
| Google satellite | `11` to `19` | dusty pink |
| ground photographs (Street View) | `60` to `75` | tan |
| USGS NAIP aerial, `1 m` | `72` to `78` | warm tan |
| Esri World Imagery | about `90` | olive tan |

The ground was painted to match the first source and came out about 60 degrees
of hue too pink. Two independent sources, the aerial survey and the ground
photographs, agreed with each other; the provider the map was matched to was the
odd one out.

**One imagery source is not a reference.** Compare several from separate
pipelines, and include photographs taken on the ground.

Lightness and saturation were already right on that map; only the hue was off.
The corrected textures were confirmed in the game files but have not yet been
checked by eye in the editor. More on this in [color and
textures](../30-dressing/colour.html).

## Not yet known

- Whether a matched border between two maps looks continuous when driven through a gateway
  in the game.
- Whether a four-model far plane draws correctly in a packed map.
- The global terrain route outside the United States has not been used for a map
  here.
- No bed data has been imported for a lake or river yet.
- Whether the color correction above looks right in the editor and in game.
- Whether a map with Max height above `512` works.

Read Saber's pages on terrain first:

```
python wiki.py howto terrain
```
