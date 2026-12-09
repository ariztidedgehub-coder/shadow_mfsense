# MfSense Architecture Trade Study — PoE/Ethernet vs 12 Independent RS-485 Links

**Date:** 2026-12-10  
**Status:** Preliminary engineering trade study; not a released design, test report, or supplier quotation.  
**System:** 12 poles, approximately 2 m high, around a 1.8 m pathway; three 3-axis magnetometers per pole (36 sensors total).  
**Design basis:** Discussions and current MfSense GitLab KiCad schematics (`ae_engineering/aemfsense`, `main`, checked 2026-12-10).

## 1. Executive verdict

**Preferred long-term direction: Option B — 12 independent, point-to-point RS-485 channels, one intelligent acquisition node per pole, each sampling three magnetometers.** It offers materially lower recurring electronic hardware cost and simpler electronics at each pole, subject to proof of sensor-link integrity, EMC, timing, and central-gateway feasibility.

**Option A — PoE/Ethernet** remains a credible lower-change first prototype because schematic development is already underway, it uses mature network infrastructure, and individual links are easy to diagnose. **Do not treat the cost or performance advantages of Option B as verified until equivalent full-system BOMs and field tests are available.**

The preferred RS-485 architecture is **not** a single multidrop RS-485 bus: it uses **12 separate links, each dedicated to one pole**.

## 2. Architecture diagrams

These are editable Mermaid source diagrams that GitHub renders as images; they reproduce the architectural visuals from the ChatGPT trade study. They are **not exported raster screenshots** of the chat visualisations.

### A. Present concept — individual PoE/Ethernet pole

```mermaid
flowchart TB
    G["Central gateway / Ethernet switch"] -->|12 separate PoE Ethernet cables| P["Each of 12 poles"]
    subgraph P["Each of 12 poles"]
      J["RJ45 MagJack"] --> PD["TPS23754 PoE power conversion"]
      J --> E["W5500 Ethernet"]
      PD --> REG["3.3 V regulation (current drawing)"]
      REG --> MCU["ESP32-S3 main controller"]
      E <-->|SPI| MCU
      MCU <-->|SPI via LTC4332 differential extenders| S1["Top MMC5983MA"]
      MCU <-->|SPI via LTC4332 differential extenders| S2["Middle MMC5983MA"]
      MCU <-->|SPI via LTC4332 differential extenders| S3["Bottom MMC5983MA"]
    end
```

*Diagram is a functional block view, not a validated schematic netlist. The PoE schematic currently has conflicting `V_IN_50v` and `VIN=5V` indications; actual regulator input and PoE converter output must be resolved before power-up.*

### B. Proposed — 12 independent RS-485 channels

```mermaid
flowchart TB
    C["Central controller / data aggregator / clock synchronisation"]
    PS["Protected 24 V DC distribution and power backup"] 
    C -->|RS-485 channel 1| P1["Pole 1: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 2| P2["Pole 2: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 3| P3["Pole 3: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 4| P4["Pole 4: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 5| P5["Pole 5: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 6| P6["Pole 6: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 7| P7["Pole 7: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 8| P8["Pole 8: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 9| P9["Pole 9: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 10| P10["Pole 10: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 11| P11["Pole 11: MCU + transceiver + 3 sensors"]
    C -->|RS-485 channel 12| P12["Pole 12: MCU + transceiver + 3 sensors"]
    PS -.->|24 V DC, protected distribution| P1
    PS -.->|same supply architecture| P12
```

*Dashed power wires to P1 and P12 are illustrative; all 12 poles receive protected DC power. Every data arrow is its own physical point-to-point connection—not a shared bus.*

### C. Typical intelligent pole block diagram

```mermaid
flowchart LR
    D["24 V DC input"] --> PROT["Fuse / polarity and transient protection"]
    PROT --> BUCK["Local 3.3 V regulator"]
    BUCK --> MCU["Low-cost MCU, SPI + UART + DMA"]
    MCU <-->|short local SPI harness| T["Top MMC5983MA"]
    MCU <-->|short local SPI harness| M["Middle MMC5983MA"]
    MCU <-->|short local SPI harness| B["Bottom MMC5983MA"]
    MCU <-->|UART| PHY["Protected RS-485 transceiver"]
    PHY <-->|dedicated twisted pair| CENTRAL["Central RS-485 channel"]
```

*For one MCU in the middle of the pole, top and bottom sensor harnesses can approach approximately 1 m. Direct SPI at those distances is not guaranteed; validate edge rates, shielding, return conductors, error handling, and noise. Retain differential sensor links if direct SPI fails.*

