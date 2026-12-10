# MfSense — Electronics hardware cost and reliability trade study

**Revision:** 1.0 | **Date:** 2026-12-10 | **Status:** Preliminary engineering review; not a released BOM or supplier quotation.

## 1. Executive decision

For the protected internal interfaces, qualify genuine Molex Micro-Fit 3.0 rather than using expensive sealed M12 receptacles throughout the pole. Retain MMC5983MA and the differential SPI architecture initially, upgrading LTC4332 to industrial temperature grade. Reserve sealed connectors or glands for exposed interfaces. Keep the existing PoE architecture until its power, isolation and schematic/PCB discrepancies are resolved. A rugged RS485 intelligent sensor architecture is a separate redesign trade, not a drop-in substitution.

| Scenario | One of each PCB (INR) | Complete pole (INR) | 12 poles (INR) | Saving vs baseline |
|---|---:|---:|---:|---:|
| Original prototype | 32,957 | 43,075 | 516,900 | — |
| Original bulk | 22,030 | 28,644 | 343,728 | Baseline |
| Amphenol M12 only | 13,330 | 17,044 | 204,528 | 40.5% |
| Amphenol + industrial SPI + smaller MCU | 13,244 | 17,098 | 205,176 | 40.3% |
| Molex headers only | 9,052 | 11,340 | 136,080 | 60.4% |
| Molex + industrial SPI + smaller MCU | 8,966 | 11,394 | 136,728 | 60.2% |
| Molex + industrial SPI, original MCU retained | 9,402 | 11,830 | 141,960 | 58.7% |

![Pole electronics cost comparison](images/Cost_Pole_Scenarios.svg)

The recommended conservative internal-Molex baseline is **INR 11,830/pole** for PCB assemblies before harnesses, extra protection, stack-up upgrades or qualification costs. The memory-reduced variant is conditional. These are scenarios, not procurement commitments.

## 2. Scope and design evidence

Design source: [Controller](../ElectronicsHarwdareDesign/Controller), [Magnetometer](../ElectronicsHarwdareDesign/Magnometer_sensor_Board), [PoE](../ElectronicsHarwdareDesign/PoePower). Source design tree was inspected at commit `7380f510442105dabc4b43f127d527baf07142e0`. This review assumes one controller, one PoE board and three identical magnetometer boards per pole, four point-to-point internal cable links, and India procurement. All costs are INR excluding GST. Prototype means a low-volume planning estimate; bulk means roughly 100+ components/boards where applicable, not a guaranteed 12-pole price tier.

| Characteristic | Controller | Magnetometer | PoE |
|---|---:|---:|---:|
| PCB bounding dimensions (mm) | 98.1 x 58.2 | 46.1 x 25.1 | 88.2 x 79.4 |
| Bounding area (cm²) | 57.1 | 11.6 | 70.1 |
| Copper layers in files | 2 | 2 | 2 |
| Placed footprints observed | 57 | 10 | 87 |
| LTC4332 in schematic | 4 | 1 | 0 |
| M12 PCB receptacles | 4 | 1 | 1 |
| Routed track segments observed | 0 | 0 | 0 |

**Release blockers:** The PoE PCB includes a fifth-designator LTC4332 absent from its schematic, repeated references (e.g., R20, C12, C13 and L1), and value differences such as Q1/Q2. Controller PCB has a D4 not found in the extracted schematic and schematic test points require reconciliation. PoE Q3 schematic footprint appears to be a connector rather than a transistor. Generic inductors, Schottky diodes, optocoupler, transformer values and crystal require exact MPN and electrical rating selection. Reconcile all schematic/PCB references and BOM/placement files; complete routing, ERC/DRC, and release review. The four controller extenders plus three sensor extenders total seven; the fourth controller link to PoE needs an explicit interface definition and may need an eighth extender. No PCB routing, manufacturing or reliability validation is claimed.

## 3. Major part price assumptions

Prior conversation budget assumptions, not a newly verified distributor quote. Check authorized distributors (Mouser India, DigiKey India, element14 India, manufacturer-approved channels) at actual lot quantities. Published technical references are listed below; no current price availability is asserted.

