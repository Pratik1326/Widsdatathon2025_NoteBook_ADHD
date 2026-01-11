# WiDS Datathon 2025 - ADHD Classification Notebook

## 🎯 Project Overview

This repository contains the notebook for the **Women in Data Science (WiDS) Datathon 2025** focused on ADHD outcome classification using functional brain connectivity data and metadata.

### Challenge Description

The goal is to predict:
- **Sex_F**: Biological sex classification
- **ADHD_Outcome**: ADHD diagnosis outcome

Using:
- Functional connectome matrices (brain connectivity data)
- Quantitative metadata
- Categorical metadata

## 📁 Repository Structure

```
.
├── Model_Test_5.ipynb          # Main classification notebook
├── requirements.txt            # Python dependencies
├── .gitignore                  # Git ignore file
└── README.md                   # This file
```

## 🛠️ Technologies Used

- **Python 3.8+**
- **Machine Learning**: scikit-learn, XGBoost, LightGBM, CatBoost
- **Data Processing**: pandas, numpy
- **Imbalanced Learning**: imbalanced-learn (SMOTE)
- **Feature Engineering**: PCA, Variance Threshold
- **Model Ensemble**: Stacking & Voting Classifiers

## 🚀 Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

### Data Setup

1. Download the WiDS 2025 competition data
2. Place data files in: `C:\Users\pratik\Downloads\widsdatathon2025`
   - `TRAIN_NEW/` - Training datasets
   - `TEST/` - Test datasets

### Running the Notebook

1. Open `Model_Test_5.ipynb` in Jupyter Notebook or VS Code
2. Run all cells sequentially
3. Predictions will be saved to the submissions folder

## 📊 Model Pipeline

1. **Data Loading**: Load connectome matrices and metadata
2. **Feature Engineering**: 
   - Variance threshold filtering
   - PCA dimensionality reduction
   - Feature combination
3. **Balancing**: SMOTE-Tomek for handling class imbalance
4. **Classification**: 
   - Separate models for Sex_F and ADHD_Outcome
   - Ensemble methods (Stacking, Voting)
   - Cross-validation with StratifiedKFold
5. **Prediction**: Generate submission file

## 🏆 Results

The notebook implements an advanced ensemble approach combining:
- CatBoost
- LightGBM
- XGBoost
- Logistic Regression (meta-learner)

## 📝 Notes

- Data files are excluded from the repository due to size constraints
- Submissions are saved to: `C:\Users\pratik\Downloads\widsdatathon2025\submissions`

## 👤 Author

**Pratik**

## 📄 License

This project is created for the WiDS Datathon 2025 competition.

## 🔗 Links

- [WiDS Datathon 2025](https://www.widsconference.org/datathon.html)
- [Competition Page](https://www.kaggle.com/competitions/widsdatathon2025)

---

*Last Updated: January 2026*
