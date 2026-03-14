# Fraud Detection System — Cost-Optimised Threshold Governance

## Project Overview
Production-grade fraud detection on 284,807 credit card transactions 
(0.17% fraud). Built with cost-sensitive classification, sensitivity 
analysis, threshold governance, and drift monitoring.

## Key Features
- Random Forest with PR-AUC optimisation
- Cost-based threshold selection (not accuracy-based)
- 3-scenario sensitivity analysis
- Decision routing: Auto Block / Manual Review / Approve
- Drift simulation with financial impact quantification
- Formal threshold governance and retraining policy

## Tech Stack
Python, scikit-learn, pandas, matplotlib, Random Forest, 
Logistic Regression, Cost-Sensitive Classification

## Results
- Recall: 0.898 at chosen threshold 0.04
- Total Cost minimised: $23,450 (Scenario B)
- Severe drift increases cost 11x — justifying drift monitoring policy

## Dataset
Kaggle Credit Card Fraud Detection dataset
284,807 transactions | 492 fraud cases | 0.17% fraud rate