| MPN | Purpose | Controller qty | Sensor qty | PoE qty | Prototype unit | Bulk unit |
|---|---|---:|---:|---:|---:|---:|
| T4144035081-000 | TE M12 connector | 4 | 1 | 1 | 3,200 | 2,300 |
| LTC4332CUFD#PBF | Differential SPI extender | 4 | 1 | 0 | 894 | 580 |
| ESP32-S3-WROOM-2-N32R16V | MCU module | 1 | 0 | 0 | 1,165 | 886 |
| MMC5983MA | Magnetometer | 0 | 1 | 0 | 280 | 207 |
| MCP9808 | Temperature sensor | 1 | 0 | 0 | 180 | 130 |
| W5500 | Ethernet controller | 0 | 0 | 1 | 332 | 206 |
| TPS23754PWP | PoE PD controller | 0 | 0 | 1 | 400 | 300 |
| 0826-1X1T-GJ-F | Ethernet MagJack | 0 | 0 | 1 | 751 | 550 |
| L6982N33DR | DC/DC regulator | 0 | 0 | 1 | 194 | 131 |

## 4. Board-by-board original cost

### 4.1 Controller board

| Item | Qty | Prototype | Bulk |
|---|---:|---:|---:|
| M12 | 4 | 12,800 | 9,200 |
| LTC4332 | 4 | 3,576 | 2,320 |
| ESP32 module | 1 | 1,165 | 886 |
| MCP9808 | 1 | 180 | 130 |
| Remaining components (allowance) | Lot | 600 | 350 |
| **BOM** | | **18,321** | **12,886** |
| Bare PCB | 1 | 500 | 150 |
| Assembly | 1 | 700 | 250 |
| Basic testing | 1 | 250 | 100 |
| **Total** | | **19,771** | **13,386** |

Remaining parts include USB4216-03-A, AQ3045-01ETG x3, 1N5819HW1-7-F, TL3301AF160QJ x2, D2F-01L3, resistors, capacitors and unresolved items. Test pads do not normally incur separate component purchase. The allowance is not an individually priced line-item BOM.

![Controller BOM cost distribution](images/Cost_Controller_BOM.svg)

M12 and SPI together account for 89.4% of prototype BOM.

### 4.2 Magnetometer sensor board

| Item | Qty | Prototype | Bulk |
|---|---:|---:|---:|
| M12 | 1 | 3,200 | 2,300 |
| LTC4332 | 1 | 894 | 580 |
| MMC5983MA | 1 | 280 | 207 |
| Capacitors (10uF x2, 1uF, 100nF) | 4 | 25 | 14 |
| Resistors (620 ohm x2, 110 ohm) | 3 | 10 | 6 |
| **BOM** | | **4,409** | **3,107** |
| Bare PCB | 1 | 200 | 50 |
| Assembly | 1 | 350 | 100 |
| Basic testing | 1 | 100 | 50 |
| **Total** | | **5,059** | **3,307** |

![Sensor BOM cost distribution](images/Cost_Sensor_BOM.svg)

The sensing IC is only 6.4% of prototype BOM. The two communication-related parts are 92.9%.

### 4.3 PoE power board

| Item | Qty | Prototype | Bulk |
|---|---:|---:|---:|
| M12 | 1 | 3,200 | 2,300 |
| W5500 | 1 | 332 | 206 |
| TPS23754PWP | 1 | 400 | 300 |
| Bel MagJack | 1 | 751 | 550 |
| L6982N33DR | 1 | 194 | 131 |
| Transformers PA1323NL/P0926NL (footprint-based assumption) | 2 | 1,000 | 700 |
| Other components (allowance) | Lot | 700 | 450 |
| **BOM** | | **6,577** | **4,637** |
| Bare PCB | 1 | 500 | 200 |
| Assembly | 1 | 800 | 350 |
| Basic testing | 1 | 250 | 150 |
| **Total** | | **8,127** | **5,337** |

Other parts: Schottky bridge diodes x8, SMAJ58A x2, BAV20 x2, BAV99 x2, MOSFETs SI7898DP-T1-GE3 and SIR664DP-T1-GE3 (schematic), MMBT3906LT3G, optocoupler, MSS1038T-223MLC, generic inductors, crystal, LED, resistors and capacitors. Final ratings, quantities, footprint fit and cost must be validated. In particular, high-voltage input capacitors/diodes and the isolation transformer cannot be priced as commodity parts without ratings.

### 4.4 Combined manufacturing cost

