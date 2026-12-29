# TAMA-8600K-P

## Machining and Semiconductor Engineering Package

| Document Information | Specification |
|---|---|
| Mechanical Drawing | TAMA-MECH-001 |
| Mechanical Revision | D |
| Processor | TAMA-8600K-P |
| Architecture | PlusMinus / SPR-120 / Geoxel |
| Copyright | © 2026 Maximillian C Smith |
| License | CC BY-NC-ND 4.0 International |
| Release Status | Preliminary Engineering |

---

## Table of Contents

1. Project Description
2. Processor Specifications
3. Performance Targets
4. Selective Parallel Reduction
5. Geoxel Graphics Array
6. Mechanical Machining Specifications
7. Mounting Hole Specifications
8. Geometric Dimensioning and Tolerancing
9. Mechanical Drawing
10. Machining Inspection Requirements
11. RK3066 Theoretical Graphics Comparison
12. JavaScript Graphics Simulator
13. Package Contents
14. Semiconductor Manufacturing Requirements
15. Manufacturing Release Status
16. Copyright and License

---

## 1. Project Description

The TAMA-8600K-P is a proposed application processor designed
around modular mathematical reduction, shared arithmetic
resources, selective parallel processing, and the Geoxel
graphics architecture.

The architecture aims to compete with the Rockchip RK3066
while reducing dedicated arithmetic circuit duplication.

The processor uses a standardized PlusMinus mathematical
cell, programmable Reduction ROM, and Selective Parallel
Reduction (SPR) resource scheduler.

This package provides preliminary mechanical machining
specifications, engineering documentation, and a theoretical
60 FPS graphics demonstration.

---

## 2. Processor Specifications

| Component | Specification |
|---|---:|
| Processor designation | TAMA-8600K-P |
| Proposed CPU cores | 2 |
| CPU word width | 32 bits |
| Total arithmetic lanes | 120 |
| Graphics arithmetic lanes | 64 |
| Graphics processing hives | 4 |
| Arithmetic modules per lane | 32 |
| Total PM1 modules | 3,840 |
| Transistors per PM1 module | 52 |
| NAND gates per PM1 module | 13 |
| Base arithmetic transistors | 199,680 |
| Graphics arithmetic transistors | 106,496 |
| Partial chip transistor estimate | 45,026,304 |

### Transistor Allocation

| Processing Subsystem | Lanes | PM1 Modules | Transistors |
|---|---:|---:|---:|
| CPU integer | 4 | 128 | 6,656 |
| CPU addressing | 4 | 128 | 6,656 |
| Vector processor | 16 | 512 | 26,624 |
| Geoxel graphics | 64 | 2,048 | 106,496 |
| Video processing | 16 | 512 | 26,624 |
| Display processing | 8 | 256 | 13,312 |
| DMA | 4 | 128 | 6,656 |
| Audio and control | 4 | 128 | 6,656 |
| **Total** | **120** | **3,840** | **199,680** |

### Partial Chip Transistor Estimate

| Component | Transistors |
|---|---:|
| Arithmetic array | 199,680 |
| Baseline memory storage | 34,603,008 |
| Additional graphics storage | 10,223,616 |
| **Partial total** | **45,026,304** |

> The partial estimate excludes additional control circuitry,
> physical routing, pipeline registers, memory peripheral
> circuits, interfaces, and unfinished subsystems.

---

## 3. Performance Targets

| Parameter | Proposed Specification |
|---|---:|
| Initial FPGA clock | 100 MHz |
| Graphics clock | 400 MHz |
| CPU clock | 800–1,600 MHz |
| Memory interface | DDR3-1600 |
| Memory bus width | 32 bits |
| Peak theoretical bandwidth | 6.40 GB/s |
| Modeled effective bandwidth | 4.48 GB/s |
| Primary graphics resolution | 1280 × 720 |
| Extended graphics resolution | 1920 × 1080 |
| Target frame rate | 60 FPS |
| Frame deadline | 16.667 ms |

### Graphics Performance Requirements

| Resolution | FPS | Pixels per Second |
|---|---:|---:|
| 640 × 480 | 60 | 18,432,000 |
| 1280 × 720 | 60 | 55,296,000 |
| 1920 × 1080 | 60 | 124,416,000 |

> These figures are engineering targets and theoretical
> estimates, not verified silicon performance measurements.

---

## 4. Selective Parallel Reduction

