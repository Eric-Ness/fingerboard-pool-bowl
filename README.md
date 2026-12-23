# Fingerboard pool bowl

A 3D-printable fingerboard park that locks together: a swimming-pool bowl, half pipe, spine ramp, outside corner, wave, euro gap and rail. Every part fits a 220 × 215 mm print bed.

The floors share one pattern of puzzle tabs, so flat pieces can join most of the set. The pool, half pipe and outside corner have a built-in ledge to sit on before dropping back in.

It also uses the connector slots from [TinySkatepark](https://github.com/ToonMeynen/TinySkatepark), so it is designed to join those ramps too.

![Long pool made of four pool sections and two middle halves](images/long-pool.png)

> **Status: not test-printed yet.** Fit has only been checked in the 3D model. Print the floor keys and `flat-80` first. They take about an hour and show how the floor tabs fit. Please open an issue to say how it went.

## What you can build

| Setup | Parts | Connectors |
|---|---|---|
| Half pipe, 160 × 400 mm | 2 middle halves | 0 |
| Square pool, 400 × 400 mm | 4 pool sections | 4 |
| Long pool, 560 × 400 mm | 4 pool sections, 2 middle halves | 6 |
| Spine run, 160 × 760 mm | 1 spine ramp, 2 middle halves, 2 `flat-160` | 0 |
| Outside corner | 1 outside corner, 2 floor keys, 2 middle halves, flats around the edge | 2 |
| Small wave | 2 wave turns, 2 wave ends | 6 |
| Wave joined to a pool or half pipe ledge | 1 wave climb, 2 wave turns, 1 wave end | 8 |
| Street line, 576 × 216 mm | Euro gap launch and landing, rail and rail tile, 1 `flat-200`, both edge strip plates | 0 |

### Outside corner

Two half pipe sides face away from each other, and the corner carries the curve around the outside. A pool section fits on either side too, for an S-shaped wall.

![Outside corner with half pipe sides and flats locked around it](images/outside-corner.png)

### Spine run

![Spine ramp between two half pipe sides, with flats](images/spine-run.png)

### Wave

The same turn piece bends left or right. The climb slopes up to the ledge of the pool or half pipe.

![Wave with flats, joined to a pool section](images/wave.png)

### Street line

The euro gap has a 28 mm launch, a 40 mm gap and a 34 mm landing. The rail is 32 mm above the floor. Edge strips slope from the floor down to the table.

![Euro gap, rail and edge strips](images/street-line.png)

## Parts

| Part | G-code file | Time | PLA |
|---|---|---|---|
| Pool section | `pool-section_print-4` | 9 h 48 min | 354 g |
| Middle half | `middle-half_print-2` | 6 h | 209 g |
| Outside corner | `outside-corner` | 4 h 51 min | 171 g |
| Two floor keys | `floor-keys_x2` | 7 min | 1 g |
| Spine ramp | `spine-ramp` | 5 h 30 min | 209 g |
| Wave turn | `wave-turn` | 7 h 19 min | 232 g |
| Wave end | `wave-end` | 4 h 30 min | 123 g |
| Wave climb | `wave-climb` | 8 h | 240 g |
| Euro gap launch | `euro-gap-launch` | 2 h 21 min | 88 g |
| Euro gap landing | `euro-gap-landing` | 4 h 39 min | 195 g |
| Rail tile | `rail-tile` | 1 h 20 min | 42 g |
| Rail | `rail` | 24 min | 12 g |
| Two 160 × 80 mm flats | `flat-160_x2` | 2 h | 65 g |
| Two 200 × 80 mm flats | `flat-200_x2` | 2 h 25 min | 80 g |
| Two 80 × 80 mm flats | `flat-80_x2` | 1 h 5 min | 34 g |
| Edge strips: 2 × 200, 2 × 160 and 2 × 80 mm | `edge-strips_plate-1` | 2 h 29 min | 54 g |
| Edge strips: 2 × 80 mm and 4 corners | `edge-strips_plate-2` | 1 h 39 min | 35 g |
| Four connectors | `connectors_x4` | 33 min | 9 g |
| Two connectors | `connectors_x2` | 29 min | 4 g |

Times and weights are OrcaSlicer estimates for one run on a Creality K2 SE.

## Print settings

- PLA, 0.4 mm nozzle, 0.20 mm layers, with thinner layers on the curves and slopes (below)
- 2 walls and 15% infill. For the rail, 3 walls and 30% infill
- No supports
- A 1.5 to 3 mm brim, and a clean bed: the big parts nearly fill it, so corners could lift
- Print each part as the STL is laid out. The rail lies on its side, so its layers run along the bar

Curves and slopes that start almost flat show wide steps at 0.20 mm. The ready-sliced files use thinner layers there. The STL files don't carry these settings, so add them in your slicer:

| Part | Height | Layer height |
|---|---|---|
| Pool, half pipe, spine, outside corner and wave parts | 4 to 16 mm | 0.08 mm |
| The same parts | 16 to 29.2 mm | 0.12 mm |
| Wave climb, as well as the two above | 48 mm and up | 0.10 mm |
| Euro gap launch and landing | 4 mm and up | 0.12 mm |
| Edge strips and corners | 0.8 mm and up | 0.10 mm |

In OrcaSlicer, right-click the part and choose Height range Modifier. Fine lines will still show near the floor. A light rub with damp 220 grit sandpaper should take off most of what's left.

The files in `gcode/creality-k2-se` are **only for the Creality K2 SE** with PLA and a 0.4 mm nozzle. For any other printer, slice the STL files yourself. Preview any G-code before you print it.

## Putting it together

1. Test that a floor key slides into a flat's socket, and a connector into a wall slot, before you print everything.
2. Work on a flat table. Stand a connector in one part's slot, line up the floor tabs, then lower the next part straight down over it.
3. One straight side of the outside corner has only sockets. Press the two floor keys into the second and fourth sockets, counting from the outer edge, before you add the part on that side.
4. Wave parts join each other with two connectors at each joint. Their outer edges lock to flats.
5. An adult should press the rail into its tile.

Set everything on a non-slip mat. The half pipe is light on its own and can tip or slide.

What doesn't lock with floor tabs: wave parts to each other, and the original TinySkatepark pieces. There is no edge strip for inside corners.

## Will my board fit?

The curves were worked out for a 96 mm board. If the nose and tail tips sit about 18 mm off the table, they should clear by a few millimetres. At about 14 mm they only just clear, and may scrape.

## Safety

- **Small parts, choking hazard.** Keep connectors, floor keys, the rail, edge strips, fingerboards and broken pieces away from children under 3. Count the small parts when you take it apart.
- The rail is only meant for a fingerboard. Leaning on it could snap it and leave sharp edges.
- The outer edge of the edge strips is thin. Sand it if it feels sharp.
- Ledges and the top of the wave have no lip, so a loose board can roll off.
- Take it apart before you lift it. The connectors and tabs do not stop a part dropping off.
- An adult should do any trimming with a knife.

This is a hobby design with no safety certification. Tipping, sliding and strength have not been tested on a real print. Check it yourself before giving it to a child.

## Files

| Folder | What it holds |
|---|---|
| `stl` | Models to slice |
| `step` | Solid models to edit in most CAD programs |
| `gcode/creality-k2-se` | Ready-sliced files for one printer |
| `source` | The original parametric design, in Partdown (the text format used by Claude's 3D Builds) |

## Earlier versions

Don't mix these with the current parts in one setup.

- [Wide ledge, before the shared floor tabs](https://github.com/Eric-Ness/fingerboard-pool-bowl/tree/76fc916): pool and half pipe only.
- [Narrow ledge](https://github.com/Eric-Ness/fingerboard-pool-bowl/tree/b234c49): the first version. It is smaller and uses less filament.

## Credits and license

The connector and slot shape come from [TinySkatepark](https://www.printables.com/model/105907-tinyskatepark-finger-board-park) by Toon, released on Printables under CC0. Thank you, Toon!

The parts were designed with Claude.

Released under [CC0 1.0](LICENSE): use it, change it, share it or sell it, with no credit needed. Remixes are welcome.
