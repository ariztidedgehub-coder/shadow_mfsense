# MfSense — Connector Selection Trade Study

**Date:** 10 December 2026  
**Source document:** *Connector_Trade_Studies.pdf*, page 1, “TRADE STUDY 01 — Connector selection”.  
**Status:** Earlier engineering decision note, transcribed and reorganised for repository use; budget numbers and scores are preliminary, **not supplier quotations or qualification evidence**.

## Scope and assumptions

Compare the original **8 × M12 connectors per pole** against **three 12-position Molex Micro-Lock Plus connector mating pairs for the sensor links, plus one Micro-Fit power pair**.

Assumptions in the source study:

- Outdoor pole approximately **2.1 m** tall.
- **Three sensor PCBs in individually sealed pods**; controller and PoE in a raised, sealed service enclosure.
- Sensor harness lengths up to approximately **2 m**.
- **10-year target service life** — an objective, **not a demonstrated guarantee**.
- Connection arrangement: **one controller, one PoE board and three sensor boards per pole**.
- Connector-only costs in **INR**, indicative; waterproof glands, cable, enclosure and assembly cost separately.

## Physical architecture

| Option | Connection / enclosure protection | Connector-cost allowance per pole |
|---|---|---:|
| Existing M12 | Four on controller, one on PoE, three on sensor PCBs; IP protection depends on correct connector/mating and assembly | **8 × ₹3,925 = ₹31,400** |
| Molex Micro-Lock Plus | Three controller-to-sensor **12-way mating pairs**, plus one internal power mating pair | **Approximately ₹1,500–₹2,400** |
| External cable entries (both designs) | Rated gland, bulkhead or sealed feedthrough to pod/enclosure | **Additional; quotation required** |

**Cost derivation in the original study:** three Micro-Lock Plus terminated mating pairs at around **₹400–₹700/pair**, plus approximately **₹300** for one Micro-Fit internal power pair. This yields a nominal range around ₹1,500–₹2,400.

**Connector-only indicative reduction:** ₹31,400 − ₹2,400 = **₹29,000/pole** at the conservative end; up to ₹29,900/pole based on this budget assumption. At 12 poles, that is approximately **₹3.48–₹3.59 lakh**, **before** added glands, wires, labour and any other enclosure changes. This is **not an eight-for-eight part substitution** and should not be interpreted as fully installed savings.

## Visual connector distinction (schematic; not part-accurate catalogue photography)

The earlier PDF contains two **illustrative rendered connector pictures**, labelled M12 and Molex. Their appearance is not a verified drawing of the exact ordering codes. The structural distinction is:

| External/IP-rated interface | Internal protected connection |
|---|---|
| **M12**: threaded circular mating interface; can be IP-rated when correctly specified and mated | **Molex Micro-Lock Plus**: compact positive-locking PCB-to-wire connector; **not waterproof** |
| Useful when the mating interface is exposed to water and needs field disconnection | Useful inside a **dry, sealed sensor pod/enclosure**, with separate waterproof cable entry |
| Larger interface, higher connector cost | Smaller, lower connector cost; requires qualified crimping and strain relief |

## Weighted trade study

| Criterion | Weight | M12 (/5) | Micro-Lock Plus (/5) |
|---|---:|---:|---:|
| Mechanical retention and vibration | 20% | 5 | 4 |
| Moisture/corrosion *inside protected pod* | 20% | 5 | 4 |
| Lifetime and serviceability | 20% | 5 | 4 |
| SPI electrical suitability | 15% | 4 | 4 |
| Size/integration | 10% | 2 | 5 |
| Connector cost | 15% | 1 | 5 |
| **Reported total in the earlier PDF** | **100%** | **4.05** | **4.25** |
| **Recomputed from the displayed weights/scores** | **100%** | **3.95** | **4.25** |

**Source discrepancy retained transparently:** The original PDF says M12 = **4.05**, but its displayed weights and scores calculate to **3.95**. This does not change the relative ranking under its stated assumptions. All scores are subjective provisional evaluations, not measured outcomes.

## Technical risks and acceptance checks

1. **Ingress and condensation:** A Micro-Lock connector is not IP-rated. It is suitable only if the pod is dry in normal and fault conditions. Validate gland seals, condensation, and any credible immersion event.
2. **Retention and harness quality:** Positive latch does not remove the need for proper tooling, crimp pull tests, wire-to-board strain relief and vibration testing.
3. **Temperature/corrosion:** Confirm the exact Molex family/order code's temperature and material data, not just the family-level rating.
4. **Magnetic cleanliness:** Test both connector assemblies for ferromagnetic content and effect on the MMC5983MA baseline. M12 metal hardware may be especially relevant; plastic bodies are not automatically free of magnetically active contacts.
5. **SPI link wiring:** Connector pin count and pair allocation depend on whether the system uses **direct SPI** or the **LTC4332 differential interface**. Both approaches can use locking internal connectors, but are not pin-compatible by default.
6. **Service philosophy:** If technicians must routinely disconnect sensors without opening pods, external rated connectors may justify their cost.

**Qualification:** Ingress/moisture, thermal cycling, vibration/cable pull, connector mating cycles, electrical contact continuity and magnetic-baseline testing of the fully assembled enclosure.

## Conclusion from the earlier connector study

**Select Micro-Lock Plus for connections inside properly sealed, dry sensor pods; use a suitable Micro-Fit internal power connection; retain IP-rated M12/bulkhead connections where external field-disconnection or direct wet exposure is required.** The proposal is conditional on the enclosure and harness qualification above.

## Relationship to later MfSense architecture discussions

This connector study was written for **PoE + ESP32 + three sensor boards per pole**. If MfSense changes to **24 V DC + local sampling MCU + one RS-485 link per pole**, revisit the pinout, sensor harness lengths, enclosure boundaries and connector counts. The original cost figures cannot simply be transferred unchanged.

## Source / provenance

- Original two-page file in the project discussion: *Connector_Trade_Studies.pdf*, p. 1.
- Molex Micro-Lock Plus family literature (manufacturer); prior element14 India M12 budget price referenced by the original study.
- All ₹ values above are **prior planning allowances**, not newly validated procurement prices.