| Board | Prototype / board | Bulk / board | Qty / pole | Prototype / pole | Bulk / pole |
|---|---:|---:|---:|---:|---:|
| Controller | 19,771 | 13,386 | 1 | 19,771 | 13,386 |
| Sensor | 5,059 | 3,307 | 3 | 15,177 | 9,921 |
| PoE | 8,127 | 5,337 | 1 | 8,127 | 5,337 |
| **Total** | | | 5 | **43,075** | **28,644** |

![Prototype versus bulk comparison](images/Cost_Board_Comparison.svg)

## 5. Connector trade study

The requirement, not the manufacturer's brand, determines suitability. TE, Amphenol and Molex all offer industrial products. An exposed, sealed, shielded M12 and an unsealed internal wire-to-board connector address different environmental conditions.

| Attribute | TE M12 | Amphenol M12 | Molex Micro-Fit 3.0 | Molex Micro-Lock Plus |
|---|---|---|---|---|
| Candidate | T4144035081-000 | MSAS-08PMMR-SF7003 | 43045-0800 family | 2 mm family; MPN TBD |
| Pitch/coding | M12 A-coded, 8 pin | M12 A-coded, 8 pin | 3 mm, 8 circuit | 2 mm, circuit count TBD |
| Retention | Thread | Thread | Positive latch | Positive latch |
| Shield | Metal shield | Metal shield | No integral shield | No integral shield |
| Environmental protection | Sealed when suitably mated | IP67 mated | Enclosure dependent | Enclosure dependent |
| Vibration | Good candidate | Good candidate | Good with harness retention | Validate |
| Power | Verify pin ratings | 2 A specified | Derate for actual wire, contacts and loading | Lower-power candidate |
| EMC | Shield termination available | Shield termination available | Shield must terminate separately | Same |
| Header bulk target | 2,300 | 850 (700–1,000 target range) | 137 | Quote TBD |
| Decision | Exposed if required | Lower-cost exposed candidate | Preferred protected internal | Compact fallback |

Amphenol is not a verified footprint/panel/pinout drop-in. Molex 43045-0800 is a vertical header candidate; choose right-angle orientation if mechanical envelope requires it. Confirm contact plating compatibility, voltage, current, temperature, wire gauge and crimp tooling. Molex Brad M12 is also an exposed-interface option. Do not use unsealed Molex in a wet or condensing pole without an independently protected housing or a sealed connector solution.

### 5.1 Internal harness economics

| Molex part | Qty / mating endpoint | Bulk target |
|---|---:|---:|
| 43045-0800 PCB header | 1 | 137 |
| 43025-0800 mating housing | 1 | 41 |
| 43030-0007 female crimp terminal (check gauge/plating) | 8 | 112 |
| **Total header + housing + contacts** | | **290** |

For eight ends (four internal harnesses), PCB headers cost INR 1,096, housings/terminals INR 1,224 and combined connector hardware INR 2,320. The 11,340 PCB-only scenario already includes headers; adding mating parts once gives 12,564 before wires, shielding, backshell/strain relief, crimping and testing. The conservative industrial-grade/original-MCU scenario including those mating parts is INR 13,054. M12 comparisons below exclude mating cables and therefore are not a full harness TCO comparison.

| Header cost per pole | TE M12 | Amphenol | Molex |
|---|---:|---:|---:|
| Unit | 2,300 | 850 | 137 |
| Qty | 8 | 8 | 8 |
| Total | 18,400 | 6,800 | 1,096 |
| Saving vs TE | 0 | 11,600 | 17,304 |

![Connector cost comparison](images/Cost_Connector_Comparison.svg)

### 5.2 Recommended connector architecture

![Protected pole with internal Molex harnesses and sealed external entry](images/Cost_Internal_Molex_Architecture.svg)

| Interface | Recommended |
|---|---|
| Controller to top/middle/bottom sensor | Molex Micro-Fit; shielded twisted pairs |
| Controller to PoE board | Molex Micro-Fit; confirm electrical interface |
| External PoE input | Sealed Ethernet entry or cable gland with strain relief |
| Internal programming | USB-C |
| Optional exposed external sensor | M12 or other qualified sealed connector |

M12 does not itself guarantee immunity. Maintain both differential pairs, ground/reference and power as dictated by the LTC4332 design. Avoid excessive untwist at the connector; implement controlled shield bonding to chassis as appropriate to installation, separate noisy power paths, and provide fault/ESD/surge protection. No final pinout is prescribed until interface schematic and harness qualification are completed.

