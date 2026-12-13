# AudioAlert: Technical Validation Pipeline

This repository contains the reproducible technical validation pipeline for the **AudioAlert** Data Descriptor Paper. The notebook reproduces all signal integrity audits, non-parametric statistical tests, duration-invariant classical baselines, pseudo-group anti-leakage stress tests, spectral/SHAP/UMAP diagnostics, AWGN SNR degradation benchmarks, and ESC-50 hard-negative co-training experiments reported in the manuscript.

## Repository Contents

* `AudioAlert_Validation.ipynb` — Complete Jupyter Notebook with preserved execution outputs reproducing all tables and figures.
* `requirements.txt` — Pinned Python dependencies for reproducing the environment.
* `LICENSE` — MIT License.

## Prerequisites

1. **Python 3.10+** (tested on Python 3.13).
2. **FFmpeg** installed and accessible via your system `PATH` (required for fault-tolerant decoding of raw `.mp3`/`.m4a` clips to 16 kHz mono 16-bit PCM `.wav`).
   * **Ubuntu/Debian:** `sudo apt-get install ffmpeg`
   * **macOS:** `brew install ffmpeg`
   * **Windows:** Install via [ffmpeg.org](https://ffmpeg.org/download.html) or `winget install Gyan.FFmpeg`.

## Datasets

1. **AudioAlert Dataset:** Download and extract the dataset archive from Zenodo ([https://doi.org/10.5281/zenodo.23647648](https://doi.org/10.5281/zenodo.23647648)).
2. **ESC-50 Dataset (Optional, for Section 6):** Download the ESC-50 environmental sound classification dataset from [GitHub](https://github.com/karolpiczak/ESC-50) to reproduce the hard-negative co-training and Nested-CV threshold calibration benchmarks.

Place the extracted folders inside a `./data/` directory at the root of this repository:

```text
.
├── AudioAlert_Validation.ipynb
├── requirements.txt
├── LICENSE
├── README.md
└── data/
    ├── AudioAlert_Dataset/
    │   ├── danger/
    │   └── normal/
    └── ESC-50/              # Optional (required for Section 6)
```

## Setup & Execution

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/<your-username>/AudioAlert-Validation.git
   cd AudioAlert-Validation
   pip install -r requirements.txt
   ```

2. **Run the validation pipeline:**
   Open `AudioAlert_Validation.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run all cells sequentially. All generated CSV tables and publication-ready PDF figures will be saved automatically to `./outputs/`.

## Citation

If you use this validation pipeline or the AudioAlert dataset in your research, please cite the AudioAlert Data Descriptor and the archived dataset/code DOIs.
