# gen~ Patch Reference

Detailed documentation for every gen~ patch in the library. Each section covers what the patch does, its inputs/outputs, parameters, and the DSP algorithm behind it.

All patches use **Direct Form II Transposed** for biquad filters and the `fixdenorm()` function to prevent CPU spikes from denormal numbers. Filter coefficients are computed per-sample using the `samplerate` constant, so patches work at any sample rate.

---

## Equalization

### eq-five-band-mastering.gendsp

**Mono 5-band mastering EQ.** Five cascaded biquad filter stages processed in series. All coefficients derived from Robert Bristow-Johnson's Audio EQ Cookbook.

**I/O:** 1 audio in, 1 audio out

**Bands and Parameters:**

| Band | Type | Parameter | Default | Range |
|------|------|-----------|---------|-------|
| 1 | High-Pass | `hpf_freq` | 30 Hz | 20–500 Hz |
| | | `hpf_Q` | 0.707 | 0.1–5.0 |
| | | `hpf_on` | 0 (off) | 0–1 |
| 2 | Low Shelf | `ls_freq` | 80 Hz | 20–1000 Hz |
| | | `ls_gain` | 0 dB | -15 to +15 dB |
| | | `ls_Q` | 0.707 | 0.1–5.0 |
| 3 | Peaking EQ | `pk1_freq` | 1000 Hz | 20–20000 Hz |
| | | `pk1_gain` | 0 dB | -15 to +15 dB |
| | | `pk1_Q` | 1.0 | 0.1–10.0 |
| 4 | Peaking EQ | `pk2_freq` | 4000 Hz | 20–20000 Hz |
| | | `pk2_gain` | 0 dB | -15 to +15 dB |
| | | `pk2_Q` | 1.0 | 0.1–10.0 |
| 5 | High Shelf | `hs_freq` | 8000 Hz | 1000–20000 Hz |
| | | `hs_gain` | 0 dB | -15 to +15 dB |
| | | `hs_Q` | 0.707 | 0.1–5.0 |

**Notes:**
- Band 1 (HPF) is bypassed by default. Set `hpf_on` >= 0.5 to enable. Useful for removing DC offset and subsonic rumble.
- Q of 0.707 = Butterworth (maximally flat passband). This is the standard default for shelving filters.
- A boost of N dB followed by a cut of N dB at the same frequency and Q produces perfectly flat response.

### eq-five-band-mastering-stereo.gendsp

**Stereo 5-band mastering EQ.** Identical algorithm to the mono version but processes left and right channels independently with the same coefficients (dual-mono). This is standard practice for mastering EQ — it preserves the stereo image.

**I/O:** 2 audio in (L/R), 2 audio out (L/R)

**Parameters:** Same as the mono version. Both channels share parameter values but maintain independent filter state.

---

## Individual Filters

Each filter is a single biquad stage. Use these as building blocks for custom EQ configurations or for surgical processing tasks.

### filter-pass-high.gendsp

**2nd-order high-pass filter (12 dB/octave).** Removes content below the cutoff frequency. Default Q of 0.707 gives a Butterworth response (maximally flat passband, no resonance at cutoff).

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `freq` | 80 Hz | 20–2000 Hz | Cutoff frequency |
| `Q` | 0.707 | 0.1–10.0 | Resonance. Higher Q = sharper cutoff with resonant peak |

### filter-pass-low.gendsp

**2nd-order low-pass filter (12 dB/octave).** Removes content above the cutoff frequency.

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `freq` | 8000 Hz | 20–20000 Hz | Cutoff frequency |
| `Q` | 0.707 | 0.1–10.0 | Resonance |

### filter-peaking.gendsp

**Parametric bell (peaking EQ) filter.** Boosts or cuts a frequency region defined by center frequency, gain, and Q.

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `freq` | 1000 Hz | 20–20000 Hz | Center frequency |
| `gain_db` | 0 dB | -15 to +15 dB | Boost/cut amount |
| `Q` | 1.0 | 0.1–10.0 | Bandwidth (higher Q = narrower band) |

### filter-shelf-low.gendsp

**Low shelf filter.** Boosts or cuts everything below a frequency. Common use: adding warmth (boost) or reducing mud (cut).

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `freq` | 80 Hz | 20–1000 Hz | Shelf frequency |
| `gain_db` | 0 dB | -15 to +15 dB | Boost/cut amount |
| `Q` | 0.707 | 0.1–10.0 | Shelf slope steepness |

