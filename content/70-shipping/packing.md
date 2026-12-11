---
title: Packing your map
part: Shipping
order: 710
summary: What packing actually does, how long it takes and how to tell it from a hang, what it changes behind your back, and the steps to run after every pack.
---

# Packing your map

The game never reads your source files. It reads **paks**: the archives in
`Documents\My Games\Expeditions\Media\Mods\`. Packing is the step that turns the
map you edit into the files the game loads, and the same is true of a custom
module, specialist or item.

The flow runs one way. You edit the source, you pack, the game reads the pak.
Nothing in the pak flows back into your source, so a fix made only in the pak is
lost the next time you pack.

The whole routine, each step explained below:

1. [Before you pack](#before-you-pack): free disk space, the source checked.
2. Pack terrain, and [let it finish](#what-the-editor-does-during-pack-and-how-long-it-takes).
3. Close the editor and the game, then run the
   [after-pack fix](#after-every-pack-the-fix-then-the-check).
4. Run `check_pack.py`.
5. Start the game and test [on a test save slot](#testing-without-losing-your-save).

## What the pack produces

### A map

Pack a map with the editor's **Pack terrain** button. Saber's documentation
describes two sets of output:

- **`.pak` files**, for playing the map yourself. They are copied into
  `Media\Mods\` automatically.
- **`.zip` files**, for uploading to mod.io. They go to `Media\levels\`.

There are several files because the game runs on several platforms. A packed
map on disk looks like this:

```
Media\Mods\
    level_<Map>.pak                    the map itself
    level_<Map>_pc.pak                 one pak per platform
    level_<Map>_nx64.pak
    level_<Map>_playstation_4.pak
    level_<Map>_playstation_5.pak
    level_<Map>_xbox_one.pak
    level_<Map>_xbox_series.pak
Media\levels\
    level_<Map>_pc.zip                 one zip per platform, for mod.io
    level_<Map>_nx64.zip               ... and four more
