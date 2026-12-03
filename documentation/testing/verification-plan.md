# Verification plan

**Updated:** 3 December 2026. No test below is recorded as passed. Agree unresolved numerical limits before testing; do not choose them afterwards to fit results.

## Evidence format

For each test record: date, operator, CAD/drawing/firmware revision, instrument and resolution, setup/photo, axis position, direction, load, raw readings, acceptance limit, pass/fail and corrective action. Save records in this folder. Keep failed trials and retest results.

## Gate A — fabrication readiness, unpowered

- Compare support, block, beam, coupling and spindle/clamp dimensions to the current drawings.
- Resolve all absent fixing patterns and model/drawing differences. Confirm the X strip/head interface and Y nut attachment.
- Measure print bars: 80 for Y angles, 100 for gantry/X bridge templates. Reject scaling errors.
- Dry-fit one angle and one block pattern before duplicating parts. Verify thread engagement, flat seating, tool access and screw relief.

**Pass:** real parts fit the approved revision; no open interface is bypassed.

## Gate B — geometry and mechanical motion

- Record two base diagonals; working target absolute difference ≤0.5 mm, plus measured flatness.
- Check rail straightness/parallelism and screw alignment; hand-traverse safely without binding.
- Inspect minimum, middle, maximum and any close-clearance positions on each axis, including coupled X/Y/Z extremes and cable paths.
- Record usable travel and actual cutter coverage separately from screw/frame lengths. Recheck the previously identified rear-bed coverage gap.
- Check gantry squareness, spindle tram, clamp security and vertical-carriage support when power is removed.

**Pass:** no collision/binding, adequate engagement and all intended working positions are safely reachable; squareness/tram limits must be specified.

## Gate C — electrical and safety

A competent person reviews hazardous-power wiring before energizing. Verify supply/driver ratings, grounding/protection and pin assignments. Bench-test one motor first. Test each limit and homing input, then low-speed motion. With guarding/clear space, verify E-stop removes hazardous operation and no automatic restart occurs on reset. Test the actual dual-Y homing/squaring strategy only if supported; otherwise document and validate a safe alternative.

**Pass:** reviewed circuit and recorded function tests succeed before loaded motion or cutting.

## Gate D — calibrated motion

1. Compute initial steps/mm = motor full steps/rev × configured microsteps ÷ screw lead in mm/rev. Example only: 200 × 16 ÷ 4 = 800 steps/mm for SFU1204; neither 200 nor 16 is confirmed for installed settings. T8 requires actual lead.
2. Command a known safe distance and measure it. New steps/mm = old steps/mm × commanded distance ÷ measured distance. Repeat at multiple positions and in both directions; do not hide backlash with scale correction.
3. Measure positional error against an instrument suitable for the **±0.1 mm target** over the verified range, documenting reference, direction and uncertainty. Passing a single short move is not full-envelope accuracy validation.
4. Measure reversal backlash and at least ten repeated approaches from the same direction at selected positions; record mean, min/max and spread. Repeatability acceptance is still to be agreed.
5. Measure X/Y squareness, spindle tram and tool runout using documented methods; set acceptance limits before judging results.

**Pass:** accuracy meets the defined scope/target and other agreed limits are satisfied; otherwise document the actual result and limitation.

## Gate E — cutting tests

Start with suitable wood/plastic and conservative settings after earlier gates pass. Cut a square, circle and diagonal pattern, then measure dimensions, squareness and finish. Record material, tool, RPM, feed, depth, workholding and extraction/guarding. Consider aluminium only after demonstrated stiffness and successful earlier tests; it is not an established capability.

**Pass:** measured part results meet preselected limits under recorded conditions. Publish those conditions with any performance claim.

## Gate F — release

Confirm final STEP/drawings match hardware, BOM matches actual installed/spare quantities, firmware and wiring records are present, open issues are explicit and results distinguish targets from achievements. A polished preview alone cannot close any gate.
