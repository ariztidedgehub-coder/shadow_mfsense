# MfSense — SPI Interface and LTC4332 Extender Trade Study

**Date:** 10 December 2026  
**Source document:** *Connector_Trade_Studies.pdf*, page 2, “TRADE STUDY 02 — Shared SPI and differential extenders”.  
**Status:** Earlier architecture trade study, transferred to Markdown. The original specifically evaluates **three magnetic sensors per pole** with a **200 Hz/sensor** target; later conversations also proposed **500 Hz/sensor** and a **local-MCU/RS-485** architecture. Those are separate design points.

## Trade question

Should three spatially separated magnetometers share an ESP32 SPI bus with **direct single-ended cabling**, or should a **differential SPI extender (Analog Devices LTC4332)** be placed at both ends of a longer cable?

**Clarification:** LTC4332 is **not** an I/O expander. It extends an SPI link electrically. The cable connection needs an appropriate LTC4332 at **both ends**.

## Architecture A — direct shared SPI

- One controller SPI peripheral (SCLK, MOSI, MISO).
- **Separate chip selects**, CS1 / CS2 / CS3, for the three sensors.
- Prefer home-run sensor cables and disciplined signal/return pairing; avoid uncontrolled stubs.
- Proposed cable pair allocation in the original document: **SCLK/GND, MOSI/GND, MISO/GND, CS/GND, power/GND, IRQ/GND where required**. Exact pin count must be checked against sensor interrupt/reset and power requirements.
- **Additional differential SPI extender IC cost: ₹0**.
- Best suited if actual **0.3–2 m harnesses** pass signal-integrity and EMI qualification.

## Architecture B — LTC4332 differential link

- Controller SPI → **local LTC4332** → **two differential twisted pairs** → **remote LTC4332** → short local SPI fanout.
- One pair of LTC4332 devices can serve a **remote cluster of up to three nearby SPI slaves**, subject to correct chip-select allocation and the mechanical placement of the sensors.
- If sensors are physically separated at three different heights, a single remote cluster **does not automatically replace three independent physical links**.
- Existing older study assumed **₹1,027 per LTC4332**:
  - One shared remote cluster: **2 × ₹1,027 = ₹2,054** in extender ICs.
  - Three independent differential links: **6 × ₹1,027 = ₹6,162** in extender ICs.
- Best suited for strong electrical interference or longer links, at the cost of additional power, conversion latency and circuitry.

**Repository implementation note:** A later review of the committed controller schematic found **four controller-side LTC4332 ICs** and **one on each of three sensor boards** — seven possible IC positions per pole. This is **not** the two-IC shared-cluster architecture in the original study. Confirm the fourth controller interface's intended purpose and fitted status before BOM sign-off.

## Side-by-side comparison

| Criterion | Direct shared SPI | LTC4332 differential SPI |
|---|---|---|
| Signal type on sensor harness | Single-ended SPI | Differential link over two twisted pairs |
| Local sensor connection | Controller-to-sensor cable | Short SPI after remote LTC4332 |
| Need extra IC per link | No | Yes, each end |
| EMI/common-mode robustness | Lower; very layout/cable dependent | Generally better |
| Cable ringing/capacitance | Significant at longer harnesses | Differential link is designed for extension |
| Power draw and heat | Lower | Higher |
| Cable complexity | Several signal/return pairs | Two differential pairs for the extender; local SPI still needed |
| Fault protection | External measures needed | Integrated capabilities, subject to datasheet ratings |
| Prototype PCB complexity | Lower | Higher |
| Indicative extender IC cost | ₹0 | ₹2,054 per shared remote cluster or ₹6,162 for three independent links |
| Fit for separated sensors | Potentially good if tested | Three separate links straightforward but more costly |
| Connector dependence | Micro-Lock or M12 possible | Micro-Lock or M12 possible |

## Sampling and SPI-bandwidth calculation

The *original study* models **9 bytes per 3-axis read**, equivalent to 24 transferred bits per axis. This is a **transport budgeting assumption**, **not a native resolution specification for the MMC5983MA**.

