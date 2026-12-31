# Build guide

These are the build steps from the design's own "Build it" plan for the tower case, in order. Every step assumes the supply is **unplugged** until *First power-up*.

## Before you start

- **Never open the Dell's metal case**, even unplugged: parts inside can hold a dangerous charge. Use a supply with an undamaged case and cord, and leave its red voltage switch on 115.
- **Measure before you print.** The case is drawn around the Dell B300NM-00 standing on its side (86 x 150 mm at the back, 140 mm deep), 4 mm binding posts (7 mm holes), a KCD1 rocker (13 x 19.5 mm cutout), the XY-SK80H module (71.7 x 39.4 mm window), the XH-M229 board (holes 121 x 41.5 mm apart) and a round USB socket (30.4 mm hole). If any of your parts differ, change that size in `Design/` first.
- **Print the front panel first** and test-fit a post, the converter, the rocker, the USB socket and a screw before printing the big shells.

## Tools

- Digital calipers
- Multimeter
- Soldering iron
- Wire cutters and strippers
- 2 mm hex key
- Phillips no. 2 screwdriver
- Small flat screwdriver
- Pliers
- Deburring tool

## Steps

### 1. Clean up the prints

- Scrape the edges, and check that an M3 screw drops through every small hole.
- The two 2.9 mm holes in the supply shell's top bevels stay tight on purpose.

### 2. Fit the nuts to the deck

- Three nuts press into the collars on top of the deck, for the screws that hold it down later.

### 3. Mount the breakout board

- Stand the board against the two ribs on the deck's upright plate, components facing in and its 24-pin socket toward the back.
- Push four 16 mm screws through its corner holes and the ribs, and put a nut on each behind the plate.
- Snug is enough: don't bend the board.
- Leave the board's own switch off. The front POWER rocker is wired across it.

### 4. Hang the load resistor

- Push the two long screws up from below and lock each with a nut.
- Bend each resistor lead into a loop with pliers, drop it on, and add the second nut.
- The body should hang clear of the plastic.

### 5. Tie down the fuse holders

- Both holders lie front to back on the deck, two cable ties through the slots for each. The left one feeds the converter. The right one feeds the 12 V posts, the robot plug and the USB socket.
- Leave both 10 A fuses out for now.

### 6. Wire the resistor to 5 V

- One wire from the board's 5V terminal, one from the ground beside it. Either way round is fine.
- Loop the bare ends under the top nuts.
- Use 5 V, not 12 V: on 12 V it would run hot enough to soften the plastic.

### 7. Add wires for 3.3 V and 5 V

- Cut two red and two black wires, 25 cm long.
- Screw one pair into the board's 3.3V and ground, one into 5V and ground. Go by the labels printed on your board.
- Solder a 5 A inline fuse holder into each red, close to the board. Tag each pair with tape.
- Leave 12V and -12V on the board empty: the 12 V posts get their own feed.

### 8. Add the power switch wires

- Solder two thin wires, 30 cm long, to the two pins of the board's switch.
- Only the low-voltage on signal runs through them.

### 9. Join the two shells

- Push the supply shell's sleeve all the way into the back of the front shell.
- Press four nuts into the pockets inside the sleeve, reaching in from the back.
- Four 16 mm screws go up from underneath. Two 10 mm screws go through the top bevels and cut their own thread.

### 10. Slide nuts into the back corners

- Each slides into its slot from the middle. A bit of tape holds it.
- Do this before the supply goes in, which blocks the slots.

### 11. Slide in the supply

- Stand it on its long side, with its side grille facing up and its cables at the top front. Back last, so the fan and power inlet face out.
- Feed its cables forward along the roof and out of the front.
- Push it forward until it stops against the step in the floor. The low ribs keep it centered.

### 12. Close the back

- The supply's back sits in the frame's recess. Add four 16 mm screws.
- The fan, power inlet and switch must stay open. If any is covered, stop.

### 13. Connect the supply's cables

- Work in front of the case, with the deck lying there.
- Push the 24-pin plug into the board. It runs the board, the 3.3 V and 5 V posts, the load resistor and the POWER rocker.
- CPU plug (4 or 8 pins): cut it off. Join its yellows to the left fuse's lead, its blacks to a 40 cm black wire.
- SATA plugs: the Dell has four. If they sit on two cables, cut the plugs off both and join both yellows to the right fuse's lead, both blacks to a 40 cm black wire. Two wires share the robot's current. If all four are on one cable, use that one.
- Solder a 30 cm red wire to each fuse's free lead. Cover every joint with heat shrink, and tape each pair with its job.

