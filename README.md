# EEG_stimulation_miniproject
EEG stimulation and analysis in google collab.
# EEG Signal Simulation and Spectral Analysis (Python)

A beginner neuroscience project that simulates an EEG-like signal and uses a
power spectrum to recover the brain rhythms hidden inside it.
Built in Google Colab as part of my learning path in neuroscience and signal analysis.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO-NAME/blob/main/notebooks/eeg_simulation.ipynb)

## Background

EEG (electroencephalography) records the combined electrical activity of many
neurons. The recorded signal is a mixture of rhythms at different frequencies,
plus noise. In this project I build such a mixture artificially, so the "true"
components are known, and then check whether spectral analysis can find them.

| Band  | Frequency used | Amplitude (µV) |
|-------|----------------|----------------|
| Delta | 2 Hz           | 20             |
| Theta | 6 Hz           | 10             |
| Alpha | 10 Hz          | 15             |
| Beta  | 20 Hz          | 5              |

Gaussian noise (standard deviation 5 µV) is added on top.

## What the code does

1. **Simulates 10 seconds of signal** at a sampling rate of 250 Hz by adding four
   sine waves (delta, theta, alpha, beta) and random noise.
2. **Plots the first 2 seconds** of the signal in the time domain.
3. **Computes the power spectral density** with Welch's method
   (`scipy.signal.welch`, 2-second windows, 0.5 Hz frequency resolution).
4. **Plots the spectrum** (0–40 Hz, log scale) and saves the figure as `simulated_eeg.png`.

## Result

![Simulated EEG and power spectrum](figures/simulated_eeg.png)

- In the time domain, the signal looks irregular and noisy, and the individual
  rhythms cannot be seen by eye.
- In the power spectrum, distinct peaks appear at 2, 6, 10 and 20 Hz, which are the
  frequencies that were put in.
- Peak heights follow the amplitudes used: delta is largest, then alpha, theta and
  beta, because spectral power grows with the square of amplitude.

## How to run

**In Google Colab (no installation):**
1. Click the "Open in Colab" badge above.
2. Choose *Runtime → Run all*.

**On your own computer:**
```bash
pip install numpy scipy matplotlib
python eeg_simulation.py
```

## Repository structure

```
├── README.md
├── requirements.txt
├── notebooks/
│   └── eeg_simulation.ipynb
└── figures/
    └── simulated_eeg.png
```

## Limitations

- The data are **simulated**, not recorded from a person or animal. Real EEG
  contains artifacts (eye blinks, muscle activity, mains hum) and non-sinusoidal
  rhythms that this model does not include.
- The signal is stationary: the rhythms have constant frequency and amplitude.
- This is a learning project and is **not** intended for clinical or diagnostic use.

## Possible next steps

- Add a band-pass filter to isolate the alpha band (8–12 Hz)
- Analyse real EEG recordings (e.g. public PhysioNet data) with MNE-Python
- Remove artifacts and compare conditions such as eyes open vs eyes closed

## Tools

Python · NumPy · SciPy · Matplotlib · Google Colab

## Author

Kadeeja Nashwa, MSc Zoology student interested in neuroscience.
Contact: nashwanash889@gmail.com
