# AI-Generated Image Detector

A deep-learning web application that classifies an image as a **real photograph** or **AI-generated**, using a fine-tuned **EfficientNet-B0** model served through a lightweight **Flask** web app.

Upload any image in the browser and get a Real / AI verdict with a confidence score — running entirely on CPU, no GPU required.

![Result screen](milestone3/docs/screenshots/02_result.jpg)

---

## Features

- 🧠 **Fine-tuned EfficientNet-B0** (transfer learning from ImageNet) for real-vs-AI classification
- 🌐 **Flask web interface** — upload an image, get an instant prediction with a confidence bar
- ⚡ **CPU inference** in ~55 ms per image; the model loads once at startup
- 🛡️ **Robust input handling** — rejects wrong file types, empty and corrupt files with friendly messages
- 🔍 **Honest by design** — every result shows a clear statement that the model can be wrong and is not a forensic tool
- ✅ **Parity-checked** — the deployed app reproduces the training pipeline's probabilities

---

## How it works

```
Browser  ──►  Flask app (app.py)  ──►  Inference (inference.py)  ──►  Model (artifacts/)
upload form   validates the file       preprocess + run model        EfficientNet-B0 weights
   ◄── HTML result ◄────────────────────── Real / AI probabilities ◄──
```

| Layer | File | Responsibility |
|-------|------|----------------|
| **Web** | `app.py` | Routes, file validation, rendering. No ML logic. |
| **Inference** | `inference.py` | Loads the model once, preprocesses (224×224, ImageNet norm), returns probabilities. |
| **Model** | `artifacts/` | Exported weights + config (`model_weights.pt`, `config.json`). |

Keeping the web layer and the ML layer separate means the same `inference.py` powers the web app, a command-line tool, and the parity check.

---

## Model

| | |
|---|---|
| **Architecture** | EfficientNet-B0 (ImageNet-pretrained), fine-tuned |
| **Input** | 224 × 224 RGB, ImageNet normalisation |
| **Classes** | `REAL` (photograph) / `FAKE` (AI-generated) |
| **Validation accuracy** | 87.2% |
| **Held-out test** | 95% of real photos → Real · 90% of AI images → AI |

---

## Quick start

```bash
# 1. Clone
git clone https://github.com/Sailaja-Parameswari/AI-image-detector.git
cd AI-image-detector/milestone3

# 2. Install
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt

# 3. Run
python app.py
```

Then open **http://127.0.0.1:5000**, upload an image, and click **Analyse image**.

**Classify a single image from the command line:**

```bash
python inference.py path/to/image.png
```

**Verify the app matches the training pipeline:**

```bash
python parity_check.py
```

---

## Project structure

```
.
├─ AI-Image-Detector-Milestone2.ipynb   # Model training & evaluation notebook
└─ milestone3/
   ├─ app.py                 # Flask routes (web layer)
   ├─ inference.py           # Model loading, preprocessing, prediction
   ├─ parity_check.py        # App-vs-training parity test
   ├─ requirements.txt
   ├─ templates/index.html   # Upload form + result page
   ├─ static/style.css
   ├─ artifacts/             # Exported model weights + config
   └─ docs/screenshots/      # Interface screenshots + design diagram
```

---

## Limitations

This is a **research prototype, not a forensic tool.** The model is trained on a modest, somewhat art-leaning dataset, so it performs well on typical images but can be wrong on styles far from its training data — heavy filters, unusual artwork, or images from AI generators it never saw. Do not treat its answer as proof.

---

## Tech stack

Python · PyTorch · torchvision (EfficientNet-B0) · Flask · Pillow
