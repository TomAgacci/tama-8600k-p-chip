# TAMA-8600K-P

# TAMA-8600K-P

## Scalable RISC-V Processor and Semiconductor Manufacturing Package

**Architecture Revision:** 3.1  
**Processor:** TAMA-8600K-P  
**Mathematical Architecture:** PlusMinus Reduction ROM  
**Resource Controller:** Selective Parallel Reduction (SPR-120)  
**Graphics Architecture:** Geoxel  
**Instruction Set Target:** RV32IMAC_Zicsr_Zifencei  
**Copyright:** © 2026 Maximillian C Smith  
**License:** CC BY-NC-ND 4.0 International  
**Manufacturing Status:** Preliminary Engineering  

---

## 1. Project Description

The TAMA-8600K-P is a proposed scalable application processor
based on mathematical reduction, modular transistor arrays,
selective parallel processing, and the Geoxel graphics engine.

The processor is designed to preserve a single logical
architecture across multiple physical semiconductor sizes.

Unlike architectures that reduce processing capabilities
by removing arithmetic resources, the TAMA-8600K-P physical
scaling model preserves the same computational resources
while changing the physical dimensions of the semiconductor
implementation.

The fundamental design principle is:

**One processor. One instruction set. One transistor
allocation. Multiple physical sizes.**

The processor targets RISC-V instruction compatibility
while retaining the original PlusMinus mathematical
architecture.

RISC-V compatibility remains subject to complete
implementation and architectural verification.

---

## 2. Master Processor Specifications

| Component | Specification |
|---|---|
| Processor designation | TAMA-8600K-P |
| Architectural word width | 32-bit |
| CPU architecture target | RISC-V RV32IMAC |
| CPU cores | 2 |
| Registers per core | 32 × 32-bit |
| Arithmetic architecture | PlusMinus |
| Mathematical controller | Reduction ROM |
| Resource controller | SPR-120 |
| Total arithmetic lanes | 120 |
| Graphics arithmetic lanes | 64 |
| Graphics partitions | 4 |
| PM1 modules | 3,840 |
| PM1 transistor count | 52 |
| PM1 NAND gate count | 13 |
| Arithmetic transistor count | 199,680 |
| Graphics arithmetic transistors | 106,496 |
| Partial chip transistor estimate | 45,026,304 |
| SRAM target | 256 KiB |
| L2 cache target | 512 KiB |
| External memory target | DDR3-1600 |
| Memory bus width | 32-bit |
| Initial FPGA clock | 100 MHz |
| Graphics clock target | 400 MHz |
| CPU clock target | 800–1,600 MHz |
| Manufacturing process candidate | 40 nm class |

All operating frequencies, transistor estimates, and
manufacturing parameters remain subject to verification.

---

## 3. PlusMinus Mathematical Architecture

The fundamental arithmetic component is the PM1 modular
addition and subtraction cell.

Each PM1 module contains:

- 13 proposed two-input NAND gates.
- 26 nominal PMOS transistors.
- 26 nominal NMOS transistors.
- 52 nominal MOSFET transistors.
- Addition and subtraction mode control.
- Carry input.
- Carry output.
- Binary result output.

### Mathematical Mode

    PM.NODE.00 = 0 : ADD
    PM.NODE.00 = 1 : SUB

### Arithmetic Transistor Formula

    PM1_TRANSISTORS = 52
    DATAPATH_BITS   = 32
    LANES           = 120

    PM1_MODULES =
        LANES * DATAPATH_BITS

    PM1_MODULES =
        120 * 32

    PM1_MODULES =
        3840

    ARITHMETIC_TRANSISTORS =
        PM1_MODULES * PM1_TRANSISTORS

    ARITHMETIC_TRANSISTORS =
        3840 * 52

    ARITHMETIC_TRANSISTORS =
        199680

The nominal structural NAND count is:

    3840 * 13 = 49920 NAND gates

These figures exclude pipeline registers, control circuitry,
memory interfaces, buffering, and physical implementation
overhead.

Actual synthesized transistor counts may differ.

---

## 4. Arithmetic Resource Allocation

| Processing Subsystem | Lanes | PM1 Modules | Arithmetic Transistors |
|---|---:|---:|---:|
| CPU integer | 4 | 128 | 6,656 |
| CPU addressing | 4 | 128 | 6,656 |
| Vector processing | 16 | 512 | 26,624 |
| Geoxel graphics | 64 | 2,048 | 106,496 |
| Video processing | 16 | 512 | 26,624 |
| Display processing | 8 | 256 | 13,312 |
| DMA processing | 4 | 128 | 6,656 |
| Audio and control | 4 | 128 | 6,656 |
| **Total** | **120** | **3,840** | **199,680** |

These allocations remain logically unchanged across all
physical semiconductor scaling configurations.

---

## 5. Partial Semiconductor Transistor Allocation

