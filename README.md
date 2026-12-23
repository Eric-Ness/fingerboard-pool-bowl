# Fingerboard pool bowl

A 3D-printable swimming-pool bowl for fingerboards, made of sections that fit a 220 × 215 mm print bed. A middle section stretches the pool, and works on its own as a half pipe.

Every piece has a built-in ledge with about 47 mm of flat deck behind the coping, so you can launch up, sit on the edge and drop back in. A fingerboard fits on it sideways.

It uses the connector slots from [TinySkatepark](https://github.com/ToonMeynen/TinySkatepark), so it is designed to join those ramps too.

![Long pool made of four corner sections and two middle halves](images/long-pool.png)

![Square pool beside the half pipe](images/square-pool-and-half-pipe.png)

> **Status: not test-printed yet.** Fit has only been checked in the 3D model. The half pipe is the cheapest setup to try first. Print one, with a connector to test in its slots, and please open an issue to say how it went.

## What to print

| Setup | Size | Pool sections | Middle halves | Connectors | PLA |
|---|---|---|---|---|---|
| Half pipe | 160 × 400 mm | 0 | 2 | 0 | about 416 g |
| Square pool | 400 × 400 mm | 4 | 0 | 4 | about 1.4 kg |
| Long pool | 560 × 400 mm | 4 | 2 | 6 | about 1.85 kg |

The sections are 80 mm tall, plus 1.2 mm of raised coping. The walls have a 79 mm radius, the same as TinySkatepark's 1-unit quarterpipe.

| Part | Time each | PLA each |
|---|---|---|
| Pool section | 9 h 53 min | 354 g |
| Middle half | 5 h 58 min | 208 g |
| Four connectors | 33 min | 9 g |
| Two connectors | 29 min | 4 g |

Times and weights are OrcaSlicer estimates for a Creality K2 SE.

## Print settings

- PLA, 0.4 mm nozzle, 0.20 mm layers, with thinner layers at the bottom of the curve (below)
- 2 walls, 15% infill
- No supports
- A 3 mm brim, and a clean bed: the pool section is 200 × 200 mm and the middle half is 209 × 160 mm, so corners could lift
- Print each part flat side down, as the STL files are laid out

The curve starts almost flat, so 0.20 mm layers leave wide steps there. The ready-sliced pool section and middle half use thinner layers in that part. The STL files don't carry these settings, so add them in your slicer:

| Height | Layer height |
|---|---|
| 0 to 4 mm | 0.20 mm |
| 4 to 16 mm | 0.08 mm |
| 16 to 29.2 mm | 0.12 mm |
| 29.2 mm and up | 0.20 mm |

In OrcaSlicer, right-click the part and choose Height range Modifier. Fine lines will still show near the floor. A light rub with damp 220 grit sandpaper should take off most of what's left.

The files in `gcode/creality-k2-se` are **only for the Creality K2 SE** with PLA and a 0.4 mm nozzle. For any other printer, slice the STL files yourself. Preview any G-code before you print it.

For a white rim, change filament at 74 mm.

## Putting it together

1. Test that a connector slides into a slot before you print everything.
2. Work on a flat table. Stand a connector in one section's slot, then lower the next section straight down over it.
3. The middle halves lock to each other with puzzle-style tabs in the floor.

The half pipe is light on its own and can tip or slide. Tape across the floor seam underneath, and set it on a non-slip mat.

## Will my board fit?

The curve was worked out for a 96 mm board. If the nose and tail tips sit about 18 mm off the table, they should clear the curve by roughly 4 mm. At about 14 mm they only just clear, and may scrape.

## Safety

- **Small parts, choking hazard.** Keep connectors, fingerboards and broken pieces away from children under 3. Count the connectors when you take it apart.
- The ledge has no lip at the back, so a loose board can roll off.
- Take it apart before you lift it. The connectors do not stop a section dropping off.
- An adult should do any trimming with a knife.

This is a hobby design with no safety certification. Check it yourself before giving it to a child.

## Files

| Folder | What it holds |
|---|---|
| `stl` | Models to slice |
| `step` | Solid models to edit in most CAD programs |
| `gcode/creality-k2-se` | Ready-sliced files for one printer |
| `source` | The original parametric design, in Partdown (the text format used by Claude's 3D Builds) |

## Earlier version

The first version had a narrow deck, about 8 mm behind the coping. It is smaller and uses less filament. You can still get it [here](https://github.com/Eric-Ness/fingerboard-pool-bowl/tree/b234c49). Its pieces connect to these, but the decks are different depths, so don't mix the two in one setup.

## Credits and license

The connector and slot shape come from [TinySkatepark](https://www.printables.com/model/105907-tinyskatepark-finger-board-park) by Toon, released on Printables under CC0. Thank you, Toon!

The pool and half pipe were designed with Claude.

Released under [CC0 1.0](LICENSE): use it, change it, share it or sell it, with no credit needed. Remixes are welcome.
