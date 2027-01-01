# Design source

The case was modelled in code with **3D Builds** in Claude, using its Partdown CAD language. Every printed part, bought part and the assembly is a plain text file, so the whole design is diffable and every size is a named parameter.

| File | What it is |
|---|---|
| `main.asm.txt` | The assembly: every part, how it is joined, and a no-collision check |
| `shell.part.txt` | Front shell (holds the deck, panel and USB socket) |
| `rear_shell.part.txt` | Supply shell (holds the Dell PSU, sleeve joint to the front shell) |
| `panel.part.txt` | Front panel with the display window, rocker cutout, post holes and labels |
| `front_frame.part.txt`, `rear_frame.part.txt` | End frames that clamp the panel and the PSU's back plate |
| `deck.part.txt` | Internal deck for the breakout board, fuse holders and load resistor |
| `supply.part.txt`, `display.part.txt`, `board.part.txt`, `usb.part.txt`, `button.part.txt`, `fuse.part.txt`, `resistor.part.txt`, `capacitor.part.txt`, `post_*.part.txt`, `xt60_lead.part.txt`, `screw.part.txt`, `nut.part.txt` | Simplified models of the bought parts, used for fit and collision checks |
| `shell_lift.test.txt`, `rear_lift.test.txt` | Stress test setups (see `Docs/STRESS_TESTS.md`) |
| `estimate_heating.tab.txt` | Hand-calculated heat estimate for the tower (see `Docs/STRESS_TESTS.md`) |
| `build_it.tab.txt` | Shopping list, tools and step-by-step build plan (readable version in `Docs/BUILD_GUIDE.md`) |
| `try_it.tab.txt` | A simple scene that powers a motor and bulb from the OUTPUT posts |

Files keep the `.txt` ending they have in the design tool. If you just want to print, use the files in `STL/`.