### 5.3 Risks and qualification

| Risk | Mitigation |
|---|---|
| Moisture/condensation | Verify pole enclosure IP rating, pressure equalization/condensation management; use sealed interface if needed |
| EMI | Shielded twisted pairs, proper shield bonding, termination and port protection |
| Vibration/disconnection | Positive locking, strain relief, secure harness; vibration and retention tests |
| Contact corrosion | Plating compatibility; temperature/humidity exposure testing |
| Incorrect mating | Keying, labels, physical segregation of power and incompatible interfaces |
| Poor crimp | Qualified tooling, strip length, pull-force and continuity testing |
| Magnetic interference | Characterize connector/hardware magnetic signature near sensor; nonmagnetic mounting |
| Ground-potential differences | Reference path, surge analysis and galvanic isolation where required |

## 6. Communication and sensing trade study

### 6.1 LTC4332 and RS485

ADI LTC4332 uses differential transmission on two twisted pairs, up to 2 MHz SPI clock subject to cable length, with ±60 V bus fault protection. Commercial C grade is 0 to 70°C; I grade is -40 to 85°C; H grade is -40 to 125°C. Upgrade to LTC4332IUFD#PBF (planning target 650; range 600–750) if environmental range is appropriate. Bus fault ratings do not establish system surge immunity.

| Device | Interface | Speed | Key trade | Cost target INR |
|---|---|---|---|---:|
| LTC4332I | Extended SPI | Up to 2 MHz SPI | Preserves remote SPI; existing architecture | 600–750 |
| THVD1450 | RS485 | Up to 50 Mbps | Lower-cost differential link; local MCU/protocol needed | 80–150 |
| THVD2410V | RS485 | Up to 1 Mbps | ±70 V fault protection; local MCU/protocol needed | 200–350 |
| ISO1410 | Isolated RS485 | 500 kbps | Isolation barrier; power and surge design still required | 300–500 |

RS485 candidates are not equivalent SPI replacements. THVD2410V is the preferred rugged non-isolated candidate for a separate design study, with local MCU, watchdog, timestamping, CRC/framing, sampling synchronization, fault handling and power regulation. Evaluate isolated RS485 if ground potential, cable length or surge exposure demands it. Cost must include both ends, MCU, isolation where needed, firmware, protection and validation. See [SPI study](SPI_Direct_vs_LTC4332_Extender_Trade_Study.md) and [architecture study](PoE_Ethernet_vs_12_Channel_RS485_Architecture_Trade_Study.md).

### 6.2 Magnetometer

| Candidate | Technology | Assessment |
|---|---|---|
| MMC5983MA | AMR | Retain; 18-bit output, ±8 gauss, SET/RESET; noise depends on bandwidth |
| LIS3MDL | AMR | Lower-cost alternative only after noise, drift, availability and field tests |
| QMC5883L | AMR | Budget candidate; not preferred without characterization and traceable supply |
| RM3100 | Magneto-inductive | Premium weak-field candidate; compare cost, sample rate, noise and size |

Avoid selecting by resolution alone. Validate noise spectral density, drift, offset, temperature dependence, dynamic range, cross-axis error, response time and real disturbance classification. The original sensor IC costs only INR 207 bulk; cutting sensing performance is poor value. Avoid steel screws, magnetic materials, inductors and switching current loops near the sensor. Validate assembled pole magnetic baseline and repeatability. See [sensor trade study](Sensor_Board_Component_Trade_Study.md).

## 7. Component recommendations by board

