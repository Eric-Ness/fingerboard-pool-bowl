# Fingerboard pool bowl

A 3D-printable swimming-pool bowl for fingerboards, made of sections that fit a 220 × 215 mm print bed. A middle section stretches the pool, and works on its own as a half pipe.

It uses the connector slots from [TinySkatepark](https://github.com/ToonMeynen/TinySkatepark), so it is designed to join those ramps too.

![Long pool made of four corner sections and two middle halves](images/long-pool.png)

![Square pool beside the half pipe](images/square-pool-and-half-pipe.png)

> **Status: not test-printed yet.** Fit has only been checked in the 3D model. Print one section and the connectors first, and please open an issue to say how it went.

## What to print

| Setup | Size | Pool sections | Middle halves | Connectors | PLA |
|---|---|---|---|---|---|
| Half pipe | 160 × 320 mm | 0 | 2 | 0 | about 310 g |
| Square pool | 320 × 320 mm | 4 | 0 | 4 | about 975 g |
| Long pool | 480 × 320 mm | 4 | 2 | 6 | about 1.3 kg |

The sections are 80 mm tall, plus 1.2 mm of raised coping. The walls have a 79 mm radius, the same as TinySkatepark's 1-unit quarterpipe.

| Part | Time each | PLA each |
|---|---|---|
| Pool section | 5 h 20 min | 241 g |
| Middle half | 3 h 44 min | 155 g |
| Four connectors | 33 min | 9 g |
| Two connectors | 29 min | 4 g |

Times and weights are OrcaSlicer estimates for a Creality K2 SE.

## Print settings

- PLA, 0.4 mm nozzle, 0.20 mm layers
- 2 walls, 15% infill
- No supports
- Print each part flat side down, as the STL files are laid out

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

## Credits and license

The connector and slot shape come from [TinySkatepark](https://www.printables.com/model/105907-tinyskatepark-finger-board-park) by Toon, released on Printables under CC0. Thank you, Toon!

The pool and half pipe were designed with Claude.

Released under [CC0 1.0](LICENSE): use it, change it, share it or sell it, with no credit needed. Remixes are welcome.
