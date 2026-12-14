# Engineering design notes

## Design parameters

| Section | Design basis |
| --- | --- |
| Supply | 12 V DC |
| Microphone approximation | 0.5 mA DC sink, 2 µA AC modulation in first-stage test; 2.2 kΩ bias resistor |
| Amplifier | Two 2N3904 common-emitter stages; 68 kΩ / 12 kΩ base divider; 4.7 kΩ collector resistor |
| Envelope | 1N5817 Schottky diode, 1 µF capacitor, 470 kΩ discharge resistor |
| Reference | Modeled 5.1 V Zener, 680 Ω series resistor |
| Fan control | Cross-coupled BJT latch, reset transistor, simplified IRF540N MOSFET model, 40 Ω resistive fan approximation |

## Calculations

- Microphone bias: 5.13 − (0.0005 × 2200) ≈ 4.03 V.
- First-stage gain magnitude: 0.14 V / 0.007 V ≈ 20 (visual estimate).
- First-stage VCE: 6.811 − 1.108 ≈ 5.70 V.
- Reference current: (12 − 5.13)/680 ≈ 10.1 mA (assuming light reference loading).
- Envelope time constant: 470 kΩ × 1 µF = 0.47 s.
- Ideal resistive fan-load current: 12/40 = 0.30 A; power = 3.6 W. These are not real fan measurements.

## Integration findings

The isolated PNP detector changed from approximately 0.29 V idle to 0.02–0.04 V during sound in one test, but the output was not qualified to drive the latch. The integrated sweep used 680 kΩ, 820 kΩ, 1 MΩ, 1.2 MΩ and 1.5 MΩ. None resolved false triggering: the idle envelope remained elevated and the latch output was approximately 6.05 V before sound. The original report identifies DC back-feeding as the main integration problem.

![Experimental integrated circuit](../images/combined-schematic.png)

![False-trigger waveform](../images/integration-false-trigger.png)

## References

- Texas Instruments, [Electret Microphone Pre-Amplifier Reference Design](https://www.ti.com/lit/ug/tidu765/tidu765.pdf).
- Pearson, [BJT Amplifiers](https://www.pearsonhighered.com/assets/samplechapter/0/1/3/4/0134420101.pdf).
- STMicroelectronics, [1N5817 Schottky rectifier](https://www.st.com/en/diodes-and-rectifiers/1n5817.html).
- Texas Instruments, [Understanding Schmitt Triggers](https://www.ti.com/lit/an/scea046/scea046.pdf).
- Texas Instruments, [Inverting Comparator With Hysteresis Circuit](https://www.ti.com/document-viewer/lit/html/SNOA997A).

Source: team Phase 1 report, November 2026. Calculations and observations are simulation-based, not hardware validation.
