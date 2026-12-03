# Mechanical design and drawing register

**Updated:** 3 December 2026. **Status:** proposed design, not manufacturing release. All dimensions below are in millimetres. Catalogue geometry and CAD positions must be checked on real parts.

## 1. Current arrangement

Three 2040 × 300 extrusions join two 400-long C-beams. Each outward-facing C-beam channel contains one Y SFU1204 screw; MGN12 rails run on the upper and lower legs. Vertical Y gantry plates carry the X-frame uprights. The X carriage carries Z through a proposed adapter, and Z carries the spindle in the already-owned clamp.

The 300 and 400 lengths describe purchased frame members, not the overall footprint or work envelope. The earlier CAD base was approximately 380 × 400 before feet and moving-axis overhangs. Measure the current STEP and actual assembled base before specifying final footprint.

## 2. Model register

Paths below are relative to the repository root.

| Subsystem | Current STEP | Main content / status |
|---|---|---|
| Base | `mechanical/CAD/components/base-frame/Base.step` | Three 2040 × 300 members, two C-beams × 400, eight 8-thick structural L-brackets; feet are proposed |
| X | `mechanical/CAD/components/x-axis/SFU1204_MGN12_construction_X_axis.step` | C-beam gantry with 2040 uprights; SFU1204 × 400; BK10/BF10; DSG12H; NEMA 17; two MGN12 × 300 rails, four blocks; proposed bridge and rail strips |
| One Y side | `mechanical/CAD/components/y-axis/SFU1204_MGN12_construction_Y_axis.step` | C-beam reference, SFU1204 × 500, two MGN12 × 400 rails, four blocks; Rev C end angles and custom ball-nut connection |
| Z | `mechanical/CAD/components/z-axis/Z_axis.step` | T8 × 300; two MGN12 × 200 rails, four blocks; NEMA 17; proposed nut holder / attachment and spindle mounting |
| Full machine | `mechanical/CAD/assembly/CNC_full_assembly.step` | Two Y sides, X on the Y plates, Z on X, spindle, proposed feet and spoilboard; still a design proposal |

PNG previews sit beside the STEP files. The full preview has no bracket close-up inset. The base, X and Z exports were refreshed from the current assembly arrangement; visual consistency is not a new engineering validation.

## 3. Fabrication sheet register

### Y screw-support angles — Rev C

[`y_axis_BK10_BF10_bracket_sheets.pdf`](../mechanical/drawings/y_axis_BK10_BF10_bracket_sheets.pdf), two pages.

- Four pieces of **50 × 25 × 8 aluminium angle, 80 long**: two BK10 and two BF10 patterns. Do not trim the legs.
- Short leg points outward and bolts to the two C-beam leg end holes. Long leg carries the support. Left/right use the same part turned over.
- Four proposed Ø5.5 through holes per angle. E1/E2: 18.5 from the outside corner, heights 10 and 70. S1/S2: heights 17 and 63; column 25.5 for BK10, 23 for BF10, measured from the outside corner.
- File a **16 × 3 relief** at mid-height of the short-leg free edge for screw clearance.
- Beam fixing: two M5 × 16 button-head bolts per angle into suitably prepared beam end holes, subject to actual profile and thread verification. Support fixing: M5 bolts, washers and nuts, length selected from actual hardware.
- Expected support-hole spacing 46; confirm before drilling. Check the real angle's inner radius and the limited bolt-head clearance. Print-check bar: 80.
- Supersedes the earlier notched bracket and Rev B drawing. Support holes are M5 clearance, **not tapped M6**.

### Y-to-X gantry plates — Rev B

[`y_gantry_plate_sheet.pdf`](../mechanical/drawings/y_gantry_plate_sheet.pdf), three pages.

- Make two identical **275 × 213 × 8 aluminium** plates with the profiled outline.
- Outline vertices from outer-face bottom-left datum O: (0,0), (150,0), (150,88), (275,88), (275,213), (225,213), (0,113).
- Group A: sixteen Ø3.4 M3 clearance holes; columns 22/42/108/128, rows 8/28/68/88, for four MGN12H blocks.
- Window W: **25 × 37**; corners (53.5,29.5) and (78.5,66.5). Enlarged from 11.5 × 33 in Rev A so the nut flange, its screw heads and the nut plate pass through.
- Group E (new in Rev B): two Ø4.2 tap-drill holes then M5 threads at (95,38) and (95,58) for the ball-nut bracket angle on the outer face. M5 × 12 bolts must not protrude from the inner face.
- Group D: six proposed Ø5.5 upright holes; columns 245/265, rows 105/150/195. Button-head M5 bolts enter from the inner face.
- **W (Rev B size), E and D are drawing-only features: the STEP still shows the Rev A window and no E or D holes.** Reconcile CAD before release.
- Print-check bar: 100; join the two actual-size template pages at J–J.

### Y ball-nut bracket — Rev A

[`y_ball_nut_bracket_sheet.pdf`](../mechanical/drawings/y_ball_nut_bracket_sheet.pdf), two pages. Proposed answer to open issue O-02; not yet in CAD and not dry-fitted.

