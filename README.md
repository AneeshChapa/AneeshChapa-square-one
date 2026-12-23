# IITG.ai Square One Task — Chess Elo Prediction

- **Name:** <Your Full Name>
- **Roll Number:** <Your Roll Number>

## Overview (Task 1)
Predicting White and Black player Elo ratings purely from chess move sequences (`moves_uci`, `moves_san`) without external/pretrained models or chess engines (e.g., Stockfish).

- **Validation Baseline (V1):** `209.65` MAE (29 basic features + default LightGBM)
- **Final Ensemble (V9):** **`158.10` MAE** (`-51.55` improvement)
- **Model Blend:** `0.5 × LightGBM + 0.1 × XGBoost + 0.4 × CatBoost` on **106 leak-free features**:
  - Summary & timing/phase features
  - 20 opening `TruncatedSVD` components
  - 10 leak-free 5-fold OOF `Ridge` stacking features (UCI, SAN, combined 240k-vocab with `alpha=6.0`, and White/Black side-split)
  - 39 deterministic `python-chess` board-state geometry snapshots (material balance, hanging pieces, doubled pawns, center control, mobility)

## Repository Structure
```text
your-github-username-square-one/
├── task1/
│   ├── submission.csv
│   ├── solution.ipynb
│   └── requirements.txt
└── README.md
```

## How to Reproduce & Generate `submission.csv`
1. Create and activate a virtual environment from the root folder:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
2. Install the required packages:
   ```powershell
   pip install -r task1/requirements.txt
   ```
3. Place `train.csv`, `test.csv`, and `sample_submission.csv` inside the `task1/` folder (ignored by `.gitignore`).
4. Open `task1/solution.ipynb` in VS Code, select the `.venv` kernel (top-right), and click **Run All**.
5. The final cell automatically runs the blend-weight grid search, verifies row count and zero NaN/Inf values, and saves **`task1/submission.csv`**.