## 3. Architecture comparison

| Criterion | Option A — PoE / Ethernet | Option B — 12 dedicated RS-485 |
|---|---|---|
| Pole computing | ESP32-S3 per pole | Smaller STM32-class MCU per pole |
| Pole uplink | W5500 Ethernet, 10/100 Mbps | One point-to-point RS-485 transceiver |
| Central equipment | PoE switch and gateway | 12-channel RS-485 gateway, central power distribution |
| Sensor acquisition | Three magnetometers via differential SPI (LTC4332) | Three magnetometers via direct SPI (subject to cable testing) |
| Distribution power | IEEE PoE from switch | Protected 24 V DC |
| Local power | PoE PD + isolated conversion + regulation | Local DC buck + protection |
| Bandwidth | Much more than necessary | Adequate if per-link bitrate selected correctly |
| Time synchronisation | Requires designed cross-pole synchronisation | Also requires designed cross-pole synchronisation; separate UART links are not inherently synchronised |
| Noise immunity | Ethernet magnetics + differential link | Differential RS-485, dependent on grounding / protection |
| Magnetic self-interference | PoE transformer, switcher, cable current and extender electronics | DC buck, MCU and RS-485 switching; likely simpler but must measure |
| Fault isolation | Separate Ethernet switch ports | Separate transceivers/channels |
| Servicing tools | Mature network tooling, switch logs | Custom protocol, diagnostics and bootloader needed |
| Expansion | Easily adds network ports | Adds independent UART/RS-485 channels |
| Design change from current KiCad | Less | Significant |
| Recurring BOM potential | Higher | Lower |
| Single central failure | Gateway / PoE switch | Gateway / central DC supply |

## 4. Data-rate calculation and suggested link speeds

Assumptions:
- 3 sensors per pole, 3 axes each; nominal data width **24 transmitted bits per axis** = 9 bytes per sensor or **27 bytes for all three**.
- This is an **illustrative transport format**, not an assertion that MMC5983MA has a native 24-bit ADC. Actual resolution and packet packing should be set in firmware.
- Example complete frame adds **14 bytes** of timestamp, sequence, flags, length and CRC overhead: **41 bytes per set of three XYZ samples**.
- 8N1 UART framing means 10 line bits per transported byte.
- No retransmissions, idle time, synchronisation packets or framing escapes are included.

At **500 XYZ sample sets per second per pole**:
- Raw magnetic payload: `27 * 500 * 8 = 108,000 bit/s` (108 kbps).
- Framed line requirement: `41 * 500 * 10 = 205,000 bit/s` (205 kbps).
- At 460,800 baud: approximately **44.5%** line utilisation.
- At 921,600 baud: approximately **22.2%** utilisation.
- At 230,400 baud: approximately **89.0%**, insufficient margin.

| XYZ sets / second / sensor | Raw payload per pole | 41-byte frames on 8N1 line | Illustrative recommended baud |
|---:|---:|---:|---|
| 100 | 21.6 kbps | 41 kbps | 115,200+ |
| 200 | 43.2 kbps | 82 kbps | 230,400+ |
| 500 | 108 kbps | 205 kbps | **460,800** initially |
| 1,000 | 216 kbps | 410 kbps | **921,600** initially |

**Note:** A dedicated RS-485 pair per pole means the central device can receive all 12 streams concurrently. The central software and hardware must nonetheless sustain approximately **2.46 Mb/s of UART line traffic total** at 500 Hz across the system (12 × 205 kbps), plus processing and buffering. The selected magnetometer operating configuration must actually achieve the target full XYZ measurement rate.

## 5. Preliminary cost comparison — INR

These figures are **order-of-magnitude engineering allowances, not verified vendor quotations**. They exclude 36 magnetometers, the 36 basic sensor-board PCBs and pods, external cables/connectors, enclosure hardware, taxes, installation and qualification unless otherwise stated. Care is needed not to double-count the SPI extender components or standard sensor boards when assembling a final BOM.

### Per-pole architecture-specific electronics

| Item | Option A — per pole | Option B — per pole |
|---|---:|---:|
| Processing MCU / support | ₹800–₹1,600 | ₹250–₹600 |
| Communication electronics | ₹400–₹900 Ethernet | ₹150–₹400 RS-485 |
| Power conversion / protection | ₹2,000–₹4,500 PoE | ₹300–₹800 DC |
| Sensor-link interface ICs | ₹5,000–₹7,500 for LTC4332 links | ₹0 additional for direct SPI |
| PCB / passives / assembly allowance | ₹1,500–₹3,000 | ₹600–₹1,500 |
| **Subtotal (illustrative)** | **₹9,700–₹17,500** | **₹1,300–₹3,300** |

