# 2-Bit Flash ADC

**LTspice · LM741 comparators · resistor ladder · diode encoder · bench verified**

A 2-bit flash analog-to-digital converter built for EECE 315 (Electronics I) at Binghamton University, team of 3. The design converts a 0–4 V analog input into a 2-bit binary code (00, 01, 10, 11) displayed on two LEDs.

![Full LTspice schematic: resistor ladder, three LM741 comparators, and diode encoder](docs/full-design.png)

*Full design in LTspice. Screenshots show the original simulation, with encoder resistor R8 at 10 kΩ; the physical board used 1.5 kΩ there — see My contribution below.*

## Design

- Divided a 5 V reference with four 10 kΩ resistors to set nominal thresholds at 1.25 V, 2.50 V, and 3.75 V.
- Compared the input against each threshold with three LM741 comparators on ±6 V supplies, producing thermometer outputs D1, D2, and D3.
- Encoded the thermometer code into binary with discrete diode logic (1N4148), with the NOT stage built around a 2N4401 NPN transistor on the physical board (generic NPN in simulation):
  - Q0 = (D1 AND NOT D2) OR D3
  - Q1 = D2 OR D3

| Input range | D3 D2 D1 | Q1 Q0 |
| --- | --- | --- |
| Below 1.25 V | 0 0 0 | 0 0 |
| 1.25–2.50 V | 0 0 1 | 0 1 |
| 2.50–3.75 V | 0 1 1 | 1 0 |
| Above 3.75 V | 1 1 1 | 1 1 |

Thresholds above are the nominal design values. Measured switching thresholds were not precisely recorded on the bench.

```mermaid
flowchart LR
    VIN["Vin<br/>0-4 V ramp"] --> C1["LM741<br/>vs 1.25 V"]
    VIN --> C2["LM741<br/>vs 2.50 V"]
    VIN --> C3["LM741<br/>vs 3.75 V"]
    REF["5 V / 4x 10k ladder"] -.-> C1
    REF -.-> C2
    REF -.-> C3
    C1 --> D1["D1"]
    C2 --> D2["D2"]
    C3 --> D3["D3"]
    D1 --> ENC["Diode encoder<br/>Q0=(D1 AND NOT D2) OR D3<br/>Q1=D2 OR D3"]
    D2 --> ENC
    D3 --> ENC
    ENC --> Q["Q1 Q0<br/>2 LEDs"]
```

## My contribution

This was a team project (team of 3). My contribution was the LTspice simulation work — all four schematics in [`ltspice/`](ltspice/) (comparator, comparator bank, encoder, and full design) are mine — and debugging the physical board on the bench alongside my teammates.

The main board issue was in the encoder's NOT and AND diode logic: its output voltage was too low to light the LED. We fixed it by using a 1.5 kΩ resistor there, which brought that path's voltage in line with the D3 path into the final OR stage — the stage that ORs D1 AND NOT D2 with D3 to produce Q0. After that change, the LEDs lit correctly and cycled through all four codes.

In simulation, the comparators switched at the nominal 1.25 V, 2.50 V, and 3.75 V thresholds. I did not precisely verify the bench switching voltages against the simulation; the bench check confirmed the code sequence and output levels described below.

## Bench verification

Built and verified on the bench on Dec 7, 2026.

- Swept the input with a 0–4 V ramp (Keysight 33500B, 4.000 Vpp + 2.000 V offset, ramp peak 3.88 V).
- Observed Q0 toggling twice per ramp and Q1 toggling once on the oscilloscope (Keysight MSO-X 3014T), as expected for a 2-bit code.
- Confirmed the two LEDs cycled through all four codes: 00, 01, 10, 11.
- Measured output-high levels of approximately 2.96 V (Q0) and 3.13 V (Q1). Supplies were 5 V for the reference divider and ±6 V for the comparators (Keysight E36312A).

## LTspice simulations

![Comparator bank schematic with 1.25, 2.50, and 3.75 V ladder taps](docs/comparator-bank.png)

*Resistor ladder and three-comparator bank. Ladder current 125 µA.*

![Thermometer outputs D1, D2, and D3 switching at 1.25, 2.50, and 3.75 V in a DC sweep](docs/thermometer-outputs.png)

*DC sweep of Vin: D1, D2, and D3 switch at 1.25 V, 2.50 V, and 3.75 V.*

![Diode encoder schematic with NPN NOT stage](docs/encoder.png)

*Diode encoder: NPN NOT stage (2N4401 on the board), AND, and OR stages producing Q0 and Q1.*

![Encoder outputs Q0 and Q1 across a 0-5 V DC sweep](docs/encoder-outputs.png)

*Q0 and Q1 across a 0–5 V DC sweep in the original simulation. Q0's middle code sits lower than Q1 — the level problem fixed on the bench with the 1.5 kΩ resistor.*

![Single LM741 comparator schematic](docs/comparator.png)

*Single-comparator test: 2 V reference, sine input.*

![Comparator output switching as the sine input crosses the 2 V reference](docs/comparator-waveform.png)

*Comparator output switching as the sine input crosses the reference.*

All schematics are in [`ltspice/`](ltspice/). Keep `lm741.lib` in the same folder as the schematics — each schematic includes it with `.include LM741.lib`.

- [`Full_Design.asc`](ltspice/Full_Design.asc) — complete ADC: resistor ladder, three comparators, and diode encoder, with Q0/Q1 outputs.
- [`ComparatorsThrice.asc`](ltspice/ComparatorsThrice.asc) — resistor ladder and three-comparator bank, with the 1.25 / 2.50 / 3.75 V taps labeled. Includes a DC sweep (`.dc V2 0 5 0.01`).
- [`Comparator.asc`](ltspice/Comparator.asc) — single LM741 comparator test with a sine input.
- [`Binary_Encoder_Design.asc`](ltspice/Binary_Encoder_Design.asc) — diode encoder alone, Q0/Q1 from D1/D2/D3.
- [`lm741.lib`](ltspice/lm741.lib) — LM741 model used by the schematics.

Open a schematic in LTspice and run it as saved. The comparator-bank and encoder schematics use a DC sweep of the input; the single-comparator and full-design schematics use a sine / transient setup as saved in the file.

## Links

- [GitHub profile](https://github.com/chvnedu)
- [LinkedIn](https://www.linkedin.com/in/chinedusemmanuel)
