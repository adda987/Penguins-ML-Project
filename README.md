#  Palmer Penguins — Exploratory Data Analysis & Machine Learning

This project explores the **Palmer Penguins dataset** using Python, combining data preprocessing, exploratory analysis, and a simple machine learning model.

The objective is to understand species characteristics and evaluate how well physical features can predict body mass.

---

## 📊 Dataset Overview

The dataset contains **344 observations** collected from three islands in Antarctica:

- Torgersen  
- Biscoe  
- Dream  

Species included:
- Adelie  
- Chinstrap  
- Gentoo  

### Measured Features:
- Beak length (mm)
- Beak depth (mm)
- Flipper length (mm)
- Body mass (g)
- Island
- Sex

---

##  Data Preprocessing

The preprocessing pipeline includes:

- Handling missing values  
  - Numerical features → replaced with mean  
  - Categorical feature (sex) → replaced with most frequent value  
- One-Hot Encoding for:
  - Species
  - Island
  - Sex
- Feature scaling before model training  

These steps ensure clean and comparable data for modeling.

---

#  Exploratory Data Analysis

##  Distribution by Island

![Pie](images/pie_island.png)

**Interpretation:**  
Almost half of the penguins originate from Biscoe Island, while Dream Island represents a secondary habitat. Torgersen contributes a smaller share of observations, indicating possible sampling imbalance across regions.

---

##  Body Mass Distribution

![Histogram](images/hist_mass.png)

**Interpretation:**  
Most penguins cluster in a mid-range body mass interval (around 3300–4000g). The relatively compact distribution suggests predictable biological structure within species groups.

---

##  Beak Length vs Beak Depth (by Species)

![Scatter](images/scatter_beak.png)

**Interpretation:**  
Species form distinct clusters in feature space:
- **Adelie** → shorter but deeper beaks  
- **Gentoo** → longer, thinner beaks  
- **Chinstrap** → intermediate measurements  

This visual separation supports the learnability of species-related patterns.

---

##  Correlation Heatmap

![Heatmap](images/heatmap_corr.png)

**Interpretation:**  
A strong positive correlation exists between body mass and flipper length.  
Gentoo penguins show strong positive association with flipper length and inverse relation with beak depth, confirming morphological differentiation.

---

#  Machine Learning Model

A **Linear Regression** model was trained to predict body mass based on the processed features.

### Workflow:
1. Define X (features) and y (target)
2. Train-test split
3. Model training
4. Performance evaluation

###  Model Performance

- MAE  
- MSE  
- RMSE  
- **R² ≈ 0.84**

**Interpretation:**  
An R² score of ~0.84 indicates that the model explains approximately 84% of the variance in penguin body mass, which is a strong result for a baseline regression model.

---

##  How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

---

Andreea S.