### 14. Slide the deck in from the front

- Tuck the supply's spare cables into the gap between the board's upright plate and the left wall, and tie them, away from the resistor. Tape over every unused plug.
- Slide the deck in past the corner blocks, upright plate on the left, with no wire trapped.

### 15. Screw the deck down

- Three screws from underneath. Tip the shell on its side to reach them.

### 16. Fit the posts to the panel

- Take the nuts and washers off, push each post in from the front, and refit them behind.
- Black on the left, red on the right of each pair.

### 17. Clip in the converter

- Press it in from the front until its side clips catch.

### 18. Fit the rocker and robot lead

- Press the rocker into its cutout from the front until its clips catch.
- Push the bare end of your XT60 female pigtail in through the ROBOT hole.
- Tie it to the collar behind with a cable tie through both slots, so a tug can't reach the solder joints.

### 19. Fit the output capacitor

- Push it into the cup behind the OUTPUT posts.
- The striped side's leg goes to the black post, the other to the red. Backwards, it can burst.
- Sleeve both legs with heat shrink, then solder.

### 20. Wire the converter's output

- OUT+ to the red OUTPUT post, OUT- to the black.
- Solder quickly: a post held hot for long softens the panel.
- Don't join this black post to the other black ones: the converter's output isn't tied to the supply's ground.

### 21. Wire the converter's input

- Lay the panel face down in front of the shell.
- The red wire from the left fuse goes to IN+. The black one from the CPU plug goes to IN-.
- Check both twice against the converter's own labels.

### 22. Wire the fixed outputs

- 3.3 V and 5 V: match each tagged pair to its name on the panel, red to red post, black to black.
- 12 V: the red wire from the right fuse goes to the red 12V post, the SATA blacks' wire to its black post. Solder the robot lead's red and black to the same two posts.
- Slide heat shrink on first, solder, then cover the joints.

### 23. Fit the USB socket in the panel

- Unscrew its plastic nut, push the socket into the round hole from the front with the cap's hinge on top, and tighten the nut from behind. Hand tight is enough.
- Cut a red and a black wire, 25 cm long. Solder or crimp them to its two tabs, red to the tab marked + on yours.
- Solder them to the red and black 12V posts along with the robot lead. The socket then runs from the right 10 A fuse, and turns off with the POWER rocker.

### 24. Wire the power rocker

- Solder the two thin wires to the rocker's pins. Either way round is fine.
- Slide heat shrink on first, then cover each joint.

### 25. Check for shorts, still unplugged

- Set the multimeter to continuity and touch red to black on each pair of posts, across the robot plug, and across the USB socket's two tabs.
- A short blip is fine. A steady beep means a short: find it before you go on.
- Then tug every wire, and put in both 10 A fuses and both 5 A fuses.

### 26. Slide nuts into the corners

- Each slides into its slot from the middle. A bit of tape holds it.

### 27. Close the front

- Fold the wires in loosely, clear of the resistor and vents.
- Put the panel on the shell, then slide the front frame over both.
- Add four 16 mm screws, one in each corner.
- Lift the robot lead's plug up through the frame as it goes on.

### 28. First power-up

- With nothing on the posts, plug in and flip POWER on. Smoke, smell or no fan: pull the plug.
- Hold a strip of paper at the back: air should blow out. If it's pulled in instead, stop: the fan is blowing the wrong way and the case needs a rethink.
- Measure each fixed pair: about 3.3, 5 and 12 V, and 12 V at the robot plug with the right polarity.
- Set OUTPUT to 5 V and measure that too.
- Flip POWER off: the fan stops, but the supply still holds a small standby voltage. Unplug it to switch it fully off.

### 29. Set limits and watch it

- In the converter's menu, cap the output at 5 A and 80 W.
- The fixed posts have no current limit, only fuses. Bring up a new board on OUTPUT first, with a low limit.
- Keep 5 cm clear behind the case, so the supply's fan can blow out.
- Stay with it for the first hour, and feel the case for hot spots.