The SPR controller selectively activates mathematical
resources according to computational demand.

### Supported Architectural Configurations

| Configuration | Arithmetic Lanes | Active Arithmetic Transistors |
|---|---:|---:|
| SPR-004 | 4 | 6,656 |
| SPR-016 | 16 | 26,624 |
| SPR-032 | 32 | 53,248 |
| SPR-060 | 60 | 99,840 |
| SPR-096 | 96 | 159,744 |
| SPR-120 | 120 | 199,680 |

Inactive lanes remain physically present.

### Proposed Scheduler Functions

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

---

## 5. Geoxel Graphics Array

| Graphics Hive | Function | Arithmetic Lanes |
|---|---|---:|
| G0 | Geometry and relative coordinates | 16 |
| G1 | Visibility, clipping and projection | 16 |
| G2 | Rasterization and depth processing | 16 |
| G3 | Texture, lighting and color processing | 16 |
| **Total** | | **64** |

The Geoxel architecture uses a stationary relative-zero
viewfinder with geometry positioned relative to the
viewing origin.

### Proposed Graphics Features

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

---

## 6. Mechanical Machining Specifications

| Parameter | Specification |
|---|---|
| Drawing number | TAMA-MECH-001 |
| Revision | D |
| Units | Millimeters |
| Proposed material | 6061-T6 aluminum |
| Component | Nonfunctional mechanical trial carrier |

### Overall Dimensions

| Feature | Nominal Dimension | Tolerance |
|---|---:|---:|
| Overall length | 40.00 mm | ±0.10 mm |
| Overall width | 40.00 mm | ±0.10 mm |
| Overall thickness | 2.00 mm | ±0.05 mm |

### Central Cavity

| Feature | Nominal Dimension | Tolerance |
|---|---:|---:|
| Cavity width | 10.20 mm | ±0.02 mm |
| Cavity length | 10.20 mm | ±0.02 mm |
| Cavity depth | 0.50 mm | ±0.02 mm |
| Cavity center X | 20.00 mm | Pending approval |
| Cavity center Y | 20.00 mm | Pending approval |
| Minimum remaining floor | 1.43 mm | Minimum |

### Minimum Floor Calculation

    Minimum carrier thickness = 2.00 - 0.05
                              = 1.95 mm

    Maximum cavity depth      = 0.50 + 0.02
                              = 0.52 mm

    Minimum remaining floor   = 1.95 - 0.52
                              = 1.43 mm

Cavity corner radius, surface finish, and location tolerance
must be approved before machining.

---

## 7. Mounting Hole Specifications

| Parameter | Specification |
|---|---|
| Number of mounting holes | 4 |
| Hole diameter | Ø3.40 ±0.05 mm |
| Hole type | Through-hole |
| Proposed fastener | M3 clearance |
| Threading | None |
| Countersink | None |
| Basic hole pitch | 30.00 × 30.00 mm |
| Position tolerance | Ø0.20 mm |

### Hole Coordinate Table

| Hole | Basic X (mm) | Basic Y (mm) | Diameter (mm) |
|---|---:|---:|---:|
| H1 | 5.00 | 5.00 | Ø3.40 ±0.05 |
| H2 | 35.00 | 5.00 | Ø3.40 ±0.05 |
| H3 | 5.00 | 35.00 | Ø3.40 ±0.05 |
| H4 | 35.00 | 35.00 | Ø3.40 ±0.05 |

Coordinates originate from the intersection of datum
surfaces B and C, viewed from datum A.

---

## 8. Geometric Dimensioning and Tolerancing

### Datum Reference System

| Datum | Reference Surface | Classification |
|---|---|---|
| A | Upper planar surface | Primary |
| B | Left planar side surface | Secondary |
| C | Bottom planar side surface in top view | Tertiary |

### Mounting Hole Feature Control Frame

    4X Ø3.40 ±0.05 THRU

    +-----+----------+-----+-----+-----+
    |  ⌖  |  Ø0.20   |  A  |  B  |  C  |
    +-----+----------+-----+-----+-----+

### Position Control

| Parameter | Specification |
|---|---|
| Geometric characteristic | Position |
| Tolerance zone | Cylindrical |
| Tolerance zone diameter | 0.20 mm |
| Maximum radial displacement | 0.10 mm |
| Material condition | RFS |
| Bonus tolerance | None |
| Datum precedence | A-B-C |
| Applicable features | All four mounting holes |
| Dimensioning convention | Proposed ASME Y14.5-style |