### filter-shelf-high.gendsp

**High shelf filter.** Boosts or cuts everything above a frequency. Common use: adding "air" (boost) or taming brightness (cut).

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `freq` | 8000 Hz | 1000–20000 Hz | Shelf frequency |
| `gain_db` | 0 dB | -15 to +15 dB | Boost/cut amount |
| `Q` | 0.707 | 0.1–10.0 | Shelf slope steepness |

---

## Dynamics

### compressor-full.gendsp

**Stereo compressor with linked detection and soft knee.** The sidechain uses the louder of the two channels (linked stereo peak detection) so the same gain reduction is applied to both, preserving the stereo image. Includes a 1ms gain smoothing filter to prevent zipper noise.

**I/O:** 2 audio in (L/R), 3 audio out (L/R/GR)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `threshold` | -20 dBFS | -60 to 0 dB | Level above which compression begins |
| `ratio` | 2:1 | 1–20 | Compression ratio. 2:1 = signal 10 dB above threshold becomes 5 dB above |
| `attack_ms` | 10 ms | 0.1–100 ms | How fast the compressor responds. Short = catches transients |
| `release_ms` | 100 ms | 10–1000 ms | How fast it stops compressing. Short can cause pumping |
| `knee_db` | 6 dB | 0–12 dB | Soft knee width. 0 = hard knee. 6 = gentle onset |
| `makeup_db` | 0 dB | 0–24 dB | Makeup gain to compensate for level reduction |
| `mix` | 1.0 | 0–1 | Dry/wet. At 0 = bypass. Useful for parallel (New York) compression |

**Output 3:** Gain reduction in dB (positive value). Connect to a meter for visual feedback.

**Auto makeup gain formula** (not built in, but useful):
`makeup_dB = -threshold * (1 - 1/ratio) / 2`

### compressor-envelope-detector.gendsp

**Standalone envelope follower.** Branching peak/RMS detector with separate attack and release coefficients. Useful as a building block for custom dynamics processing or for analysis/visualization.

**I/O:** 1 in, 1 out (envelope level, linear)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `attack_ms` | 10 ms | 0.1–100 ms | Attack time |
| `release_ms` | 100 ms | 10–1000 ms | Release time |
| `mode` | 0 (peak) | 0–1 | 0 = peak detection, 1 = RMS detection |

### limiter-full.gendsp

**Look-ahead peak limiter.** Uses 5ms look-ahead delay buffers (512 samples each, L/R) to detect peaks before they arrive at the output. This allows smooth gain reduction curves instead of hard clipping. Nothing above the ceiling passes through.

**I/O:** 2 audio in (L/R), 3 audio out (L/R/GR)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `ceiling_db` | -1 dBFS | -18 to 0 dB | Absolute maximum output level. -1 dBFS is standard for streaming |
| `release_ms` | 100 ms | 10–500 ms | Gain release time |
| `drive_db` | 0 dB | 0–24 dB | Input gain. Push signal into the limiter for loudness maximization |

**Output 3:** Gain reduction in dB (positive value).

**Note:** The limiter introduces 5ms of latency due to the look-ahead buffer. Account for this in A/B comparisons by delaying the dry reference signal by the same amount.

---

## Saturation

All saturators accept a mono signal. For stereo use, place one instance on each channel, or process mid/side independently.

### distort-tanh-saturator.gendsp

**Classic tanh saturation.** Symmetric waveshaping that asymptotically approaches +/-1. Produces primarily odd harmonics (3rd, 5th, 7th). The most "neutral" saturation character. Normalized to maintain unity gain at low drive levels.

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `drive_db` | 0 dB | 0–24 dB | Saturation intensity. 0 = nearly linear |
| `mix` | 1.0 | 0–1 | Dry/wet blend |

### distort-cubic-soft-clipper.gendsp

**Julius O. Smith cubic soft clipper.** The waveshaping function `f(x) = 1.5x - 0.5x^3` produces only 3rd harmonic distortion. Very clean. Good for transparent peak control where you don't want audible coloring. Hard clips to +/-1 before shaping, so the derivative is zero at the clipping points (smooth transition, no discontinuity).

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `drive_db` | 0 dB | 0–12 dB | Drive level |
| `mix` | 1.0 | 0–1 | Dry/wet blend |

