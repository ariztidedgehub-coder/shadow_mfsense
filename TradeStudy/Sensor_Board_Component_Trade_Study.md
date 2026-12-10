# MfSense — Magnetic Sensor Board Component Trade Study

**Date:** 10 December 2026  
**Status:** Preliminary design review and component trade study; not design approval, DRC/ERC certification, BOM quote or laboratory validation.  
**Source baseline:** GitLab `ae_engineering/aemfsense`, `main`, source files under `ElectricalElectronics/electronics/magSensor/schematicsPcbDesign/Magnometer_sensor_Board/`.  
**Deployment:** 12 poles; three remote 3-axis magnetic sensor boards per pole; 36 sensor boards total. Approximate pole height 2 m and pathway width 1.8 m.

## 1. Executive summary

**Keep MEMSIC MMC5983MA as the baseline magnetometer and evaluate PNI RM3100 as a performance benchmark.** For the existing PoE/ESP32-S3 architecture, retain the LTC4332 differential SPI link for the reliability-oriented initial prototype. Evaluate a direct-SPI variant once installed harness lengths, electromagnetic interference and timing are characterised. Favour a **2-layer sensor PCB** with disciplined magnetic cleanliness and ground-return routing. Consider replacing expensive M12 connections **only inside adequately sealed dry pods**. Add cable-entry ESD/transient protection if the environmental and EMC assessment requires it.

**Release blocker:** The repository's current sensor PCB file contains component footprints but **zero copper track segments, zero vias and zero copper zones**. It is not a finished routed PCB.

**Architecture dependence:** The later proposed 12-channel RS-485 system would still require three magnetometers per pole, but a *small pole MCU* could sample them locally. That would change whether LTC4332 and existing M12 connections are needed; do not freeze this BOM independently of the system-level architecture decision.

## 2. Confirmed present design

Source: `Magnometer_sensor_Board.kicad_sch` and `Magnometer_sensor_Board.kicad_pcb` (retrieved from GitLab `main`).

| Ref | Present schematic value | Function / engineering interpretation |
|---|---|---|
| IC1 | **MMC5983MA** | 3-axis magnetoresistive magnetic sensor |
| IC2 | **LTC4332CUFD#PBF** | SPI differential cable extender |
| J4 | **T4144035081-000** | TE Connectivity connector; compare with selected mating system |
| R8 | **110 Ω** | Part of differential interface network; exact placement/function requires netlist check |
| R9 / R10 | **620 Ω each** | Differential interface network; verify bias/termination topology against datasheet |
| C1 | **10 µF** | Supply capacitor; function and placement to be confirmed from schematic connectivity |
| C2 | **1 µF** | Supply capacitor |
| C6 | **10 µF** | Supply capacitor |
| C7 | **100 nF** | Local high-frequency decoupling |

**PCB as retrieved:** two copper layers, 1.6 mm nominal board thickness, ten component footprints, and no routed segments/vias/zones. This is a **file-content observation**, not the result of running KiCad ERC, DRC, 3D model collision checks, formal electrical connectivity analysis or manufacture review. Footprint and symbol library integrity still require validation.

The source contains **MMC5983MA**, not a fitted RM3100 or ±25 G sensor. Other sensor datasheets in the GitLab `datasheet` directory are selection references, not evidence those parts are assembled.

## 3. Trade study A — magnetometer

### Problem framing

The key metric is not the largest gauss rating: it is the **repeatable signal-to-noise ratio of target-induced magnetic disturbance at the worst-case position**. A person near the centre of a 1.8 m-wide corridor is roughly 0.9 m from each pole centreline (actual geometry depends on offsets and mounting). A small magnetisable object's far-field response can decay approximately as distance cubed under dipole-like assumptions; actual targets vary in size, permeability, orientation and remanence.

**Do not infer detection range or metal identification accuracy from gauss full-scale range alone.** Field tests must establish the smallest required object, orientation, speed, expected false-alarm rate and probability of detection.

