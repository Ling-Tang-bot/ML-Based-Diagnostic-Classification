# **ME/CFS & Depression Differential Diagnosis — Inference Guide**
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange) ![Status](https://img.shields.io/badge/Status-Coursework_Submission-green) 

**Module:** BUSI3122 - Introduction to Data Science (Autumn 2025) 

**Author Name:** Yingke Shi, Wenxin Lyu, Qingyi Xu, Jialin Tang

**Date:** December 2025

This repository provides pretrained model artifacts (`*.pkl`) and a standalone script `predict.py` to run **batch predictions** for:
- `ME/CFS`
- `Depression`
- `Both`

## **What you need in the same folder**

Make sure the following files are in the project directory (same folder as `predict.py`):

- `predict.py`
- Input CSV: `group_11.csv` (or your own CSV with the same feature columns)
- Model artifacts:
  - `dt_clinical_model_v1.pkl`
  - `rf_clinical_model_v1.pkl`
  - `rf_simple_model_v1.pkl`
  - `rf_weighted_model_v1.pkl`
  - `logit_scaled_model_v1.pkl`

## **Environment setup (Conda/pip)**

```bash
conda env create -f environment.yml
```
or, if you prefer pip:
```bash
pip install -r requirements.txt
```

## **Folder structure**

Place files like this:

- `predict.py`
- `group_11.csv` (or your own input csv)
- `models/` (all model artifacts)
  - `dt_clinical_model_v1.pkl`
  - `rf_clinical_model_v1.pkl`
  - `rf_simple_model_v1.pkl`
  - `rf_weighted_model_v1.pkl`
  - `logit_scaled_model_v1.pkl`
- `outputs/` (created automatically for prediction results)
- `readme.md`
## **Input CSV format**
- One row per patient.
- Use the same feature columns as the training data (use `group_11.csv` as the template).
- Do not include the label/target column (if it is included, your script may fail depending on how the model was trained).

## **Run batch inference**
From the project directory:
```bash
python predict.py
```
The script will:
1. Load each model (`.pkl`)
2. Read `group_11.csv`
3. Generate predictions
4. Save one output CSV per model

## **Outputs**
For each model, an output file will be created:
- `predictions_dt_clinical_model_v1.csv`
- `predictions_rf_clinical_model_v1.csv`
- `predictions_rf_simple_model_v1.csv`
- `predictions_rf_weighted_model_v1.csv`
- `predictions_logit_scaled_model_v1.csv`

Each output CSV appends:
- `Predicted_Diagnosis`
- `Confidence` (max predicted probability, if available)
- `Confidence_Text` (formatted percentage)

### **Common issue: “Model file not found”**
If you see errors like `Model file not found`, it usually means you ran the script from a different working directory.

Fix by either:
- Opening a terminal inside the project folder and running `python predict.py`
- Ensuring your `predict.py` uses paths based on its own location (script directory).