| Board | Existing | Candidate / decision | Bulk target INR | Qualification |
|---|---|---|---:|---|
| Controller | TE M12 x4 | Molex Micro-Fit 3.0 x4 internally | 137 each | Harness/pinout/mechanics |
| Controller | LTC4332C x4 | LTC4332I x4 | 650 each | Industrial temperature and supply |
| Controller | ESP32-S3-WROOM-2-N32R16V | Retain initially; WROOM-1-N8R8 optional | 886 / 450 | Flash 32→8 MB, PSRAM 16→8 MB; pinout, OTA, antenna, RF, memory and thermal review |
| Controller | MCP9808 | Retain | 130 | Temperature range/placement |
| Controller | AQ3045-01ETG | Retain subject to ESD review | Quote | USB signal integrity |
| Controller | USB4216-03-A | Retain | Quote | USB connector and ESD |
| Controller | D2F-01L3, TL3301AF160QJ | Retain initially | Quote | Mechanical life/tamper and switch rating |
| Controller | 1N5819HW1-7-F | Retain if suitable | Quote | Reverse voltage/current/thermal |
| Sensor | TE M12 | Micro-Fit internally | 137 | Magnetic signature and EMC |
| Sensor | LTC4332C | LTC4332I | 650 | Temperature and link test |
| Sensor | MMC5983MA | Retain | 207 | Detection performance |
| Sensor | Passives | Yageo 1% resistors; Murata/TDK X7R | Quote | Voltage derating, tempco, DC bias, nonmagnetic requirements |
| Sensor | Port / supply | Evaluate TVS and low-noise filtering | TBD | Capacitance, bus fault coordination, power noise |
| PoE | TE M12 | Micro-Fit internally | 137 | Interface/power budget |
| PoE | TPS23754PWP | Retain baseline; TPS23753APWR candidate | 300 baseline | IEEE 802.3af Type 1 power limit, isolated flyback design, efficiency/heat |
| PoE | W5500 | Retain | 206 | Ethernet compliance and layout |
| PoE | 0826-1X1T-GJ-F | Qualified PoE MagJack alternative | 550 baseline | Magnetics, center taps, isolation and Ethernet |
| PoE | L6982N33DR | Retain | 131 | Current, load transients, ripple |
| PoE | PA1323NL/P0926NL | Qualified equivalent only | 700 combined baseline | Exact magnetics specifications, saturation/isolation |
| PoE | SMAJ58A | Retain suitable vendor equivalent | Quote | Surge coordination |
| PoE | MOSFETs, generic Schottky diodes | Select exact qualified parts | Quote | Voltage, current, switching loss and temperature |
| PoE | Discrete PoE circuit | Silvertel Ag9700 module candidate | TBD | Compare total BOM, assembly, power budget, supply and qualification |

No alternative is a released drop-in. Do not choose parts solely on price or advertised maximum ratings.

## 8. Cost scenarios and sensitivity

| Board | Original bulk | Amphenol only | Amphenol + I grade + smaller MCU | Molex only | Molex + I grade + smaller MCU | Molex + I grade + original MCU |
|---|---:|---:|---:|---:|---:|---:|
| Controller | 13,386 | 7,586 | 7,430 | 4,734 | 4,578 | 5,014 |
| Sensor | 3,307 | 1,857 | 1,927 | 1,144 | 1,214 | 1,214 |
| PoE | 5,337 | 3,887 | 3,887 | 3,174 | 3,174 | 3,174 |
| **One each** | **22,030** | **13,330** | **13,244** | **9,052** | **8,966** | **9,402** |
| **Per pole** | **28,644** | **17,044** | **17,098** | **11,340** | **11,394** | **11,830** |

![Board cost after internal Molex substitution](images/Cost_Molex_Board_Comparison.svg)

Reproducible calculator (all INR):

```
controller = 13386 + 4*(header_price-2300) + 4*(spi_price-580) + (mcu_price-886)
sensor     = 3307  + (header_price-2300)   + (spi_price-580)
poe        = 5337  + (header_price-2300)
pole       = controller + 3*sensor + poe
fleet      = pole * number_of_poles
```

A INR 100 header reduction saves INR 800/pole; INR 100 SPI reduction saves INR 700/pole. If only some interfaces are internal, compute the saving for each qualified header substitution individually. Add any eighth SPI extender required by the PoE interface, its passives, and associated assembly/test costs separately. At the planning target of INR 700 for Amphenol headers alone, the earlier estimate was INR 15,844/pole; at 850 the corresponding value is 17,044.

Additional cost opportunities: lower-memory ESP32 saves 436 if validated; PoE circuit optimization target 300–700; PCB size reduction target 100–300 subject to layout and isolation requirements. Earlier stage targets of 13,000–16,000 for PoE/SPI optimization and 10,000–13,000 for intelligent RS485 nodes were unvalidated architecture goals under the M12 scenario and must be re-baselined after Molex; do not treat them as additive savings or a proven advantage over the new baseline.

## 9. Reliability, immunity and manufacturing verification

