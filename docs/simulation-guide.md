# Simulation guide

| File | Purpose |
| --- | --- |
| `microphone-bias-amplifier.asc` | 20 ms transient; probe MIC and COLLECTOR; compare peak-to-peak measurements. |
| `envelope-detector-test.asc` | 2 s transient; inspect ENVELOPE and DET_OUT before, during and after sound (0.5–1.5 s). |
| `latch-pulse-diagnostic.asc` | 2 s transient with artificial trigger and reset; inspect LATCH_OUT and fan drain. |
| `experimental/threshold-sweep.asc` | Five threshold-resistor values; inspect idle, sound, hold and reset measurements. Known false trigger. |
| `experimental/combined-circuit.asc` | Earlier experimental integration attempt, not validated. |
| `experimental/behavioral-trigger-diagnostic.asc` | Uses an ideal behavioral source to generate a trigger when ENVELOPE exceeds 0.10 V; simulation only, not discrete hardware. |

All six schematics are copied unchanged from the supplied archive, apart from filenames. Standard LTspice symbols and device models may depend on the installed version. No raw simulation output or editable Falstad export was supplied.

## Additional evidence

![Amplifier waveform](../images/amplifier-waveform.png)

![Falstad latch and fan driver concept](../images/falstad-latch-concept.jpeg)
