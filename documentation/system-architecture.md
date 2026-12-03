# System architecture

**Updated:** 3 December 2026. **Status:** proposed, not physically verified.

## Mechanical load path

```text
Three 2040 cross-members + two outward-facing C-beams
  -> two Y units: screw in channel; rails on upper/lower legs
  -> two vertical Y gantry plates
  -> X-frame uprights and C-beam gantry
  -> X carriage
  -> proposed Z adapter and Z axis
  -> owned spindle clamp -> 500 W spindle -> cutter
```

| Axis | Drive | Guidance | Motors |
|---|---|---|---:|
| Y, dual | Two SFU1204 × 500 | Four MGN12 × 400, eight MGN12H blocks | 2 NEMA 17 |
| X | SFU1204 × 400 | Two MGN12 × 300, four MGN12H blocks | 1 NEMA 17 |
| Z | T8 × 300, actual lead to confirm | Two MGN12 × 200, four MGN12H blocks | 1 NEMA 17 |

BK10/BF10 locate the SFU screws; Y uses Rev C angle supports beyond the beam ends and a custom nut connection. X uses a proposed front bridge, DSG12H and rail strips. Z needs a verified T8-specific support/nut arrangement. Gantry, motor, adapter and nut fixing details remain open; see the [design register](mechanical-design.md).

## Electrical and control concept

```text
Computer / CAM -> G-code -> MKS DLC32 CNC MAX
  -> compatible step/direction drivers -> X, Y-left, Y-right, Z motors
  -> verified homing/limit inputs
  -> compatible spindle control electronics -> spindle

24 V supply -> compatible controller / motor electronics
48 V supply -> compatible spindle electronics (verify spindle rating)
Hardware E-stop -> reviewed removal of hazardous actuator power
```

The inventory includes TMC2209 modules, four NEMA 17 motors, eight limit switches, a fan, drag chains and an emergency-stop button. These entries are not a wiring design. Check exact board revision, driver sockets/current, supply current, motor models and spindle control requirements. A fourth motor output does not automatically imply independent dual-Y auto-squaring support. Decide firmware and homing strategy only after confirming actual capabilities.

Protective earthing, appropriately sized wiring/fusing, shielding and safe switching must be designed and reviewed. An E-stop must not rely exclusively on firmware; test that it stops hazardous movement/spindle operation and requires deliberate restart.

## Software and future vision

Firmware must support verified motion, homing and limits; record the exact version and configuration. Calibrate steps per unit using measured travel. Computer vision/OpenCV remains a future extension for workpiece alignment or inspection after the basic CNC has been validated; it is not present in the current mechanical model.

## Document locations

This is the canonical architecture document. The nested architecture file links here to avoid two competing versions. Calculations live in `documentation/calculations/`; validation in `documentation/testing/`; planned wiring in `electrical/`; firmware records in `firmware/`. These future records must not be described as completed.