### distort-piecewise-tanh-soft-clipper.gendsp

**Piecewise tanh mastering clipper.** Linear below a threshold, tanh saturation above. Only affects peaks that exceed the threshold — everything below passes through unchanged. This is the recommended saturator for mastering: transparent on normal signal, graceful on peaks.

**I/O:** 1 in, 1 out

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `drive_db` | 0 dB | 0–24 dB | Drive level |
| `threshold` | 0.5 | 0.1–0.9 | Linear amplitude where saturation begins |
| `mix` | 1.0 | 0–1 | Dry/wet blend |

**Tip:** Place this before the limiter. It tames transient peaks gently, reducing the limiter's workload and allowing more loudness with fewer audible limiting artifacts.

---

## Stereo Processing

### stereo-width-mid-side.gendsp

**Mid/side stereo width control.** Encodes L/R to mid/side, scales mid and side independently based on the width parameter, then decodes back to L/R.

**I/O:** 2 in (L/R), 2 out (L/R)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `width` | 1.0 | 0–2 | 0 = mono (only mid), 1 = original, 2 = extra wide (only side) |

**Warning:** Width values above 1.0 boost side content, which can cause phase problems on mono playback systems. Check the correlation meter.

### stereo-correllation-meter.gendsp

**Stereo correlation meter.** Outputs a smoothed correlation value between -1 and +1.

**I/O:** 2 in (L/R), 1 out (correlation)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `smooth_ms` | 50 ms | 10–200 ms | Measurement smoothing time |

**Reading the output:**
- **+1.0** = perfectly mono (identical channels)
- **0.0** = uncorrelated (independent channels)
- **-1.0** = perfectly out of phase (one channel is the inverse)
- Below **~0.2** = likely phase problems on mono systems (phone speakers, club PAs)

---

## Metering

### meter-k_weighting-48kHz.gendsp / meter-k_weighting-44.1kHz.gendsp

**K-weighting filter for LUFS measurement.** Two cascaded biquad stages implementing the ITU-R BS.1770 K-weighting curve. Stage 1 is a high-shelf pre-filter modeling the acoustic effect of the human head (~+4 dB above 1.5 kHz). Stage 2 is a high-pass (revised low-frequency B-curve) rolling off below ~100 Hz.

**I/O:** 1 in, 1 out (K-weighted signal)

**No parameters.** Coefficients are hardcoded for the specified sample rate. Use the 48 kHz version when your session is at 48 kHz, and the 44.1 kHz version for 44.1 kHz. Feed the output into the LUFS meter.

### meter-LUFS-momentary-loudness.gendsp

**LUFS momentary loudness meter.** Implements the BS.1770 400ms sliding window loudness measurement. Uses a circular buffer (Data) to maintain a running sum of squared K-weighted samples.

**I/O:** 2 in (K-weighted L/R), 1 out (loudness in LUFS)

**No parameters.** Output is in LUFS. Common streaming platform targets:
- Spotify: -14 LUFS
- Apple Music: -16 LUFS
- YouTube: -14 LUFS
- Broadcast (EBU R 128): -23 LUFS

**Usage:** K-weight the signal first, then feed into this meter:
```
[audio L] → [gen~ meter-k_weighting-48kHz] → [gen~ meter-LUFS-momentary-loudness]
[audio R] → [gen~ meter-k_weighting-48kHz] ↗
```

### meter-peak.gendsp

**Peak meter with ballistics.** Instant attack, slow exponential release per EBU PPM specification (1.7 seconds default).

**I/O:** 1 in, 1 out (peak level in dBFS)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `release_ms` | 1700 ms | 100–3000 ms | Release ballistic time |

### meter-RMS.gendsp

**RMS meter.** One-pole smoothed mean-square measurement with configurable window.

**I/O:** 1 in, 1 out (RMS level in dBFS)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `window_ms` | 300 ms | 50–1000 ms | Averaging window |

### meter-crest-factor.gendsp

**Crest factor meter.** Outputs peak minus RMS in dB. Indicates how much dynamic range / transient content the audio has.

