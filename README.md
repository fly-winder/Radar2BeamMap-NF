# radcom: Radar-to-Beam Learning for V2I Near-Field Beam Prediction

This directory contains the radar-to-beam learning pipeline used in our V2I near-field beam prediction experiments. The goal is to predict the communication beam from passive radar.

This repository is the code release for our paper **"Radar-Aided Near-Field Beam Prediction via Beam Map Learning for XL-MIMO V2I Communications"**. The paper is currently **unpublished**.

The current implementation supports:

- heatmap-based beam map learning with a lightweight U-Net
- a CNN-based beam classification baseline
- ablations on loss design and label design
- notebook-based paper figure generation and metric analysis

## Directory Overview

Main files:

- `train.py`
- `classification_baseline.py`
- `dataset.py`
- `model.py`
- `losses.py`
- `precompute_cache.py`
- `performance_evaluation.ipynb`

Typical local folders:

- `train_data/`: cached training samples
- `test_data/`: cached test samples
- `outputs/`: trained checkpoints, curves, and paper figures

## Pipeline

The full workflow is:

1. Generate raw sensing/communication samples in the root project pipeline.
2. Split dataset indices into `train_index.csv` and `test_index.csv`.
3. Precompute cached radar spectra and labels with `precompute_cache.py`.
4. Train the proposed heatmap model and baselines from cache.
5. Run `performance_evaluation.ipynb` to generate figures/tables for the paper.

## Cached Data Format

Each cached `.npz` sample stores:

- `radar_bartlett_spectrum`
- `soft_label`
- `gt_az_idx`
- `gt_el_idx`

The cache manifest `cache_manifest.csv` stores:

- `sample_idx`
- `cache_path`
- `scene_id`
- `speed`


## Environment

Recommended environment:

- Python 3.9+
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Jupyter

The code was mainly developed with Anaconda on Windows and Conda on Linux servers.

If OpenMP duplication errors occur on Windows, set:

```python
import os
os.environ["KMP_DUPLICATE_LIB_OK"] = "TRUE"
```

before importing `torch`/`numpy` inside notebooks.

## Data Preparation

Before running this module, please first download and prepare the scenario dataset from the SenseComm project website:

- [SenseComm dataset download page](https://fly-winder.github.io/SenseComm/#download)

After the raw scenario data and beam labels are available under the root project structure, precompute the cached training/test samples for `radcom`.

To download this code locally, you can first clone the repository:

```bash
git clone https://github.com/fly-winder/Radar2BeamMap-NF.git
cd Radar2BeamMap-NF
```

From the project root:


```bash
python -m radcom.precompute_cache --index-file train_index.csv --output-dir train_data
python -m radcom.precompute_cache --index-file test_index.csv --output-dir test_data
```

By default, cache files are written under:

- `radcom/train_data/`
- `radcom/test_data/`

## Training

### 1. Proposed beam map learning

Gaussian heatmap label + neighborhood-weighted MSE:

```bash
python -m radcom.train \
  --cache-manifest radcom/train_data/cache_manifest.csv \
  --epochs 100 \
  --batch-size 128 \
  --lr 1e-3 \
  --loss-type weighted_mse \
  --label-mode gaussian \
  --loss-weight-alpha 8.0 \
  --output-dir radcom/outputs/radcom_ep100
```

### 2. Ablation: proposed without weighted MSE

Gaussian heatmap label + standard MSE:

```bash
python -m radcom.train \
  --cache-manifest radcom/train_data/cache_manifest.csv \
  --epochs 100 \
  --batch-size 128 \
  --lr 1e-3 \
  --loss-type mse \
  --label-mode gaussian \
  --output-dir radcom/outputs/radcom_mse_ep100
```

### 3. Ablation: proposed without soft label

One-hot heatmap label + standard MSE:

```bash
python -m radcom.train \
  --cache-manifest radcom/train_data/cache_manifest.csv \
  --epochs 100 \
  --batch-size 128 \
  --lr 1e-3 \
  --loss-type weighted_mse \
  --label-mode one_hot \
  --output-dir radcom/outputs/radcom_onehot_ep100
```

### 4. CNN-based beam classification baseline

```bash
python -m radcom.classification_baseline \
  --cache-manifest radcom/train_data/cache_manifest.csv \
  --epochs 100 \
  --batch-size 128 \
  --lr 1e-3 \
  --output-dir radcom/outputs/radcom_classification_ep100
```

## Training Notes

- The current heatmap model uses a fixed validation split from the training cache unless `--val-cache-manifest` is provided.
- `train.py` reports:
  - `loss`
  - `Top-1`
  - `Top-5`
  - `Top-10`
- `classification_baseline.py` also reports the same top-k metrics.
- Best checkpoints are saved under the output directory as `best_model.pt`.

## Model Variants Used in the Paper

The notebook currently compares:

- `Proposed beam map learning`
- `Proposed w/o weighted MSE`
- `Proposed w/o soft label`
- `CNN-based Beam Classification`
- `Radar-Assisted Beam Selection`

Where:

- `Radar-Assisted Beam Selection` is a non-learning baseline that directly uses the radar Bartlett peak
- `CNN-based Beam Classification` predicts a discrete beam bin as a hard class label

## Evaluation

Open:

- `performance_evaluation.ipynb`

This notebook computes:

- scene-wise `Top-1 / Top-5 / Top-10`
- speed-wise plots and summary tables
- DBA-style distance metrics
- normalized beam gain / beam loss
- normalized SE CDF

The notebook assumes:

- model checkpoints exist in `radcom/outputs/...`
- cached test samples exist in `radcom/test_data/...`
- raw test paths are available from `dataset/test_index.csv`

### Main evaluation outputs

Paper figures are typically saved to:

- `radcom/outputs/paper_figures/scene_topk_accuracy.pdf`
- `radcom/outputs/paper_figures/speed_topk_accuracy.pdf`
- `radcom/outputs/paper_figures/normalized_se_cdf.pdf`




## Citation / Context

This code is part of our radar-assisted V2I beam prediction study under heterogeneous sensing/communication configurations and near-field communication beam codebooks, corresponding to the paper **"Radar-Aided Near-Field Beam Prediction via Beam Map Learning for XL-MIMO V2I Communications"**.