| Candidate | Sensor technology | Strengths | Limitations / unknowns | Decision |
|---|---|---|---|---|
| **MEMSIC MMC5983MA** | Low-noise AMR, 3 axes | Compact, SPI support, low magnetic noise, suitable range for geomagnetic disturbances | Fast modes have greater noise; ±8 G headroom may be inadequate near large magnets/strong local fields; magnetic offset/calibration required | **Keep as reference baseline** |
| **PNI RM3100** | Magneto-inductive, 3 axes | Attractive low-noise benchmark for small field changes | Larger physical magnetic components, higher price, cycle-count/noise/rate trade-off | **Benchmark side-by-side** |
| **Melexis MLX90393** | Triaxis Hall magnetic sensor | Compact, configurable conversion and averaging | Verify full XYZ noise at required data rate and cost | Secondary evaluation |
| **TI TMAG5170** | 3D Hall-effect sensor | High-speed and large field range variants | Higher noise than low-noise geomagnetic candidates in many configurations; not a like-for-like low-field substitute | Keep for strong-field/saturation use cases |

### Measurement-range and noise considerations

- MMC5983MA has **±8 G** full scale (nominal) and 18-bit digital XYZ output. Verify exact datasheet revision and mode-specific specifications before release.
- Earlier review cited approximately **0.4 mG RMS** at the slowest bandwidth and approximately **1.2 mG RMS** at the fastest regular bandwidth; these values must be checked against the actual operating mode and published datasheet.
- Proposed sampling study: **200 and 500 complete XYZ sets per second**. Confirm conversion/data-ready capability, not just SPI register-transfer bandwidth.
- **±25 mT equals ±250 G**, not ±25 G. Do not compare alternate parts without normalising units.
- A wider field range is not automatically worse or better in noise; compare **noise spectral density, RMS bandwidth, gain, drift and usable dynamic range** individually.

### Provisional comparison scoring

1 = poor; 5 = strong. Weights reflect current MfSense objectives and are **subjective engineering screening scores**, not measurements.

| Criterion | Weight | MMC5983MA | RM3100 | MLX90393 | TMAG5170 |
|---|---:|---:|---:|---:|---:|
| Weak-field resolution/noise | 30% | 4 | 5 | 3 | 1 |
| High-speed complete XYZ acquisition | 20% | 5 | 3 | 3 | 5 |
| Range/headroom | 10% | 3 | 4 | 4 | 5 |
| Size/integration | 10% | 5 | 2 | 5 | 5 |
| Temperature/stability outlook | 10% | 4 | 4 | 3 | 4 |
| Cost/sourcing outlook | 15% | 4 | 2 | 4 | 4 |
| Integration simplicity | 5% | 5 | 2 | 4 | 4 |
| **Computed weighted result / 5** | **100%** | **4.25** | **3.50** | **3.50** | **3.10** |

**Scoring note:** The prior discussion showed an inconsistent 3.55 score for MLX90393. The arithmetic from the displayed weights is **3.50**. These values are screening judgements, not sensor vendor specifications.

**Recommendation:** Keep MMC5983MA for the first sensor boards. Test RM3100 on a separate evaluation board as the high-sensitivity benchmark; do not redesign the PCB around RM3100 before observing meaningful gain under identical target and noise conditions.

## 4. Trade study B — sensor communications

The existing sensor PCB has **one LTC4332 at the sensor end**; the controller design has corresponding differential interfaces.