| Component | Estimated Transistors |
|---|---:|
| PlusMinus arithmetic array | 199,680 |
| Historical baseline memory estimate | 34,603,008 |
| Additional graphics storage estimate | 10,223,616 |
| **Partial semiconductor estimate** | **45,026,304** |

The partial estimate does not include all required:

- Instruction decoding.
- Register files.
- Pipeline registers.
- Clock distribution.
- Resource scheduling.
- Physical routing.
- Cache peripheral circuitry.
- DDR controllers and PHY.
- Analog circuits.
- Input/output circuitry.
- Power switching circuitry.
- Semiconductor protection circuitry.

The final transistor count must be determined through
complete implementation and physical synthesis.

---

## 6. RISC-V Instruction Architecture

The TAMA-8600K-P targets the following instruction set:

    RV32IMAC_Zicsr_Zifencei

### Instruction Set Components

| Instruction Extension | Purpose |
|---|---|
| RV32I | Base 32-bit integer instructions |
| M | Integer multiplication and division |
| A | Atomic memory operations |
| C | Compressed instruction encoding |
| Zicsr | Control and status registers |
| Zifencei | Instruction-fetch synchronization |
| F | Optional future floating-point extension |
| D | Optional future double-precision extension |

### Instruction Execution Architecture

    RISC-V INSTRUCTION
            |
            V
    INSTRUCTION DECODER
            |
            V
    REDUCTION ROM
            |
            V
    SPR RESOURCE SCHEDULER
            |
            V
    PLUSMINUS ARITHMETIC ARRAY
            |
            V
    RESULT WRITEBACK

The Reduction ROM provides internal mathematical execution
sequences without changing the programmer-visible
instruction semantics.

The processor must preserve all required RISC-V register
behavior, instruction results, memory ordering, exceptions,
and architectural state.

### Compatibility Status

| Compatibility | Status |
|---|---|
| RV32I | Partial RTL implementation |
| RV32M | Proposed |
| RV32A | Proposed |
| RV32C | Proposed |
| Zicsr | Requires implementation |
| Zifencei | Requires implementation |
| RISC-V GCC | Target |
| RISC-V binary compatibility | Unverified |
| Linux | Future integration target |
| ARM binary compatibility | Not supported natively |
| AVR binary compatibility | Not supported natively |

RISC-V architectural compatibility tests must be completed
before the processor can be described as a compliant
RISC-V implementation.

---

## 7. Selective Parallel Reduction

The SPR controller selectively activates the processor's
arithmetic resources according to workload requirements.

The physical processor always contains the same 120 lanes.

### Operating Modes

| Mode | Enabled Lanes | Enabled PM1 Modules | Arithmetic Transistors Associated With Enabled Lanes |
|---|---:|---:|---:|
| SPR-004 | 4 | 128 | 6,656 |
| SPR-016 | 16 | 512 | 26,624 |
| SPR-032 | 32 | 1,024 | 53,248 |
| SPR-060 | 60 | 1,920 | 99,840 |
| SPR-096 | 96 | 3,072 | 159,744 |
| SPR-120 | 120 | 3,840 | 199,680 |

Inactive lanes remain physically present.

### SPR Resource Control

- Dynamic arithmetic lane allocation.
- Cross-bank workload redistribution.
- Multi-issue arithmetic scheduling.
- Tagged request and result routing.
- Graphics frame-deadline scheduling.
- Display and audio reservations.
- Memory arbitration.
- Clock gating.
- Power-domain control.
- Electrical monitoring.
- Thermal monitoring.
- Performance monitoring.

### Proposed Reduction ROM Commands

| Command | Function |
|---|---|
| 0xA0 | SPR_INITIALIZE |
| 0xA1 | SPR_MEASURE_DEMAND |
| 0xA2 | SPR_ALLOCATE_LANES |
| 0xA3 | SPR_RELEASE_LANES |
| 0xA4 | SPR_CLOCK_GATE |
| 0xA5 | SPR_POWER_GATE |
| 0xA6 | SPR_MEMORY_BALANCE |
| 0xA7 | SPR_THERMAL_REGULATE |
| 0xA8 | SPR_FRAME_DEADLINE |
| 0xA9 | SPR_PERFORMANCE_RATIO |

Physical clock and power gating require qualified
implementation and verification.

---

## 8. Geoxel Graphics Architecture

The Geoxel graphics processor uses four processing hives,
each containing 16 arithmetic lanes.

| Hive | Function | Lanes |
|---|---|---:|
| G0 | Geometry and relative coordinates | 16 |
| G1 | Visibility, clipping and projection | 16 |
| G2 | Rasterization and depth processing | 16 |
| G3 | Texture, lighting and color processing | 16 |
| **Total** | | **64** |

### Graphics Architecture Functions

