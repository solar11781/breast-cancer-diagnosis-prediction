# Breast Cancer Diagnosis Prediction

This project explores the use of **Decision Tree models** to predict breast cancer diagnosis based on biomedical features. It involves **data preprocessing**, **exploratory data analysis (EDA)**, **feature engineering**, and **model comparison** to identify the most effective approach for accurate predictions.

Dataset: [Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)

1. **Data Preparation**

   - Converted the diagnosis label to numeric (`M` → 1, `B` → 0).
   - Dropped non-informative identifiers (e.g., `ID`).

2. **Exploratory Data Analysis (EDA)**

   - Identified the strongest predictors of diagnosis: `radius1`, `perimeter1`, `area1`, `concavity1`, `concave_points1`.
   - Observed low–moderate inter-feature correlations among the remaining variables, motivating composite features.
   - Cluster structure suggested 2–3 natural groupings in the data.

3. **Feature Engineering & Selection**

   - Reduced redundancy by keeping only the **10 mean** features (dropped _standard error_ and _worst_ fields).
   - Built **composite features** by combining low‑correlation predictors with high‑correlation ones.
   - Removed features providing negligible information (e.g., `fractal_dimension1`).

4. **Modeling**

   - Trained **five Decision Tree models** on different feature sets.
   - Used a **70/30** train/test split.
   - Evaluated with **accuracy** and confusion‑matrix‑based diagnostics.

5. **Results (Accuracy on Test Set)**
   | Model | Feature Set | Accuracy |
   |------:|--------------------------------|:--------:|
   | 1 | Baseline features | 89.47% |
   | 2 | Normalized features | 88.89% |
   | 3 | Baseline + composite features | 88.89% |
   | 4 | **Selected features only** | **91.23%** |
   | 5 | Normalized + selected | 89.47% |

   **Takeaways**

   - The **Selected features** set (Model 4) performed best, indicating that removing irrelevant/redundant variables improved generalization.
   - **Normalization** had minimal effect on the Decision Tree in this context.
   - The initial composite features did not outperform the simpler selected‑feature set.

## Installation & Usage

1. **Clone the repository**

   ```bash
   git clone https://github.com/solar11781/breast-cancer-diagnosis-prediction.git
   cd breast-cancer-diagnosis-prediction
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   - Open `breast-cancer-diagnosis-prediction.ipynb` in Jupyter Notebook or VS Code.
   - Execute cells to view EDA, modeling, and evaluation.