For 3 sensors × 200 XYZ sets/s × 9 bytes/set × 8 bits/byte:

```text
Raw data = 3 × 200 × 9 × 8 = 43,200 bits/s = 43.2 kbps
500-kHz SPI raw payload time = 43,200 / 500,000 = 0.0864 s/s ≈ 86 ms/s
```

The raw payload consumes about **8.64%** of a 500-kHz SPI clock budget before command bytes, chip-select setup, addressing, status polls, interrupt handling and gaps.

The original note also cites **LTC4332 SPI link up to 2 MHz**, so the 200-Hz payload fits nominally, subject to actual protocol and timing limits.

At the later proposed **500 Hz per sensor** (same 9 bytes/read):
- `3 × 500 × 9 × 8 = 108 kbps` raw.
- At 500-kHz SPI, the payload alone occupies **21.6%** of bus time.
- **Bus capacity does not prove** that the magnetometer can generate 500 fresh complete XYZ conversions per second with suitable noise performance.

### RM3100 rate/noise example retained from the original trade study

| RM3100 setting | Cited nominal single-axis rate | Idealised maximum complete XYZ sets/s |
|---|---:|---:|
| Cycle count 100 | 850 readings/s | ~283 |
| Cycle count 200 | 440 readings/s | ~147 |

At a 200-Hz complete XYZ target, **RM3100 CC=200 would be insufficient under the original sequential-axis model**, whereas CC=100 might have margin before protocol overhead and noise trade-offs. **This example is for RM3100, not the currently committed MMC5983MA.** Exact RM3100 operating configuration and data-ready behaviour must be checked against its manual.

## Failure modes

**Direct shared SPI:** Long cable branches; high cable capacitance; SCLK reflections/ringing and overshoot; MOSI/MISO cross-talk; unreliable ground return; PoE switching noise; ESD and intermittent connector contacts; slave select contention; stale or dropped samples.

**Differential LTC4332:** Higher part count and power; remote-end placement constraints; two-ended device dependence; component availability; conversion latency; differential termination and cabling issues. It improves communication electrical robustness but **does not prevent magnetic-field interference** from PoE transformers, steel hardware, cable currents or mechanical movement.

## Verification plan from original note

1. Begin at **500 kHz SPI** and test **100 kHz, 250 kHz, 500 kHz and 1 MHz**.
2. Use **worst-case harness length up to 2 m**, including realistic connectors and termination.
3. Scope **SCLK, MISO and power** for edge quality, ringing, setup/hold margin and supply sag.
4. Record bit errors, bad or stale register values, missed interrupts, data-ready timing and dropped sample sets.
5. Repeat with PoE **on/off and at varying load**, plus EMI stress, wet/condensing and thermal conditions appropriate to the product.
6. Validate **36-sensor time synchronisation** across all 12 poles.
7. Only remove LTC4332 after statistically meaningful link-integrity tests at worst-case conditions.

## Verdict — context matters

**Original page-2 verdict:** “Prototype direct shared SPI first”: target **200 Hz/sensor**, start at **500 kHz**, test the maximum cable length, and retain LTC4332 as a fallback if signal-integrity or EMI testing fails.

**Later discussion refinement:** Because **first-prototype reliability** was prioritised, retaining the existing **LTC4332 differential links** for initial bring-up was also recommended, with a direct-SPI bypass/alternative evaluated separately. These are different risk priorities, not an unnoticed part substitution.

**If adopting the newer 12-channel RS-485 system:** Place a small sampling MCU in each pole and consider direct short SPI from that MCU to three magnetometers; the **RS-485 channels serve pole-to-gateway communication**, not sensor-to-local-MCU communication. Validate the longest sensor SPI harness before deleting extenders.

## Source / provenance

- Original two-page file: *Connector_Trade_Studies.pdf*, p. 2.
- PNI RM3100 user manual for cycle-count/sample-rate relationship.
- Analog Devices LTC4332 datasheet for differential topology and SPI capability.
- LTC4332 prices are previously discussed planning estimates, not fresh distributor quotes.
