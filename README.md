# Network Intrusion Detection — TON_IoT ML Project

**Google drive link:** https://drive.google.com/drive/folders/1GQWczw27WD-Lkp-96Mw1ahkac7DuiDi1?usp=drive_link

## Project Overview
This project implements a binary classification workflow to detect malicious network traffic (Network Intrusion Detection) using Zeek network flow logs from the **TON_IoT Network Dataset**.

- **Target Variable**: `label` (`0` = Normal traffic, `1` = Attack traffic)
- **Objective**: Preprocess the data without leakage, benchmark against a majority-class baseline, train and lightly tune 5 distinct ML classifiers, and compare their performance on a held-out test set.

## Dataset Details
- **File**: `train_test_network.csv`
- **Source**: UNSW Canberra Cyber Range Lab — [TON_IoT Datasets](https://research.unsw.edu.au/projects/toniot-datasets)
- **Raw Dimensions**: 211,043 rows × 44 columns (50,000 Normal / 161,043 Attack; 20,569 exact duplicate rows)
- **After Cleaning**: 190,474 unique rows × **23 input features** (16 numeric, 7 categorical) + 1 target (`label`)
- **Key Features Kept**:
  - **Numeric (16)**: `src_port`, `dst_port`, `duration`, `src_bytes`, `dst_bytes`, `missed_bytes`, `src_pkts`, `src_ip_bytes`, `dst_pkts`, `dst_ip_bytes`, `dns_qclass`, `dns_qtype`, `dns_rcode`, `http_request_body_len`, `http_response_body_len`, `http_status_code`
  - **Categorical (7)**: `proto`, `service`, `conn_state`, `dns_AA`, `dns_RD`, `dns_RA`, `dns_rejected`
- **Columns Dropped**: `type` (multiclass attack label — direct target leak), `src_ip` and `dst_ip` (lab-specific IP identifiers), `dns_query` (high-cardinality text), and protocol-specific SSL/HTTP/Weird string columns with >95% `"-"` (missing/N/A) values.
- **Train / Test Split**: Stratified **70% train (133,331 rows) / 30% test (57,143 rows)** with `random_state=42` (attack rate: 77.93% in both splits).

## Project Structure
```text
.
├── ML_Project.ipynb          # Complete end-to-end notebook (EDA, preprocessing, modeling, evaluation)
├── train_test_network.csv    # TON_IoT network flow dataset
├── requirements.txt          # Minimal Python dependencies
├── pyproject.toml            # uv project configuration
├── uv.lock                   # Locked dependency versions for uv
└── README.md                 # Project documentation
```

## Setup & Installation

### Option 1: Using `pip` and `venv`
```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

### Option 2: Using `uv`
```bash
uv sync
```

## How to Run
1. Activate your virtual environment (`.venv`).
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook ML_Project.ipynb
   ```
3. In Jupyter, select **Kernel → Restart & Run All** to execute the full workflow from top to bottom.

To execute the notebook headlessly from the terminal and save outputs in place:
```bash
jupyter nbconvert --to notebook --execute --inplace ML_Project.ipynb
```

## Models & Workflow Summary
1. **Data Loading & EDA**: Inspects shape, data types, `"-"` missing placeholders, duplicates, class distribution, attack-type breakdown, `log1p` feature box plots, and a numeric correlation heatmap.
2. **Leak-Free Preprocessing**: Deduplicates data, drops leaky/empty columns, performs a stratified 70/30 split, and fits a `ColumnTransformer` strictly inside each model `Pipeline`:
   - Numeric: `SimpleImputer(strategy="median")` → `StandardScaler()`
   - Categorical: `SimpleImputer(strategy="constant", fill_value="missing")` → `OneHotEncoder(handle_unknown="ignore", sparse_output=False)`
3. **Baseline**: `DummyClassifier(strategy="most_frequent")`.
4. **5 Tuned Models** (3-fold `GridSearchCV` optimizing `f1`):
   - **Logistic Regression**: tuned `C` (`[0.1, 1.0, 10.0]`) → best `C=1.0`
   - **Gaussian Naive Bayes**: tuned `var_smoothing` (`[1e-9, 1e-6, 1e-3]`) → best `var_smoothing=0.001`
   - **Decision Tree**: tuned `max_depth` (`[10, 20, None]`), `min_samples_leaf` (`[1, 5]`) → best `max_depth=20, min_samples_leaf=1`
   - **Random Forest** (`n_estimators=60`): tuned `max_depth` (`[15, None]`), `min_samples_leaf` (`[1, 5]`) → best `max_depth=None, min_samples_leaf=1`
   - **HistGradientBoosting**: tuned `learning_rate` (`[0.05, 0.1]`), `max_depth` (`[8, None]`) → best `learning_rate=0.1, max_depth=None`

## Key Results

### Test Set Performance (57,143 rows)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | 0.9984 | 0.9989 | 0.9991 | 0.9990 | 0.9999 |
| **HistGradientBoosting** | 0.9981 | 0.9985 | 0.9990 | 0.9988 | 1.0000 |
| **Decision Tree** | 0.9975 | 0.9982 | 0.9987 | 0.9984 | 0.9959 |
| **Logistic Regression** | 0.9826 | 0.9883 | 0.9893 | 0.9888 | 0.9938 |
| **Gaussian Naive Bayes** | 0.9133 | 0.9267 | 0.9651 | 0.9455 | 0.9723 |
| **Baseline (Dummy)** | 0.7793 | 0.7793 | 1.0000 | 0.8760 | 0.5000 |

### Top 10 Influential Features (Random Forest Gini Importance)
1. `num__src_pkts` (0.1038)
2. `cat__proto_udp` (0.1005)
3. `num__src_ip_bytes` (0.0818)
4. `cat__dns_rejected_F` (0.0770)
5. `cat__proto_tcp` (0.0609)
6. `cat__service_dns` (0.0501)
7. `num__dst_port` (0.0491)
8. `cat__conn_state_S0` (0.0446)
9. `num__dst_ip_bytes` (0.0391)
10. `num__duration` (0.0370)