| Criterion | Direct SPI from local/pole MCU | LTC4332 differential SPI |
|---|---|---|
| Additional extender devices | None | One at both ends of each independent link |
| Cable signalling | Single-ended SPI | Differential cable link with local SPI at each end |
| Electrical noise immunity | Must be demonstrated on real harness | Better inherent common-mode robustness |
| Power / BOM | Lower | Higher |
| Board size | Smaller | Larger |
| Physical placement | Short MCU-to-sensor harnesses preferred | Useful when remote cable EMI/reliability is critical |
| Fault protection | Add dedicated protection as appropriate | Extender has defined differential interface protections, but full system protection still required |
| Prototype confidence | Lower without validation | **Preferred initial baseline for current PoE architecture** |
| Long-term cost | Attractive if measured robust | Higher, but defensible if necessary |

**Decision rule:** A 500 kHz SPI clock is not automatically reliable over 0.6–2 m of cable. Measure ringing, edge rate, load capacitance, sample timing and noise susceptibility. For direct SPI, route signal/return pairs and minimise branch stubs. Revisit connector pinouts if switching from LTC4332 to direct SPI.

**RS-485 architecture option:** If each pole instead uses a local sampling MCU, **RS-485 is the pole-to-central uplink**. The **three sensor-to-local-MCU** runs remain a separate design issue; direct SPI still needs bench validation. RS-485 does not automatically make these sensor SPI connections reliable.

## 5. Trade study C — connector and harness

| Option | Advantages | Constraints | Fit |
|---|---|---|---|
| **TE M12 T4144035081-000** (present) | Rugged threaded field mating; rated variants can offer environmental sealing | Size, cost, metal near magnetic sensor, and correct sealed mating requirement | External wet/disconnectable interface |
| **Molex Micro-Lock Plus** (alternative) | Compact positive latch, lower connector cost potential | Not waterproof, relies on sealed pod; correct crimp/strain relief needed | Internal connection within sealed dry pod |
| **JST GH** (additional small-form alternative) | Compact locking wire-to-board option | Qualify current rating, cable termination, mating life, vibration, moisture | Alternative for internal protected wiring |

Previous connector trade study planning values: original 8 × M12 connectors per pole around **₹31,400**; proposed internal Micro-Lock Plus sensor pairs and Micro-Fit power pair about **₹1,500–₹2,400** connector-only. **These figures represent a broader per-pole connector-architecture redesign, not a like-for-like sensor-board-only price comparison**. Waterproof glands, cables, labour and serviceability remain additional.

**Recommendation:** Use Micro-Lock Plus only where water and condensation cannot contact the unmated/internal connector. Retain suitably rated external connections where necessary. Measure ferromagnetic disturbance from all connector hardware and nearby screws.

Related document: [Connector_Selection_Trade_Study.md](Connector_Selection_Trade_Study.md).

## 6. Trade study D — power, decoupling and protection

| Element | Existing | Alternatives / checks | Action |
|---|---|---|---|
| Power supply | Local capacitors; board operates from system-provided rail | Verify cable drop, minimum/maximum input, sensor and LTC4332 absolute ratings | **Verify complete schematic nets** |
| 10 µF capacitors (C1, C6) | Present | X7R/X5R MLCC with appropriate DC-bias, voltage and temperature derating | Retain if effective capacitance sufficient |
| 1 µF capacitor (C2) | Present | Check device reference circuit and positioning | Verify |
| 100 nF capacitor (C7) | Present | Short trace/ground return close to device supply pins | Retain, optimise placement |
| 110 Ω and 620 Ω resistors | Present | Confirm exact role, impedance and differential bias network | Do not change without topology verification |
| Cable transient/ESD | No dedicated ESD IC evident from component list | Appropriately rated low-capacitance TVS at entry; consider common-mode stress and cable shield | **Engineering evaluation required** |
| Power ripple | Not measured | Local supply filtering or low-noise regulation only if required by noise tests | Measure before changing |
| Supply monitor | Not identified as standalone device | Pole MCU / controller diagnostics or supervisory IC if safety/availability analysis supports | Optional |

A generic TVS choice is not sufficient: use maximum working voltage, ESD/surge class, capacitance, leakage and failure mode appropriate to the actual cable and IC interface.

## 7. Trade study E — PCB layers and layout

