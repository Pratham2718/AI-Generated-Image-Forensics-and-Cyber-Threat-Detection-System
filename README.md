AI-Generated Image Forensics and Cyber Threat Detection System

# AI-Generated Image Forensics and Cyber Threat Detection System

Detect whether an image is **real or AI-generated**, and see **why** the model thinks so with Grad-CAM heatmaps.

This is our B.Tech CSE (AI & ML) project at K.R. Mangalam University. The long-term goal is a full image forensics platform that detects AI-generated images, localises edited regions, checks metadata and gives a cyber threat rating for things like deepfake fraud, impersonation and visual misinformation. This repo has the first working stage: the detector, the explainability, the robustness tests and a demo app.

---

## Features

| Feature | Status |
|---|---|
| Real vs AI image classifier (EfficientNet-B0) | ✅ Done |
| Grad-CAM heatmaps for every prediction | ✅ Done |
| Robustness tests (JPEG, rescale, crop) | ✅ Done |
| Unseen-generator evaluation | ✅ Done |
| Streamlit demo app | ✅ Done |
| Vision Transformer comparison | 🔜 Planned |
| DCGAN synthetic image generation | 🔜 Planned |
| Manipulation localisation (U-Net on CASIA 2.0 / Columbia) | 🔜 Planned |
| EXIF / metadata analysis | 🔜 Planned |
| Cyber threat scoring | 🔜 Planned |
| Full web platform (FastAPI + React + PostgreSQL) | 🔜 Planned |

---

## How it works

```
Dataset → Preprocessing → EfficientNet-B0 → Grad-CAM → (Threat Assessment) → Report / Demo App
```

- **Data:** a subset of the [GenImage](https://github.com/GenImage-Dataset/GenImage) benchmark, downloaded from Hugging Face (`jhutter2/281_Genimage`). Images in `nature/` are labelled real (0). Everything else is labelled AI (1).
- **Preprocessing:** no resizing, on purpose, because resizing erases generator fingerprints. Training uses a random 224×224 crop plus a horizontal flip. Evaluation uses a centre 224×224 crop. Both use ImageNet normalisation.
- **Model:** ImageNet-pretrained EfficientNet-B0 (`timm`) with a single output logit. Training uses BCEWithLogits loss, AdamW (lr 1e-4) and mixed precision for 8 epochs.
- **Explainability:** Grad-CAM on the last EfficientNet block (`model.blocks[-1]`), using `pytorch-grad-cam`.

---

## Results

These come from a small GenImage subset (~5.8K images: 2,842 real, 996 SD v1.5, 968 ADM, 958 Wukong). The model was trained **only on Stable Diffusion v1.5**. They are early-stage results, not a final benchmark.

**Seen vs unseen generators** (class-balanced test sets)

| Fake source | Accuracy | ROC-AUC |
|---|---|---|
| Stable Diffusion v1.5 (seen) | 92.6% | 0.974 |
| Wukong (unseen) | 80.3% | 0.910 |
| ADM (unseen) | 52.6% | 0.590 |

**Robustness** (150 real + 150 SD v1.5 test images)

| Transformation | Accuracy | ROC-AUC |
|---|---|---|
| None | 88.0% | 0.967 |
| JPEG q90 | 85.0% | 0.948 |
| JPEG q70 | 83.0% | 0.939 |
| JPEG q50 | 82.7% | 0.927 |
| Rescale 0.5× | 77.0% | 0.886 |
| Centre crop 60% | 87.7% | 0.965 |

**What we learned:** the detector works well on the generator it was trained on. It partly transfers to similar latent-diffusion models like Wukong, but it fails on ADM. Rescaling hurts it the most. Training on SD v1.5 + ADM and testing on Wukong gave 78.5% accuracy and 0.872 AUC.

---

## Project structure

```
├── app.py                  # Streamlit demo (upload → prediction + Grad-CAM)
├── genforensics_data.py    # Dataset scanning, transforms, PyTorch Dataset
├── detectot.ipynb          # Training, evaluation, robustness, Grad-CAM
├── huggingface.ipynb       # Downloads the GenImage subset
├── requirements.txt
├── checkpoints/            # detector_effb0.pt (not tracked, see below)
├── data/raw/genimage_small # dataset (not tracked)
└── outputs/                # Grad-CAM samples, model graph
```

---

## Setup

**Requirements:** Python 3.11 and an NVIDIA GPU with CUDA 12.8 (tested on an RTX 4060 Laptop GPU). CPU works for the demo but is slow for training.

```bash
git clone https://github.com/Pratham2718/AI-Generated-Image-Forensics-and-Cyber-Threat-Detection-System
.git
cd <repo-name>
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux / macOS
pip install -r requirements.txt
```

**1. Download the dataset.** Run `huggingface.ipynb`, or:

```python
from huggingface_hub import snapshot_download
snapshot_download(repo_id="jhutter2/281_Genimage", repo_type="dataset",
                  local_dir="data/raw/genimage_small")
```

**2. Train.** Run `detectot.ipynb` top to bottom. The best checkpoint is saved to `checkpoints/detector_effb0.pt`.

**3. Run the demo.**

```bash
streamlit run app.py
```

Upload a JPG, PNG or WEBP image. The app shows the prediction, the AI/real probability, a confidence level and a Grad-CAM overlay. Keep the sidebar preprocessing on **"Center crop 224 (no resize)"** so it matches training.

---

## Tech stack

**Current:** Python 3.11 · PyTorch 2.11 (CUDA 12.8) · torchvision · timm · pytorch-grad-cam · NumPy · pandas · Pillow · scikit-learn · matplotlib · Streamlit

**Planned:** OpenCV · FastAPI · React · PostgreSQL

---

## Limitations

- Small training subset (3 generators, ~5.8K images).
- Weak on some unseen generators (ADM is close to chance).
- Sensitive to rescaling.
- Grad-CAM shows where the model looked. It is **not proof** of manipulation.
- This is a research prototype. Don't use it as the only evidence for real-world decisions.

---

## Roadmap

- [x] GPU environment and GenImage subset preparation
- [x] EfficientNet-B0 baseline detector
- [x] Grad-CAM, robustness tests, Streamlit demo
- [ ] Larger GenImage training and ViT comparison
- [ ] Generalisation tests on Community Forensics
- [ ] Augmentation for JPEG and resizing during training
- [ ] DCGAN, U-Net manipulation localisation (CASIA 2.0, Columbia)
- [ ] EXIF metadata checks and threat scoring
- [ ] FastAPI + React + PostgreSQL web platform

---

## Datasets and references

- GenImage: Zhu et al., NeurIPS 2023 ([arXiv:2306.08571](https://arxiv.org/abs/2306.08571))
- Community Forensics: Park & Owens, CVPR 2025 ([arXiv:2411.04125](https://arxiv.org/abs/2411.04125))
- CASIA v2.0 Image Tampering Dataset
- [Columbia Uncompressed Image Splicing Dataset](https://www.ee.columbia.edu/ln/dvmm/downloads/AuthSplicedDataSet/AuthSplicedDataSet.htm)
- EfficientNet: Tan & Le, ICML 2019
- Grad-CAM: Selvaraju et al., ICCV 2017

---

## Team

| Name | Roll No. |
|---|---|
| Pratham Kumar | 2301730012 |
| Ayush Kumar | 2301730016 |

B.Tech CSE (AI & ML), School of Engineering and Technology, K.R. Mangalam University, Gurugram
