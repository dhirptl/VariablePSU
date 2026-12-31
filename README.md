# DP's Variable Bench PSU
![Render](images/render_iso.png)

A variable bench power supply built from a salvaged **Dell B300NM-00 300 W** desktop PSU. A 3D-printed PETG tower case (about 130 x 185 x 290 mm) wraps the whole supply, with an adjustable **0.6 to 36 V, 5 A, 80 W** output (XY-SK80H buck-boost module), fixed **3.3 V, 5 V and 12 V** binding posts, a fused **XT60 robot lead** for servo projects, and a **USB charging socket** on the front panel. Designed in code with Claude's 3D Builds (Partdown CAD), stress tested with FEA, and sized for a 235 x 235 mm printer bed.

Status: design finished and stress tested, parts in hand, printing and wiring next.

To build it, see the [build guide](Docs/BUILD_GUIDE.md).

## Features
* **Adjustable OUTPUT:** 0.6 to 36 V, constant voltage or constant current, capped at 5 A / 80 W, with its own display and knob
* **Fixed rails:** 3.3 V, 5 V and 12 V pairs on 4 mm binding posts
* **ROBOT lead:** XT60 on the Dell's 12 V rail through its own 10 A fuse, for servo loads too big for the 5 A module
* **USB socket** on the front panel (USB-C PD + USB-A), switched with the main power
* **POWER rocker** on the front, wired to the PSU's low-voltage on signal (no mains wiring touched)
* **Tower layout:** the Dell stands on its side, so the front panel is tall and narrow and the case takes less desk space
* **Fully enclosed PSU:** the Dell's fan exhausts straight out the back frame, and side vents up the full height feed its top-facing grille
* **Prints without supports** in 6 parts on a 235 mm bed

## Bill of Materials (BOM)

### Electronics
| Qty | Part | Purpose | Approx. cost (CAD) |
|---|---|---|---|
| 1 | Dell B300NM-00 300 W ATX PSU | Main power source | Salvaged |
| 1 | XY-SK80H buck-boost CC/CV module (6 to 36 V in, 0.6 to 36 V / 5 A / 80 W out) | Adjustable OUTPUT and display | $22.03 |
| 1 | XH-M229 24-pin ATX breakout board | Breaks out 3.3 V and 5 V, on switch, onboard fuses | $5.70 |
| 10 | 4 mm binding posts (5 red, 5 black) | 3.3 V, 5 V, 12 V and OUTPUT pairs | $6.62 |
| 1 | Inline blade fuse holder pair, 14 AWG, with 10 A fuses | One feeds the SK80H, one feeds the 12 V posts, robot lead and USB socket | $9.68 |
| 1 | XT60 female pigtail | ROBOT lead | $6.01 |
| 1 | KCD1 rocker switch (13 x 19.5 mm cutout) | POWER switch | $4.19 |
| 1 | 12 to 24 V car-style USB socket, 30 mm hole (USB-C PD + USB-A) | USB charging on the front panel | $5.89 |
| 1 | 47 Ω 10 W ceramic resistor | Minimum load on the 5 V rail so the PSU regulates | $6.80 (pack of 10) |
| 1 | 220 µF 50 V electrolytic capacitor | Smooths the OUTPUT posts | $4.49 (pack of 10) |
| 2 | Inline fuse holders with 5 A fuses | 3.3 V and 5 V posts. Only needed if the breakout board's own fuses are bigger than 5 A | Optional |

### Wire and hardware
| Qty | Part | Approx. cost (CAD) |
|---|---|---|
| 3 m each | 16 AWG silicone wire, red and black | $16.38 (10 m) |
| 60 cm | Thin hookup wire, 22 to 26 AWG (POWER rocker) | From an Arduino kit |
| 1 kit | Heat shrink tube, assorted | $5.69 |
| about 20 | Cable ties, 2.5 mm | |
| 16 | M3 x 16 button-head screws | $14.89 (392 pc M3 kit) |
| 5 | M3 x 10 button-head screws | (same kit) |
| 2 | M3 x 20 button-head screws | (same kit) |
| 23 | M3 nuts | (same kit) |

