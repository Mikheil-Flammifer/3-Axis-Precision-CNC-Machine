# Design decisions and open issues

**Baseline recorded:** 3 December 2026, from the current design discussion, repository and drawings. This is not a claim that the hardware is assembled.

## Decisions currently reflected in the design

| Topic | Decision | Reason / qualification |
|---|---|---|
| Drives | X and both Y sides use SFU1204; Z uses T8 | Confirmed drive selection; nominal SFU lead 4 per revolution, T8 lead still to measure |
| Y arrangement | Screw in outward C-beam channel, rails on upper/lower legs | Confirmed layout; two Y units carry the X frame through gantry plates |
| Base | Three 2040 × 300 members, two C-beams × 400, eight 8-thick L-brackets | User-specified frame; member lengths are not the outer footprint |
| Y end brackets | Rev C plain 50 × 25 × 8 angle, 80 long, outward short leg, small screw relief | Easier fabrication and visibly simple L shape; supersedes old notched geometry; holes provisional |
| Y support fastening | Ø5.5 clearance with M5 bolts/nuts; low-profile beam-end heads | Corrects previous tapped-M6 proposal and bolt-head obstruction; actual hardware must be checked |
| X mounting bridge | Retain proposed front bridge and two rail strips in current layout | DSG12H/support widths do not directly fit the channel; no-bridge X layout was discussed but not adopted |
| Y-to-X plates | Two profiled 8-thick plates; Rev B sheet | Current joining concept; upright D holes, enlarged window and bracket holes E not yet reconciled in CAD |
| Y ball-nut bracket | Nut plate through the gantry-plate window, held by an outside angle; Rev A sheet | Flat in-model bracket had no workable fixing or tool access; proposal only until dry-fitted |
| Spindle clamp | Use the already-owned clamp | Not a missing purchase; real dimensions still needed |
| CAD storage | STEP plus PNG previews; editable Fusion archives stay local | Portable repository models; no `.f3z` files |
| Full assembly | Use current `mechanical/CAD/assembly/` design | First generated full assembly was rejected and must not be reused as an accepted baseline |
| Reporting | Targets separate from measured results | Recruiter-facing documentation must reflect actual evidence |

## Open issues and release gates

| ID | Open item | Required evidence before closing |
|---|---|---|
| O-01 | Actual parts differ from catalogue geometry | Dated measurements/photos and corrected patterns |
| O-02 | Y custom ball-nut bracket and plate fixing | Proposal drawn (bracket sheet Rev A, gantry plate Rev B). Still needs the real nut pattern, CAD update and dry-fit; no catalogue part trimming to fake a fit |
| O-03 | X rail strips | Resolve 2 top/bottom overhang, partial B-head coverage, strip holes and parallel height |
| O-04 | Model/drawing differences | Add verified Y upright holes; reconcile X tapped/countersunk features and all attachments |
| O-05 | Four motor mounts | Use or adapt owned mounts with verified shaft heights, screws and couplings |
| O-06 | Z T8 support and nut holder | Real lead/end diameters, support arrangement, holder pattern and falling/back-driving assessment |
| O-07 | Rails and blocks | Count physical stock; reconcile eight rails/sixteen blocks needed against six/twelve baseline |
| O-08 | Full usable travel | Check extremes and intermediate positions, cutter coverage, screw/rail limits, cable movement and safe stops |
| O-09 | Spindle and bed | Measure clamp/spindle, specify bed fixing and clearance; previous assembly missed roughly rear 100 of proposed bed |
| O-10 | Controller and power | Board revision, independent Y-driver/homing capability, motor curves/current, supply ratings and spindle controller compatibility |
| O-11 | Safety and wiring | Reviewed E-stop/limits/power diagram, grounding, cable sizing, restart behaviour and tests |
| O-12 | Engineering and performance | Completed load/stiffness calculations and recorded calibration/cutting results |

Update this record when an issue is resolved, with the date, chosen change and supporting file/test. Do not close an issue merely because a preview was regenerated.