- Stationary relative-zero viewfinder.
- Relative coordinate transformations.
- Geometry caching.
- Six-plane visibility testing.
- Rear-face culling.
- Perspective projection.
- Tile binning.
- Tile-local rasterization.
- Depth processing.
- Texture processing.
- Color and lighting calculations.
- Framebuffer output.

### Relative Coordinate Equations

    X_RELATIVE = X_GEOMETRY - X_ORIGIN
    Y_RELATIVE = Y_GEOMETRY - Y_ORIGIN
    Z_RELATIVE = Z_GEOMETRY - Z_ORIGIN

### Graphics Arithmetic Ceiling

At a theoretical 400 MHz graphics clock:

    GRAPHICS_LANES = 64

    IDEAL_ADDITIONS_PER_SECOND =
        64 * 400000000

    IDEAL_ADDITIONS_PER_SECOND =
        25600000000

The theoretical lane-level ceiling is 25.6 billion
independent additions per second.

This assumes every lane receives an operation every cycle.

Actual throughput is limited by scheduler issue width,
memory bandwidth, instruction dependencies, routing,
and arithmetic operation complexity.

This figure is not equivalent to 25.6 GFLOPS.

---

## 9. Physical Semiconductor Scaling

All physical scaling configurations preserve:

- Two CPU cores.
- 120 arithmetic lanes.
- 64 graphics lanes.
- Four graphics hives.
- 3,840 PM1 modules.
- 199,680 nominal arithmetic transistors.
- Reduction ROM capacity.
- SPR architecture.
- RISC-V architectural instruction target.
- Logical memory capacity.
- Peripheral functionality targets.

Physical scaling does not remove computational resources.

### Reference Arithmetic Array

| Parameter | Reference Value |
|---|---:|
| Logical module columns | 64 |
| Logical module rows | 60 |
| Total PM1 modules | 3,840 |
| Assumed module pitch | 10 µm |
| Reference width | 640 µm |
| Reference height | 600 µm |
| Reference arithmetic area | 0.384 mm² |

The assumed module pitch is a geometric modeling parameter,
not a verified semiconductor fabrication dimension.

### Complete Physical Size Table

| Scale | Module Pitch | Array Width | Array Height | Arithmetic Area |
|---:|---:|---:|---:|---:|
| 200% | 20.000 µm | 1,280 µm | 1,200 µm | 1.5360 mm² |
| 150% | 15.000 µm | 960 µm | 900 µm | 0.8640 mm² |
| 100% | 10.000 µm | 640 µm | 600 µm | 0.3840 mm² |
| 75% | 7.500 µm | 480 µm | 450 µm | 0.2160 mm² |
| 50% | 5.000 µm | 320 µm | 300 µm | 0.0960 mm² |
| 25% | 2.500 µm | 160 µm | 150 µm | 0.0240 mm² |
| 12.5% | 1.250 µm | 80 µm | 75 µm | 0.0060 mm² |
| 6.25% | 0.625 µm | 40 µm | 37.5 µm | 0.0015 mm² |

These dimensions describe the mathematical arithmetic array
only. They do not represent the total semiconductor die,
package dimensions, or verified transistor feature sizes.

### Relative Area

| Linear Size Ratio | Relative Arithmetic Area |
|---:|---:|
| 200% | 400% |
| 150% | 225% |
| 100% | 100% |
| 75% | 56.25% |
| 50% | 25% |
| 25% | 6.25% |
| 12.5% | 1.5625% |
| 6.25% | 0.390625% |

---

## 10. Universal Physical Resizing Equations

Define:

    S = physical linear scaling ratio

    WIDTH_NEW =
        WIDTH_REFERENCE * S

    HEIGHT_NEW =
        HEIGHT_REFERENCE * S

    AREA_NEW =
        AREA_REFERENCE * S * S

    MODULE_PITCH_NEW =
        MODULE_PITCH_REFERENCE * S

    PM1_MODULE_COUNT =
        3840

    ARITHMETIC_TRANSISTOR_COUNT =
        199680

### Reference Equations

    WIDTH_NEW  = 640 * S
    HEIGHT_NEW = 600 * S
    AREA_NEW   = 0.384 * S * S

Widths and heights are expressed in micrometers.

Area is expressed in square millimeters.

The actual semiconductor layout must be independently
implemented for each qualified manufacturing process.

---

## 11. Electrical Resistance Scaling

Electrical conductor resistance is expressed as:

    R = resistivity * length / cross_sectional_area

Where:

- R is resistance in ohms.
- Resistivity is the electrical resistivity of the material.
- Length is the conductor length.
- Cross-sectional area depends on width and thickness.

For theoretical uniform scaling of all three conductor
dimensions, assuming unchanged material resistivity:

    RESISTANCE_NEW =
        RESISTANCE_REFERENCE / S

### Reference Resistance Scenario

    REFERENCE_RESISTANCE = 10 ohms
    REFERENCE_CURRENT    = 0.010 amperes

### Resistance and Conductor Loss Table

