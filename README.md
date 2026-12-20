# Dual-Layer Voice Defense System — Prototype

SIH prototype for AI-powered voice cloning impersonation detection, combining:
- **Layer 1 — Watermarking (prevention):** simulated in this demo with a checkbox
  (represents an official source's call carrying a verified audio signature).
- **Layer 2 — Regional-language voice clone detection (fallback):** analyzes an
  uploaded audio clip using signal features (MFCC variance, spectral flatness,
  pitch jitter) and flags it as genuine or suspicious.

## How to run

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Run the app:
   ```
   streamlit run app.py
   ```
3. It opens in your browser (usually http://localhost:8501).

## Demo flow for judges

1. Tick "watermark present" → show the green verified state (Layer 1, prevention).
2. Untick it, upload a real recorded voice clip → show it classified as genuine.
3. Upload an AI-generated voice clip (from any free TTS tool) → show it flagged
   as suspicious with a confidence score.
4. Click "Download forensic report" to show the evidence-generation feature.

## What's real vs simplified in this prototype

- **Real:** audio feature extraction (MFCC, spectral flatness, pitch jitter) using
  librosa — these are genuine audio-forensics signals researchers use.
- **Simplified for hackathon time:** the scoring is rule-based, not a trained
  neural network, and "regional-language tuning" is represented by a language
  selector rather than actually swapped model weights. The watermark layer is a
  toggle, not real cryptographic embedding.
- **For a full build (mention in PPT as future work):** replace the rule-based
  scorer with a model fine-tuned on ASVspoof / In-the-Wild datasets plus
  regional-language speech samples (e.g. Wav2Vec2), and implement real audio
  watermark embedding/verification on the sender side.

## Suggested PPT structure

1. Problem (PS 105) — voice cloning impersonation fraud, gap in regional-language
   coverage and lack of proactive prevention.
2. Existing solutions and their gaps.
3. Proposed architecture — the two-layer diagram (watermark check → fallback to
   AI detection → alert + forensic report).
4. Tech stack — Python, librosa, Streamlit (demo), Wav2Vec2/CNN (planned), audio
   watermarking (planned).
5. Live prototype demo / screenshots.
6. Impact — India-specific fraud context, elderly/vulnerable users, cybercrime
   reporting integration.
   ## Demo Output

### Layer 1: Watermark verified
![Verified](verified.png.png)

### Layer 2: Voice clone detection
![Detection](detection.png.png)

### Explainable features
![Features](features.png.png)

### Sample forensic report
See [forensic_report.txt](forensic_report.txt)

## Team 
 - Susithra
 - Subhiksha
 - Varshni
