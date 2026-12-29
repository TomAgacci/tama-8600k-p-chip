============================================================
TAMA-8600K-P
MACHINING AND SEMICONDUCTOR ENGINEERING PACKAGE
============================================================

Mechanical Drawing: TAMA-MECH-001
Mechanical Revision: D
Architecture: TAMA PlusMinus / SPR-120 / Geoxel
Copyright (C) 2026 Maximillian C Smith

License:
Creative Commons Attribution-NonCommercial-NoDerivatives
4.0 International (CC BY-NC-ND 4.0)

============================================================
1. PROJECT DESCRIPTION
============================================================

The TAMA-8600K-P is a proposed application processor designed
around modular mathematical reduction, shared arithmetic
resources, selective parallel processing and the Geoxel
graphics architecture.

The architecture aims to compete with the Rockchip RK3066
while reducing dedicated arithmetic circuit duplication.

The processor uses a standardized PlusMinus mathematical
cell, programmable Reduction ROM and Selective Parallel
Reduction (SPR) resource scheduler.

This package provides preliminary mechanical machining
specifications, engineering documentation and a theoretical
60 FPS graphics demonstration.

============================================================
2. PROCESSOR SPECIFICATIONS
============================================================

Processor designation:          TAMA-8600K-P
Proposed CPU cores:             2
Proposed CPU word width:        32 bits
Total arithmetic lanes:         120
Graphics arithmetic lanes:      64
Graphics processing hives:      4
Arithmetic modules per lane:    32
Total PM1 modules:              3,840
Transistors per PM1 module:      52
NAND gates per PM1 module:      13

Base arithmetic transistors:    199,680
Graphics arithmetic transistors:106,496

Partial chip transistor estimate:
45,026,304

The partial estimate excludes additional control circuitry,
physical routing, pipeline registers, memory peripheral
circuits, interfaces and other unfinished subsystems.

============================================================
3. PERFORMANCE TARGETS
============================================================

Initial FPGA clock:             100 MHz
Proposed graphics clock:        400 MHz
Proposed CPU clock:             800-1600 MHz
Memory interface target:        DDR3-1600
Memory bus width:               32 bits
Peak theoretical bandwidth:     6.40 GB/s
Modeled effective bandwidth:    4.48 GB/s

Graphics target:
1280 x 720 at 60 frames per second

Extended graphics target:
1920 x 1080 at 60 frames per second

Frame deadline:
16.667 milliseconds

These figures are engineering targets and theoretical
estimates, not verified silicon performance measurements.

============================================================
4. SELECTIVE PARALLEL REDUCTION
============================================================

The SPR controller selectively activates mathematical
resources according to computational demand.

Supported architectural configurations:

SPR-004:      4 arithmetic lanes
SPR-016:     16 arithmetic lanes
SPR-032:     32 arithmetic lanes
SPR-060:     60 arithmetic lanes
SPR-096:     96 arithmetic lanes
SPR-120:    120 arithmetic lanes

Proposed scheduler functions:

- Cross-bank workload redistribution.
- Multiple arithmetic requests per clock cycle.
- Geoxel frame-deadline scheduling.
- Dedicated display and audio reservations.
- Memory bandwidth arbitration.
- Clock gating.
- Power-domain control.
- Performance monitoring.
- Thermal monitoring.
- Tagged request and result routing.

Physical power gating and integrated scheduler performance
require hardware implementation and verification.

============================================================
5. GEOXEL GRAPHICS ARRAY
============================================================

G0: Geometry and relative coordinates.
G1: Visibility, clipping and projection.
G2: Rasterization and depth processing.
G3: Texture, lighting and color processing.

Each graphics hive is allocated 16 arithmetic lanes in the
proposed performance architecture.

Total graphics arithmetic lanes: 64

The Geoxel architecture uses a stationary relative-zero
viewfinder with geometry positioned relative to the viewing
origin.

Proposed features include:

- Relative-zero coordinate processing.
- Six-plane visibility testing.
- Rear-face culling.
- Perspective projection.
- Geometry caching.
- Tile-local rendering.
- Texture processing.
- Depth processing.
- Framebuffer output.

Complete hardware integration remains pending.

============================================================
6. MECHANICAL MACHINING SPECIFICATIONS
============================================================

Drawing number: TAMA-MECH-001
Revision:       D
Units:          Millimeters
Material:       Proposed 6061-T6 aluminum
Component:      Nonfunctional mechanical trial carrier

