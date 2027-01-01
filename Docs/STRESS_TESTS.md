# Stress tests

The two printed shells carry the whole weight of the Dell supply (about 1.36 kg) when you pick the case up, so both were checked with a finite-element stress solver before printing. The test setups are in `Design/shell_lift.test.txt` and `Design/rear_lift.test.txt`.

**Pass criteria:** safety factor of at least **3** and no point moving more than **2 mm**. PETG prints are weakest between layers and get weaker when warm, so both tests also take off 20% strength and 15% stiffness for the warm air next to the supply.

**Material model:** PETG, 6 walls, 60% infill, brief load.

## Results (tower version, rerun Dec 31, 2026)

| Test | Part | Load case | Safety factor (target 3) | Max deflection (limit 2 mm) | Weakest spot | Verdict |
|---|---|---|---|---|---|---|
| Shell when lifted | Front shell | Held by both hands on the side walls, carrying the rear shell, supply and rear frame (about 1.85 kg) through the 4 floor screws, the 2 roof screws and the sleeve joint | **8.04** | **0.22 mm** | Side wall near the vents, layers pulling apart | PASS |
| Simulate lifting | Supply (rear) shell | Held at the 4 joint screws and 2 roof screws, resting on the front shell's floor, carrying the supply and rear frame (about 1.42 kg) | **25.7** | **0.21 mm** | Floor at the collar step, layers pulling apart | PASS |

The flat version of the case, before the tower redesign, passed at 6.58 (front shell) and 10.6 (rear shell).

## Heat check (tower version, Dec 31, 2026)

A hand-calculated estimate, not a simulation or a measurement, in `Design/estimate_heating.tab.txt`. It assumes the Dell's own fan doesn't help, so the real case should run cooler. Air comes in through the lower side vents of the front shell and rises out of the upper ones, about 70 mm higher. The limit I chose is 50 °C for the air inside, about 20 °C below where PETG starts to soften.

| Case | Air inside | Load resistor surface | Outside of shell |
|---|---|---|---|
| 80 W out, 23 °C room, converter 88% efficient | about 39 °C | about 60 °C | about 29 °C |
| 80 W out, 35 °C room, Dell case 25 °C above room | about 52 °C | about 73 °C | about 41 °C |

In that hot worst case, keep the output under about 64 W to stay below 50 °C. The converter's own heat sink runs hotter than the air and isn't worked out here, so watch its temperature reading.

Both lifting tests were also run at 50 °C, with no extra allowance for heat: the front shell passed at **6.8** and the supply shell at **21.7**.

## What failed first, and the fix

The first version of the joint between the two shells only had 4 screws through the floor. When the front shell was lifted, the tip of the rear shell's sleeve levered up against the front shell's roof, and the shell test came back at a **safety factor of 1.34**, well under the target of 3. The rear shell also came in low, at **2.8**.

The fix was two extra M3 x 10 screws through the top bevels on each side of the joint, so the roof is held down instead of being pried up. That took the front shell to **6.6** and the rear shell to **10.6** in the flat version.

## Limits of these results

These are estimates for one part and one load, not proof that the case holds. The solver leaves out heat build-up over time, tipping, drops and repeated loads, and treats screws as perfectly tight. Have someone qualified look at the design before relying on it.