**I/O:** 1 in, 1 out (crest factor in dB)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `window_ms` | 300 ms | 50–1000 ms | RMS averaging window |

**Reading the output:**
- **~3–6 dB**: Heavily compressed / limited material
- **~10–15 dB**: Typical pop/rock master
- **~15–20+ dB**: Dynamic material (classical, jazz, film scores)

### meter-true-peak-estimator.gendsp

**True peak estimator.** Uses 4-point Lagrange interpolation to detect inter-sample peaks that exceed the sample values. Checks at t=0.25, 0.5, and 0.75 between each pair of samples. Important for broadcast compliance (EBU R 128 s1 specifies dBTP).

**I/O:** 1 in, 1 out (true peak level, linear)

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `release_ms` | 1700 ms | 100–3000 ms | Release ballistic time |

**Note:** Output is linear amplitude. Convert to dBTP: `20 * log10(peak)`

---

## Fade Curves

All fade patches take a **normalized position** (0.0 to 1.0) as input and output a **gain value**. They are not audio processors — they are envelope generators. Use them to control the gain of audio signals, drive crossfades, or shape grain windows.

The fade patches use **visual gen~ patching** (wired objects) rather than codebox, so you can see the math as a signal flow graph.

### fade-cosine.gendsp
**Formula:** `gain = (1 - cos(t * pi)) / 2`

Smooth S-shaped curve. Zero derivative at both endpoints. Commonly used for granular synthesis grain envelopes and crossfades. Similar to equal-power but with a slightly different shape.

### fade-sCurve.gendsp
**Formula:** `gain = 3t^2 - 2t^3` (Hermite interpolation)

Smooth start and end with zero derivative at both endpoints (flat at 0 and 1). Mathematically the simplest S-curve. Good for UI-driven fades.

### fade-raisedCosine.gendsp
**Formula:** `gain = 0.5 * (1 - cos(2*pi*t))` (Hann window)

The Hann window function. Zero at both ends, smooth everywhere. Standard window for spectral analysis and grain envelopes. Use for symmetric grain windows where both onset and offset need to reach exactly zero.

### fade-equalPower.gendsp
**Formula:** `gain = sin(t * pi/2)`

Equal-power crossfade curve. When two signals are crossfaded using `sin` and `cos` curves, the total power remains constant: `sin^2(x) + cos^2(x) = 1`. This prevents the dip in perceived loudness at the crossfade midpoint that linear crossfading produces.

### fade-squareRoot.gendsp
**Formula:** `gain = sqrt(t)`

Fast initial rise, gentle approach to 1.0. Perceptually similar to equal-power but computationally cheaper (no trig).

### fade-logarithmic.gendsp
**Formula:** `gain = log(1 + 9*t) / log(10)`

Fast initial rise, slow approach to maximum. Approximates how humans perceive loudness changes — a logarithmic fade sounds "linear" to the ear.

### fade-exponential.gendsp
**Formula:** `gain = (e^(k*t) - 1) / (e^k - 1)`

Slow start, fast finish. The curvature parameter `k` controls the shape: small `k` is nearly linear, large `k` creates a dramatic acceleration. The inverse of logarithmic character.

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `k` | 5 | — | Curvature. Higher = more dramatic acceleration |

### fade-asymptotic.gendsp
**Formula:** `gain = 1 - e^(-t/tau)`

RC circuit charging curve. Fast initial rise that decelerates as it approaches 1.0. Mimics how analog gear naturally responds — the "knob turn" feel. Mathematically never reaches 1.0 (approaches asymptotically).

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `tau` | 0.2 | — | Time constant. Smaller = faster attack. At t=tau, output is ~63.2% |

### fade-taperedCosine.gendsp
**Formula:** Tukey window (cosine-tapered)

Flat at 1.0 in the middle, cosine taper at the edges. The taper ratio controls how much of the window is tapered vs flat. At ratio=0 it's a rectangular window; at ratio=1 it's a Hann window.

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `taper_ratio` | 0.5 | 0–1 | Fraction of the window that is tapered |

### fade-quantize.gendsp
**Formula:** `gain = floor(t * steps) / steps`

Staircase fade with discrete steps. Creates a "lo-fi" or "bit-crushed" fade effect. Can also be useful for stepped automation.

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `steps` | 8 | — | Number of discrete levels |