| Scale | Resistance | Current | Voltage Drop | Resistive Loss |
|---:|---:|---:|---:|---:|
| 200% | 5 Ω | 10 mA | 0.050 V | 0.50 mW |
| 150% | 6.667 Ω | 10 mA | 0.067 V | 0.67 mW |
| 100% | 10 Ω | 10 mA | 0.100 V | 1.00 mW |
| 75% | 13.333 Ω | 10 mA | 0.133 V | 1.33 mW |
| 50% | 20 Ω | 10 mA | 0.200 V | 2.00 mW |
| 25% | 40 Ω | 10 mA | 0.400 V | 4.00 mW |
| 12.5% | 80 Ω | 10 mA | 0.800 V | 8.00 mW |
| 6.25% | 160 Ω | 10 mA | 1.600 V | 16.00 mW |

### Ohm's Law

    VOLTAGE_DROP =
        CURRENT * RESISTANCE

    CURRENT =
        VOLTAGE / RESISTANCE

    RESISTIVE_POWER =
        CURRENT * CURRENT * RESISTANCE

    RESISTIVE_POWER =
        VOLTAGE * CURRENT

These reference values describe an illustrative isolated
conductor, not the processor's total electrical resistance.

Actual conductor resistance requires process-specific
electrical characterization.

---

## 12. Dynamic Power Scaling

Dynamic semiconductor power is approximated by:

    P_DYNAMIC =
        ACTIVITY * CAPACITANCE * VOLTAGE^2 * FREQUENCY

Under simplified uniform geometric scaling:

    CAPACITANCE_NEW =
        CAPACITANCE_REFERENCE * S

At constant voltage, frequency, and switching activity:

    POWER_NEW =
        POWER_REFERENCE * S

### Reference Operating Scenario

| Parameter | Illustrative Value |
|---|---:|
| Supply voltage | 1.8 V |
| Arithmetic clock | 100 MHz |
| Reference arithmetic power | 1.44 W |
| Reference arithmetic current | 0.80 A |
| Reference scale | 100% |

### Physical Power Scaling Table

| Scale | Modeled Arithmetic Power | Modeled Supply Current |
|---:|---:|---:|
| 200% | 2.880 W | 1,600 mA |
| 150% | 2.160 W | 1,200 mA |
| 100% | 1.440 W | 800 mA |
| 75% | 1.080 W | 600 mA |
| 50% | 0.720 W | 400 mA |
| 25% | 0.360 W | 200 mA |
| 12.5% | 0.180 W | 100 mA |
| 6.25% | 0.090 W | 50 mA |

These are illustrative arithmetic switching-power values.

They are not measured processor power ratings or
manufacturer-approved operating conditions.

Actual operating voltage cannot be determined from geometric
size and conductor resistance alone.

---

## 13. Thermal Power Density

Thermal power density is calculated as:

    POWER_DENSITY =
        POWER / AREA

Under the simplified scaling model:

    POWER_DENSITY_NEW =
        POWER_DENSITY_REFERENCE / S

### Arithmetic Density Model

| Scale | Arithmetic Area | Modeled Power | Modeled Power Density |
|---:|---:|---:|---:|
| 200% | 1.5360 mm² | 2.880 W | 1.875 W/mm² |
| 150% | 0.8640 mm² | 2.160 W | 2.500 W/mm² |
| 100% | 0.3840 mm² | 1.440 W | 3.750 W/mm² |
| 75% | 0.2160 mm² | 1.080 W | 5.000 W/mm² |
| 50% | 0.0960 mm² | 0.720 W | 7.500 W/mm² |
| 25% | 0.0240 mm² | 0.360 W | 15.000 W/mm² |
| 12.5% | 0.0060 mm² | 0.180 W | 30.000 W/mm² |
| 6.25% | 0.0015 mm² | 0.090 W | 60.000 W/mm² |

Smaller physical dimensions can increase localized power
density even when total dynamic power decreases.

The smallest configurations exhibit extremely aggressive
modeled power densities and may be physically impractical.

Thermal qualification, current-density analysis, voltage
regulation, and operating-frequency adjustments are mandatory.

No configuration is thermally qualified by this table.

---

## 14. Total Semiconductor Power Accounting

The complete processor must account for all power-consuming
subsystems.

    TOTAL_POWER =
        ARITHMETIC_POWER
        + CONTROL_POWER
        + MEMORY_POWER
        + CLOCK_POWER
        + LEAKAGE_POWER
        + GRAPHICS_SUPPORT_POWER
        + PERIPHERAL_POWER
        + INTERCONNECT_LOSSES

    SUPPLY_CURRENT =
        TOTAL_POWER / SUPPLY_VOLTAGE

The isolated conductor-loss scenario and dynamic power model
must not be combined without checking for double counting.

### Required Electrical Characterization