**Recommend two layers for the sensor PCB** because component count and routed data rates are modest, provided routing and magnetic/noise tests pass.

| Topic | 2 layers (preferred) | 4 layers |
|---|---|---|
| BOM/manufacture cost | Lower | Higher |
| Routing | Sufficient if short, well-separated paths | Easier where density is high |
| Ground continuity | Requires thoughtful bottom-layer return and local copper | Strong reference planes easier |
| EMI control | More layout-dependent | Often improved with disciplined stack-up |
| Intrinsic magnetic accuracy | **Not inherently reduced** | **Not inherently improved** |
| Prototype suitability | **Preferred** | Use only if layout/EMI evidence justifies |

Recommended layout zoning:
- Magnetometer at quiet end of PCB, well separated from LTC4332, connector, switching currents and ferromagnetic hardware.
- Do not place high-current loops close to the magnetic sensor.
- Use short decoupling return paths and predictable signal return; avoid unnecessary plane slits.
- Preserve known sensor XYZ orientation and alignment reference for all 36 assemblies.
- Mark test points where they can be used without approaching the sensor with magnetic probes/tools.
- Copper ground planes do **not** shield static magnetic fields.

**Current hard blocker:** The committed sensor PCB was observed with **0 track segments, 0 vias and 0 zones**. Complete routing, ERC/DRC, mechanical fit and manufacturing outputs before fabrication.

## 8. Trade study F — mechanical and environmental construction

| Choice | Pros | Cons / design risks | Recommendation |
|---|---|---|---|
| Individually sealed sensor pods | Modular and replaceable | Multiple seals and cable entries | **Preferred** |
| Immersion-rated lower pod | Addresses credible flood exposure | Must specify immersion depth/time and seal durability | Specify where needed |
| One long sealed tube | Fewer external pod joints | Harder sensor access and possible moisture accumulation | Evaluate only if maintainability acceptable |
| Full PCB potting | Moisture barrier and mechanical restraint | Rework difficulty, stress, material outgassing, temperature drift | Defer until tested |

Use **verified nonmagnetic** fasteners and mounts where practical. Assess pole structural material, connector body, power cables, return-current loops, pod motion and sensor placement. Seal-rating labels alone do not demonstrate service life, condensation resistance or freedom from internal corrosion.

## 9. System-dependent trade-offs

| System architecture | Sensor-board consequences |
|---|---|
| Current PoE + ESP32-S3 + differential SPI | Baseline MMC5983MA + LTC4332 + M12; optimise after validation |
| Future DC + Wi-Fi | Sensor board may remain identical if differential SPI retained; power interface changes mainly at controller |
| Proposed 24 V DC + one small MCU/pole + 12 independent RS-485 links | MMC5983MA likely retained; **LTC4332 may be removed only if direct sensor SPI works**; connector counts and harness topology change |

Do not count eliminating LTC4332 as a confirmed cost saving until direct SPI has passed worst-case electrical and environmental tests. Consider what happens when an SPI cable intermittently opens or a sensor locks up.

## 10. Prioritised test and verification plan

| Priority | Test | Required evidence |
|---|---|---|
| P0 | Sensor type and full-scale suitability | No unacceptable saturation in realistic strong-field cases; measurable target signature at centre of 1.8 m pathway |
| P0 | Comparative sensor bench | MMC5983MA versus RM3100, same positions/speeds/objects, signal-to-noise and false-alarm measurements |
| P0 | Complete PCB routing and design checks | KiCad ERC, DRC, inspected nets, correct footprint, clearance and copper; manufacturable Gerbers/BOM |
| P0 | Sampling | Stable **200 and 500 fresh XYZ sets/s**, mode-specific noise and data-ready timing confirmed |
| P0 | Power and magnetic cleanliness | Noise/offset with all switching electronics idle, loaded and transmitting |
| P1 | SPI reliability | Cable worst case; 100/250/500 kHz and 1 MHz; no corrupted/stale samples beyond agreed rate |
| P1 | Mechanical magnetic background | Fastener, M12/Molex and pole effects tested in final assembled orientation |
| P1 | Ingress / temperature / humidity | Condensation, temperature cycles, flooding/immersion where relevant |
| P1 | ESD/transient | Appropriate to exposed installation; protection does not corrupt measurements |
| P1 | Calibration and service | Per-axis offsets, gain/alignment, temperature effect, replacement sensor interchangeability |
| P2 | BOM and assembly | Actual Indian procurement prices, alternate sources, lead times, DFM/DFT and test fixture costs |

