# Robust IoMT Intrusion Detection

CS 4371 group project based on the paper *Securing Healthcare with Deep Learning: A CNN-Based Model for Medical IoT Threat Detection*.

This project implements and evaluates two binary intrusion-detection models for medical Internet of Things network traffic:

1. A supervised one-dimensional convolutional neural network (1D CNN).
2. A benign-only Isolation Forest anomaly detector.

Both models classify CICIoMT2024 network-flow records as normal or malicious/suspicious. They are evaluated on the same test records using accuracy, precision, recall, F1 score, false-negative rate, and confusion matrices.

## Research question

How effectively can a supervised 1D CNN and a benign-only Isolation Forest distinguish malicious medical-IoT network traffic from benign traffic?

## Dataset

The project uses a manageable sample of the CICIoMT2024 dataset.

### Training data

| Traffic category | Records |
| --- | ---: |
| Benign | 2,000 |
| ARP Spoofing | 2,000 |
| Recon Port Scan | 2,000 |
| **Total** | **6,000** |

### Test data

| Traffic category | Records |
| --- | ---: |
| Benign | 2,000 |
| ARP Spoofing | 1,744 |
| Recon Port Scan | 2,000 |
| **Total** | **5,744** |

Each record contains 45 numerical network-flow features.

The data loader:

- obtains the traffic category from each CSV filename;
- assigns `0` to benign traffic and `1` to malicious traffic;
- replaces infinite values with missing values;
- fills missing values using medians calculated from the training data;
- fits a `StandardScaler` only on the training data; and
- applies the fitted scaler to both training and test data.

Fitting preprocessing objects only on the training data prevents test-data leakage.

## Models

### 1D CNN

The supervised CNN trains using the network-flow features and their binary labels.

Architecture:

```text
Conv1D (32 filters, kernel size 3)
MaxPooling1D (pool size 2)
Conv1D (64 filters, kernel size 3)
MaxPooling1D (pool size 2)
Flatten
Dense (128 neurons, ReLU)
Dense (1 neuron, sigmoid)
```

Training configuration:

| Setting | Value |
| --- | --- |
| Optimizer | Adam |
| Loss | Binary cross-entropy |
| Epochs | 10 |
| Batch size | 32 |
| Validation proportion | 20% |
| Classification threshold | 0.75 |
| Random seed | 42 |

The CNN outputs:

- a binary prediction (`0` = benign, `1` = malicious); and
- a malicious-traffic probability.

### Isolation Forest

The Isolation Forest is trained using only the 2,000 benign training records. The algorithm receives the 45 traffic features but does not receive attack labels during model fitting.

The labels are used earlier by the data loader to select the benign-only training subset.

Configuration:

| Setting | Value |
| --- | --- |
| Number of estimators | 100 |
| Contamination | `auto` |
| Random seed | 42 |
| CPU jobs | All available cores |

The Isolation Forest outputs:

- a binary prediction (`0` = normal, `1` = suspicious); and
- an anomaly score, where a higher value indicates more unusual traffic.

A suspicious prediction is not proof of a previously unknown attack. It indicates traffic that differs from the learned benign pattern and may require investigation.

## Verified results
The following metrics are from one verified clean-sample run using Python 3.12.10 and TensorFlow 2.21.0. CNN results may vary slightly between runs because deterministic TensorFlow operations are not enabled. For example, a second complete run produced 93.00% CNN accuracy compared with 93.19% in the run reported below.

The complete pipeline was executed using Python 3.12.10 and TensorFlow 2.21.0.

| Metric | CNN | Isolation Forest |
| --- | ---: | ---: |
| Accuracy | **93.19%** | 86.82% |
| Precision | **98.58%** | 91.54% |
| Recall | **90.87%** | 87.90% |
| F1 score | **94.57%** | 89.69% |
| False-negative rate | **9.13%** | 12.10% |
| True negatives | **1,951** | 1,696 |
| False positives | **49** | 304 |
| False negatives | **342** | 453 |
| True positives | **3,402** | 3,291 |

The CNN performed better on every reported metric. It detected 3,402 of the 3,744 malicious test records and produced 49 false alarms.

<img width="750" height="600" alt="image" src="https://github.com/user-attachments/assets/e9ee5769-15d0-4a26-ae21-57387f1c30c6" />

The Isolation Forest detected 3,291 malicious records without fitting on labeled attack examples, but it missed 453 attacks and produced 304 false alarms.

<img width="750" height="600" alt="image" src="https://github.com/user-attachments/assets/865a4d94-5a9c-4721-8119-0685e917d89a" />

## Requirements

The complete pipeline was verified with:

- Windows 11
- Python 3.12.10
- TensorFlow 2.21.0

Install the exact Python dependencies from `requirements.txt`.

## Setup

Clone the repository and open its root directory:

```powershell
git clone https://github.com/Computer-Security-2026/robust-iomt-intrusion-detection.git
cd robust-iomt-intrusion-detection
```

Create a virtual environment:

