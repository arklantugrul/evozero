# EvoZero

EvoZero is an open-source neuroprosthetic control platform (the first project under Nerevo). The goal is a modular system where different neural interfaces can be plugged in, tested, and scored independently on the same control pipeline.

I chose EEG as the first signal source because it is non-invasive and accessible to build and test outside a lab.

## Current Hardware Prototype

After debugging issues in two earlier board revisions, the current working prototype is built around:
- **Custom 4-layer EEG PCB** (100 × 80 mm) using a TI ADS1299 analog front-end and a Raspberry Pi Pico (RP2040) over SPI.
- **Adapted EEG headset** (OpenBCI Ultracortex Mark IV frame) with custom 3D-printed gel-channel electrode holders for cup electrodes.
- **Custom recording and test software** (MicroPython firmware + Python acquisition and analysis tools), run strictly on battery power whenever connected to a person.

*(Hardware photo will be added here once photographed on the bench.)*

## Verified Bench Tests (No Subject Connected)

Before recording from a person, the board and acquisition pipeline were tested on the bench (250 SPS, gain 24):

| Check | Result | Reference / Note |
| :--- | :--- | :--- |
| Chip ID & SPI register read/write | Pass (`0x3E`) | Verified against TI ADS1299 datasheet (SBAS499C) |
| DRDY timing (1,000 samples) | `250.54 Hz`, `0` dropped | Target 250 SPS |
| Power rails (internal MVDD) | AVDD `4.917 V`, DVDD `3.291 V` | Measured via ADS1299 internal supply channel |
| Internal test signal (8 channels) | `0.977 Hz`, `~3718 µVpp` | Expected `3750 µVpp` |
| Shorted-input noise floor (0.5–70 Hz) | `0.127 µVrms` (`0.96 µVpp`) | Worst channel; datasheet typical `0.14 µVrms` |
| Long continuous stream (600 s) | `150,000 / 150,000` samples | `0` dropped, `0` corrupted |

## First Human Pilot Recording (Occipital Alpha)

In an eyes-open / eyes-closed A–B–A–B pilot (four 60-second blocks at 250 SPS, gain 24, occipital channel, BIAS off, battery-powered laptop), the setup captured a clear alpha rhythm increase with eyes closed:

![EvoZero Occipital Alpha Pilot](assets/alpha-pilot.png)

- **Combined alpha power ratio (8–12 Hz):** `3.29x` (Cycle 1: `3.89x`, Cycle 2: `2.82x`)
- **Spectral peak (eyes closed):** `10.25–10.75 Hz` on the connected scalp channel (absent on unused control channels)
- **Beta control ratio (13–30 Hz):** `1.33x` (below the `1.5x` specificity threshold, ruling out broad movement/muscle artifact)
- **Saturation:** `0%` across all four blocks

### Known Limitations of This Prototype
- Single subject, single session; not yet replicated across sessions or users.
- 50 Hz mains pickup sat near the upper contact limit (`96–99 µV`) because BIAS/DRL feedback was disabled on this board revision and the pilot used ultrasound gel instead of proper conductive EEG gel.
- One input trace (Channel 2) had an open connection on this revision, so recordings used Channel 1.

## Repository Status

Hardware design files, firmware, and software are currently being cleaned up and redesigned for the next low-noise wireless revision. Code and CAD files will be published here as subsystems stabilize.