- Static power consumption.
- Dynamic power consumption.
- Leakage current.
- Core supply voltage.
- Input/output supply voltage.
- Conductor resistance.
- Gate capacitance.
- Interconnect capacitance.
- Maximum current density.
- Voltage-drop distribution.
- Electromigration limits.
- Thermal resistance.
- Operating temperature.
- Maximum reliable clock frequency.

---

## 15. Memory Architecture

The logical memory configuration remains unchanged
throughout physical semiconductor scaling.

| Component | Target |
|---|---:|
| SRAM | 256 KiB |
| L2 cache | 512 KiB |
| External memory interface | DDR3-1600 |
| Memory bus width | 32-bit |
| Peak theoretical bandwidth | 6.40 GB/s |
| Modeled memory efficiency | 70% |
| Modeled effective bandwidth | 4.48 GB/s |

### Memory Bandwidth Formula

    BANDWIDTH =
        TRANSFERS_PER_SECOND * BUS_WIDTH / 8

    BANDWIDTH =
        1600000000 * 32 / 8

    BANDWIDTH =
        6400000000 BYTES_PER_SECOND

Actual bandwidth depends on memory-controller efficiency,
request patterns, refresh operations, arbitration, and
physical interface performance.

---

## 16. Pipeline and Memory Stall Timing

Reference controller clock:

    100 MHz

Reference clock period:

    10 nanoseconds

### Historical Pipeline Timing Model

| Processing Hive | Base Cycles |
|---|---:|
| G0 | 116 |
| G1 | 144 |
| G2 | 44 |
| G3 | 60 |
| **Total** | **364** |

### Memory Stall Scenarios

| Condition | Total Stall Cycles | Total Latency Cycles | Modeled Latency |
|---|---:|---:|---:|
| No stalls | 0 | 364 | 3.64 µs |
| Light stalls | 32 | 396 | 3.96 µs |
| Moderate stalls | 120 | 484 | 4.84 µs |
| Heavy stalls | 328 | 692 | 6.92 µs |

### Pipeline Throughput Model

| Condition | Issue Interval | Work Items per Second |
|---|---:|---:|
| No stalls | 144 cycles | 694,444 |
| Light stalls | 148 cycles | 675,676 |
| Moderate stalls | 160 cycles | 625,000 |
| Heavy stalls | 188 cycles | 531,915 |

These figures originate from the earlier Geoxel work-item
scheduling model.

They are retained as historical reference budgets, not
verified timing specifications of the revised processor.

A graphics work item is not necessarily a pixel.

---

## 17. Graphics Display Performance Targets

| Resolution | Target FPS | Active Pixels per Second |
|---|---:|---:|
| 320 × 240 | 60 | 4,608,000 |
| 640 × 480 | 60 | 18,432,000 |
| 1280 × 720 | 60 | 55,296,000 |
| 1920 × 1080 | 60 | 124,416,000 |

### Frame Deadline

    FRAME_TIME_MS =
        1000 / FRAME_RATE

    FRAME_TIME_MS =
        1000 / 60

    FRAME_TIME_MS =
        16.666667 milliseconds

All physical sizes retain the same graphics resources.

However, equivalent graphics performance requires each
physical implementation to achieve sufficient timing,
power, and memory bandwidth.

---

## 18. Rockchip RK3066 Comparison

| Feature | Rockchip RK3066 | TAMA-8600K-P |
|---|---|---|
| CPU architecture | ARM Cortex-A9 | Proposed RISC-V |
| CPU cores | 2 | 2 |
| CPU frequency | Up to 1.6 GHz | 800–1,600 MHz target |
| GPU | Mali-400 MP4 | Geoxel |
| Graphics clock | Up to 400 MHz | 400 MHz target |
| Mathematical architecture | Conventional CPU/GPU | PlusMinus Reduction |
| Resource scheduling | Implemented commercial architecture | SPR |
| Physical scaling | Manufacturer-specific | Proposed eight-size model |
| Total transistor count | Unverified | Partial estimate of 45,026,304 |
| Manufacturing status | Commercial silicon | Experimental design |

### Fundamental Architectural Difference

The TAMA-8600K-P shares standardized mathematical
resources through the Reduction ROM and SPR controller.

The objective is to reduce unnecessary arithmetic
circuit duplication while preserving processing
capabilities through selective parallelism.

The architecture does not yet establish equivalent
performance, compatibility, or power efficiency compared
with actual RK3066 hardware.

### Reference

https://www.rock-chips.com/upload/DatasheetRK3066.pdf

---

## 19. Theoretical 60 FPS Graphics Comparison

### Simulation Conditions

| Parameter | Value |
|---|---:|
| Resolution | 1280 × 720 |
| Target frame rate | 60 FPS |
| Frame deadline | 16.667 ms |
| TAMA graphics clock | 400 MHz |
| SPR issue width | 16 |
| Memory utilization | 70% |
| Compute/memory overlap | 50% |
| Graphics issue share | 60% |
| TAMA useful issue efficiency | 65% |
| Overdraw | 1.5 |
| Normalized work units per fragment | 12 |
| Texture bytes per fragment | 8 |
| Fixed frame overhead | 1 ms |

