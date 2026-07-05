# Personalized Voice-Activated Assistant with Wake Word Detection

A lightweight, offline-first voice assistant that wakes up only when it hears a personal, self-enrolled wake word (e.g. *"Hey Assistant"*), then listens to a voice command, transcribes it, and reads the response back out loud — the same basic pipeline behind commercial assistants like Alexa or Siri.

> Final project for **Fundamentals of Language and Speech Processing**, Hamedan University of Technology.
> Instructor: Dr. Mehdi Seifipour · TA: Amir Naddaf Fahmideh · Semester 1404–1405 (2nd)

## How it works

| Stage | Technique |
|---|---|
| Voice Activity Detection (VAD) | Energy (RMS) thresholding, auto-calibrated from ambient silence |
| Wake word enrollment | MFCC (13-dim) + Delta + Delta-Delta feature extraction, recorded 3x |
| Wake word matching | Dynamic Time Warping (DTW) distance against enrolled templates |
| Speech-to-Text (ASR) | OpenAI Whisper (`base` model) |
| Text-to-Speech (TTS) | `pyttsx3` (fully offline) |

## Project status

- [x] Step 0 — Project setup & repo structure
- [x] Step 1 — VAD threshold calibration
- [ ] Step 2 — Wake word enrollment
- [ ] Step 3 — DTW threshold calibration
- [ ] Step 4 — Main loop & wake word detection
- [ ] Step 5 — Voice command recording
- [ ] Step 6 — Speech-to-text (Whisper)
- [ ] Step 7 — Text-to-speech (pyttsx3)
- [ ] Step 8 — Exit command handling

Progress and technical write-ups for every step live in [`reports/`](./reports), and are consolidated into the final technical report at the end of the project.

## Repository structure

```
voice-assistant/
├── notebooks/
│   └── Final_Project.ipynb   # the full pipeline, step by step
├── config/                   # auto-generated thresholds & enrolled templates (gitignored, sample kept)
├── audio_samples/            # optional sample recordings captured during runs
├── reports/                  # one markdown report per step + final consolidated report
├── requirements.txt
└── README.md
```

## Setup

```bash
git clone <your-repo-url>.git
cd voice-assistant
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### System dependencies

`pyaudio` and `pyttsx3` wrap native OS libraries and need extra packages installed **before** `pip install`:

- **Linux (Debian/Ubuntu):**
  ```bash
  sudo apt-get install portaudio19-dev python3-pyaudio espeak-ng
  ```
- **macOS:**
  ```bash
  brew install portaudio espeak
  ```
- **Windows:** `pyaudio` installs from a prebuilt wheel via pip; `pyttsx3` uses the built-in SAPI5 voice, no extra install needed.

### Running

```bash
jupyter notebook notebooks/Final_Project.ipynb
```
Run the cells top to bottom. The notebook needs a working microphone and speakers, so it must be run locally on your machine (not in a hosted/cloud notebook without audio device access).

## Author

_Add your name here._