**Important repository-specific correction:** The committed controller schematic includes **four LTC4332 ICs** and each of three sensor schematics includes one, thus **seven potential LTC4332 ICs per pole**, rather than the six required for just three matched links. Determine whether the fourth controller channel is populated/used. If all seven are counted, adjust the Option A cost upward by approximately ₹1,000 per pole versus the six-IC allowance; do not add this again if it is already included in a revised supplier quote.

### 12-pole architecture-specific system allowances

| Cost | Option A | Option B |
|---|---:|---:|
| 12 pole electronic assemblies | ₹1.16–₹2.10 lakh | ₹0.16–₹0.40 lakh |
| Central communications equipment | ₹8,000–₹20,000 | ₹12,000–₹30,000 |
| Extra central DC distribution | Within PoE switch allowance, subject to switch specification | ₹3,000–₹10,000 |
| **Illustrative total** | **₹1.24–₹2.30 lakh** | **₹0.31–₹0.80 lakh** |

**Arithmetic:** Option A per-pole interval 12×₹9,700–₹17,500 = ₹116,400–₹210,000; with ₹8,000–₹20,000 central = ₹124,400–₹230,000. Option B 12×₹1,300–₹3,300 = ₹15,600–₹39,600; plus ₹12,000–₹30,000 central and ₹3,000–₹10,000 DC = ₹30,600–₹79,600.

**Not a supplier-priced comparison.** Complete cost must include cable lengths and gauge, 12 waterproof pole interfaces, termination and strain relief, surge protection, galvanic isolation where needed, supply backup, labour, IP-rated housings, test fixtures, spare units, PCB yield and repair costs. Connector choice (M12 versus sealed internal Molex) is **independent of uplink architecture** and should be priced consistently. Use the same magnetometer hardware or explicitly price sensor changes on both sides.

## 6. Magnetic signal quality

Both designs can use **MMC5983MA** on three sensor boards per pole. Neither Ethernet nor RS-485 changes the magnetometer's intrinsic field sensitivity.

| Source of disturbance | Option A | Option B | Mandatory test |
|---|---|---|---|
| Switched power magnetics | PoE flyback and buck | Local DC buck | Baseline noise and offset at several load levels |
| Digital switching | ESP32, W5500, LTC4332 | Pole MCU, RS-485 | Idle versus continuous data streaming |
| Harness current / geometry | PoE cable and sensor harness | 24 V cable and sensor harness | Compare magnetic offset and time-varying field |
| Metal hardware | Connectors and screws | Connectors and screws | Magnetic characterisation of mounted product |
| Sensors separated from controller | Differential remote SPI | Direct local SPI | Sensor data corruption and noise under conducted/radiated stress |
| Synchronisation | Requires explicit scheme | Requires explicit scheme | Cross-pole time alignment during target passage |

A claim that Option B **improves detection range or magnetic signature accuracy** is **not established** without controlled experiments. Less power-circuit complexity is promising but not sufficient proof.

## 7. Reliability, safety and maintenance

| Topic | Option A | Option B |
|---|---|---|
| Independent link faults | Ethernet switch port isolation | Dedicated RS-485 interface isolation |
| Wired EMC robustness | Ethernet differential/magnetics | RS-485 differential with chosen TVS, termination, bias and ground management |
| Surge and grounding | Ethernet surge/shield design | DC power + RS-485 surge/ground-potential design |
| Galvanic isolation | Ethernet magnetics and designed PoE isolation | **Not automatic**: decide whether each RS-485 port requires galvanic isolation |
| Detection of corrupted records | Ethernet CRC / protocol stack | Application packet CRC, sequence numbers, framing |
| Pole firmware update | Network OTA/bootloader practical | RS-485 bootloader, rollback and interruption recovery |
| Field diagnostics | Standard IP network tools | Custom commands and logs |
| Faulty shared central supply | PoE switch affects several/all poles | 24 V PSU affects several/all poles; add per-branch fuses |
| Lifetime and weather | Sealed connectors, environmental qualification | Same; additionally verify cable power voltage drop |

RS-485 is **not** a current-and-power distribution standard; its A/B data wires must not be treated as power conductors. Size DC wiring separately, and avoid uncontrolled ground loops.

## 8. Development effort and principal risks

