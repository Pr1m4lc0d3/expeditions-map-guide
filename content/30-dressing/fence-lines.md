---
title: Breakable fences and guardrails from a line
part: Dressing the map
order: 325
summary: Lay a fence or guardrail like a road, then let the Fence Lines app turn it into sections trucks can knock down.
---

A fence or guardrail can go on a map two ways, and each has a catch. **As a line** (an
overlay, drawn like a road), it follows your curve and the ground, but it never breaks:
a truck stops dead against it. **As models** placed one section at a time, it breaks,
but a long run means placing and lining up every section by hand.

**Fence Lines** gives you both. You draw the line, and the app replaces it with
breakable sections that follow the same path.

!!! note "How much of this is tested"
    **In a running game:** a breakable fence section has been driven into and knocked
    down, a fence line has stopped a truck, and two of the swing gates have been driven
    through.

    **In the editor:** a run placed by Fence Lines has been looked at for one style, the
    buck-and-rail fence. Its sections ran along the line, stood on the ground and joined
    up. That run was made of whole sections. The steel guardrail line and the curled end
    cap have been seen too.

    **By the game's converter only:** the links (the sections without a far post) for
    all 14 styles, and the timber and log guardrails with their ends. As of December
    2026, runs made of links had not been looked at in the editor or driven into.

    What is still open is listed under [What is not known](#what-is-not-known).

## Why a line can't break

The game breaks a model by its parts. A breakable fence section is built from separate
pieces (a first post, the panel or rail, a far post), each held to the next by a joint
with a breaking strength. A hard enough hit snaps the joint and the piece falls. The
game's own breakable fences work the same way.

An overlay is one mesh stretched along your line and pressed onto the ground. It has
collision, so it stops a truck, but it has no parts and no joints, so nothing on it can
come loose. No setting in its files changes that. To make a line breakable, it has to
be swapped for models.

## What you need

- The **Fences** or **Guardrails** package installed whole. Each one installs the
  Fence Lines app (Start menu) along with the pieces it places. A line whose pieces
  are missing is skipped, with a message naming them.

| Line | Becomes |
|---|---|
| Any of the 11 fence lines (`fence_..._line`) | Breakable fence sections, a post at every joint and at both ends |
| `guardrail_line` (steel W-beam) | Breakable rail sections with a steel end cap on each end |
| `guardrail_timber_line` | Breakable timber rail with the turned-down timber end on each end |
| `guardrail_log_line` | Breakable log rail with the sloping log end on each end |
| The two stone wall lines | Left as lines: stone is built not to break |

## Drawing a line that converts well

- **Draw in the direction you mean.** A style that leans one way, such as barbed wire
  on angled arms, leans to one side of the line. Drawing the line the other way round
  flips it.
- **A line stops on its last whole section**, so in the editor it can end up to one
  section short of your last point. Fence Lines measures from the line's points, not
  from where the drawn line stopped, and ends its run within half a section of the last
  point.
- **Leave a gap where a gate goes.** End one line and start another; the app places
  no gates.
- **Keep the line off the road's true edge.** A road is a curve as wide as its class
  says, not the straight lines between its points; see [The road is a curve, and as
  wide as its class says](../20-land/roads.html#the-road-is-a-curve-and-as-wide-as-its-class-says).
- **Fence what needs fencing.** A fence holds stock in or marks a yard. A fence that
  rings nothing reads as decoration.

## Making a line breakable

1. Draw the line in the editor, from the **overlay** list, the way you would draw a road.
   You can draw as many lines as you like, in any styles, on any of your maps.
2. **Rebuild terrain and save** the map. The app stands its sections on the saved ground.
3. **Close the editor.** The editor keeps the map in memory, and a save after the app
   runs would write the old version back over its work. The app refuses to run while
   the editor is open.
4. Run **Fence Lines**. It lists every saved map with a fence or guardrail line and
   how many sections each will get, asks once, and places them.
5. Open the map and click **Rebuild terrain**.

Do not skip the last step. Until the terrain is rebuilt, the hidden line is still drawn
on top of the new sections, and every joint looks as if it has two fences in it.

The line is now a chain of sections standing on the ground. A curve becomes short
straight sections, each one post spacing long, `9.8 ft (3 m)`, or `12.5 ft (3.81 m)` for
the steel W-beam, tilted to the slope under its two posts, the way a real fence crosses
a bend. The run stops on the last whole section, within half a section of where your
line ends.

The line itself is hidden, not deleted, so you can change the fence later.

## Checking a finished run

Look at it in the editor after the rebuild, then drive into it in a game:

- **Along the line, not across it.** Every section should run the way you drew.
- **One post at every joint**, and a post at both ends of the run.
- **Feet on the ground** at both posts of every section, on slopes too.
- **The line is gone.** If a second fence still shows through the sections, rebuild
  the terrain again.
- **Guardrail ends** turn down or curl away from the rail at both ends of the run.
- **In a game**, hit a section. It should come apart and let the truck through.

If something is off, send the app's output to a folder and read it without touching the
map:

```
"Fence Lines.exe" --out C:\some\folder
```

That writes the sections file there and changes nothing in the map.

## Changing a fence afterwards

Move or reshape the hidden line (the toolbar's **Show all overlays** highlights hidden
overlays in blue), save, close the editor, and run Fence Lines again. It replaces that
fence; it never adds a second one.

If you reshape the ground under a fence, run it again as well. The sections were stood
on the ground as it was.

## Steel guardrail ends

The steel W-beam gets **curled** ends. For the hazard or chevron plates instead, run
the app from a command prompt in its folder:

```
"Fence Lines.exe" --cap hazard
"Fence Lines.exe" --cap chevron
```

To convert one map only, add `--level` and the map's folder name, for example
`--level level_my_map`. Add `--yes` to place without being asked.

An end cap is a cap only: no rail and no post of its own. Its origin is the foot of the
run's last post, which carries it. The same hazard and chevron caps serve the timber and
log rails if you place them by hand.

## How the sections join

Each style has two section models. The **link** (`_bay`) is a section without its far
post. The whole **section** (`_break`) has a post at both ends. A run is links, end to
end, closed by one whole section, so every joint has exactly one post and the run
ends on a post. Placing whole sections end to end would stand two posts on every
joint.

You can place either model by hand as well; both break.

## What the app writes

Two things change in the map's folder under `Media\prebuild`:

- A new file, `subgroups\Model_<line name> sections.xml`, holding every section as a
  placed model. Running the app again replaces this file.
- In each line's own file under `data\Overlay`, `isInvisible="false"` becomes
  `isInvisible="true"`.

Both are written with bare `LF` line endings. The editor silently ignores a group file
saved with Windows `CRLF` endings, so if you edit one by hand, keep them. Each section's
model name carries `\Media`, as every custom model does on a map.

Once you move sections by hand and save, that group is your work. A later run of the app
on the same line replaces it.

## Gates

Fence Lines does not place gates. Leave a gap in the line and place a gate from the
**Swing Gates** package by hand. A gate is `13 ft (4 m)` between its posts. The light
gates are one leaf across the whole opening; the solid ones are a pair of leaves that
swing away to each side.

Two have been driven through in a running game, a pair and a single: the leaves swing,
the posts hold, and they close behind the truck. The other five are built the same way
and have not been driven. The posts are fixed and do not break.

## Building your own breakable section

Fence Lines places only the styles in the two packages. If you build your own
breakable fence to place by hand, this is the pattern that broke in a game, taken from
the game's own `fence_01`:

- A skinned mesh on four bones: a root, the first post, the panel or rail as a child
  of the first post, and the far post as a child of the root. Each bone has its own
  collision mesh named `cdt_<bone>`.
- In the class, the root has no mass, each part is a body, and each is held by a
  `Fixed` constraint with a `BreakOffThreshold`. The model is marked `Fence="true"`.
- Set `Instanced="false"`. An instanced model is packed into the map's scene file,
  where the [after-pack fix](making-models.html#after-every-pack-terrain) cannot rename
  it.
- A link is the same model without the far post's bone.

[Making your own overlays](../20-land/making-overlays.html#a-geometric-overlay) covers
the line that goes with it.

## What is not known

- **Whether the hidden line still blocks trucks.** A visible line does. If a hidden one
  does too, the sections in front of it would break and the truck would still stop. It
  has not been tested. If a run doesn't let trucks through, delete the line in the
  editor after converting it; you lose the easy re-run.
- **Which way the guardrail ends face at the start of a run.** The app turns the start
  cap round and uses the opposite hand from the end cap. That was worked out from the
  models and has not been looked at in the editor.
- **Runs made of links** have not been looked at in the editor or driven into. Only a
  run of whole sections, in one style, has been seen.
- **The timber and log guardrails and their ends** have passed the converter and have
  not been seen in the editor or a game. The stone walls' collision has not been
  checked in a game.
- **A long steel guardrail line** once lost large stretches after a Rebuild terrain and
  later drew whole. The cause was never found.
