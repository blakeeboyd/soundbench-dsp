# RNBO Patch Reference

RNBO patches are the export-ready versions of the gen~ algorithms. They can be compiled to VST3, AU, Max for Live devices, Web Audio, or Raspberry Pi targets using RNBO's export sidebar in Max.

---

## eq-five-band-mastering.rnbopat

**Stereo 5-band mastering EQ for RNBO.** The same cascaded biquad algorithm as the gen~ version, wrapped in RNBO's `codebox~` with `inport`/`param` objects for each parameter. All parameters are exposed as RNBO params, which map directly to VST/AU plugin parameters on export.

**I/O:** 2 audio in (L/R), 2 audio out (L/R)

**Exported Parameters:**

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `hpf_freq` | 30 Hz | 20–500 Hz | High-pass cutoff |
| `hpf_Q` | 0.707 | 0.1–5.0 | High-pass resonance |
| `hpf_on` | 0 | 0–1 | High-pass enable |
| `ls_freq` | 80 Hz | 20–1000 Hz | Low shelf frequency |
| `ls_gain` | 0 dB | -15 to +15 dB | Low shelf gain |
| `ls_Q` | 0.707 | 0.1–5.0 | Low shelf slope |
| `pk1_freq` | 1000 Hz | 20–20000 Hz | Bell 1 frequency |
| `pk1_gain` | 0 dB | -15 to +15 dB | Bell 1 gain |
| `pk1_Q` | 1.0 | 0.1–10.0 | Bell 1 bandwidth |
| `pk2_freq` | 4000 Hz | 20–20000 Hz | Bell 2 frequency |
| `pk2_gain` | 0 dB | -15 to +15 dB | Bell 2 gain |
| `pk2_Q` | 1.0 | 0.1–10.0 | Bell 2 bandwidth |
| `hs_freq` | 8000 Hz | 1000–20000 Hz | High shelf frequency |
| `hs_gain` | 0 dB | -15 to +15 dB | High shelf gain |
| `hs_Q` | 0.707 | 0.1–5.0 | High shelf slope |

### Exporting as a Plugin

1. Open the `.rnbopat` in Max (inside an `rnbo~` object)
2. Open the RNBO sidebar (Export)
3. Select your target:
   - **VST3** — works in any DAW on macOS/Windows
   - **AU** — macOS only (Logic, GarageBand, etc.)
   - **Web Audio** — JavaScript module for browser use
4. Set your output path and build

### Future RNBO Patches

The remaining gen~ patches (compressor, limiter, saturation, stereo width, meters) can be converted to RNBO by:

1. Wrapping the codebox code in an RNBO `codebox~`
2. Adding `inport` objects for each `Param`
3. Adding `param` objects with min/max/default matching the gen~ version
4. Connecting the signal flow (in~/out~, codebox~, param)

The gen~ codebox syntax is nearly identical to RNBO codebox~ syntax. The main differences are:
- RNBO uses `inport`/`outport` instead of `in`/`out` for message I/O
- RNBO `param` objects have additional attributes (`displayname`, `order`, `exponent`, `enum`)
- `Data` buffers in gen~ become `buffer` references in RNBO
- `peek`/`poke` syntax is the same
