# 2-Bit Flash ADC

**LTspice · LM741 comparators · resistor ladder · diode encoder · bench verified**

A 2-bit flash analog-to-digital converter built for EECE 315 (Electronics I) at Binghamton University, team of 3. The design converts a 0–4 V analog input into a 2-bit binary code (00, 01, 10, 11) displayed on two LEDs.

![Full LTspice schematic: resistor ladder, three LM741 comparators, and diode encoder](docs/full-design.png)

*Full design in LTspice, as built: encoder resistor R8 is 1.5 kΩ. It started at 10 kΩ in the original simulation — see My contribution below.*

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

The main board issue was in the encoder's NOT and AND diode logic: its output voltage was too low to light the LED. We fixed it by changing that resistor (R8) from the original 10 kΩ to 1.5 kΩ, which brought that path's voltage in line with the D3 path into the final OR stage — the stage that ORs D1 AND NOT D2 with D3 to produce Q0. After that change, the LEDs lit correctly and cycled through all four codes.

In simulation, the comparators switched at the nominal 1.25 V, 2.50 V, and 3.75 V thresholds. I did not precisely verify the bench switching voltages against the simulation; the bench check confirmed the code sequence and output levels described below.

## Bench verification

Built and verified on the bench on Dec 7, 2026.

- Swept the input with a 0–4 V ramp (Keysight 33500B, 4.000 Vpp + 2.000 V offset, ramp peak 3.88 V).
- Observed Q0 toggling twice per ramp and Q1 toggling once on the oscilloscope (Keysight MSO-X 3014T), as expected for a 2-bit code.
- Confirmed the two LEDs cycled through all four codes: 00, 01, 10, 11.
- Measured output-high levels of approximately 2.96 V (Q0) and 3.13 V (Q1). Supplies were 5 V for the reference divider and ±6 V for the comparators (Keysight E36312A).

### Bench photos

![Oscilloscope capture: Q0 toggling twice and Q1 once against the 0-4 V ramp](docs/scope-q0-q1-ramp.jpg)

*Oscilloscope (Keysight MSO-X 3014T): Q0 toggles twice per ramp, Q1 once, as the 0–4 V input sweeps. Max readings: Q0 ~2.96 V, Q1 ~3.13 V, ramp peak 3.88 V.*

![Breadboard build with both output LEDs lit](docs/breadboard-leds.jpg)

*Breadboard build: resistor ladder and LM741 comparators, diode encoder, and the two output LEDs lit.*

![Waveform generator set to a 4.000 Vpp ramp with 2.000 V offset](docs/waveform-generator-ramp.jpg)

*Input ramp (Keysight 33500B): 4.000 Vpp + 2.000 V offset, sweeping 0–4 V.*

![Power supply showing the 5 V reference and +/-6 V comparator rails](docs/power-supply-rails.jpg)

*Supplies (Keysight E36312A): 5 V for the reference divider, ±6 V for the comparators.*

## LTspice simulations

![Comparator bank schematic with 1.25, 2.50, and 3.75 V ladder taps](docs/comparator-bank.png)

*Resistor ladder and three-comparator bank. Ladder current 125 µA.*

![Thermometer outputs D1, D2, and D3 switching at 1.25, 2.50, and 3.75 V in a DC sweep](docs/thermometer-outputs.png)

*DC sweep of Vin: D1, D2, and D3 switch at 1.25 V, 2.50 V, and 3.75 V.*

![Diode encoder schematic with NPN NOT stage](docs/encoder.png)

*Diode encoder, as built (R8 = 1.5 kΩ, changed from 10 kΩ in the original simulation): NPN NOT stage (2N4401 on the board), AND, and OR stages producing Q0 and Q1.*

![Encoder outputs Q0 and Q1 across a 0-5 V DC sweep, original 10 kΩ R8](docs/encoder-outputs.png)

*Before — original simulation, R8 = 10 kΩ: Q0's middle code (1.25–2.50 V) sits at ~2.2 V, well below Q1's ~4.4 V. On the bench this level was too low to light the LED.*

![Encoder outputs Q0 and Q1 across a 0-5 V DC sweep, as-built 1.5 kΩ R8](docs/encoder-outputs-1p5k.png)

*After — as-built simulation, R8 = 1.5 kΩ: Q0's middle code rises to ~3.9 V, in line with the D3 path and Q1 at ~4.4 V. Same fix that made the board work.*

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

## Bill of materials

| Component | Quantity | Purpose |
| --- | --- | --- |
| LM741 op-amp | 3 | Comparators |
| 1N4148 diode | 6 | AND / OR encoder logic |
| 2N4401 NPN transistor | 1 | NOT stage |
| LED | 2 | Q1 / Q0 display |
| 10 kΩ resistor | 8 | Reference ladder (4), NOT base/collector, Q0/Q1 pull-downs |
| 1.5 kΩ resistor | 1 | Encoder AND stage (R8, as built) |
| Breadboard, jumper wires, DC supplies | — | Construction, 5 V reference and ±6 V comparator rails |

## Limitations

- The LM741 is an op-amp used open-loop as a comparator, not a dedicated comparator; its output levels are not clean low-voltage logic levels, which is why the encoder levels needed the R8 adjustment described above.
- Two-bit resolution: the input is divided into four ranges with a 1.25 V step, so small input changes within a range do not change the output.
- Resistor tolerance, reference variation, and comparator offset can shift the actual switching thresholds from the nominal 1.25 / 2.50 / 3.75 V values; bench thresholds were not precisely measured.

## Links

- [GitHub profile](https://github.com/chvnedu)
- [LinkedIn](https://www.linkedin.com/in/chinedusemmanuel)