Overall length:      40.00 +/- 0.10 mm
Overall width:       40.00 +/- 0.10 mm
Overall thickness:    2.00 +/- 0.05 mm

Central cavity:

Width:               10.20 +/- 0.02 mm
Length:              10.20 +/- 0.02 mm
Depth:                0.50 +/- 0.02 mm
Nominal center X:    20.00 mm
Nominal center Y:    20.00 mm

Minimum remaining floor thickness:

1.95 - 0.52 = 1.43 mm

Cavity corner radius, surface finish and location tolerance
must be approved before machining.

============================================================
7. MOUNTING HOLE SPECIFICATIONS
============================================================

Number of mounting holes: 4
Hole diameter:            3.40 +/- 0.05 mm
Hole type:                Through-hole
Proposed fastener:        M3 clearance
Threading:                None
Countersink:              None
Nominal hole pitch:       30.00 x 30.00 mm

HOLE     BASIC X     BASIC Y     DIAMETER
------------------------------------------------------------
H1        5.00        5.00       3.40 +/- 0.05
H2       35.00        5.00       3.40 +/- 0.05
H3        5.00       35.00       3.40 +/- 0.05
H4       35.00       35.00       3.40 +/- 0.05
------------------------------------------------------------

Coordinates originate from the intersection of datum
surfaces B and C, viewed from datum A.

============================================================
8. GEOMETRIC DIMENSIONING AND TOLERANCING
============================================================

Datum A:
Primary reference, upper planar surface.

Datum B:
Secondary reference, left planar side surface.

Datum C:
Tertiary reference, bottom planar side surface in top view.

Mounting hole feature control frame:

4X DIA 3.40 +/- 0.05 THRU

+----------+-----------+-----+-----+-----+
| POSITION | DIA 0.20  |  A  |  B  |  C  |
+----------+-----------+-----+-----+-----+

Material condition:
Regardless of Feature Size (RFS).

Position tolerance zone:
0.20 mm diameter.

Maximum radial displacement:
0.10 mm.

Bonus tolerance:
None.

This position control supersedes independent X/Y coordinate
tolerances from earlier mechanical revisions.

The position requirement applies throughout the mounting
hole thickness.

Datum surface flatness and perpendicularity requirements
remain subject to engineering approval.

============================================================
9. MECHANICAL DRAWING
============================================================

                  40.00 +/- 0.10
           <------------------------>

           +------------------------+
           |                        |
           |  O H3            H4 O  |
           |                        |
           |      +----------+      |
           |      |          |      |
           |      |  CAVITY  |      | 40.00
           |      |  10.20   |      | +/-0.10
           |      |          |      |
           |      +----------+      |
           |                        |
           |  O H1            H2 O  |
           |                        |
 DATUM B ->+------------------------+
           ^
           DATUM C (bottom side surface)

Top planar surface: DATUM A

All four mounting holes:

4X DIA 3.40 +/- 0.05 THRU
POSITION DIA 0.20 | A | B | C

Not to scale.

The accompanying SVG and PNG drawings contain the complete
dimensioned views and position-tolerance callout.

============================================================
10. MACHINING INSPECTION REQUIREMENTS
============================================================

The manufacturer shall review the proposed specifications
before accepting the machining work order.

Inspection requirements:

1. Verify overall carrier dimensions.
2. Verify carrier thickness.
3. Verify cavity width, length and depth.
4. Verify remaining floor thickness.
5. Verify all four mounting hole diameters.
6. Establish datum reference frame A-B-C.
7. Verify mounting hole-axis positions.
8. Verify through-hole condition.
9. Remove machining burrs from both faces.
10. Supply a dimensional inspection report.
11. Supply material identification or certification.
12. Confirm compatibility with the proposed mating fixture.

Coordinate measuring machine inspection or an equivalent
qualified measurement method is recommended.

============================================================
11. RK3066 THEORETICAL GRAPHICS COMPARISON
============================================================

Default modeled resolution: 1280 x 720
Target frame rate:          60 FPS
Frame deadline:             16.667 ms

MEASUREMENT          RK3066 MODEL    TAMA-8600K-P MODEL
------------------------------------------------------------
Memory bandwidth     2.24 GB/s       4.48 GB/s
Computation time    11.06 ms         6.65 ms
Memory access       13.99 ms         6.99 ms
Total frame time    20.52 ms        11.32 ms
Uncapped FPS        48.74           88.36
Display-capped FPS  48.74           60.00
60 FPS deadline     MISS            PASS
------------------------------------------------------------

