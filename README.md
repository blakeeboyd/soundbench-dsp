# Max/MSP DSP Algorithms

A library of production-ready DSP algorithms for Max/MSP, implemented as gen~ and RNBO patches. These are the building blocks of a mastering chain: EQ, compression, limiting, saturation, metering, stereo processing, and fade curves.

Every patch is a standalone, functional module. Drop it into a `gen~` object and it works. The gen~ patches are designed to be composed into a complete mastering signal chain, and the RNBO versions can be exported as VST/AU plugins or embedded in web applications.

## Signal Chain

The patches are designed to be wired in this order for mastering:

```
Input ─► EQ ─► Compressor ─► Saturation ─► Stereo Width ─► Limiter ─► Output
                                                              │
                                                         K-Weighting
                                                              │
                                                         LUFS Meter
```

## Patches

### Equalization

| Patch | I/O | Description |
|-------|-----|-------------|
| `eq-five-band-mastering.gendsp` | 1 in / 1 out | 5-band mastering EQ (mono). HPF, low shelf, two parametric bells, high shelf. Cascaded biquad filters using Robert Bristow-Johnson's Audio EQ Cookbook. All bands processed in series via Direct Form II Transposed. |
| `eq-five-band-mastering-stereo.gendsp` | 2 in / 2 out | Stereo version of the 5-band mastering EQ. Dual-mono processing (same coefficients, independent state per channel). |
| `eq-five-band-mastering.rnbopat` | 2 in / 2 out | RNBO version of the stereo mastering EQ. Exportable to VST/AU/Web. |

### Filters

Individual biquad filter stages. Use these as building blocks or for surgical processing.

| Patch | I/O | Description |
|-------|-----|-------------|
| `filter-pass-high.gendsp` | 1 in / 1 out | 2nd-order high-pass filter (12 dB/oct). Butterworth default (Q=0.707). |
| `filter-pass-low.gendsp` | 1 in / 1 out | 2nd-order low-pass filter (12 dB/oct). Butterworth default. |
| `filter-peaking.gendsp` | 1 in / 1 out | Parametric bell filter. Frequency, gain (dB), and Q. |
| `filter-shelf-low.gendsp` | 1 in / 1 out | Low shelf filter. Boost/cut below a frequency. |
| `filter-shelf-high.gendsp` | 1 in / 1 out | High shelf filter. Boost/cut above a frequency. |

### Dynamics

| Patch | I/O | Description |
|-------|-----|-------------|
| `compressor-full.gendsp` | 2 in / 3 out | Stereo compressor with linked detection. Soft knee, threshold, ratio, attack, release, makeup gain, dry/wet mix. Out 3 = gain reduction (dB). |
| `compressor-envelope-detector.gendsp` | 1 in / 1 out | Standalone envelope follower. Branching peak/RMS detector with separate attack and release. |
| `limiter-full.gendsp` | 2 in / 3 out | Look-ahead peak limiter. 5ms look-ahead with delay buffers, instant attack, smooth release. Ceiling control and input drive for loudness maximization. Out 3 = gain reduction (dB). |

### Saturation

| Patch | I/O | Description |
|-------|-----|-------------|
| `distort-tanh-saturator.gendsp` | 1 in / 1 out | Classic tanh saturation. Symmetric, smooth, odd harmonics. Drive and dry/wet mix. |
| `distort-cubic-soft-clipper.gendsp` | 1 in / 1 out | Julius O. Smith cubic soft clipper. Only 3rd harmonic distortion. Clean, transparent peak control. |
| `distort-piecewise-tanh-soft-clipper.gendsp` | 1 in / 1 out | Linear below threshold, tanh above. Transparent mastering clipper that only saturates peaks. Recommended for mastering use. |

### Stereo

| Patch | I/O | Description |
|-------|-----|-------------|
| `stereo-width-mid-side.gendsp` | 2 in / 2 out | Mid/side stereo width control. 0 = mono, 1 = original, 2 = extra wide. |
| `stereo-correllation-meter.gendsp` | 2 in / 1 out | Stereo correlation meter (-1 to +1). Smoothed measurement. Values below ~0.2 indicate phase problems. |

### Metering