```powershell
py -3.12 -m venv .venv
```

Activate it in PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

Upgrade `pip` and install the dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Confirm the Python and TensorFlow versions:

```powershell
python --version
python -c "import tensorflow as tf; print(tf.__version__)"
```

## Running the complete pipeline

Run all commands from the repository root.

### 1. Train and run the CNN

```powershell
python -m src.cnn_model
```

Generated files:

```text
results/cnn_predictions.npy
results/cnn_probabilities.npy
```

### 2. Train and run the Isolation Forest

```powershell
python -m src.isolation_forest
```

Generated files:

```text
results/isolation_forest_predictions.npy
results/isolation_forest_scores.npy
```

### 3. Evaluate both models

```powershell
python -m src.evaluation
```

Generated files:

```text
results/metrics.csv
results/cm_cnn.png
results/cm_isolation_forest.png
```

The prediction arrays must contain the same number of records and remain in the same row order as `y_test`. The evaluation module checks their lengths before calculating the metrics.

### 4. Run the automated tests

```powershell
python -m pytest tests -v
```

Verified test result:

```text
9 passed
```

The tests verify:

- the expected 45 input features;
- binary label values;
- removal of invalid feature values;
- held-out attack filtering behavior;
- benign-only training selection;
- attack-name extraction;
- Isolation Forest prediction format;
- anomaly-score behavior; and
- rejection of empty training data.

## Repository structure

```text
.
|-- AI_AUDIT.md
|-- README.md
|-- requirements.txt
|-- data/
|   |-- README.md
|   `-- sample/
|       |-- train/
|       `-- test/
|-- src/
|   |-- __init__.py
|   |-- data_loader.py
|   |-- cnn_model.py
|   |-- isolation_forest.py
|   `-- evaluation.py
|-- tests/
|   |-- test_data_loader.py
|   `-- test_isolation_forest.py
`-- results/
    |-- README.md
    |-- cnn_predictions.npy
    |-- cnn_probabilities.npy
    |-- isolation_forest_predictions.npy
    |-- isolation_forest_scores.npy
    |-- metrics.csv
    |-- cm_cnn.png
    `-- cm_isolation_forest.png
```

Generated result files may be excluded from Git and recreated by running the pipeline.

## Team contributions

| Team member | Primary contribution |
| --- | --- |
| Sapnil Basnet | Paper review, verification, coordination, and project integration |
| Joseph Andrews | Dataset loading, labeling, cleaning, scaling, and holdout support |
| Andres Rosso | 1D CNN implementation, training, prediction, and output generation |
| Danah Alqahtani | Isolation Forest implementation, anomaly scores, output generation, and automated tests |
| Karen Nyadu | Evaluation metrics, confusion matrices, and results generation |

## Reproducibility

The project sets seed `42` for sampling, NumPy, TensorFlow, the train/validation split, and Isolation Forest. However, deterministic TensorFlow operations are not enabled, so CNN results can vary slightly between runs and machines. The results table represents one verified sample run rather than guaranteed identical output.

For every reported run, record:

- Python and package versions;
- dataset files;
- preprocessing choices;
- train/test split;
- model settings;
- classification threshold;
- random seed; and
- commands used.

AI-generated code or documentation is treated as unverified until it has been reviewed and tested. Material AI assistance is recorded in [`AI_AUDIT.md`](AI_AUDIT.md).

## Limitations

- The experiment uses a small sample containing only two attack categories.
- The reported task is binary classification, not attack-family identification.
- The reported run used the clean sample split and did not test controlled feature corruption or a held-out attack.
- Therefore, the results do not demonstrate confirmed unknown-attack detection.
- The Isolation Forest uses labels during preprocessing to select benign training records, although model fitting itself is unsupervised.
- The CNN uses a fixed threshold of 0.75 that was not extensively optimized.
- The models were evaluated on dataset records, not live hospital traffic.
- The system has not been deployed in a hospital or connected to real medical devices.
- Results from this sample should not be generalized to every IoMT device or attack type.

## Source material

- Paper: *Securing Healthcare with Deep Learning: A CNN-Based Model for Medical IoT Threat Detection*
- [Original paper implementation](https://github.com/alirezamohamadiam/Securing-Healthcare-with-Deep-Learning-A-CNN-Based-Model-for-medical-IoT-Threat-Detection)
- Dataset: CICIoMT2024
- **Foundational dataset paper:** [Dadkhah et al. (2024), *CICIoMT2024: A benchmark dataset for multi-protocol security assessment in IoMT*](https://doi.org/10.1016/j.iot.2024.101351). Mohamadi et al. cite this work as reference [15] and use its dataset.
- **Follow-up study:** [Doménech et al. (2025), *Evaluating and enhancing intrusion detection systems in IoMT: The importance of domain-specific datasets*](https://doi.org/10.1016/j.iot.2025.101631). The authors cite Mohamadi et al. as reference [40], discuss their CNN results and metric weighting, and compare general IoT and medical IoT datasets.