These calculations use assumed workload rates, memory
efficiencies, scheduler utilization and overlap between
computation and memory access.

They do not establish that TAMA-8600K-P outperforms actual
RK3066 silicon.

Rockchip reference documentation:

https://www.rock-chips.com/upload/DatasheetRK3066.pdf

============================================================
12. JAVASCRIPT GRAPHICS SIMULATOR
============================================================

Filename:

TAMA_RK3066_60FPS.html

Open directly in a compatible web browser.

No external libraries or internet connection are required.

Features:

- Side-by-side animated graphics.
- Geoxel-style rotating geometry.
- Relative-zero viewfinder.
- Rear-face culling.
- Adjustable resolution.
- Adjustable graphics frequency.
- Adjustable SPR issue width.
- Adjustable memory efficiency.
- Adjustable workload complexity.
- Theoretical FPS calculations.
- Frame-deadline indicators.
- Pause and reset controls.

The simulator is a behavioral demonstration and theoretical
performance model, not a transistor-level hardware emulator.

============================================================
13. PACKAGE CONTENTS
============================================================

TAMA_8600K_P_Machining_RevD.zip

    TAMA_8600K_Machining_Drawing.svg
    TAMA_8600K_Machining_RevD.png
    TAMA_RK3066_60FPS.html
    HOLE_COORDINATES.csv
    GD_AND_T.txt
    MACHINING_COUPON.txt
    MANUFACTURING_RFQ.md
    COMPARISON.md
    README.md
    LICENSE.txt

Revision D adds the complete position-tolerance callout,
mounting hole leader and raster drawing preview.

Previous mechanical dimensions remain unchanged.

============================================================
14. SEMICONDUCTOR MANUFACTURING REQUIREMENTS
============================================================

The following requirements must be completed before
functional semiconductor fabrication:

- Integrated SystemVerilog RTL.
- Arithmetic verification.
- Scheduler verification.
- FPGA synthesis.
- Static timing analysis.
- Complete CPU instruction implementation.
- Complete Geoxel rasterization implementation.
- DDR controller and physical interface implementation.
- Memory coherence verification.
- Physical transistor characterization.
- Foundry process design kit integration.
- Physical placement and routing.
- Clock-tree implementation.
- Power distribution verification.
- Design rule checking (DRC).
- Layout versus schematic verification (LVS).
- Semiconductor packaging specifications.
- Electrical and thermal qualification.
- Operating system and graphics driver development.

A functional semiconductor cannot be manufactured from the
mechanical drawing alone.

The supplied mechanical drawing specifies a nonfunctional
prototype carrier, not the semiconductor die itself.

============================================================
15. MANUFACTURING RELEASE STATUS
============================================================

Mechanical engineering documentation: PRELIMINARY
Machining quotation:                  PERMITTED FOR REVIEW
Mechanical production release:        PENDING APPROVAL
Arithmetic RTL verification:          INCOMPLETE
Integrated FPGA verification:         PENDING
Silicon timing verification:          PENDING
Semiconductor fabrication release:    NOT APPROVED

============================================================
16. COPYRIGHT AND LICENSE
============================================================

Copyright (C) 2026 Maximillian C Smith.

This work is licensed under the Creative Commons
Attribution-NonCommercial-NoDerivatives 4.0 International
License (CC BY-NC-ND 4.0).

Attribution:
Credit must be provided to the copyright holder.

NonCommercial:
The licensed material may not be used for commercial
purposes under this license.

NoDerivatives:
Adapted material may not be distributed under this license.

Commercial manufacturing, distribution of modified designs
and other activities outside the license require separate
authorization where applicable.

Third-party intellectual property remains subject to its
respective ownership and licensing conditions.

License information:
https://creativecommons.org/licenses/by-nc-nd/4.0/

Full legal code:
https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode

============================================================
TAMA-8600K-P
PLUSMINUS MATHEMATICAL REDUCTION ARCHITECTURE
SELECTIVE PARALLEL REDUCTION / GEOXEL GRAPHICS ARRAY

COPYRIGHT (C) 2026 MAXIMILLIAN C SMITH
============================================================
END OF README
============================================================