### Theoretical Results

| Measurement | RK3066 Scenario | TAMA-8600K-P Scenario |
|---|---:|---:|
| Effective memory bandwidth | 2.24 GB/s | 4.48 GB/s |
| Computation time | 11.06 ms | 6.65 ms |
| Memory access time | 13.99 ms | 6.99 ms |
| Total modeled frame time | 20.52 ms | 11.32 ms |
| Uncapped modeled FPS | 48.74 | 88.36 |
| Display-capped modeled FPS | 48.74 | 60.00 |
| 60 FPS deadline | MISS | PASS |

The RK3066 normalized work rate is an assumed scenario,
not a measured Mali-400 GPU benchmark.

These results demonstrate the behavior of the theoretical
performance model only.

---

## 20. JavaScript Graphics Simulator

### Application Filename

    TAMA_RK3066_60FPS.html

The simulator can be opened directly in a compatible
web browser.

### Features

- Side-by-side animated graphics.
- Geoxel-style geometry.
- Stationary relative-zero viewfinder.
- Rear-face culling.
- Perspective projection.
- Adjustable graphics frequency.
- Adjustable resolution.
- Adjustable workload complexity.
- Adjustable memory utilization.
- Adjustable SPR issue width.
- Graphics frame-time calculations.
- Theoretical FPS indicators.
- Frame-deadline indicators.
- Pause and reset controls.

No external JavaScript libraries are required.

The simulator is a behavioral visualization, not a
transistor-level semiconductor emulator.

Browser animation speed must not be interpreted as actual
processor performance.

---

## 21. Semiconductor Machining Documentation

The physical scaling package includes eight dimensioned
arithmetic-array planning drawings.

| Drawing | Physical Scale |
|---|---:|
| scale_200.svg | 200% |
| scale_150.svg | 150% |
| scale_100.svg | 100% |
| scale_75.svg | 75% |
| scale_50.svg | 50% |
| scale_25.svg | 25% |
| scale_12.5.svg | 12.5% |
| scale_6.25.svg | 6.25% |

Each drawing preserves the logical 64 × 60 PM1 module
arrangement.

### Manufacturing Parameters Requiring Approval

| Parameter | Status |
|---|---|
| Final semiconductor die width | Foundry determination |
| Final semiconductor die height | Foundry determination |
| Semiconductor thickness | Foundry determination |
| Transistor channel dimensions | PDK determination |
| Metal layer thickness | PDK determination |
| Metal trace width | PDK determination |
| Metal trace spacing | PDK determination |
| Semiconductor fabrication tolerances | PDK determination |
| Bond pad dimensions | Package determination |
| Package dimensions | Package determination |
| Pinout | Engineering determination |
| Saw street dimensions | Foundry determination |
| Thermal limits | Qualification required |

PDK means Process Design Kit.

The theoretical drawings are not semiconductor masks.

Integrated circuits require semiconductor fabrication,
rather than conventional CNC machining of individual
transistor structures.

---

## 22. Historical Mechanical Carrier Specification

The earlier TAMA-MECH-001 Revision D engineering drawing
is retained as a reference for a nonfunctional
mechanical trial carrier.

| Feature | Specification |
|---|---|
| Proposed material | 6061-T6 aluminum |
| Overall width | 40.00 ±0.10 mm |
| Overall length | 40.00 ±0.10 mm |
| Thickness | 2.00 ±0.05 mm |
| Central dummy cavity | 10.20 × 10.20 mm |
| Cavity dimensional tolerance | ±0.02 mm |
| Cavity depth | 0.50 ±0.02 mm |
| Minimum remaining floor | 1.43 mm |
| Mounting holes | 4 |
| Mounting hole diameter | Ø3.40 ±0.05 mm |
| Position tolerance | Ø0.20 mm RFS |

### Datum References

| Datum | Surface |
|---|---|
| A | Upper planar surface |
| B | Left planar side surface |
| C | Lower planar side surface in top view |

### Mounting Hole Locations

| Hole | Basic X | Basic Y |
|---|---:|---:|
| H1 | 5.00 mm | 5.00 mm |
| H2 | 35.00 mm | 5.00 mm |
| H3 | 5.00 mm | 35.00 mm |
| H4 | 35.00 mm | 35.00 mm |

### Position-Tolerance Callout

    4X Ø3.40 ±0.05 THRU

    +----------+----------+-----+-----+-----+
    | POSITION |  Ø0.20   |  A  |  B  |  C  |
    +----------+----------+-----+-----+-----+

The historical mechanical carrier is not automatically
resized according to semiconductor scaling ratios.

It is not the semiconductor die itself.

---

## 23. Historical SystemVerilog Development Files

The archived processor development packages contain
prototype hardware descriptions and behavioral models.