This position control supersedes independent X/Y coordinate
tolerances from earlier mechanical revisions.

The position requirement applies throughout the mounting
hole thickness.

Datum surface flatness and perpendicularity requirements
remain subject to engineering approval.

---

## 9. Mechanical Drawing

### Top View

                  40.00 ±0.10 mm
           <------------------------>

           +------------------------+
           |                        |
           |  O H3            H4 O  |
           |                        |
           |      +----------+      |
           |      |          |      |
           |      |  CAVITY  |      | 40.00
           |      |  10.20   |      | ±0.10
           |      |          |      |
           |      +----------+      |
           |                        |
           |  O H1            H2 O  |
           |                        |
 DATUM B ->+------------------------+
           ^
           DATUM C

Top planar surface: Datum A.

### Cross-Section

                  10.20 ±0.02
                 <---------->

    DATUM A
        __________________          __________________
                          |________|
                           0.50 mm
        ______________________________________________

        Overall thickness: 2.00 ±0.05 mm
        Minimum floor:     1.43 mm

### Full Engineering Drawing

TAMA_8600K_Machining_RevD.png

### Vector Drawing

TAMA_8600K_Machining_Drawing.svg

> Drawings are not to scale. Use specified dimensions
> rather than measuring the illustrations.

---

## 10. Machining Inspection Requirements

The manufacturer shall review the proposed specifications
before accepting the machining work order.

### Inspection Checklist

- [ ] Verify overall carrier length.
- [ ] Verify overall carrier width.
- [ ] Verify carrier thickness.
- [ ] Verify cavity width.
- [ ] Verify cavity length.
- [ ] Verify cavity depth.
- [ ] Verify remaining floor thickness.
- [ ] Verify all four mounting hole diameters.
- [ ] Establish datum reference frame A-B-C.
- [ ] Verify mounting hole-axis positions.
- [ ] Verify through-hole condition.
- [ ] Remove machining burrs from both faces.
- [ ] Supply dimensional inspection report.
- [ ] Supply material identification or certification.
- [ ] Confirm compatibility with the proposed mating fixture.

Coordinate measuring machine (CMM) inspection or an
equivalent qualified measurement method is recommended.

---

## 11. RK3066 Theoretical Graphics Comparison

### Default Simulation Configuration

| Parameter | Value |
|---|---:|
| Resolution | 1280 × 720 |
| Target frame rate | 60 FPS |
| Frame deadline | 16.667 ms |
| TAMA graphics frequency | 400 MHz |
| SPR issue width | 16 |
| Memory utilization | 70% |
| Compute/memory overlap | 50% |

### Theoretical Results

| Measurement | RK3066 Model | TAMA-8600K-P Model |
|---|---:|---:|
| Effective memory bandwidth | 2.24 GB/s | 4.48 GB/s |
| Computation time | 11.06 ms | 6.65 ms |
| Memory access time | 13.99 ms | 6.99 ms |
| Total frame time | 20.52 ms | 11.32 ms |
| Uncapped FPS | 48.74 | 88.36 |
| Display-capped FPS | 48.74 | 60.00 |
| 60 FPS deadline | MISS | PASS |

These calculations use assumed workload rates, memory
efficiencies, scheduler utilization, and overlap between
computation and memory access.

They do not establish that TAMA-8600K-P outperforms actual
RK3066 silicon.

### Reference Documentation

