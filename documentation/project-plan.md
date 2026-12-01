# Project Work Plan — 3-Axis Precision CNC Machine

A step-by-step plan for finishing the machine and keeping this repository up to date.
It follows the eleven phases in [`project-progress.md`](project-progress.md).
Tick each box when the step is done **and** its files are uploaded.

**Document status:** Working plan. Update it as the design changes.

---

## How to work with this repository

Do this every time you finish a step, not at the end of the project.

### Where each file goes

| What | Folder |
| --- | --- |
| `.step` model and preview picture of one subsystem | `mechanical/CAD/components/<base-frame, x-axis, y-axis, z-axis>/` |
| New subsystems (gantry plates, motor plates) | `mechanical/CAD/components/<new-folder>/` |
| Full machine model | `mechanical/CAD/master-assembly/` |
| 2D drawings for manufacturing (`.pdf`, `.dxf`) | `mechanical/drawings/` (new) |
| Wiring diagram and pin table | `electrical/` (new) |
| Controller configuration file | `firmware/` (new) |
| Calculations | `documentation/calculations/` |
| Test results and measurements | `documentation/testing/` |
| Build photos | `media/photos/` (new) |
| Parts list | `BOM/components.csv` |

### Rules

1. **One step, one upload.** Upload when a step is finished, with a message that says what changed, for example `Add gantry plates CAD (8 mm, left and right)`.
2. **Upload STEP only.** `.step` opens in any CAD program. Fusion archives (`.f3z`) are kept on your own computer, not in the repository.
3. **File names:** no spaces, name what the part really is, for example `SFU1204_MGN12_construction_Y_axis.step`.
4. **Replace, do not duplicate.** A new version overwrites the old file with the same name. Git keeps the history, so never add `_v2`, `_final`, `_new`.
5. **File size:** GitHub rejects files over 100 MB. Current CAD files are 3–19 MB, which is fine. If one grows past 50 MB, export the subsystem separately.
6. **Update the parts list in the same upload** whenever a part is added, removed or assigned to an axis.
7. **Write down every decision** in `documentation/design-decisions.md`: date, what was decided, why. One or two lines is enough.
8. **Mark a release** at the end of each phase (GitHub → Releases → new tag: `v0.2-cad-complete`, `v0.6-assembled`, `v1.0`).

### Housekeeping to do first

- [ ] Write `README.md` (it is empty): one paragraph on the machine, one picture, the targets, the folder map above, current status.
- [ ] Upload the master assembly as `.step` to `mechanical/CAD/master-assembly/`.
- [ ] Delete the duplicate empty `documentation/system-architecture.md` (keep the one in `documentation/architecture/`).

---

## Phase 1 — Requirements and system architecture

- [ ] Confirm the targets in `documentation/requirements/system-requirements.md`: work area, materials to cut, accuracy, repeatability.
- [ ] Fill in `documentation/architecture/system-architecture.md`: a block diagram of mechanics, motors, drivers, controller, power, spindle, limit switches, emergency stop.

**Done when:** every later decision can be checked against a written number.

## Phase 2 — Mechanical CAD design

- [ ] **Gantry plates** (left and right). 8–10 mm aluminium, as short as the layout allows. Replaces the flat placeholder plates.
- [ ] **NEMA 17 motor plates** for X, both Y and Z.
- [ ] **X gantry beam.** Decide the profile (C-beam or two extrusions bolted together) and record why.
- [ ] **Z screw support.** Add an 8 mm bearing block for the T8 lead screw; BK10/BF10 do not fit it.
- [ ] **Assign every rail and plate to an axis.** Remove each "TBD" in `BOM/components.csv`.
- [ ] **Couplings.** Record the bore sizes (motor shaft / screw end) for all four.
- [ ] **Bed / spoilboard.** Size, material, how it is fixed.
- [ ] **Limit switch mounts and cable chain routes** for all axes.
- [ ] **Checks in the master assembly:** full travel on every axis without collision, spindle reaches the whole bed, all bolts can be reached with a tool.
- [ ] Export each subsystem and the master assembly as `.step`, then upload.

