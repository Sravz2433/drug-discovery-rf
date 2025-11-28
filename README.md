# Computational Drug Discovery for RUNX1 (CHEMBL2093862)

This repository focuses on predicting ligand bioactivity against **RUNX1**, a transcription factor associated with leukemia and other cancers. Using bioactivity data from **ChEMBL**, the project builds machine-learning regression models — primarily a **Random Forest Regressor** — to estimate compound **pIC50** values.

---

## 🔍 Objective
Develop a reproducible ML pipeline that:
- Retrieves and processes RUNX1 bioactivity data.
- Computes molecular descriptors and fingerprints.
- Trains and evaluates regression models for pIC50 prediction.
- Identifies important features contributing to RUNX1 inhibition.

---

## 📂 Workflow

### 1. Data Retrieval  
- Download bioactivity data for **RUNX1 (CHEMBL2093862)** from ChEMBL.
- Filter for IC50 measurements and clean missing or duplicate entries.

### 2. Descriptor & Fingerprint Generation  
- Use **RDKit** to compute:
  - Physicochemical descriptors  
  - Molecular fingerprints (e.g., Morgan/ECFP)  
- Standardize chemical structures before descriptor calculation.

### 3. Model Development  
- Build regression models using:
  - **Random Forest Regressor (Primary)**
  - (Optional) Linear Regression, SVR, XGBoost for comparison  
- Implement hyperparameter tuning and cross-validation.

### 4. Evaluation  
- Performance metrics:
  - **RMSE**
  - **MAE**
  - **R² Score**
- Generate predicted vs. actual scatter plots.
- Extract feature importance from the trained Random Forest model.

### 5. Deployment  
- Save the trained model.
- Provide scripts for predicting activity of new compounds using SMILES strings.

---

## 🧪 Technologies Used
- **Python**
- **RDKit**
- **pandas**, **numpy**
- **scikit-learn**
- **matplotlib**, **seaborn**

---

## 📘 Applications
- Early-stage hit identification for RUNX1 inhibition  
- Ligand prioritization in drug discovery pipelines  
- SAR (Structure–Activity Relationship) exploration  

---

## 📁 Repository Structure
```
├── data/
├── notebooks/
├── src/
│ ├── descriptors.py
│ ├── model.py
│ └── utils.py
├── results/
└── README.md
```

---

## 📜 License
This project is released under the MIT License.

---

## 👤 Author
**Sravya Sri Mallampalli**

---

