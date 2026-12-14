# Audio-Activated Automatic Cooling System

Discrete analog electronics project exploring sound-triggered DC fan control with LTspice and Falstad CircuitJS. Developed as a two-person computer engineering course project at Abu Dhabi University (2026).

**Status:** Phase 1 simulation prototype. Amplification, envelope detection and an artificial-trigger latch diagnostic were demonstrated separately. End-to-end acoustic activation and physical hardware remain unverified.

## System design

```mermaid
flowchart LR
    A[Microphone model] --> B[Two-stage BJT amplifier]
    B --> C[Schottky envelope detector]
    C --> D[Experimental threshold detector]
    D --> E[BJT latch]
    E --> F[MOSFET fan driver]
    G[Manual reset] --> E
```

The intended system detects a sufficiently loud sound and keeps a 12 V fan on until reset. The design targets discrete transistor operation without an op-amp or microcontroller.

![Microphone bias and first amplifier schematic](images/microphone-amplifier.png)

## Simulation results

| Test | Reported result | Status |
| --- | --- | --- |
| First common-emitter stage | Approximately 20× voltage gain magnitude (visual estimate) | Standalone simulation |
| Zener reference | Approximately 5.13 V | Standalone simulation |
| Envelope detector | 0.16–0.18 V with 5 mV, 1 kHz input | Separate test |
| Latch and fan driver | ON at 0.5 s, held ON, reset OFF at 1.8 s | Artificial 5 V trigger only |
| Integrated threshold sweep | Five resistor values tested; idle envelope approximately 0.68–0.72 V | False triggering unresolved |

### Audio envelope response

![Envelope response during sound ON/OFF test](images/envelope-waveform.png)

### Latch diagnostic

![Latch and modeled fan response to a test pulse](images/latch-diagnostic.png)

This diagnostic uses an artificial trigger, not a successful discrete sound-to-latch interface.

## Run the simulations

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) (original tests used version 26.1.1).
2. Clone or download this repository and open the relevant `.asc` file in LTspice.
3. Click Run and probe the named nodes. For `.meas` results, open the SPICE Error Log.
4. Start with the microphone amplifier (`MIC`, `COLLECTOR`), then the envelope test (`ENVELOPE`, `DET_OUT`), then the latch pulse diagnostic (`LATCH_OUT` and fan drain).

The `experimental/` folder contains integration attempts and a behavioral-source diagnostic; these are not validated hardware designs. See [simulation guide](docs/simulation-guide.md) and [engineering notes](docs/design-notes.md).

## Repository layout

- `simulations/` — original LTspice schematics with descriptive filenames.
- `simulations/experimental/` — integration attempts and threshold experiments.
- `images/` — original schematic and waveform screenshots, including a Falstad concept.
- `docs/` — design calculations, test interpretation and references.

## Team contributions

Collaborative academic project by Syeda Aafiya and Meharuna Sultana. Work was divided into microphone modeling, BJT amplification, Zener reference, envelope and threshold experiments in LTspice, and latch/reset/MOSFET fan-driver design in Falstad. The team attempted integration in LTspice. The supplied report uses Member A/B labels without explicitly mapping names to roles, so individual ownership of specific stages is not asserted here.

## Limitations and next steps

- Prevent detector back-feeding and develop a reliable adjustable threshold.
- Verify complete sound-on, sound-off, hold and manual reset sequence.
- Validate real microphone and fan ratings, MOSFET gate drive, flyback protection and hardware performance.
- The Falstad editable export was not supplied; its screenshot is included for reference.

Results are from the original project report and screenshots; simulations have not been independently rerun for this repository. No open-source license has been assigned pending agreement between contributors.