**Done when:** the master assembly contains no placeholder parts.

## Phase 3 — Mechanical engineering calculations

Fill in the empty files in `documentation/calculations/`. Each one: inputs, formula, result, conclusion.

- [ ] `motor-torque.md` — torque needed on X, Y, Z against the NEMA 17 motors.
- [ ] `ball-screw-calculations.md` — critical speed and load for SFU1204 at 400 and 500 mm.
- [ ] `gantry-deflection.md` — bending and twist of the X beam under cutting force.
- [ ] `frame-deflection.md` — base frame under the weight of the gantry.
- [ ] `linear-rail-loads.md` — load on the MGN12H blocks.
- [ ] Update `accuracy-analysis.md` with the results.

**Done when:** each calculation ends with "meets the requirement" or a design change.

## Phase 4 — Electrical schematics and component verification

- [ ] Wiring diagram: power supplies, controller, drivers, motors, limit switches, emergency stop, spindle, fan.
- [ ] Pin table: which controller pin goes to what.
- [ ] Record the current rating of both power supplies and the model of every motor in the parts list.
- [ ] Confirm the controller can drive the two Y motors separately, each with its own limit switch.
- [ ] Choose the spindle speed controller and add it to the parts list.
- [ ] Choose wire gauges; shielded cable for limit switches.

**Done when:** the machine could be wired by someone else from the diagram alone.

## Phase 5 — Firmware configuration

- [ ] Set steps per mm (SFU1204 = 4 mm per turn; T8 = check the lead of your screw).
- [ ] Set maximum speed, acceleration, travel limits, homing direction.
- [ ] Set motor current on each driver.
- [ ] Upload the configuration file to `firmware/` with a short note on each non-default setting.

## Phase 6 — Mechanical manufacturing and assembly

- [ ] Drawings (`.pdf` + `.dxf`) of every plate to `mechanical/drawings/`.
- [ ] Get plates cut; drill and tap.
- [ ] Assemble the base frame. Diagonals equal within 0.5 mm. Record the two numbers.
- [ ] Fit Y axis one: rail straight against a reference edge.
- [ ] Fit Y axis two parallel to the first; gantry moves freely by hand along the full length.
- [ ] Fit the gantry and X axis.
- [ ] Fit the Z axis and spindle clamp.
- [ ] Photo of each stage to `media/photos/`.

## Phase 7 — Electrical integration

- [ ] Bench test first: controller, one driver, one motor, no load.
- [ ] Wire all axes, limit switches and emergency stop following the diagram.
- [ ] Test the emergency stop and every limit switch before the first powered move.
- [ ] Route cables through the drag chains; spindle cable kept apart from signal cables.

## Phase 8 — Motion calibration

- [ ] Home all axes; the two Y sides square the gantry.
- [ ] Calibrate steps per mm against a measured distance on each axis.
- [ ] Measure backlash and repeatability with a dial indicator (10 runs per axis).
- [ ] Square X to Y; tram the spindle to the bed.
- [ ] Results to `documentation/testing/` as a table.

## Phase 9 — Cutting tests and performance validation

- [ ] Follow `documentation/testing/verification-plan.md`.
- [ ] Test cuts: square, circle, diagonal — first in wood or plastic, then aluminium with light cuts.
- [ ] Measure the cut parts and compare to the targets. Record measured values, including the ones that miss.

## Phase 10 — Computer vision integration

- [ ] Define the goal first (for example: find the workpiece edge, or check a finished part).
- [ ] Camera mount in CAD, then code in a new `software/` folder.

## Phase 11 — Final technical documentation and project release

- [ ] `README.md` updated with photos, measured results and a short video link.
- [ ] `design-decisions.md` complete.
- [ ] Final parts list with real quantities and cost.
- [ ] Release `v1.0`.

---

## Suggested order for the next two weeks

1. Housekeeping (README, master assembly, duplicate file).
2. Gantry plates and motor plates in CAD.
3. X beam decision and Z screw support.
4. Remove every "TBD" from the parts list.
5. Motor torque and gantry deflection calculations.