| Patch | I/O | Description |
|-------|-----|-------------|
| `meter-LUFS-momentary-loudness.gendsp` | 2 in / 1 out | ITU-R BS.1770 momentary loudness (400ms window). Feed K-weighted signal in. Output in LUFS. |
| `meter-k_weighting-48kHz.gendsp` | 1 in / 1 out | K-weighting filter for LUFS measurement at 48 kHz. Two cascaded biquad stages per BS.1770. |
| `meter-k_weighting-44.1kHz.gendsp` | 1 in / 1 out | K-weighting filter for LUFS measurement at 44.1 kHz. Recalculated coefficients. |
| `meter-peak.gendsp` | 1 in / 1 out | Peak meter with EBU PPM ballistics (1.7s release). Output in dBFS. |
| `meter-RMS.gendsp` | 1 in / 1 out | RMS meter with configurable window (default 300ms). Output in dBFS. |
| `meter-crest-factor.gendsp` | 1 in / 1 out | Crest factor (peak minus RMS in dB). Higher = more dynamic. |
| `meter-true-peak-estimator.gendsp` | 1 in / 1 out | True peak estimation using 4-point Lagrange interpolation. Detects inter-sample peaks for dBTP compliance. |

### Fade Curves

Gain envelope shapes for crossfades, grain windows, and fade-in/out. Input: normalized position (0.0 to 1.0). Output: gain value.

| Patch | Formula | Character |
|-------|---------|-----------|
| `fade-cosine.gendsp` | `(1 - cos(t * pi)) / 2` | Smooth, commonly used for granular synthesis grain envelopes. |
| `fade-sCurve.gendsp` | `3t^2 - 2t^3` | Hermite S-curve. Smooth start and end, flat at extremes. |
| `fade-raisedCosine.gendsp` | `0.5 * (1 - cos(2*pi*t))` | Hann window shape. Zero at both ends, smooth everywhere. |
| `fade-equalPower.gendsp` | `sin(t * pi/2)` | Equal-power crossfade. Constant energy when crossfading two signals. |
| `fade-squareRoot.gendsp` | `sqrt(t)` | Fast rise, gentle approach to 1.0. |
| `fade-logarithmic.gendsp` | `log(1 + 9t) / log(10)` | Fast initial rise, slow approach. Perceptually linear. |
| `fade-exponential.gendsp` | `(e^(k*t) - 1) / (e^k - 1)` | Slow start, fast finish. Adjustable curvature via `k`. |
| `fade-asymptotic.gendsp` | `1 - e^(-t/tau)` | RC circuit charging curve. Natural "knob turn" feel. Adjustable `tau`. |
| `fade-taperedCosine.gendsp` | Tukey window | Flat in the middle, cosine taper at edges. Adjustable taper ratio. |
| `fade-quantize.gendsp` | `floor(t * steps) / steps` | Staircase fade. Discrete steps. |

## Usage

### In Max/MSP (gen~)

1. Create a `gen~` object in your Max patcher
2. Double-click to open the gen~ editor
3. Drag a `.gendsp` file onto the editor, or use `File > Open` to load it
4. Connect audio inputs and outputs as indicated in the patch comments
5. Expose parameters to the parent patcher using `[param]` objects or `[attrui]`

Example mastering chain in Max:

```
[adc~] or [sfplay~]
  |
[gen~ eq-five-band-mastering-stereo]
  |
[gen~ compressor-full]
  |
[gen~ distort-piecewise-tanh-soft-clipper]  (on each channel)
  |
[gen~ stereo-width-mid-side]
  |
[gen~ limiter-full]
  |     \
  |    [gen~ meter-k_weighting-48kHz] → [gen~ meter-LUFS-momentary-loudness]
  |
[dac~]
```

### In RNBO (for VST/AU export)

1. Create an `rnbo~` object in Max
2. Load the `.rnbopat` file
3. Use RNBO's export sidebar to build a VST3, AU, or Web Audio target

### Sample Rate

All filter coefficients are computed using the `samplerate` constant. The patches work at any sample rate without modification, except the K-weighting filters which have hardcoded coefficients for specific rates (44.1 kHz and 48 kHz versions provided).

## Algorithm References

- **Robert Bristow-Johnson, Audio EQ Cookbook** — Biquad filter coefficient formulas for all EQ and filter types.
- **ITU-R BS.1770-5** — K-weighting filter and LUFS loudness measurement standard.
- **EBU R 128** — Momentary, short-term, and integrated loudness metering specification.
- **Giannoulis, Massberg, Reiss, "Digital Dynamic Range Compressor Design" (JAES 2012)** — Compressor envelope detection and gain computation.
- **Julius O. Smith III, "Physical Audio Signal Processing" (CCRMA)** — Cubic soft clipper and filter implementation.

## Requirements

- Max/MSP 9.1+ (gen~ patches)
- RNBO license for VST/AU export (rnbo patches)

## License

MIT
