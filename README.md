# Digital Communication Lab

This repository contains a set of Python/Jupyter notebook experiments about digital communication systems, from constellation design to a complete audio modem pipeline.

## Repository contents

- [`minimal modem analysis/phase1.ipynb`](minimal%20modem%20analysis/phase1.ipynb) - the complete analysis and audio communication demonstration.
- [`minimal modem analysis/phase2.ipynb`](minimal%20modem%20analysis/phase2.ipynb) - an additional copy of the same Phase 1 notebook.

The notebooks are **identical** and contain the same implementation.

## What the code demonstrates

### 1. Digital modulation

The first section defines constellations for several modulation schemes:

| Scheme | Bits per symbol | Mapping |
|---|---:|---|
| BPSK | 1 | `0 -> -1`, `1 -> +1` |
| QPSK | 2 | Four points on the unit circle |
| 16-QAM | 4 | 16 points arranged on a 4 x 4 grid |
| 64-QAM, natural | 6 | 64 points using natural binary labels |
| 64-QAM, Gray | 6 | 64 points using Gray-style axis labels |

`modulate_bitstream()` converts groups of bits into complex I/Q symbols. `demodulate_symbols()` reverses the process by choosing the constellation point nearest to each received symbol.

The constellation plots show both the real (in-phase) and imaginary (quadrature) components of every symbol.

### 2. Pulse shaping

The notebooks generate rectangular, Raised Cosine (RC), and Root Raised Cosine (RRC) pulses. Oversampling creates multiple time samples for each symbol.

- **Rectangular pulses** have the fastest but less controlled spectral decay.
- **RC pulses** shape the transmitted spectrum and reduce inter-symbol interference.
- **RRC pulses** are commonly split between transmitter and receiver: TX and RX RRC filters together form an effective RC response.
- **Roll-off factor `r`** controls how much excess bandwidth is used. Larger values give wider bandwidth and smoother transitions.

The pulse plots compare their time-domain shapes and frequency spectra.

### 3. Eye diagrams

The received signal is divided into two-symbol windows and overlaid on the same plot. A wide, clear opening indicates that symbols can be sampled reliably. The code also calculates a measured vertical noise margin from the samples.

The notebook evaluates a matrix of:

- BPSK, QPSK, 16-QAM, natural 64-QAM, and Gray 64-QAM
- Rectangular, RC, and RRC pulse shaping
- 15 modulation/pulse combinations in total

### 4. Channel impairments

`apply_channel_effects()` and `apply_channel()` model realistic receive distortions:

1. **Multipath:** delayed copies of the signal are added with 0.5 and 0.25 amplitudes.
2. **Frequency offset:** the signal is multiplied by a rotating complex phasor.
3. **Phase offset:** a fixed carrier phase is added.
4. **AWGN:** additive Gaussian noise is calculated from the requested SNR in dB.

This lets the notebook observe how constellation points spread and how reliable detection becomes as SNR changes.

### 5. Receiver and carrier recovery

The receiver section applies a matched filter, down-samples at symbol timing, and performs minimum-distance detection.

For carrier recovery, the code uses pilot symbols to estimate:

- carrier frequency offset
- fixed carrier phase offset

The recovery section fits a straight line through the unwrapped pilot phase trajectory, then uses that result to derotate the entire received frame. This is more stable than estimating frequency from one adjacent-pilot pair.

`carrier_recovery()` is therefore useful as a compact demonstration of data-aided frequency and phase synchronization.

### 6. BER and adaptive modulation

Theoretical BER functions use the complementary error function (`erfc`) for BPSK, QPSK, and QAM approximations. The BER plot compares theoretical performance with simulated QPSK results.

The throughput section:

1. Calculates packet error rate for 100-bit packets.
2. Computes effective throughput for fixed BPSK, QPSK, 16-QAM, and 64-QAM.
3. Selects the modulation mode expected to give the best throughput based on SNR.

The adaptive rule is:

- SNR below 5 dB: BPSK
- 5 to below 10 dB: QPSK
- 10 to below 18 dB: 16-QAM
- 18 dB or higher: 64-QAM

### 7. End-to-end audio modem

The final section builds a short audio communication pipeline:

```text
WAV audio
  -> mu-law companding
  -> 8-bit quantization
  -> bit stream
  -> QPSK symbols
  -> pilot preamble
  -> RRC pulse shaping
  -> multipath + frequency offset + phase offset + AWGN
  -> matched RRC filtering
  -> symbol sampling
  -> carrier recovery
  -> minimum-distance QPSK demodulation
  -> 8-bit dequantization
  -> inverse mu-law expansion
  -> reconstructed WAV
```

The pipeline prints estimated carrier parameters and saves:

- `reconstructed_Fvoice.wav`
- `constellations.png`
- `eye_diagram.png`
- `psd.png`
- `ber_curves.png`

## Running the notebooks

Required Python packages include:

```text
numpy
matplotlib
scipy
```

Open a notebook in Jupyter Lab or Google Colab and run the cells in order. The final audio pipeline expects an input file named `Fvoice.wav` in the notebook's working directory. That file is not included in the repository, so add an audio WAV file with that name before running the final `main()` cell.