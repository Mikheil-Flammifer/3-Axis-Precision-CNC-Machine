# 3-Axis Precision CNC Machine

An in-progress engineering project by **Mikheil Simonishvili**: a compact CNC machine with dual SFU1204-driven Y axes, an SFU1204 X axis, a T8 Z axis and a 500 W spindle. This repository is the engineering source of truth for the CAD, fabrication drawings, parts list and build records.

![Current proposed full CNC assembly](mechanical/CAD/assembly/CNC_full_assembly_preview.png)

**Status — 3 December 2026:** proposed mechanical CAD and three fabrication sheets are available. Physical assembly, electrical integration, motion calibration and cutting performance are not verified. Orange custom parts are proposals, not approved manufacturing geometry. No drawing is released for drilling until checked against the actual hardware.

## Start here

- [Current CAD and drawing register](documentation/mechanical-design.md) — files, revisions, dimensions and known model/drawing differences.
- [Assembly and fabrication guide](documentation/assembly-guide.md) — practical work order and stop points.
- [Step-by-step project plan](documentation/project-plan.md) — eleven phases and completion checks.
- [System architecture](documentation/system-architecture.md) and [requirements](documentation/project-requirements.md).
- [Design decisions and open issues](documentation/design-decisions.md).
- [Verification plan](documentation/testing/verification-plan.md) and [project progress](documentation/project-progress.md).
- [Parts list](BOM/components.csv) — inventory baseline; rail quantities and several assignments still need reconciliation.

## Models

| Assembly | STEP | Preview |
|---|---|---|
| Base | [Base.step](mechanical/CAD/components/base-frame/Base.step) | [Base](mechanical/CAD/components/base-frame/base_preview.png) |
| X axis | [X STEP](mechanical/CAD/components/x-axis/SFU1204_MGN12_construction_X_axis.step) | [X](mechanical/CAD/components/x-axis/x_axis_preview.png) |
| One Y side | [Y STEP](mechanical/CAD/components/y-axis/SFU1204_MGN12_construction_Y_axis.step) | [Y](mechanical/CAD/components/y-axis/y_axis_preview.png) |
| Z axis | [Z_axis.step](mechanical/CAD/components/z-axis/Z_axis.step) | [Z](mechanical/CAD/components/z-axis/z_axis_preview.png) |
| Full machine | [Full STEP](mechanical/CAD/assembly/CNC_full_assembly.step) | [Full machine](mechanical/CAD/assembly/CNC_full_assembly_preview.png) |

## Targets, not results

Positioning accuracy: **±0.1 mm target**, not measured. The earlier approximately 150 × 150 × 150 mm work-envelope figure remains provisional; screw length and frame dimensions are not usable travel. Repeatability, feed rates, cut quality and suitability for aluminium must be established through testing. Computer vision is a later extension after the basic machine works safely.

## Repository map

- `mechanical/CAD/components/` — subsystem STEP models and PNG previews.
- `mechanical/CAD/assembly/` — current full-machine model and preview.
- `mechanical/drawings/` — proposed manufacturing PDFs.
- `BOM/` — component inventory.
- `documentation/` — design, work plan, decisions, calculations and verification.
- Future build records: `electrical/`, `firmware/`, `media/photos/` and `software/` as those stages are completed.

STEP and PNG are the published CAD formats. Keep editable Fusion archives locally; do not reintroduce `.f3z`. Replace existing filenames when revising a model and update its preview, affected drawing and documentation together. Preserve Git history; do not treat a polished render as proof of buildability.
