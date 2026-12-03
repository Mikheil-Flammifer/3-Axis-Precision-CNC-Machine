# Step-by-step project work plan

**Updated:** 3 December 2026. Working checklist; a checked documentation task does not mean physical construction is complete. Use the [progress table](project-progress.md), [assembly guide](assembly-guide.md) and [open issues](design-decisions.md).

## Repository workflow

Keep subsystem STEP/PNG files in `mechanical/CAD/components/<subsystem>/`, full-machine STEP/PNG in **`mechanical/CAD/assembly/`**, PDFs in `mechanical/drawings/`, inventory in `BOM/components.csv`, calculations in `documentation/calculations/` and results in `documentation/testing/`. Create `electrical/`, `firmware/`, `media/photos/` and `software/` only as those deliverables are produced.

Replace existing filenames, keeping Git history. Publish STEP plus PNG, not `.f3z`; keep editable Fusion archives locally. Update model, preview, affected sheet, BOM changes and decision notes together. GitHub's 100 MB per-file limit still applies; split large assemblies sensibly. Tag a phase release only after its evidence and acceptance checks pass, never on appearance alone.

## 1. Requirements and architecture

- [x] Document current layout and component selections.
- [x] Provide a repository README, file register and canonical architecture/requirements links.
- [ ] Confirm usable work envelope, repeatability/runout limits and intended cutting materials.
- [ ] Record actual component measurements and controller capabilities.

**Done when:** requirements have traceable acceptance checks, not only proposed numbers.

## 2. Mechanical CAD design

- [x] Publish proposed base, X, Y, Z and full-machine STEP models and previews.
- [x] Publish Rev C Y angles, Rev B Y gantry plates and Rev B X bridge PDFs.
- [x] Publish proposed sheets for the Y ball-nut bracket, X carriage plate, Z adapter plate, Z carriage plate and T8 nut holder.
- [ ] Dry-fit those proposals and update CAD to match; resolve X strip fixing/overhang, four motor mounts and Z screw end support.
- [ ] Reconcile drawing-only features with CAD; assign actual rail/block/plate quantities in BOM.
- [ ] Verify real spindle/clamp, feet, bed, couplings, cable routes and switch locations.
- [ ] Check travel extremes/intermediate positions, cutter coverage and fastener access.

**Done when:** all required interfaces are specified and measured parts fit without placeholder assumptions.

## 3. Mechanical engineering calculations

- [ ] Complete motor torque-speed/current assessment, screw load/critical-speed checks, rail/block moment loads, frame/gantry/plate deflection and Z holding/back-driving assessment.
- [ ] Record input sources, units, assumptions, method, results, safety margins and design consequences in the existing calculation files.

**Done when:** calculations support the chosen operating limits; outlines alone do not qualify.

## 4. Electrical design and component verification

- [ ] Confirm board revision, independent Y outputs/homing, drivers, motor ratings, supplies and spindle speed controller.
- [ ] Produce wiring diagram and pin table, cable/fuse sizing, protective earthing, shielding and reviewed hardware E-stop circuit.
- [ ] Update BOM for verified additions and assignments.

**Done when:** a competent person can review and wire from the documentation without guessing.

## 5. Firmware configuration

- [ ] Record supported firmware/version and Y homing strategy.
- [ ] Set verified steps per unit (SFU nominal lead 4; T8 lead must be measured), currents, speeds, accelerations, limits and spindle settings.
- [ ] Save configuration and explain non-default settings.

**Done when:** settings correspond to real hardware and safe motion boundaries.

## 6. Manufacturing and mechanical assembly

- [ ] Check actual parts against templates; release corrected drawings before drilling.
- [ ] Prototype one Y angle, then fabricate remaining supports and verified plates.
- [ ] Square the base; record both diagonals against the working 0.5 difference target.
- [ ] Align first Y, second Y and gantry; fit X, then Z and the owned spindle clamp.
- [ ] Record free hand movement, clearances, fastener engagement and stage photos.

**Done when:** no binding or unresolved attachment remains and all checks are recorded.

## 7. Electrical integration

- [ ] Bench-test controller/one driver/one motor with spindle isolated.
- [ ] Wire per reviewed schematic; confirm limits, E-stop and deliberate restart before powered loaded motion.
- [ ] Secure drag chains and separate spindle/power cables from signal wiring.

**Done when:** wiring and safety checks pass with recorded evidence.

## 8. Motion calibration

- [ ] Establish safe usable travels and correct homing/dual-Y strategy.
- [ ] Calibrate each axis; measure accuracy, backlash and at least ten repeated approaches.
- [ ] Check X/Y squareness, spindle tram and runout.

**Done when:** measured results and conditions are saved against agreed acceptance limits.

## 9. Cutting validation

- [ ] Follow the verification plan; start with conservative wood/plastic tests.
- [ ] Measure square, circle and diagonal cuts; record tool, material, speed, feed, depth and failures.
- [ ] Assess light aluminium trials only after rigidity and earlier tests support them.

**Done when:** material capability and accuracy claims are supported by measurements.

## 10. Computer vision

- [ ] Define one goal and acceptance test, then design camera mounting/calibration and implement it.

**Done when:** alignment or inspection works against a measured reference without compromising safety.

## 11. Final documentation and release

- [ ] Add actual build photos, measured results, final BOM, firmware and remaining limitations.
- [ ] Review all open issues and issue a tagged release only for the verified scope.

**Done when:** another person can identify what is built, what is measured and what remains proposed.
