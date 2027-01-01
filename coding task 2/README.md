# Federated Learning for ECG Arrhythmia Classification

Assignment 2. Dataset: ECG5000 (5,000 heartbeats, 140 points each, 5 classes).

## How to run
    pip install -r requirements.txt
    jupyter notebook federated_ecg.ipynb

Run all cells. The data downloads automatically into `data/` from a public GitHub copy of ECG5000.
It takes a few minutes on a CPU.

## Method
- Preprocessing: missing value check, z-score per heartbeat, stratified 80/20 train/test split
- 5 clients, IID and Non-IID (Dirichlet, alpha = 0.5), 15% local validation
- Model: 1D-CNN (74,789 parameters)
- 20 rounds, 2 local epochs, all clients in every round
- Compared: Centralized, FedAvg IID, FedAvg Non-IID, FedProx Non-IID (mu = 0.01)

## Results (test set, 1,000 beats, after round 20)
| Setup | Accuracy | Macro F1 | Weighted F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Centralized | 0.945 | 0.584 | 0.943 | 0.874 | 0.596 |
| FedAvg IID | 0.957 | 0.613 | 0.953 | 0.942 | 0.634 |
| FedAvg Non-IID | 0.955 | 0.615 | 0.948 | 0.937 | 0.619 |
| FedProx Non-IID | 0.956 | 0.620 | 0.949 | 0.936 | 0.622 |

All metrics, curves and confusion matrices are in `results/`.

## What the results show
- Accuracy is high, but macro F1 is much lower because the classes are very imbalanced.
- The "Unclassified" class (only 5 test beats) is never predicted correctly.
- The gap between IID and Non-IID is very small here. FedProx is also about the same as FedAvg.
- Centralized training did not act as an upper bound. Its macro F1 was higher at round 5 (0.633)
  than at round 20, which may be overfitting.

## Limitations
- One random seed, so small differences are not meaningful.
- ECG5000 beats come from one patient's recording, so the clients are simulated and the test
  beats are not from new patients.
