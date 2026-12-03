# Project requirements

**Updated:** 3 December 2026. **Status:** design requirements and provisional targets, not measured results.

## Objective and scope

Build a compact three-axis CNC machine for milling and engraving, then document its actual engineering performance. Dual Y drives support the X gantry; Z carries a 500 W ER11 spindle in the user's existing clamp. Future computer-vision work follows successful basic motion and cutting validation.

## Confirmed design selections

| ID | Requirement / selection |
|---|---|
| FR-01 | Three controlled motion axes: X, Y and Z |
| FR-02 | X: one SFU1204 ball screw; current model uses 400 length |
| FR-03 | Y: two SFU1204 ball screws and two motors; current model uses 500 screws |
| FR-04 | Z: T8 lead screw; current model uses 300 length, lead to measure |
| FR-05 | Dual Y guidance: four rails and eight blocks; full machine guidance totals eight rails and sixteen blocks |
| FR-06 | Spindle-based milling/engraving with nominal 500 W ER11 spindle |
| FR-07 | Verified automatic homing and travel limits; dual-Y squaring strategy must suit actual controller/firmware |
| FR-08 | G-code execution with documented firmware/configuration |
| FR-09 | Hardware emergency-stop provision with verified safe restart behaviour |
| FR-10 | Allow later computer-vision integration; no current implementation claimed |

## Mechanical requirements

Base members: three 2040 extrusions × 300 and two C-beams × 400, joined with eight 8-thick structural L-brackets. These member lengths do **not** specify a 400 × 300 outer footprint. Record final outer dimensions from current CAD and real hardware, including overhangs separately.

Y screws sit in the outward channels, with rails on upper/lower legs. Y-to-X plates use the proposed 8-thick Rev A pattern; Y bearing supports use Rev C plain angles. X uses the proposed 8-thick front bridge. All custom geometry and final fasteners must pass actual-hardware checks and full-travel clearance review before manufacture.

The full layout requires four 400 rails, two 300 rails and two 200 rails with two blocks per rail. Reconcile physical inventory rather than silently treating CAD quantities as owned parts.

## Performance targets

- Positioning accuracy: **±0.1 mm target**, to be measured over the confirmed usable range.
- Working envelope: earlier approximately **150 × 150 × 150** is provisional and not established from current travel checks. Confirm each axis's safe usable travel and cutter coverage before adopting a requirement.
- Repeatability, backlash, speed/acceleration and spindle runout: numeric acceptance limits still to be selected and recorded before testing.
- Rigidity/material capability: validate actual load and cutting conditions; do not claim aluminium capability from renders alone.

## Electrical and software requirements

Candidate inventory: MKS DLC32 CNC MAX, TMC2209, NEMA 17 motors, 24 V motion supply, provisional compatible 48 V spindle supply, limit switches and hardware E-stop. Verify board revision, rated currents, driver/motor compatibility, independent Y control/homing, spindle electronics, grounding and protection before wiring.

Firmware records must include steps per unit, verified screw lead/microstep settings, driver current, speed, acceleration, safe travel limits, homing and spindle behaviour. Safety inputs and hazardous-power removal must be tested before cutting. Results must include instrument/setup information and failures as well as successful tests.

See [verification plan](testing/verification-plan.md), [work plan](project-plan.md) and [open design issues](design-decisions.md).