- Two parts per side, two sets. **Nut plate 70 × 36 × 8 aluminium**; **angle 30 × 30 × 4 aluminium, 32 long**.
- Reason for the shape: the screw axis is only 11.5 from the gantry plate inner face, so the nut flange passes through the plate. The flat bracket in the STEP has no workable fixing or tool access. The nut plate passes through window W and is held on the outer face by the angle, where all bolts are reachable.
- Nut plate, datum O at the bottom corner of the end inside the C-beam: H Ø23 at (19.5,18) for the Ø22 nut body; N four Ø3.3 tap-drill, M4, at (8.2/30.8, 6.7/29.3), i.e. 16 from the H centre — **transfer from the real nut flange**; P two Ø5.5 at (56,8) and (56,28). The gantry plate occupies 31–39 along the plate.
- Angle: two Ø6 holes per leg, 17 from the outside corner, 6 and 26 along the length; oversize for alignment.
- Fasteners for both sides: eight M4 × 16, four M5 × 20 with washers and lock nuts, four M5 × 12 with washers.
- Assembly order: nut plate onto the flange before the screw enters its supports; gantry plate over the flange and nut plate; angle finger-tight; align with the gantry at the fixed end, then tighten.
- Height 36 must stay below 38 to enter the 40 channel. The 19.5 offset must be measured on the assembled axis before drilling H.

### X carriage plate and Z adapter plate — Rev A

[`x_carriage_and_z_adapter_plate_sheet.pdf`](../mechanical/drawings/x_carriage_and_z_adapter_plate_sheet.pdf), two actual-size pages. Both plates **150 × 150 × 8 aluminium**, viewed from the front, datum O bottom-left.

- X carriage plate: A sixteen Ø3.4 with front-face countersinks to Ø6.5, columns 22/42/108/128, rows 29/49/101/121 (four MGN12H blocks); B four Ø5.5 with countersinks to Ø10.5 at (63/87, 57.5/92.5) for the DSG12H housing (24 × 35, confirm thread on the real part); C four Ø4.2 tap-drill, M5, 10 from each edge.
- Z adapter plate: F six Ø5.5 countersunk on the **back** face, columns 45/105, rows 15/75/135, M5 × 12 into T-nuts in the two outer back slots of the Z C-beam (60 spacing is a catalogue value); G four Ø5.5, 10 from each edge, M5 × 16 from the front into C.
- Deviation from the STEP: the model uses cap-head screws in adapter-plate pockets; the sheet uses flush countersunk screws instead. Holes C, F and G are not in the STEP.

### Z carriage plate and T8 nut holder — Rev A

[`z_carriage_plate_and_nut_holder_sheet.pdf`](../mechanical/drawings/z_carriage_plate_and_nut_holder_sheet.pdf), two pages.

- Z carriage plate **150 × 150 × 6 aluminium**, front view: A sixteen Ø3.4 countersunk, columns 35/55/95/115, rows 40/60/90/110; N two Ø4.5 countersunk at (64.5,75) and (85.5,75) for the nut holder. Spindle-clamp holes are **not drawn**: transfer from the owned clamp inside the 90 × 40 zone, at least 4 clear of A and N.
- T8 nut holder: **30 × 32 from 30 × 10 aluminium flat bar**. H Ø10.5 through, 15 from the side and 21 above the bottom edge; T two Ø3.3 tap-drill, M4, 12 deep, in the bottom edge 4.5 from each side. Nut flange holes are transferred from the real nut (M3).
- The 21 offset and the roughly 1 clearance to the channel floor are model values; measure the assembled axis first. The Z screw end support (O-06) is still open.

### X front mounting bridge — Rev B

[`x_axis_mounting_plate_sheet.pdf`](../mechanical/drawings/x_axis_mounting_plate_sheet.pdf), three pages.

- Make one **468.8 × 80 × 8 aluminium** plate, cut to the measured X C-beam length. Viewed from the screw-side front face, datum O is bottom-left at the BF10 end.
- A: four Ø5.5 through holes, columns 40.4/430.4 and rows 10/70; M5 bolts into beam-slot T-nuts.
- B: six Ø5.5 holes, columns 140.4/240.4/340.4 and rows 10/70, front-face 90° countersinks to Ø10.5 for flush M5 heads; verify actual head dimensions.
- C: four Ø4.2 tap-drill holes then M5 threads, columns 60.4/408.9 and rows 17/63; BK10/BF10 supports. Bolt penetration into plate must not exceed 8 and must be checked against the beam behind.
- The PDF's tapped C holes and countersunk B holes are fabrication proposals; the STEP is not a complete threaded/countersunk manufacturing representation.
- Two proposed rail strips are **300 × 12 × 26.5**. In CAD they extend 2 beyond the plate at top and bottom and cover only part of each B-hole area. Resolve clearance, stiffness and fixing before manufacture.
- Rail-strip-to-plate holes are **not specified**. Do not invent or drill them from the render.
- Print at actual size, check the 100 bar and join the template halves at 234.4 from O.

## 4. Inventory reconciliation

The current layout uses eight rails and sixteen blocks: Y = four 400 rails / eight blocks, X = two 300 / four, Z = two 200 / four. The inventory baseline lists six rails and twelve blocks, including only two 400 rails. Confirm physical stock before buying: the model requirement exceeds the baseline by **two 400 rails and four blocks**. This is a design-to-inventory discrepancy, not confirmation of what is missing from the workshop.

Three SFU1204 screws serve X and the two Y sides. The fourth listed BK10/BF10 pair is not a T8 Z support. The three listed T8 anti-backlash nuts are not three nuts to be installed in series; identify one suitable operating nut and record intended spares. The spindle clamp is already owned; measure its bore and hole pattern.

## 5. Not yet resolved

Dry-fit of the proposed Y ball-nut bracket and CAD update for it; all motor mounts using the four owned NEMA 17 brackets where suitable; Z screw-bearing arrangement; CAD update for the proposed adapter fixing and nut holder; X rail-strip fixing and overhang; actual spindle/clamp dimensions; subsystem bolts, switch positions, cable chains, electronics, full-travel collisions and usable cutter envelope. Previous CAD checks found no static intersections in selected revisions, but that does not prove clearance over motion or under cutting load.
