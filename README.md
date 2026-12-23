# IoT-Rare-Attack-Detection
Multiclass IoT Network Intrusion Detection using SMOTE-Tomek and Ensemble Learning

# IoT Attack Detection Roadmap: Tackling Class Imbalance in UNSW-NB15

A machine learning framework designed to solve severe class imbalance in IoT and network intrusion detection systems (IDS). By combining **Pre-Encoding Feature Selection**, **Targeted Majority Undersampling**, and a **Soft Voting Ensemble** (Random Forest, XGBoost, CatBoost), this project significantly boosts the detection rate (**Recall**) of rare cyber threats such as `Worms`, `Shellcode`, `DoS`, and `Analysis`.

---

## 📌 Key Achievements

* **Massive Recall Jump for Rare Threats:**
  * **Worms:** Increased from **42% to 81%** (Soft Voting) and **92%** (XGBoost) — up to **+50% improvement**.
  * **Shellcode:** Achieved **92% Recall** (up from 74%).
  * **DoS:** Improved Recall from **17% to 42%** (more than 2.4× increase).
  * **Analysis:** Raised Recall from **17% to 42% – 57%**.
* **Macro Recall Boost:** Overall Macro Recall jumped from **0.58 to 0.71** (+11% overall gain across all classes).
* **Trade-off Rationale:** A minor 4% decrease in overall accuracy (0.83 → 0.78) dramatically reduces critical False Negatives for high-risk minority attack categories.

---

## 🛠️ Methodology & Architecture

```
               [ Raw UNSW-NB15 Dataset ]
                           │
                           ▼
        [ Data Cleaning & Deduplication ]
                           │
                           ▼
      [ Pre-Encoding XGBoost Feature Selection ] ──► (Drop features < 1% importance)
                           │
                           ▼
             [ OHE & RobustScaler ]
                           │
     ┌─────────────────────┴─────────────────────┐
     ▼                                           ▼
[ Baseline Scenario ]                   [ Proposed Scenario ]
- Imbalanced Raw Distribution           - Targeted Majority Undersampling
- Default Hyperparameters                 (Capped Normal & Exploits at 3,000)
     │                                  - Hyperparameter Optimized Base Models
     └─────────────────────┬─────────────────────┘
                           ▼
             [ Soft Voting Ensemble ] ──► (Random Forest + XGBoost + CatBoost)
```

1. **Data Cleaning:** Removal of duplicates, missing value handling, and dropping non-informative identifiers (`id`).
2. **Pre-Encoding Feature Selection:** Feature importance was evaluated using XGBoost on original features *before* One-Hot Encoding to prevent categorical fragmentation. Attributes with importance strictly below 1% (`< 0.01`) were removed.
3. **Scaling & Encoding:** Applied One-Hot Encoding to categorical variables and `RobustScaler` to numerical attributes to handle traffic bursts and outliers.
4. **Targeted Undersampling (Ablation Setup):** Majority classes (`Normal` and `Exploits`) were capped at 3,000 samples in the training set while retaining all rare attack samples. The test set remained untouched (21,548 samples).
5. **Soft Voting Ensemble:** Probability distributions from Random Forest, XGBoost, and CatBoost were averaged to produce robust decision boundaries.

---

## 📊 Master Experimental Results

The unified table below provides a full comparison of per-class threat detection rates (Recall) across all models, alongside the overall classification metrics evaluated on the 21,548 test samples.

| Class / Overall Metric | Support | Baseline Soft Voting | Proposed RF | Proposed CatBoost | Proposed XGBoost | Proposed Soft Voting | Recall Delta ($\Delta$)* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Analysis** | 319 | 0.17 | 0.36 | 0.53 | 0.57 | 0.42 | **+25.0%** |
| **Backdoor** | 307 | 0.14 | 0.25 | 0.25 | 0.26 | 0.22 | **+8.0%** |
| **DoS** | 761 | 0.17 | 0.47 | 0.39 | 0.42 | 0.42 | **+25.0%** |
| **Exploits** | 3,969 | 0.87 | 0.70 | 0.70 | 0.71 | 0.72 | -15.0% |
| **Fuzzers** | 3,230 | 0.77 | 0.87 | 0.86 | 0.88 | 0.89 | **+12.0%** |
| **Generic** | 836 | 0.83 | 0.86 | 0.84 | 0.86 | 0.86 | **+3.0%** |
| **Normal** | 10,378 | 0.92 | 0.82 | 0.80 | 0.80 | 0.80 | -12.0% |
| **Reconnaissance** | 1,504 | 0.74 | 0.80 | 0.80 | 0.80 | 0.80 | **+6.0%** |
| **Shellcode** | 218 | 0.74 | 0.91 | 0.84 | 0.92 | 0.92 | **+18.0%** |
| **Worms** | 26 | 0.42 | 0.77 | 0.50 | 0.92 | 0.81 | **+39.0%** |
| **Macro Avg (Recall)** | **21,548** | **0.58** | **0.68** | **0.65** | **0.71** | **0.69** | **+11.0%** |
| **Overall Accuracy** | **21,548** | **0.82** | **0.78** | **0.77** | **0.78** | **0.78** | **-4.0%** |
| **Weighted Precision** | **21,548** | **0.83** | **0.85** | **0.84** | **0.85** | **0.85** | **+2.0%** |
| **Weighted F1-Score** | **21,548** | **0.82** | **0.80** | **0.79** | **0.80** | **0.80** | **-2.0%** |

*\*Recall Delta ($\Delta$) compares Proposed Soft Voting Ensemble against Baseline Soft Voting.*

---

## 📁 Repository Structure

```
.
├── data/
│   └── processed/                # Preprocessed dataset pickles (.pkl)
├── figures/                      # Confusion matrix grids & evaluation plots
│   ├── all_models_confusion_matrices.png
│   └── recall_jump_comparison.png
├── reports/                      # CSV reports & master classification summaries
│   ├── overall_metrics_comparison.csv
│   └── master_classification_reports.txt
├── src/
│   ├── 01_preprocess.py          # Data cleaning, feature selection & scaling
│   ├── 02_train_models.py        # Model training & probability exporting
│   └── 03_evaluate_and_report.py # Metric evaluation & figure generation
├── README.md
└── requirements.txt
```

---

## 🚀 Getting Started

### 1. Prerequisites & Installation

Clone the repository and install dependencies:

```bash
git clone <your-repository-url>
cd iot-attack-detection
pip install -r requirements.txt
```

### 2. Execution Order

Run the complete pipeline:

```bash
# 1. Train Baseline and Proposed models (RF, XGBoost, CatBoost, Soft Voting)
python src/02_train_models.py

# 2. Evaluate predictions, generate CSV reports, and export plot figures
python src/03_evaluate_and_report.py
```

---

## 📜 License

This project is licensed under the MIT License.