### Option A
- More hardware at every pole: PoE PD and conversion, Ethernet IC, four controller-side LTC4332 positions, three sensor-side extenders.
- Existing schematic investment reduces schedule change.
- Need to resolve contradictory `V_IN_50v` versus `VIN=5V` indications and verify the actual input voltage of the L6982 regulator.
- Complete PCB routing and isolation/EMC validation; current committed PoE PCB was observed without track segments.

### Option B
- Redesign each pole around a smaller MCU and protected RS-485, plus simple DC regulator.
- Validate long sensor SPI harnesses (up to around 1 m) without differential extenders; retain differential links if required.
- Build a central **12-channel UART/RS-485 frontend**. ESP32-S3 alone does not expose 12 independent hardware UARTs; use a suitable MCU/processor, multi-UART expanders or multiple acquisition controllers.
- Define framing, data integrity, buffer handling, time stamping, synchronisation, watchdog and firmware upgrade protocol.
- Design for maximum installed RS-485 cable length, common-mode ground differences and simultaneous channel input.

## 9. Weighted decision matrix

**Provisional subjective scores** from the engineering conversation; maximum score 5.

| Criterion | Weight | PoE/Ethernet | 12× RS-485 |
|---|---:|---:|---:|
| Hardware cost | 25% | 2 | 5 |
| Magnetic measurement environment | 20% | 3 | 4 |
| Communication reliability | 20% | 5 | 4 |
| Sampling/synchronisation implementation potential | 15% | 4 | 5 |
| Maintainability | 10% | 5 | 3 |
| Development risk | 10% | 4 | 3 |
| **Weighted result** | **100%** | **3.60 / 5** | **4.20 / 5** |

Calculation: Option A = 0.25×2 + 0.20×3 + 0.20×5 + 0.15×4 + 0.10×5 + 0.10×4 = **3.60**. Option B = 0.25×5 + 0.20×4 + 0.20×4 + 0.15×5 + 0.10×3 + 0.10×3 = **4.20**.

**Correction:** The chat's earlier weighted row showed 3.50 and 4.25, which did not match the displayed weights and scores. This Markdown uses the mathematically correct results. Scoring for synchronisation must be verified through design and testing; dedicated RS-485 links are not inherently time-synchronised.

## 10. Test plan before architecture freeze

| Test | Acceptance question |
|---|---|
| Sensor throughput | Can the pole MCU acquire three complete XYZ streams at 200 and 500 Hz without stale or missing data? |
| RS-485 data integrity | Do all 12 point-to-point links run at ≥460,800 baud, at maximum route length, with acceptable error rates? |
| Synchronisation | Can all poles timestamp common events to the required accuracy for detection/classification? Requirement TBD. |
| Magnetic cleanliness | How do PoE and local DC supply alter noise/offset with no target present and during varying load? |
| Detection validity | Are object signatures distinguishable at worst-case 0.9 m lateral distance, various heights and walking/running speeds? |
| EMI/transient | Does power cycling, ESD/surge and neighbouring equipment generate false events or link failures? |
| Fault recovery | Does a broken cable, stuck MCU, shorted branch or corrupted frame leave other poles operating? |
| Cost validation | Does a manufacturer-priced, assembled 12-pole BOM confirm material savings after gateway, wiring and connectors? |

## 11. Final recommendation and next steps

**Select Option B as the provisional production architecture** for the fixed 12-pole MfSense installation and run a small proof-of-concept **before** committing to a full hardware redesign. Keep Option A available if link/EMC, time alignment or schedule constraints change the decision.

1. Build **one intelligent pole** using a small MCU, 3 MMC5983MA modules, protected 24 V input, 3.3 V regulator and RS-485 transceiver.
2. Validate direct SPI at the actual longest sensor cable lengths; introduce differential SPI only if needed.
3. Validate two simultaneous RS-485 poles, then a 12-channel gateway bench prototype.
4. Compare like-for-like noise and signature recordings using identical sensors at controlled positions.
5. Freeze timing tolerances, cable lengths, grounding, surge class, firmware update approach and supplier-priced BOM.

### References / design provenance

- MfSense current engineering design: GitLab `ae_engineering/aemfsense`, paths under `ElectricalElectronics/electronics/controller/`, `.../magSensor/` and `.../poePower/`, `main` branch (reviewed 2026-12-10).
- ChatGPT MfSense architecture discussion and earlier PoE-versus-RS-485 trade study, 2026-12-10.
- External datasheets to validate during engineering sign-off: MEMSIC MMC5983MA, Analog Devices LTC4332, TI TPS23754, WIZnet W5500, and the eventual selected RS-485 transceiver.