```

Each platform zip holds the main map pak and that platform's pak. The main pak
holds the map's settings as readable JSON (`zone_settings.json`,
`objective_settings.json`, `level_desc.json` and others), the compiled scene in
`[scene]/`, the terrain textures, and any store art.

**Restart the game after packing.** It looks for new paks only at launch. A map
needs at least one Expedition and one Deploy zone to load; see
[A map that loads](../00-start/map-that-loads.html).

### A custom module, specialist or item

These are packed from the **EXP MODs creation** dialog with **File > Pack**,
not with Pack terrain. The paks go to the root of `Media\Mods\`. For a base
module, Saber's documentation puts the zips in the module's own folder there.

For a base module the toolkit's `pack_fob_module.py` does the same job without
the editor, and avoids its traps (below). It writes
`BaseUpgradeDesc_<name>.pak` and a `BaseUpgradeDesc_<name>_pc.pak` carrying the
textures. The whole module process is on
[Custom FOB modules](../60-custom/fob-modules.html).

## Before you pack

A pack is long and cannot be resumed, so remove the reasons for a second one
first.

- **Check free disk space.** The pack writes a full set of paks and six upload
  zips, and converts textures into the `prebuild` folder on the way. A disk that
  fills mid-write leaves a cut-off pak or an empty converted file, and neither
  announces itself; see [A full disk](#a-full-disk-cuts-files-short).
- **Check the objective layer against the source.**
  `python check_objectives.py <level>` does it in a second.
- **If a tool edited the map while the editor was closed, answer No to the
  backup prompt.** On opening, the editor may ask "You have backup for this
  level, would you like to load it?". That backup is its own autosave from
  before the outside edit. Loading it puts the old overlays and subgroup files
  back on top of the new ones, and the map you pack is the reverted one. This
  was seen on a map whose road and rock edits came back undone.
- **Rebuild terrain after any height change made outside the editor.** The
  editor draws the terrain it last built until you click Rebuild Terrain, while
  paint is rebuilt on opening, so new paint appears on old ground. Judge the
  ground only after a rebuild, and save.
- **Remove plant layers that grow nothing.** Every distribution layer is a set
  of `dstr_*.tga` files, about 4 MB per terrain tile whatever it holds, so
  about 65 MB on a 16-tile map. Twenty-one empty layers on one map cost
  1.37 GB of project size (measured November 2026). A layer with no pixel above
  128 grows nothing; delete the layer and its Distribution entry together.
- **Do not clean out "unused" custom models without checking every map.** A
  model missing from `Media` is missing from the next pack of every map that
  places it. One cleanup that kept only the models of two maps broke three
  others. Before and after any cleanup of `Media`, compare the custom models
  each map places (the `Brand="<name>\Media"` entries in its Model XML files)
  with what is installed. `list_installed_models.py` prints the installed
  side.

## What the editor does during Pack, and how long it takes

Measured in December 2026, packing a large map with many custom models that
carry 4K textures. The editor works through four jobs, in this order:

1. **It writes the level data** to `Media\levels\<map>\`.
2. **It converts every custom texture the map uses, one at a time.** For each
   texture it runs `ResourceConverter.exe` and `TextureConverter.exe` from the
   game's `Bin` folder: ASTC 6x6 compression, 9 mip levels, encoded on the CPU.
   One 4K texture takes about 1 to 4 minutes. Each result is cached as
   `prebuild\textures\pct\*.pct`, so the next pack skips every texture that has
   not changed.
3. **It writes the pak files into `Media\Mods\`** (eight on that map). They sit
   at 0 bytes until the very end.
4. **It writes one upload zip per platform** into `Media\levels\`, about 3
   minutes each.

On that map the first pack took about **80 minutes**. Other maps built for this
guide have packed in about 25 minutes; even without a texture to convert, the
pack writes output for six platforms, not one. A later pack skips every texture
whose converted copy is already cached.

**A long pack is not a hang.** For the whole of that 80 minutes the editor
window said "not responding" and its progress stayed on stage 7.

### Working or frozen: how to tell

The toolkit's `pack_watch.py` (in `map-tools`) takes these readings for you and
changes nothing:

```
python pack_watch.py <level>            watch until the pack is finished (Ctrl+C to stop)
python pack_watch.py <level> --once     one reading, then exit
```

Each reading shows whether the editor and the converters are running, the
editor's CPU seconds (rising means working), how many `.pct` files exist and
how old the newest is, and the size of each pak. It prints `PACK FINISHED` when
every pak has a size and opens as a zip.

The same signs by hand:

| Look at | Working | Frozen |
|---|---|---|
| Task Manager, the editor's **CPU time** | keeps rising | stands still |
| Task Manager, the editor's **I/O write bytes** | keeps rising | stands still |
| `Media\prebuild\textures\pct\` | new `.pct` files keep appearing | nothing new for many minutes |
| Task Manager, process list | `ResourceConverter.exe` or `TextureConverter.exe` come and go | neither runs |

Add the CPU time and I/O write bytes columns in Task Manager's Details tab.
Check twice, a few minutes apart, and compare.

!!! danger "Do not kill the editor during a pack"
    The window title and the stuck stage number say nothing. The paks are
    0 bytes until the last step, so a pack that is ended early leaves nothing
    usable and the next one starts the pak and zip stages over. Only the
    converted textures are kept.

!!! note "The game will not launch while a pack converts textures"
    On the Epic Games version, the launcher counts every `ResourceConverter.exe`
    or `TextureConverter.exe` started from the game's `Bin` folder as the game
    running. While one runs, pressing Launch does nothing. It clears the moment
    the last converter ends. Read from the launcher's log in November 2026. Any
    tool that converts textures with the game's converters has the same effect,
    so do not start a batch conversion when you are about to play.

### Why this shapes the way you work

Every test in the game costs a pack, so a trial-and-error loop costs half an
hour or more per attempt. Catch mistakes before you pack, against the source.

Saber's own validator writes `base\logs\ModMapError.txt` at pack time, which is
too late to save the pack, and on this project it has been empty every time it
was read.

## After every pack: the fix, then the check

The pack is not finished when the editor says so. Two commands follow it, every
time.

<div class="step"><div class="n">1</div><div>

### Close the editor and the game

The fix rewrites the packed map. A running game keeps using the pak it already
opened, and the fix will not write while the file is in use.

</div></div>

<div class="step"><div class="n">2</div><div>

### Run the after-pack fix once

```
python after_pack.py --check     dry run: shows what it would rename, writes nothing
python after_pack.py             fix every map in your Mods folder
python after_pack.py level_my_map     just one map
```

It renames custom models and custom road overlays in the packed map to the
names the game looks up, corrects links to other maps, and refreshes any
installed region. Why each is needed is on
[Custom models in a map](../30-dressing/models.html#custom-models-in-a-map-the-step-after-every-pack)
and [Gateways between maps](../40-zones/gateways.html).

**Read the whole output, not the last lines.** When the game is
still open the fix refuses: it prints a line starting `REFUS` for the map and
then finishes normally with 0 paks rewritten. Close the editor as well before you run it. The ending looks the same as a
run that had nothing to do. A refused run leaves the map exactly as the pack
wrote it, and a map with custom models then
[drops back to the menu](troubleshooting.html#a-map-with-a-custom-model-drops-back-to-the-menu).

It is safe to run twice. A map that is already fixed, or that has no custom
models, is reported and left alone.

</div></div>

<div class="step"><div class="n">3</div><div>

### Check the pack

```
python check_pack.py <Level>
python check_objectives.py <Level> --pak
```

`check_pack.py` compares the packed map with your source and reports, on one
screen:

- how many zones have properties in the source and in the pak, and says plainly
  if the pack dropped any
- construction zones that existed in the source and are missing from the pak
- zone names missing from the compiled scene, deploy zones first
- zone references that point at nothing, which is what hangs the Deploy screen
- free-roam stages with an empty map field, which makes the game load a
  different map

It ends with `OK - the pack preserved everything` or `NOT OK - see above`. If the
pack dropped the zone properties, `--restore-source` copies a known-good
snapshot of the zone files back over the source so you can pack again; pass
the snapshot folder with `--snapshot`.

`check_pack.py` knows nothing about custom models. A map can pass it and still
drop to the menu because step 2 was skipped.

</div></div>

For a module, run `check_fob_module.py` on the folder or the pak. To check only
the bytes of any pak against the rules below:

```
python expeditions_oracle.py pak <file.pak>
```

!!! warning "A clean check is not a working map"
    These checks catch the failures that are known. The game is the test.

## What the pack rewrites behind your back

This is the part that matters. The pack is not a plain copy, and several things
come out different from what you put in. None of them announces itself.

### Zone properties can come back empty

The editor's pack has twice written a skeleton `zone_settings.json`, silently
dropping **every zone property on the map**: loot, deploy, recovery and the
bridge construction zones. Zone names survive, because they come from the
objects in your scene, but the settings attached to them are gone. The file is
still valid JSON and the map still loads. Why it happens is not known.

The fix is to restore the properties in the **source** and pack again. See
[My zone settings vanished](troubleshooting.html#my-zone-settings-vanished).

### Zone names are baked in and cannot be changed afterwards

A packed map holds each zone's name twice: in the editable
`zone_settings.json`, and in `[scene]/data_for_ssl.bin`, which is compiled at
pack time and cannot be edited. The two must match exactly.

Rename zones in a packed map and the names no longer match the compiled scene.
If one of them is a deploy zone, the Deploy screen builds empty and the game
hangs, with no popup, no log line and no crash dump. Fix zone names in the
source, before packing.

This collides with a second rule. The editor matches settings to your scene by
name, and scene names may contain spaces; the game splits item references on
spaces, so a zone that holds items cannot have one. See
[Loot and deliveries do nothing](troubleshooting.html#loot-and-deliveries-do-nothing).

### An invalid type is emptied, not rejected

A descriptor with an invalid `$type` is silently nulled at pack time. The source
looks right and the pak holds nothing. If a fix seems to have no
effect, compare the packed file with the source before anything else.

### A module pack can swallow its own output

The editor packs a module from its folder, and it writes its platform zips into
that same folder. The next pack sweeps those zips into the new pak, and the zips
built around it grow again. One measured pack took a module pak from 2.4 MB to
73 MB. Nothing errors and the module keeps working.

**Delete the platform zips from the module folder before every pack.** The pack
rebuilds them, so nothing is lost. `check_fob_module.py` reports zips in the
folder as a warning and zips inside the pak as an error.
`pack_fob_module.py` packs only what belongs in the pak, so it cannot do this.

### Custom models come out under a name the game cannot find

If your map has any model of your own on it, the packed map will drop back to the
main menu every time it loads, with no error. The game registers the model under one
name and looks it up under another. The fix is to rename the model in the packed map
after every pack, which is what the
[after-pack fix](#after-every-pack-the-fix-then-the-check) does; the reason is in
[Custom models in a map](../30-dressing/models.html#custom-models-in-a-map-the-step-after-every-pack).
A custom road overlay has the same fault and shows as a leveled roadbed with no
pavement on it.

### Links to another map lose their prefix

The pack writes a reference to another custom map as `level_<name>`, a level
that does not exist once the map is installed as `mod_level_<name>`. The
after-pack fix corrects these too. See
[Gateways between maps](../40-zones/gateways.html).

## Testing without losing your save

A test in the game uses your real profile unless you arrange otherwise. Three
rules, each learned from a loss.

**Test on a spare save slot, never the first one.** The first slot is
`CompleteSave.dat`; the second is `CompleteSave1.dat`, then `CompleteSave2.dat`
and `CompleteSave3.dat`. A test that needs a new game, started in the first
slot, replaces your real game with a new one: one main save went from 240 KB to
41 KB that way and everything played since the last backup was gone. Copy the
whole save folder somewhere safe before a test run, and look at
`CompleteSave.dat`'s size after it.

**If a test breaks the main save, stop and repair that first.** Moving on in a
test slot leaves the real game broken. Keep every backup until the save is
confirmed working again.

**Never move your Mods folder aside to "isolate" a test.** A save remembers the
mod items it holds. With the item's mod gone, loading a map whose storage holds
one freezes, and the crash dump in `base\ssl_crash_dump` names
`CreateInventoryItem`. Seen when 95 mods were set aside for one model test;
putting them back was the fix.

A save slot isolates save data only. Installed mods load for the whole game, in
every slot, so a test slot cannot stand in for "this mod is not installed". To
test a missing mod, make the game look up a name that no installed mod has, for
example a made-up class name.

!!! warning "Do not try out a tool by running it with `--help`"
    A script that parses no arguments ignores `--help` and simply runs. One such
    run rewrote a map's objective and zone settings from a built-in default.
    Read a tool's usage text in the file, or use its dry-run switch, before the
    first run on a map you care about.

## Changing a packed file

The right fix is in the source, followed by a fresh pack. A change made only in
the pak works for one test and disappears at the next pack.

When a single test justifies it, change one member in place with
`patch_member.py` or `pak_splice.py`. Both copy the original pak byte for byte
and replace only the member you name.

!!! danger "Never write a pak while the game is running"
    A running game keeps using the pak it already opened. The write appears to
    succeed, the session plays on with the old content, and whatever you
    conclude gets credited to the wrong version. `pak_splice.py` refuses to run
    while the game is open.

### What has to be closed for what

| You are doing | Editor | Game |
|---|---|---|
| Pack terrain | open, it does the work | cannot launch until the texture conversion ends |
| The after-pack fix | closed | closed |
| Changing a member of a packed map | closed | closed |
| Editing map source files with a tool | closed, then answer No to the backup prompt | either |
| Updating an installed model's texture, material or class XML | may stay open | closed |

The last row was done once with the editor open, for a glow map added to 14
installed models: replace the texture and the mesh XML, delete the model's
converted copy in `Media\prebuild\meshes`, then Rebuild terrain in the editor to
load the new version. A full reimport of a model is still done with the editor
closed.

## Rules for any tool that writes a pak

A pak is an ordinary ZIP archive, but the game is stricter about it than any
zip tool:

| Rule | What breaks |
|---|---|
| Map paks are **STORED** (uncompressed); mod paks are **DEFLATE** | rebuilding a map pak produces one the game will not list |
| No **extra field** in any entry's local header | the game drops that entry; a 36-byte NTFS timestamp block is enough |
| Do not re-encode a map pak; splice the changed member | a rebuilt map pak is refused even when it looks identical |
| Write to a temporary name, check it, then swap it in | a write that is interrupted leaves a cut-off pak in place of the good one |
| One writer per pak at a time | two tools writing one pak: the last one wins and the other's change is gone |
| Never rewrite `initial.pak` whole | the game crashes at load; see below |

The extra-field trap catches Python's `zipfile` in particular: copying an
entry's `extra` writes it into the local header as well as the directory, and
`zipfile` only ever shows you the directory. `pack_fob_module.py` builds every
entry fresh and walks the local headers to check.

The editor pads paks with zeros to a multiple of 4096 bytes. For a mod pak that
padding does not matter: the mod paks confirmed working in game are plain
unpadded zips.

### Write to a temporary name, then swap

Write the new pak beside the old one under a temporary name, open it and check
the member count, and only then replace the live file. A leftover temporary
file next to a pak after a failed run is then a complete recovery copy.
`pak_splice.py` works this way. A tool that writes straight over the live pak
turns any interruption into a broken mod.

Keep a copy of a pak you are about to change until the result has been seen
working in the game.

### A full disk cuts files short

Two failures were traced to a full system drive in November 2026, and neither
gave an error at the time.

**A truncated pak.** A 283 MB pak written with the drive 99% full was cut off
before its end record. To detect it, open the pak as a zip: a truncated one
will not open at all, because the directory at the end of the file is missing.
Most of it can be salvaged. Every complete entry is still readable by walking
the local headers from the start of the file (each begins with the bytes
`PK\x03\x04`) and checking its CRC; the rest comes from your last copy.

**Empty converted files.** With 0 MB free, the converter wrote 0-byte meshes
and textures into `Media\prebuild`. The editor does not convert a model again
when its converted file exists, so it loaded the empty ones and crashed when the
model library was opened. After any disk-full event, search `Media\prebuild`
for 0-byte files and delete them with the editor closed; the editor converts
those models again.

### Never rewrite `initial.pak` whole

Proven in November 2026: a tool that rebuilt the game's `initial.pak` with a zip
writer, changing two bytes of content, produced a file that passed a zip test
with all 7,989 members reading clean. The game crashed about 12 seconds into
loading on every launch and the editor froze on startup. Putting the two bytes
back did not help, because the file kept its rewritten layout. Only a
byte-for-byte copy of the saved original fixed it. Why the game rejects the
rewritten layout is not known.

So for a game pak: patch bytes in place at the same length, or splice the one
member, and keep a byte-identical copy of the original to go back to. Restore
by copying that file, never by running the tool in reverse. If several tools
patch different members of the same pak, restore only the member yours changed,
or you erase the others' work.

## Distributing a finished map

Upload the zips from `Media\levels\` to mod.io. Saber's instructions: upload
**each platform's zip as a separate file**, and tick that file's platform on the
same page. A wrong platform tick produces no error.

**Upload all six platforms.** mod.io serves each platform its own file, so a
map uploaded for Windows only never reaches console players. Console files wait
in Saber's review, and until they pass the mod's page lists only Windows. To
confirm the uploads arrived, look at the mod's file list, not its platform
list. The one exception is anything that depends on a patched game file, such
as [delivering a custom item](../60-custom/items.html#delivering-a-custom-item):
that is PC only.

The after-pack fix changes only `level_<Map>.pak` in `Media\Mods\`. It does not
touch the platform paks or the upload zips. How a map with custom models
behaves once it is installed from mod.io has not been checked; see "Not yet
known" on
[Custom models in a map](../30-dressing/models.html#custom-models-in-a-map-the-step-after-every-pack).

!!! danger "Never rebuild the distribution zip with a general-purpose zip tool"
    Upload the zips exactly as the pack wrote them. A map distribution zip that
    was rebuilt once stopped the map listing in the game. The zip's byte layout
    matters, not only its contents: no extra fields in either header, and the
    compression of each member as the editor wrote it.

To change a published map, change the source and pack again. That produces a
fresh, matching set of paks and zips.