### Hardware Modules

| Filename | Purpose |
|---|---|
| spr_lane_if.sv | Arithmetic lane interface |
| spr_lane.sv | PlusMinus arithmetic implementation |
| spr_lane_adapter.sv | Hardware interface adapter |
| spr_bank.sv | Arithmetic lane bank |
| spr_scheduler.sv | SPR scheduler |
| spr_multi_issue.sv | Multi-issue scheduler |
| spr_fabric.sv | Global workload allocation |
| spr_clock_control.sv | Preliminary clock and power control |
| pm32_pipe.sv | Segmented arithmetic pipeline |
| spr_hier_router.sv | Hierarchical routing |
| tama_boot_cpu.sv | Partial RV32I execution core |
| geoxel_rebase.sv | Relative coordinate arithmetic |
| tama_sram.sv | Scratchpad memory interface |

### Verification and Simulation Files

| Filename | Purpose |
|---|---|
| tb_spr.sv | Arithmetic verification |
| tb_scheduler.sv | Scheduler testbench |
| tb_multi_issue.sv | Multi-issue testbench |
| spr_sim.py | Behavioral arithmetic scheduler |
| multi_sim.py | Multi-issue behavioral simulation |
| fabric_sim.py | Global allocation simulation |
| verify_model.py | Mathematical reference checks |
| run_sim.sh | Simulation execution script |

These historical files are prototype implementations.

They do not collectively establish a complete, integrated,
RISC-V-compatible processor.

Full HDL compilation, integration, synthesis, and
physical verification remain necessary.

---

## 24. Manufacturer Work Order

The manufacturer shall review the proposed fixed logical
TAMA-8600K-P architecture and evaluate the eight physical
scaling configurations.

### Required Manufacturer Evaluation

- Available semiconductor fabrication processes.
- Qualified transistor cell libraries.
- Achievable arithmetic cell dimensions.
- Achievable total semiconductor die area.
- Supported memory macros.
- Metal layer availability.
- Actual conductor resistance.
- Gate and interconnect capacitance.
- Supply voltage requirements.
- Maximum operating frequency.
- Leakage current.
- Current-density limits.
- Thermal dissipation.
- Packaging options.
- Manufacturing yield estimates.
- Production tolerances.
- Prototype fabrication requirements.

The manufacturer must not remove arithmetic lanes or change
architectural functionality solely to meet a physical
size target without engineering authorization.

If a physical size cannot be achieved while preserving
the architecture, the manufacturer shall identify that
configuration as infeasible.

---

## 25. Semiconductor Verification Requirements

### Architecture Verification

- [ ] Complete RV32I instruction implementation.
- [ ] Complete multiplication and division implementation.
- [ ] Complete atomic instruction implementation.
- [ ] Complete compressed instruction implementation.
- [ ] Implement control and status registers.
- [ ] Implement instruction-fetch synchronization.
- [ ] Verify interrupts and exceptions.
- [ ] Verify instruction semantics.
- [ ] Verify register behavior.
- [ ] Verify memory ordering.
- [ ] Run RISC-V architectural compatibility tests.
- [ ] Execute GCC-compiled applications.

### Arithmetic and SPR Verification

- [ ] Verify PM1 addition and subtraction.
- [ ] Verify carry propagation.
- [ ] Verify overflow behavior.
- [ ] Verify arithmetic pipeline timing.
- [ ] Verify 120-lane resource allocation.
- [ ] Verify cross-bank scheduling.
- [ ] Verify tagged result matching.
- [ ] Verify backpressure handling.
- [ ] Verify scheduler fairness.
- [ ] Verify clock gating.
- [ ] Verify power-domain transitions.

### Graphics Verification

- [ ] Verify Geoxel coordinate processing.
- [ ] Verify visibility and clipping.
- [ ] Verify rasterization.
- [ ] Verify depth processing.
- [ ] Verify texture processing.
- [ ] Verify framebuffer output.
- [ ] Verify graphics drivers.
- [ ] Measure 60 FPS frame-deadline performance.

### Semiconductor Physical Verification

- [ ] Integrate qualified process design kit.
- [ ] Characterize arithmetic transistor cells.
- [ ] Perform SPICE simulation.
- [ ] Perform synthesized netlist verification.
- [ ] Complete FPGA prototype verification.
- [ ] Complete static timing analysis.
- [ ] Complete physical placement and routing.
- [ ] Complete clock-tree synthesis.
- [ ] Complete extracted resistance/capacitance analysis.
- [ ] Complete voltage-drop analysis.
- [ ] Complete electromigration analysis.
- [ ] Complete thermal analysis.
- [ ] Complete design rule checking.
- [ ] Complete layout versus schematic verification.
- [ ] Complete design-for-test implementation.
- [ ] Complete semiconductor packaging qualification.

Each physical scale requires independent verification.

---

## 26. Manufacturing Deliverables