[Rockchip RK3066 Datasheet](https://www.rock-chips.com/upload/DatasheetRK3066.pdf)

---

## 12. JavaScript Graphics Simulator

### Application

TAMA_RK3066_60FPS.html

Open the HTML file directly in a compatible web browser.

No external libraries or internet connection are required.

### Simulator Features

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

> The simulator is a behavioral demonstration and theoretical
> performance model, not a transistor-level hardware emulator.

---

## 13. Package Contents

### Manufacturing Archive

    TAMA_8600K_P_Machining_RevD.zip
    |
    |-- TAMA_8600K_Machining_Drawing.svg
    |-- TAMA_8600K_Machining_RevD.png
    |-- TAMA_RK3066_60FPS.html
    |-- HOLE_COORDINATES.csv
    |-- GD_AND_T.txt
    |-- MACHINING_COUPON.txt
    |-- MANUFACTURING_RFQ.md
    |-- COMPARISON.md
    |-- README.md
    `-- LICENSE.txt

### File Descriptions

| Filename | Description |
|---|---|
| TAMA_8600K_Machining_Drawing.svg | Vector engineering drawing |
| TAMA_8600K_Machining_RevD.png | Raster drawing preview |
| TAMA_RK3066_60FPS.html | JavaScript graphics simulator |
| HOLE_COORDINATES.csv | Mounting hole coordinate data |
| GD_AND_T.txt | Geometric tolerance specification |
| MACHINING_COUPON.txt | Mechanical machining specification |
| MANUFACTURING_RFQ.md | Manufacturer quotation documentation |
| COMPARISON.md | RK3066 architectural comparison |
| README.md | Project documentation |
| LICENSE.txt | Copyright and licensing information |

### Revision History

| Revision | Description |
|---|---|
| A | Original dimensioned machining drawing |
| B | Added hole locations and diameters |
| C | Added position tolerances and datum references |
| D | Added full position callout, leader and PNG preview |

Previous mechanical dimensions remain unchanged.

---

## 14. Semiconductor Manufacturing Requirements

The following requirements must be completed before
functional semiconductor fabrication.

### Digital Hardware Verification

- [ ] Integrated SystemVerilog RTL.
- [ ] Arithmetic verification.
- [ ] Scheduler verification.
- [ ] FPGA synthesis.
- [ ] Static timing analysis.
- [ ] Complete CPU instruction implementation.
- [ ] Complete Geoxel rasterization implementation.
- [ ] DDR controller and physical interface implementation.
- [ ] Memory coherence verification.

### Physical Semiconductor Design

- [ ] Physical transistor characterization.
- [ ] Foundry process design kit integration.
- [ ] Physical placement and routing.
- [ ] Clock-tree implementation.
- [ ] Power distribution verification.
- [ ] Design rule checking (DRC).
- [ ] Layout versus schematic verification (LVS).
- [ ] Semiconductor packaging specifications.
- [ ] Electrical qualification.
- [ ] Thermal qualification.

### Software Development

- [ ] CPU bootloader.
- [ ] Operating system support.
- [ ] Memory management implementation.
- [ ] Geoxel graphics drivers.
- [ ] Graphics API compatibility.
- [ ] Performance benchmarking.

> A functional semiconductor cannot be manufactured from
> the mechanical drawing alone. The supplied mechanical
> drawing specifies a nonfunctional prototype carrier,
> not the semiconductor die itself.

---

## 15. Manufacturing Release Status

| Development Stage | Status |
|---|---|
| Mechanical engineering documentation | Preliminary |
| Machining quotation | Available for review |
| Dimensioned machining drawing | Included |
| Hole coordinate specifications | Included |
| Geometric tolerance specification | Included |
| Theoretical graphics simulator | Included |
| Mechanical production release | Pending approval |
| Arithmetic RTL verification | Incomplete |
| Integrated FPGA verification | Pending |
| Silicon timing verification | Pending |
| Semiconductor fabrication release | Not approved |

### Manufacturing Notice

This package is intended for preliminary engineering
review, prototype development, machining quotations,
and theoretical performance evaluation.

Production manufacturing requires additional engineering
approval and verified semiconductor fabrication data.

---

## 16. Copyright and License

**Copyright © 2026 Maximillian C Smith.**

This work is licensed under the:

**Creative Commons Attribution-NonCommercial-NoDerivatives
4.0 International License (CC BY-NC-ND 4.0).**

### License Conditions

#### Attribution (BY)

Credit must be provided to the copyright holder.

#### NonCommercial (NC)

The licensed material may not be used for commercial
purposes under this license.

#### NoDerivatives (ND)

Adapted material may not be distributed under this license.

### Manufacturing Authorization

Commercial manufacturing, distribution of modified designs,
and activities outside the license require separate
authorization where applicable.

Third-party intellectual property remains subject to its
respective ownership and licensing conditions.

### License References

- [Creative Commons BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)
- https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode
- LICENSE.txt

---

# TAMA-8600K-P

**PlusMinus Mathematical Reduction Architecture**

**Selective Parallel Reduction (SPR-120)**

**Geoxel Graphics Processing Array**

Copyright © 2026 Maximillian C Smith

Licensed under CC BY-NC-ND 4.0 International.

---

**END OF README**