| Concern | Required engineering action |
|---|---|
| Controller stack-up | Evaluate 4-layer continuous reference plane and return paths; price increment separately |
| PoE stack-up | Evaluate 4 layers, isolation barrier, creepage/clearance, thermal and switch-loop layout |
| Sensor stack-up | Two layers may suffice only after noise/return-path tests; keep sensor remote from magnetic/current sources |
| ESD | IEC 61000-4-2 verification |
| EFT | IEC 61000-4-4 verification |
| Surge | IEC 61000-4-5 verification, port/installation specific |
| Conducted RF | IEC 61000-4-6 verification |
| Radiated RF | IEC 61000-4-3 verification |
| Emissions | Select applicable product standard and measure radiated/conducted emissions |
| Shielding and return | Shield bonding, differential routing, termination and ground-potential analysis |
| Power | PoE power budget, isolation, overload/short, brownout, ripple and heat tests |
| Environmental | Temperature cycling, humidity/condensation, ingress, vibration, cable retention |
| Magnetic sensing | Noise floor, temperature drift, baseline calibration, repeatability and detection validation in final enclosure |
| Manufacturing | ERC/DRC, BOM/PCB reconciliation, DFM/DFA, AOI, crimp inspection, functional fixtures and yield tracking |

IEC methods are proposed references, not a compliance declaration. Establish installation class, cable lengths, earthing, actual pole internal temperature, immunity levels and pass criteria before qualification. Fault protection, temperature grade and connector brand alone do not prove reliability.

## 10. Procurement and next actions

1. Freeze enclosure boundary and exposure classification for all eight endpoints; select Molex internally only where qualified.
2. Freeze interface pinout, cable specification, shield termination, mating components, wire lengths and manufacturing process.
3. Resolve fourth SPI link and PoE schematic/PCB mismatch; assign exact MPNs to generic and missing parts.
4. Obtain authorized supplier quotes at 1, 12, 50 and 100 pole equivalents (controller/PoE x1, sensors x3 per pole; spares and MOQ separately).
5. Request PCB and EMS quotes with layer-count alternatives, stencil/NRE, panel utilization, minimum lot and testing requirements.
6. Build prototypes and measure link error rates, sensor noise and temperature, power margins, environmental and EMC performance before releasing substitutes.
7. Maintain approved vendor list, alternates, lifecycle and lead time; track actual landed cost and manufacturing yield.

**Excluded:** GST, shipping/import duties, cable material and assembly, external sealed Ethernet entry, enclosures, mechanical parts, mounting, field installation, engineering/NRE, tooling, additional EMC parts, four-layer upgrades, production calibration, qualification and warranty/rework/yield allowances. Basic assembly/test estimates are not supplier quotes. Procurement must compare total landed cost, not just connector header prices.

**Final verdict:** prioritize internal connector substitution; retain sensing performance and proven differential architecture; upgrade temperature grade, then validate. Pursue RS485 and PoE redesign only if the full cost and reliability case warrants it. This study makes no hardware design changes.

## 11. Technical references

- [Analog Devices LTC4332 product information](https://www.analog.com/en/products/ltc4332.html) — differential SPI, fault protection and temperature grades.
- [Amphenol LTW MSAS-08PMMR-SF7003](https://amphenolltw.com/product-info/MetricCircularConnector/M-Series.M12.ACode/MSAS-08PMMR-SF7003.html) — 8-pin shielded M12 candidate.
- [Molex Micro-Fit connector family](https://www.molex.com/en-us/products/connectors/wire-to-board-connectors/micro-fit-connectors) — confirm exact MPN specifications and mating combinations before approval.
- [TI THVD2410V](https://www.ti.com/product/THVD2410V), [THVD1450](https://www.ti.com/product/THVD1450), [ISO1410](https://www.ti.com/product/ISO1410) — RS485 candidate device information.
- [TI TPS23754](https://www.ti.com/product/TPS23754), [TPS23753A](https://www.ti.com/product/TPS23753A) — PoE device selection.
- [Espressif ESP32-S3 modules](https://www.espressif.com/en/products/modules) — check exact variants and memory, pinout and thermal ratings.
- [MEMSIC](https://www.memsic.com/) — MMC5983MA datasheet and magnetic sensor qualification.
- [Existing connector trade study](Connector_Selection_Trade_Study.md).

Technical links support further verification; they are not pricing citations. All price figures are retained or recalculated planning assumptions from the engineering discussion. Obtain dated, quantity-specific quotations before purchasing.
