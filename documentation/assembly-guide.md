# Fabrication and assembly guide

**Updated:** 3 December 2026. **Status:** work sequence for a proposed design, not released manufacturing instructions. Read the [drawing register](mechanical-design.md) first. Stop at every unresolved interface; never drill an unspecified hole simply because a render looks complete.

## 1. Measure before making parts

1. Label parts by axis. Record actual screw lengths and end diameters, rail lengths, block hole patterns, bearing-support holes, C-beam slots/end cores, angle corner radius and clamp dimensions.
2. Reconcile rail/block quantities against the CAD requirement. Confirm the T8 **lead**, not just its diameter or thread pitch.
3. Check existing NEMA 17 mounts for shaft height, bolt pattern and tool access.
4. Print each drawing at 100% / actual size with fit-to-page disabled. Measure its 80 or 100 check bar with a ruler; reject a scaled print.
5. Dry-fit paper patterns to real parts. Record deviations and revise the PDF and STEP together before fabrication release.

**Stop:** unresolved ball-nut, rail-strip, motor and Z support interfaces must be designed before completing the associated plate.

## 2. Square the base

1. Work on a flat surface. Assemble the three 300-long 2040 members between the two 400 C-beams with the eight structural L-brackets and suitable M5 T-nuts/bolts.
2. Orient both C-beam channels outward. Keep upper/lower rail faces unobstructed.
3. Tighten gradually while checking both diagonals and flatness. The working assembly target is diagonal difference no more than 0.5; record both readings, do not call it achieved without measurement.
4. Check fasteners do not bottom out or obstruct rail hardware. The proposed feet must provide clearance beneath the lower blocks; verify on the real frame.

## 3. Prototype one Y end bracket

1. Cut one piece of square-faced 50 × 25 × 8 aluminium angle to 80. Deburr; retain full legs.
2. Verify the Rev C short-leg orientation on the beam end, real inner corner clearance and screw centreline. Mark the 16 × 3 relief and provisional holes from the correct face/datums.
3. Confirm beam end cores can accept the proposed M5 fastening before tapping. Use appropriate tooling and follow actual profile guidance.
4. Drill the verified Ø5.5 holes, file the relief, deburr and dry-fit with low-profile button heads.
5. Attach the real BK10 or BF10 with M5 bolts, washers and nuts. Leave adjustment available until the screw and rails are aligned.
6. Check support flatness, bolt/head clearance and screw alignment. Make the remaining pieces only after the prototype works. BK10/BF10 column positions differ; make two of each.

## 4. Assemble and align dual Y

1. Fit the first side's two rails to the upper/lower C-beam legs; use a straight reference and the rail manufacturer's tightening procedure.
2. Fit four blocks, the checked gantry plate, screw supports and screw/nut assembly without forcing alignment.
3. Complete the custom nut-to-plate attachment and motor mount only from a verified design. Do not modify catalogue ball-nut geometry just to obtain clearance.
4. Move the unpowered carriage over the intended travel. Identify binding before final tightening.
5. Fit the opposite side, keep rails parallel, then install both gantry plates and X-frame uprights. Support the frame safely while loose.
6. Check gantry squareness and smooth hand movement with both screws coordinated. Do not force one screw against the other or energize loose hardware.

## 5. Make and install the X bridge

1. Resolve the 2 rail-strip overhang, partly covered B heads and strip fixing first. The strips' 26.5 height is not a standard hand-cut spacing: use accurately machined stock or a verified alternative, not uneven shims.
2. Measure the real X C-beam length before cutting the proposed 468.8 × 80 × 8 bridge.
3. Confirm A/B patterns on the beam and C on the supports. Mark from datum O, pilot-drill, finish to the drawing sizes, tap C to M5 and countersink B last.
4. Test actual flat-head bolts for flush seating and support bolts for penetration/clearance. Deburr both faces.
5. Install the bridge, final verified rail strips, two rails, four blocks, screw/nut, carriage and motor mount. Align and hand-traverse before final tightening.

## 6. Fit Z and the spindle

1. Verify the adapter attachment between X carriage and Z, the T8 nut holder and proper end support for the actual T8 journal. BK10/BF10 are not automatically suitable for it.
2. Fit two rails, four blocks, T8 screw/nut and motor mount; prevent the vertical carriage falling while unpowered.
3. Fit the already-owned clamp only after checking its bore, pattern and rigidity against the real spindle. CAD spindle dimensions are assumptions.
4. Check lowest/highest tool positions, bed clearance, rail-block engagement and access to all fasteners.

## 7. Before powering or cutting

- Complete load/torque/stiffness checks and a reviewed wiring diagram. Verify driver, motor, board and supply ratings; do not assume independent Y homing is supported.
- Provide a hardware emergency-stop arrangement that removes hazardous motion/spindle power and prevents unexpected restart. Mains wiring and safety switching need competent review.
- Test one motor on the bench with spindle isolated, then verify limits, homing and emergency stop before loaded motion.
- Validate the [verification plan](testing/verification-plan.md). Begin cutting with conservative wood/plastic tests, appropriate eye/hearing protection, guarding and dust extraction; assess hazards and never leave the machine unattended.
- Record photos, measurements, firmware and failures. No verified accuracy or usable envelope is currently reported.
