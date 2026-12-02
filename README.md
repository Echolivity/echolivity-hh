<div align="center">

<img src="docs/images/hh_banner.png" alt="Echolivity H&H Echo Unit — fixed record head and sliding replay head" width="100%">

# H&H Echo Unit

### One fixed record head. One moving replay head. A delay you play.

A stage-by-stage Max for Live model of the **HH Electronic Echo Unit**, reconstructed from MAJ Electronic Service Manual M107 and circuit diagram C/AC20000, issue 7 (26-5-77).

[**Explore the signal path**](#signal-path) · [**See the controls**](#the-instrument) · [**Install**](#installation) · [**Test status**](#validation)

<br>

![Ableton Live 12](https://img.shields.io/badge/ABLETON-LIVE%2012-79e8bd?style=flat-square&labelColor=0b1412)
![Max for Live](https://img.shields.io/badge/MAX%20FOR%20LIVE-gen~-79e8bd?style=flat-square&labelColor=0b1412)
![Model source](https://img.shields.io/badge/MODEL-M107%20SERVICE%20MANUAL-c9f7e2?style=flat-square&labelColor=0b1412)
![Development build](https://img.shields.io/badge/BUILD-v0.2.3--dev-c9f7e2?style=flat-square&labelColor=0b1412)

</div>

> [!IMPORTANT]
> **Development build: v0.2.3-dev.** The last tagged release is **v0.2.1**. Offline checks pass, but this development build has not yet been compiled in Max 9, loaded in Live 12, or validated by listening. Panel images are approximate renders, not application screenshots. See [validation](#validation) and [release status](RELEASE_STATUS.md).

---

## The mechanism is the instrument

The original H&H layout puts a **single replay head on a sliding bar above a fixed record head**. Move the replay head and you change the tape distance — and therefore the delay time. The gesture is the opposite of an Echoplex-style moving record head.

This model follows the hardware signal stages rather than treating the unit as a generic delay:

- Input amplifiers and record limiter
- Record amplifier with pre-emphasis
- 12 in/s tape path
- Sliding replay head and replay preamp
- Baxandall echo tone stage and output mixer

Then it adds practical performance controls for a modern Live set: tempo sync, tap, HOLD, DRIVE, STOP, loop filtering, modulation, and output protection.

<div align="center">

<img src="docs/images/hh_signal_path.png" alt="H&H signal path from input and record stages through tape and sliding replay head to repeat and tone stages" width="100%">

<sub>Signal path simplified from schematic C/AC20000. Component detail, bias and power are omitted.</sub>

</div>

## The instrument

<div align="center">

<img src="docs/images/hh_panel_el.png" alt="Approximate render of the Echolivity H&H control panel in EL theme" width="100%">

<sub>Approximate panel render, not a Live screenshot. The device is 1,216 px wide in Live; EMBER is the default theme.</sub>

</div>

| Section | What it does |
|---|---|
| **Head / delay** | SYNC, TAP or MANUAL; sliding replay-head position; divisions, triplets, dotted values, multiplier, offset and response |
| **Performance** | HOLD, DRIVE and STOP momentary pads, with latch options and CC footswitch support |
| **Tape** | Repeat, saturation, bass and treble, record LIMIT, wow, flutter, noise and splice |
| **Loop & tone** | Repeat HP / LP / resonance inside the feedback loop; echo HP / LP; dry treble |
| **Output** | Dry, Echo and Output levels, meters, plus PROTECT ceiling, gain reduction and overload indication |
| **Engine** | HEAD / SPEED, MONO / DUAL, SHORT / LONG loops, DRV FB, slider taper, dry mono and mechanical response settings |

Two panel themes are included: **EMBER** (warm amber, default) and **EL** (electroluminescent-inspired).

## Hardware reference

Values below distinguish documented hardware behaviour from Echolivity design choices.

| Detail | Model |
|---|---|
| Transport | One sliding replay head; fixed record head |
| Tape speed | 30.5 cm/s (12 in/s), synchronous motor |
| Tape loops | SHORT: 650 mm (2.13 s) · LONG: 3.0 m (9.84 s) |
| Inputs | Two channels into one mix; up to +6 dB at volume “10” |
| Dry treble | ±16 dB at 10 kHz |
| Echo bass / treble | ±10 dB at 100 Hz / ±14 dB at 10 kHz |
| Echo response | −3 dB at 70 Hz and 11 kHz |
| Record limiter | 80 mV input threshold; 3 dB output change per 30 dB input change |
| Delay range | Default 60–600 ms; configurable from 2 ms to 4 s (development choice) |

The original manual does not specify the slider's travel, so the delay range is an explicitly labelled design choice. The **SPEED** mechanism is an additional mode; **HEAD** is the documented sliding-head arrangement.

**Full technical reference:** [54 parameters](docs/PARAMETERS.md) · [Modelling notes and source tags](docs/HH_MODELING_NOTES.md) · [Known limitations](KNOWN_LIMITATIONS.md).

## Installation

1. Add `devices/Echolivity_HH_v0.2.3-dev.amxd` to an audio track in **Ableton Live 12**.
2. For the last tagged release, check out `v0.2.1` and use `devices/Echolivity_HH.amxd`.
3. If Live refuses the development device:
   - Create an empty **Max Audio Effect** and click **Edit**.
   - Delete its `plugin~` and `plugout~` objects.
   - Open `devices/Echolivity_HH_v0.2.3-dev.maxpat` in Max, select all and copy.
   - Paste into the empty device and save it as an `.amxd`.

## Validation

**Offline development-build results (v0.2.3-dev):**

| Suite | Result |
|---|:---:|
| Reference suite | 38/38 |
| GenExpr source | 14/14 |
| Modulation | 4/4 |
| Hardware slider | 6/6 |
| Dry mono | 4/4 |
| UI theme | 4/4 |
| Master-stage prototypes | 33/33 |

The v0.2.3 rename of gen~-reserved names is bit-identical to v0.2.2.

| Validation stage | Status |
|---|---|
| Offline reference and source checks | **Passed** |
| Max 9 compilation / golden harness | **Not yet run** |
| Ableton Live 12 integration | **Not yet run** |
| Listening / ear validation | **Not yet run** |

**Max 9 golden procedure (about 20 minutes):**

1. Set Max audio to 48 kHz and open [the v0.2.3-dev golden harness](tests/golden/HH_golden_harness_v0.2.3-dev.maxpat).
2. Check the Max Console, then run GOLD1, GOLD2 and GOLD3.
3. Compare each output with its reference using [the comparison script](tests/golden/compare.py).

If the console names `s`, `f` or `r`, use the [fallback harness and GenExpr](tests/golden/fallback/). The full procedure is in [the Max / Live test plan](docs/TEST_PLAN_Max_Live.md).

## Known limitations

- Output protection is sample-peak only; square waves and clicks can reach +3.6 dBTP between samples. Leave headroom — this is not a true-peak limiter.
- A MIDI note mapped to a momentary pad can latch because Live does not send note-off to toggles. Use a CC footswitch (127 / 0).
- Fast slider throws with feedback can create an HF “siren” as re-pitched content compounds over repeats.
- Saturation, wow / flutter rates, splice, and stop / start times are approximations.

See the full [known limitations](KNOWN_LIMITATIONS.md), [release status](RELEASE_STATUS.md), and [changelog](CHANGELOG.md).

## Project notes

The panel design is Echolivity's own. The EL theme takes its cue from electroluminescent-lit panels of 1970s HH units; no HH logo, legends or panel graphics are copied. *HH is a trademark of its respective owner. This project is not affiliated with or endorsed by that owner.*

<details>
<summary><strong>Developer reference · architecture, tests and build</strong></summary>

| Path | Contents |
|---|---|
| `devices/` | Max for Live device and editable Max patch |
| `dsp/hh_core.genexpr` | Single gen~ codebox; DSP source of truth |
| `reference/` | Python / Numba DSP mirror and master-stage prototypes |
| `build/` | Device, parameter-table, harness, preview and report generators |
| `docs/` | Architecture, signal flow, modelling notes, reports and images |
| `tests/` | Reference suite, GenExpr tests, Max golden harness and investigations |

```sh
pip install numpy scipy numba matplotlib
python3 build/build_device.py && python3 build/make_param_table.py
python3 tests/run_tests.py && python3 tests/genexpr_sim/run_gx_tests.py
python3 tests/golden/make_golden.py
```

When changing DSP, update `dsp/hh_core.genexpr` and `reference/tape_engine.py` together. The GenExpr test runner checks that they remain aligned.

</details>

<div align="center">

**ECHOLIVITY · CLASSIC ECHO COLLECTION**

[EP-3 Tape Echo](https://github.com/Echolivity/echolivity-ep3) · [Dub Siren](https://github.com/Echolivity/echolivity-dub-siren) · [Fisher Spring](https://github.com/Echolivity/fisher-spring)

</div>