### Printed parts (PETG, about 1.02 kg total)
| Part | File | Mass |
|---|---|---|
| Front shell | `STL/shell.stl` | 349 g |
| Supply shell | `STL/rear_shell.stl` | 429 g |
| Front panel | `STL/panel.stl` | 58 g |
| Front frame | `STL/front_frame.stl` | 50 g |
| Rear frame | `STL/rear_frame.stl` | 64 g |
| Deck with board plate | `STL/deck.stl` | 67 g |

PETG, not PLA: PLA softens in the warm air from the supply. Black frames and a light gray panel give the look in the renders. Prices are what the parts cost on AliExpress in December 2026, before tax.

### Tools
Digital calipers, multimeter, soldering iron, wire cutters and strippers, 2 mm hex key, Phillips #2 and small flat screwdrivers, pliers, deburring tool.

## Project Gallery

### 1. The finished design
![Front, back and top views](images/render_views.png)

*Front: the SK80H display on top, then OUTPUT beside the USB socket, then the 3.3 V and 5 V pairs, then 12 V, the ROBOT lead and the POWER rocker, all in two columns. Back: the Dell's own fan, IEC inlet and 115/230 switch stay open through the rear frame. Side: vents up the full height. Top: the name engraved in the roof.*

### 2. Inside the case
![Internals](images/render_internals.png)

*With the shells hidden: the PSU standing on its side at the back, the deck with the breakout board standing upright on its own plate, two 10 A fuse holders and the 5 V load resistor, and the panel with the converter, posts, USB socket and output capacitor.*

### 3. The electronics
![Electronics](images/render_electronics.png)

*The case and frames hidden, from four sides: the front panel with the converter, posts, USB socket, rocker and robot lead, the deck with the breakout board standing upright, and the Dell behind with its grille facing up.*

![Electronics without the PSU](images/render_electronics_no_psu.png)

*The same with the Dell hidden too: the converter and USB socket behind the panel, the breakout board on the deck's upright plate, and the load resistor hanging on its screws about 2.5 mm above the deck so it never touches the plastic.*

### 4. Cross section
![Section](images/render_section.png)

*A cut through the front shell, looking back. The breakout board stands on the deck's upright plate on the left, the fuse holders and load resistor sit on the deck, and the Dell stands behind. Spare cables tuck into the gap behind the board's plate.*

### 4. The donor PSU
| Back | Side |
|---|---|
| ![PSU back](images/photo_psu_back.jpg) | ![PSU side](images/photo_psu_side.jpg) |

*The Dell B300NM-00. Its fan is on the back face next to the IEC inlet, which is what made a fully enclosed case possible: the fan exhausts straight out the back frame and the case only needs side vents.*

### 5. Breakout board test fit
| Breakout board | On the PSU |
|---|---|
| ![Breakout](images/photo_breakout_board.jpg) | ![Breakout on PSU](images/photo_psu_with_breakout.jpg) |

*The XH-M229 on the Dell's 24-pin plug. It has its own glass fuse on each rail, which is what the 3.3 V and 5 V posts lean on.*

### 6. Parts haul
![Parts](images/photo_parts_haul.jpg)

*Everything from the AliExpress order laid out: SK80H, breakout board, binding posts, fuse holders, XT60 pigtails, load resistors, wire and the M3 kit.*

## How it's wired

```
                          ┌── 24-pin ──► XH-M229 breakout ──┬─► 3.3 V posts (board fuse)
                          │                                 ├─► 5 V posts (board fuse)
                          │                                 ├─► 47 Ω 10 W load resistor (5 V)
                          │                                 └── PS_ON ◄── POWER rocker
Dell B300NM-00 ───────────┼── CPU 4-pin (12 V rail B) ──► 10 A fuse ──► XY-SK80H ──► 220 µF ──► OUTPUT posts
                          │
                          └── SATA (12 V rail A) ──► 10 A fuse ──┬─► 12 V posts
                                                                 ├─► ROBOT XT60 lead
                                                                 └─► USB socket
```

The SK80H's output is isolated from the PSU's ground, so the OUTPUT black post is kept separate from the other black posts.

## Challenges I ran into

**1. A PSU too big for the printer.** The Dell is 150 x 86 x 140 mm, and a case around it plus the front electronics is almost 300 mm deep. That doesn't fit a 235 mm bed, so the case is split into a front shell and a supply shell that join with a 30 mm sleeve, and each half prints on its own.