## 11. Estimated cost and value opportunities

Because suppliers, ordering quantity, assembly method and connector packaging are not frozen, the following are **relative** rather than verified full per-board BOM prices:

| Change | Cost direction | Impact / risk |
|---|---|---|
| Retain MMC5983MA | Baseline | Lowest current redesign effort |
| RM3100 on all sensors | Typically higher | Only justified by measured detection gain |
| Remove sensor-side LTC4332 and associated counterpart | Major potential saving | Only after direct SPI qualification |
| Replace exposed M12 with internal Micro-Lock | Potentially major saving | Requires sealed pods, harness changes and environmental validation |
| Keep 2-layer PCB | Generally lower PCB cost | No compromise if EMI and return routing pass |
| Add TVS/filtered supply | Small increase | May significantly reduce field failures |
| Add test points/diagnostics | Small increase | Can reduce assembly and field service cost |

For the detailed previous connector and SPI cost models see:
- [Connector selection study](Connector_Selection_Trade_Study.md)
- [Direct SPI versus LTC4332 study](SPI_Direct_vs_LTC4332_Extender_Trade_Study.md)
- [PoE/Ethernet versus dedicated RS-485 architecture](PoE_Ethernet_vs_12_Channel_RS485_Architecture_Trade_Study.md)

## 12. Final verdict

1. **Magnetometer:** Keep **MMC5983MA** as first baseline; **RM3100** performance benchmark; do not move to a higher-gauss alternative without a saturation/noise argument.
2. **Sensor-link IC:** For present PoE first bring-up, **retain LTC4332** for robustness; design direct SPI as a cost-reduction validation path, especially for the later local-MCU/RS-485 architecture.
3. **Connector:** Prefer **internal Micro-Lock Plus** only in verified sealed dry pods; retain rated **M12** at exposed wet interfaces.
4. **PCB:** **Two layers**, 1.6 mm is reasonable; routing and magnetic cleanliness are more important than adding layers.
5. **Power:** Retain appropriate capacitors subject to connectivity/reference-design review; verify power rail/EMC/ESD and add protection where required.
6. **Mechanical:** Nonmagnetic hardware, rigid XYZ orientation, repeatable calibration, sealed pods.
7. **Release gate:** **Do not manufacture** from the currently observed unrouted PCB; resolve all P0 tests and complete electrical/manufacturing review.

### Reference provenance

- Source schematic: `ElectricalElectronics/electronics/magSensor/schematicsPcbDesign/Magnometer_sensor_Board/Magnometer_sensor_Board.kicad_sch`
- Source PCB: `ElectricalElectronics/electronics/magSensor/schematicsPcbDesign/Magnometer_sensor_Board/Magnometer_sensor_Board.kicad_pcb`
- Prior MfSense sensor component trade study and 2-vs-4-layer PCB discussion, 10 December 2026.
- Technical specifications and equivalence must be verified using the latest manufacturer datasheets: MEMSIC MMC5983MA, PNI RM3100, Melexis MLX90393, TI TMAG5170 and Analog Devices LTC4332.

> **Scope boundary:** This document differentiates confirmed source BOM/PCB observations from engineering recommendations and earlier estimates. No DRC, lab test, supplier pricing or compliance certification was conducted as part of this Markdown upload.
