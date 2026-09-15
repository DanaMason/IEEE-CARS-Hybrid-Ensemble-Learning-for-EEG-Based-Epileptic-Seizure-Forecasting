# Hybrid Ensemble Learning for EEG-Based Epileptic Seizure Forecasting

Code for the paper presented at the 2026 IEEE Cyber Awareness and Research
Symposium (CARS), by Mason Dana and Khandaker Mamun Ahmed, Dakota State University.

## Overview

A patient-independent seizure forecasting pipeline evaluated on CHB-MIT under
strict Leave-One-Patient-Out cross-validation. Five deep learning models
(EEGNet, BiLSTM, TFT, Conformer, Dilated TCN) and three classical models
(Random Forest, XGBoost, LinearSVC) are combined through a Platt-calibrated
logistic regression stacking meta-learner, with alarm smoothing and a
refractory period applied on top. The decision threshold and all
post-processing parameters are selected on a held-out meta slice rather than
on test labels.

## Contents

- `IEEECARS_EpilepsyForecastingResearchFinal.ipynb` — the full pipeline: data download,
  preprocessing, feature extraction, LOPO fold runner, stacking,
  post-processing, and evaluation.

**The notebook retains the outputs of the run that produced Tables I–III in the
paper.** Table I can be verified without re-running anything.

## Data

CHB-MIT Scalp EEG Database (PhysioNet). The notebook downloads it via Kaggle by
default, or directly from PhysioNet if `USE_KAGGLE = False`.

## Running it

Written for Google Colab with an L4 GPU and Google Drive mounted. A complete
24-fold run takes roughly 32 hours.

Before running:
- Set Colab secrets `KAGGLE_USERNAME` and `KAGGLE_KEY` (or `PHYSIONET_USER` /
  `PHYSIONET_PASS` if not using Kaggle).
- Edit the paths in Cell 2 — `DRIVE_DIR` and related constants are hardcoded to
  `/drive/MyDrive/seizure_project`.

Features and per-fold results are cached to Drive, so interrupted runs resume.

## Known issue

The deep-learning branch's training pool is indexed on the unshuffled patient
ordering while the calibration and meta slices use the shuffled ordering, so
the two overlap. This is disclosed in the paper's Limitations section and the
code is published as-run so the reported results reproduce. The correct form is
`shuffled_train_idx[:val_cut]`; see the inline comments in the fold runner. The
held-out test patient is excluded at every stage regardless, so the reported
test metrics are unaffected.

## Citation

M. Dana and K. M. Ahmed, "Hybrid Ensemble Learning for EEG-Based Epileptic
Seizure Forecasting," in *Proc. 2026 IEEE Cyber Awareness and Research
Symposium (CARS)*, 2026.