**2. Keeping it cool while fully enclosed.** The first version sat the PSU on an open tray because I didn't know which face the fan was on. Once I checked and found the fan on the back face, the case could wrap the whole supply: the rear frame is an open ring around the Dell's back plate, so the fan exhausts straight out. In the tower version the Dell's intake grille faces up, with a gap under the roof, and slanted vents run up both sides so air can rise to it. The shells are PETG because PLA would soften in the warm air.

**3. The joint failed its first stress test.** The target was a safety factor of 3 for lifting the case by its sides. The first version of the sleeve joint, held only by floor screws, came back at **1.34**: the tip of the sleeve levered the front shell's roof upward. Two extra screws through the top bevels fixed it (6.6 and 10.6 in the flat version). In the tower version the front shell passes at **8.0** and the supply shell at **25.7**. Details in [Docs/STRESS_TESTS.md](Docs/STRESS_TESTS.md).

**4. The robot needs more current than the module can give.** The SK80H tops out at 5 A. Three STS3215 servos at stall can pull about 8 A, so the robot can't run from the adjustable output. The fix was a separate ROBOT lead straight off the Dell's 12 V rail with its own 10 A fuse. The adjustable output stays the safe tool for bringing up new boards with a low current limit.

**5. Splitting the 12 V load across both rails.** The Dell has two 12 V rails. The SK80H is fed from the CPU plug, and the 12 V posts, robot lead and USB socket are fed from the SATA cables, each through its own 10 A fuse. That way no single wire or rail carries both loads, and a short on one side doesn't take down the other.

**6. Small parts that matter.** An ATX supply needs a minimum load on 5 V to regulate, so the case has a 47 Ω 10 W resistor on 5 V (about 0.5 W, so it stays cool). A 10 Ω resistor on 12 V, which a lot of guides suggest, would burn 14.4 W and cook the plastic. The output capacitor is 220 µF, not the 1000 µF some guides use, because a big capacitor dumps its charge into a short faster than the current limit can react.

**7. Outputs got cut that I actually needed.** While simplifying the front panel, the 3.3 V and 5 V posts were dropped on the idea that the adjustable output covered them. That was wrong for how I work, since I want all three fixed rails available at once without touching the knob. I caught it and put them back, each on the breakout board's own fuse.

**8. Printing without supports and matching the parts I really bought.** Overhangs on the supply shell's back and the rear frame's top got chamfers so they print without supports. The robot lead's strain-relief collar collided with a post and had to move. When the parts arrived, the 12 mm latching button became a KCD1 rocker and the case got a cutout for the USB socket I bought, so the model matches the real hardware.

**9. Going vertical to fit the USB socket.** The first case was wide and low (186 x 107 mm panel), and the USB socket's 40 mm rim had no room on the front, so it sat in the roof, where it's awkward to reach and a spill could land in it. Standing the Dell on its side turned the panel tall and narrow with room for everything in two neat columns, and the roof became solid. That move broke other things: the 128 mm breakout board no longer fit flat in a 120 mm wide case, so it now stands upright on a plate that grows out of the deck, with nuts behind the plate. The deck had to narrow to slide past the front corner blocks. A tall, narrow box tips more easily, so the feet moved out to the corners. The stress tests were rewritten for the new joint screw spots and rerun.

## Repo layout
| Folder | Contents |
|---|---|
| `STL/` | One STL per printed part, plus `plates/` with 3MF print plates for a 235 x 235 mm bed |
| `CAD/` | `VariablePSU_assembly.step`, the full assembly with bought parts, for any CAD tool |
| `Design/` | The Partdown source for every part, the assembly, stress tests and build plan |
| `Docs/` | [Build guide](Docs/BUILD_GUIDE.md) and [stress test results](Docs/STRESS_TESTS.md) |
| `images/` | Renders and build photos |

## Safety
This connects to mains power through the PSU. **Never open the Dell's metal case**, even unplugged, because its capacitors can hold a dangerous charge. All the wiring in this build is on the low-voltage side. PETG is not flame-retardant, so don't leave the supply running unattended, and keep 5 cm clear behind it for the fan. The fixed posts have fuses but no current limit, so bring up new circuits on OUTPUT with a low limit first. Have someone qualified check the design before you build or use it.
