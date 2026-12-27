# Convex Optimization and Math for Linear Models
**Author:** B Chandu Chowdary, M.Tech (NIT)
---

## Folder Structure
Final/
├── Exe_Notebooks/  
│   ├── Equations/  
│   ├── preprocessed_df.pkl  
│   ├── Question_1.ipynb  
│   ├── Question_2.ipynb  
│   ├── Question_2F.ipynb  
│   └── Question_3.ipynb  
├── HTML_Scripts/  
└── PDFS/  

---

# California Housing (Linear Regression)

## Summary
- Target: MedHouseVal  
- Methods: Linear Regression + Ridge  
- Features: Polynomial + interaction terms  
- Training: Batch GD and Mini-Batch GD  

## Top Features
- Medinc_log²  
- spatial_proximity_score²  
- Medinc_log × AveRooms  
- Medinc_log × Population  
- AveRooms × spatial_proximity_score  

## Performance
- Best R² ≈ 0.68  
- Mini-Batch (10%) performs best  
- Simplified 3-feature model also reaches R² ≈ 0.68  

---

# Polynomial + LASSO Regression

## Results
- MSE: 5.6105  
- R²: –3.2135  

## Interpretation
- Polynomial expansion did not help  
- LASSO removed most features → underfitting  
- Worse than mean prediction  

---

# Breast Cancer – Logistic Regression

## Model
- Logistic Regression with L2 penalty  
- Solvers: GD, SGD, Mini-Batch (32, 64), SAGA  

## 5-Fold CV Accuracy
- GD: 0.9469  
- SGD: 0.9646  
- Mini-Batch 32/64: 0.9558  
- SAGA: 0.9558  

## Train vs Test Loss
- Very small gap → minimal overfitting  

## Lambda (λ) Effect
- Smaller λ → slightly higher accuracy  
- Larger λ → more regularization  

---

---

## Interpreting the reported experiments

The results in this repository are experiment-specific and intentionally include a failed model configuration. In particular, the polynomial + LASSO result (MSE 5.6105, R² −3.2135) is worse than the mean-prediction baseline on the evaluated split; it is evidence of a poor configuration/fit, not a successful model. The California Housing result (R² ≈ 0.68) and Breast Cancer cross-validation results belong to different datasets and tasks and must not be compared as if they measured the same objective.

For each experiment, distinguish training objective from held-out evaluation, state the split or cross-validation protocol, and report the regularization convention consistently (for example, whether λ multiplies the penalty directly or is represented as its inverse). A negative test R² is possible and means the model performs worse than predicting the test-set target mean; it is not a software error by itself.

This repository is a collection of mathematical and computational experiments/notebooks, not a single deployed model. The folder names and notebook outputs are the source of truth for the individual exercises.

---

## Visual workflow

```mermaid
flowchart TB
    subgraph REG["California Housing · regression experiments"]
      A["Housing data"] --> B["Feature construction<br/>Polynomial + interactions"]
      B --> C["Linear / Ridge objectives"]
      C --> D["Batch GD and Mini-batch GD"]
      D --> E(["Held-out R² comparison"])
    end
    subgraph LASSO["Polynomial + LASSO experiment"]
      F["Expanded feature matrix"] --> G["L1-regularized objective"]
      G --> H["Sparse coefficient fit"]
      H --> I(["MSE and R² interpretation"])
    end
    subgraph LOGIT["Breast Cancer · logistic regression"]
      J["Prepared binary-classification data"] --> K["L2-regularized logistic objective"]
      K --> L["GD · SGD · Mini-batch · SAGA"]
      L --> M(["5-fold CV and train/test loss"])
    end
    classDef data fill:#e8f1ff,stroke:#356ac3,color:#142b4d
    classDef transform fill:#f1eaff,stroke:#7952b3,color:#30204b
    classDef optimize fill:#fff2d9,stroke:#b7791f,color:#4a3210
    classDef result fill:#e6f5ed,stroke:#27835a,color:#153d2b
    class A,F,J data
    class B transform
    class C,D,G,H,K,L optimize
    class E,I,M result
```

The three lanes are separate dataset/objective experiments. Their scores measure different tasks and must not be compared as one leaderboard.