Before semiconductor fabrication, the final engineering
package must contain:

| Deliverable | Purpose |
|---|---|
| Integrated RTL | Complete hardware description |
| Verified netlist | Logical implementation |
| Timing constraints | Frequency and timing requirements |
| GDSII or OASIS | Fabrication layout |
| Semiconductor layer map | Physical process mapping |
| Extracted RC report | Electrical resistance and capacitance |
| Timing report | Verified operating frequencies |
| Power report | Electrical power characterization |
| Thermal report | Temperature and heat dissipation |
| DRC report | Design rule validation |
| LVS report | Layout consistency |
| Package drawing | Physical packaging dimensions |
| Pinout specification | Electrical connections |
| Test vectors | Production verification |
| Manufacturing approval | Authorized fabrication release |

The current archive does not contain a complete set of
production-qualified fabrication deliverables.

---

## 27. Package Contents

### Master Archive

    TAMA_8600K_P_All_Physical_Sizes.zip

### Directory Structure

    TAMA_8600K_P_All_Physical_Sizes.zip
    |
    |-- README.md
    |-- LICENSE.txt
    |-- MACHINING.md
    |-- SCALING.csv
    |
    |-- drawings/
    |   |-- scale_200.svg
    |   |-- scale_150.svg
    |   |-- scale_100.svg
    |   |-- scale_75.svg
    |   |-- scale_50.svg
    |   |-- scale_25.svg
    |   |-- scale_12.5.svg
    |   `-- scale_6.25.svg
    |
    `-- historical/
        |-- TAMA_8600K_Performance_Closure_v0.5.zip
        |-- TAMA_8600K_P_Machining_RevD.zip
        `-- TAMA_8600K_RK3066_60FPS_Manufacturing.zip

### Primary Files

| Filename | Description |
|---|---|
| README.md | Project overview |
| LICENSE.txt | Copyright and licensing |
| MACHINING.md | Physical semiconductor scaling requirements |
| SCALING.csv | Dimensions and electrical scaling values |
| drawings/ | Eight physical arithmetic-array drawings |
| historical/ | Previous engineering development packages |

This expanded README consolidates the architecture,
electrical models, physical dimensions, and historical
engineering documentation for repository publication.

---

## 28. Manufacturing Release Status

| Development Stage | Status |
|---|---|
| Mathematical architecture | Defined conceptually |
| PM1 structural arithmetic | Prototype |
| Physical scaling equations | Defined |
| Eight physical scaling configurations | Documented |
| Electrical resistance model | Theoretical |
| Dynamic power model | Theoretical |
| Thermal density model | Theoretical |
| SPR scheduler | Prototype RTL |
| Geoxel graphics architecture | Partial implementation |
| RISC-V architecture | Partial implementation |
| Integrated FPGA verification | Pending |
| Foundry physical layout | Pending |
| Electrical characterization | Pending |
| Semiconductor production release | Not approved |

This package is intended for preliminary engineering
review, manufacturer quotations, prototype development,
and architectural research.

The proposed physical dimensions do not guarantee that
the semiconductor can be fabricated at every size.

The proposed electrical models do not establish safe or
required operating conditions.

Production fabrication requires complete semiconductor
engineering validation.

---

## 29. Reference Documentation

### RISC-V Instruction Set

https://docs.riscv.org/

### Rockchip RK3066

https://www.rock-chips.com/upload/DatasheetRK3066.pdf

### Creative Commons License

https://creativecommons.org/licenses/by-nc-nd/4.0/

---

## 30. Copyright and License

**Copyright © 2026 Maximillian C Smith.**

The TAMA-8600K-P engineering documentation is designated
for licensing under the:

**Creative Commons Attribution-NonCommercial-NoDerivatives
4.0 International License (CC BY-NC-ND 4.0).**

### Attribution

Appropriate credit must be provided to the copyright
holder when sharing licensed material.

### NonCommercial

The licensed material may not be used for commercial
purposes under this license.

### NoDerivatives

Adapted material may not be distributed under this license.

### Manufacturing Authorization

Commercial manufacturing, commercial distribution,
distribution of adapted designs, and other activities
outside the license require separate authorization
where applicable.

Third-party intellectual property, software components,
instruction architectures, standards, and referenced
documentation retain their respective ownership and
licensing conditions.

This license designation does not establish patent rights
or semiconductor manufacturing authorization.

### Full License

https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode

---

# TAMA-8600K-P

## PlusMinus Mathematical Reduction Architecture

## RISC-V Instruction Architecture

## Selective Parallel Reduction — SPR-120

## Geoxel Graphics Processing Array

## Universal Physical Semiconductor Scaling

**One processor.**

**One instruction set.**

**One transistor allocation.**

**Eight physical sizes.**

Copyright © 2026 Maximillian C Smith.

CC BY-NC-ND 4.0 International.

---

**END OF README**

OLD
---------------------------------------------------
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
