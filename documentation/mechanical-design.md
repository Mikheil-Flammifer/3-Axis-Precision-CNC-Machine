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

### Y-to-X gantry plates — Rev A

[`y_gantry_plate_sheet.pdf`](../mechanical/drawings/y_gantry_plate_sheet.pdf), three pages.

- Make two identical **275 × 213 × 8 aluminium** plates with the profiled outline.
- Outline vertices from outer-face bottom-left datum O: (0,0), (150,0), (150,88), (275,88), (275,213), (225,213), (0,113).
- Group A: sixteen Ø3.4 M3 clearance holes; columns 22/42/108/128, rows 8/28/68/88, for four MGN12H blocks.
- Window: 11.5 × 33; corners (58.5,31.5) and (70,64.5).
- Group D: six proposed Ø5.5 upright holes; columns 245/265, rows 105/150/195. Button-head M5 bolts enter from the inner face. **These holes are proposed in the PDF, not included in the model at the time the sheet was issued.** Reconcile CAD before release.
- Ball-nut-bracket fixing holes are intentionally absent: final bracket and fasteners are unresolved.
- Print-check bar: 100; join the two actual-size template pages at J–J.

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

Y ball-nut bracket and its attachment; all motor mounts using the four owned NEMA 17 brackets where suitable; Z screw-bearing arrangement and adapter attachment; X rail-strip fixing and overhang; actual spindle/clamp dimensions; subsystem bolts, switch positions, cable chains, electronics, full-travel collisions and usable cutter envelope. Previous CAD checks found no static intersections in selected revisions, but that does not prove clearance over motion or under cutting load.
