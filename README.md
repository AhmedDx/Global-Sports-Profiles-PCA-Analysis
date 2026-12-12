# 🌍 Exploratory Multivariate Analysis of Global Sports Profiles

<p align="center">
  <img src="https://img.shields.io/badge/SIMCA-18.2-6C3483?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Analysis-PCA-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Countries-73-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Sports-16-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Research-informational?style=for-the-badge" />
</p>

<p align="center">
  **Discovering Global Sports Patterns Through Multivariate Data Analysis**
</p>

---

## 📌 Overview

This project presents an exploratory multivariate analysis of global sports profiles using **SIMCA 18.2**.

The study investigates how countries differ in their sports characteristics and explores the relationships between various sports using **Principal Component Analysis (PCA)**.

A dataset containing **73 countries and 16 sports variables** was analyzed to identify regional patterns, similarities between countries, relationships among sports, and potential outliers.

The analysis focuses on transforming complex multivariate data into meaningful visual representations that make global sports patterns easier to understand and interpret.

## 🎯 Project Objectives

- 🔹 Apply Principal Component Analysis (PCA) to global sports data.
- 🔹 Reduce the dimensionality of 16 sports variables.
- 🔹 Identify similarities and differences between countries.
- 🔹 Explore regional patterns in sports profiles.
- 🔹 Investigate relationships between different sports.
- 🔹 Evaluate model quality using explained variance.
- 🔹 Detect potential outliers using Hotelling's T² diagnostics.
- 🔹 Develop an integrated interpretation of global sports profiles.

## 🛠️ Software & Technologies

| Tool | Purpose |
|---|---|
| SIMCA 18.2 | Multivariate data analysis |
| PCA | Dimensionality reduction |
| Score Plot | Country grouping and pattern identification |
| Loading Plot | Sports variable interpretation |
| Hotelling's T² | Outlier diagnostics |

## 📊 Dataset Description

The dataset consists of:

| Parameter | Description |
|---|---|
| Observations | 73 Countries |
| Variables | 16 Sports |
| Classification | 6 World Regions |
| Software | SIMCA 18.2 |
| Analysis Method | PCA-X |
| Principal Components | PC1 and PC2 |

### 🏅 Sports Variables

The analysis includes 16 sports:

1. Athletics
2. Baseball
3. Basketball
4. Cricket
5. Diving
6. Golf
7. Handball
8. Ice Hockey
9. Rugby
10. Soccer
11. Squash
12. Swimming
13. Table Tennis
14. Tennis
15. Volleyball
16. Weightlifting

### 🌎 Geographical Classification

Countries are classified into six geographical regions:

- 🇪🇺 Europe
- 🌏 Asia
- 🌍 Africa
- 🇺🇸 North America
- 🌎 South America
- 🌊 Oceania

Regional classification is used to color and interpret the visualizations rather than to fit separate PCA models.

## ⚙️ Methodology

The project follows a structured multivariate analysis workflow:

**1. Data Preparation**

Importing the dataset into SIMCA and defining the sports variables as X-variables.

**2. PCA Model Development**

Creating a PCA-X model containing all 73 countries and 16 sports variables.

**3. Model Evaluation**

Examining the explained variance of the first two principal components.

**4. Score Plot Analysis**

Investigating similarities and differences between countries based on their PCA scores.

**5. Loading Plot Analysis**

Identifying the sports contributing to the variation represented by each principal component.

**6. Outlier Detection**

Using Hotelling's T² diagnostics to examine unusual observations and assess their distance from the model center.

**7. Integrated Interpretation**

Combining score plots, loading plots, and diagnostic results to understand global sports patterns.

## 📈 Results & Visualizations

### 1. PCA Model Summary

The developed PCA model explains **58.5% of the total variance** using two principal components.

| Component      | Explained Variance |
| -------------- | -----------------: |
| PC1            |              41.3% |
| PC2            |              17.2% |
| **Cumulative** |          **58.5%** |

### 2. Score Plot – Global Sports Profiles

The score plot illustrates the distribution of 73 countries according to their first two principal component scores.

Countries located close to each other have similar sports profiles within the analyzed dataset.

\<p align="center">   \<img src="Scores.png" width="90%" alt="PCA Score Plot - Global Sports Profiles"> \</p>

### 3. Loading Plot – Sports Contributions

The loading plot illustrates the contribution and direction of the 16 sports variables within the PCA model.

**Key observations:**

- Swimming, Tennis, Diving, and Table Tennis have strong positive loadings on PC1.
- Cricket, Squash, Rugby, and Golf contribute positively to PC2.
- Volleyball, Soccer, Basketball, and Handball contribute negatively to PC2.

\<p align="center">
&#x20; \<img src="Loadings.png" width="90%" alt="PCA Loading Plot">
\</p>

### 4. Hotelling's T² – Outlier Diagnostics

Hotelling's T² was used to evaluate observations and identify potentially unusual country profiles.

Two diagnostic confidence limits were considered:

- 95% Confidence Limit.
- 99% Confidence Limit.

No observation exceeded the 99% critical limit.

**Line Plot:**

\<p align="center">
&#x20; \<img src="Hotelling%27s.png" width="90%" alt="Hotelling's T2 Line Plot">
\</p>

**Column Plot:**

\<p align="center">
&#x20; \<img src="Hotelling%27s%28Column-Plot%29.png" width="90%" alt="Hotelling's T2 Column Plot">
\</p>

### 5. Integrated Analysis

The combined interpretation of PCA scores and loadings reveals regional, cultural, and historical patterns in global sports profiles.

The results indicate that countries exhibit different combinations of sports characteristics rather than being randomly distributed across the PCA space.\</summary>\</p>

## 🔍 Key Findings

| Finding | Result |
|---|---|
| Total Countries | 73 |
| Sports Variables | 16 |
| Principal Components | 2 |
| PC1 Variance | 41.3% |
| PC2 Variance | 17.2% |
| Total Explained Variance | 58.5% |
| Strong Outliers | None above the 99% limit |

### Main Insights

- 🌍 Countries demonstrate recognizable regional patterns in their sports profiles.
- 📊 PC1 represents a general variation across most sports.
- 🏏 PC2 highlights differences between groups of sports with contrasting loadings.
- 📈 PCA provides a useful visual representation of complex sports data.
- 🔎 Hotelling's T² diagnostics indicate no strong outliers according to the 99% threshold.

## 📂 Project Structure

```text
Global-Sports-Profiles-PCA-Analysis/
│
├── README.md
│
├── Dataset/
│
├── SIMCA_Project/
│
├── Results/
│   ├── Score_Plot/
│   ├── Loading_Plot/
│   └── Hotellings_T2/
│
├── Figures/
│
└── Documentation/
```

## 🏁 Conclusion

This project demonstrates how Principal Component Analysis can be used to explore complex global sports data and reveal meaningful relationships between countries and sports variables.

Using SIMCA 18.2, the analysis successfully reduced 16 sports variables into two principal components explaining 58.5% of the total variance.

The combination of Score Plots, Loading Plots, and Hotelling's T² diagnostics provides an integrated understanding of global sports profiles and their underlying patterns.

---

## 👨‍💻 Author

**Ahmed Mohamed Ahmed**

Mechatronics Engineering Department

Egyptian Academy for Engineering & Advanced Technology

**Course:** SCADA and Automation Systems – MEC 483

## 📚 References

- Jolliffe, I. T. (2002). *Principal Component Analysis*, 2nd Edition. Springer.
- Abdi, H., & Williams, L. J. (2010). Principal component analysis. *WIREs Computational Statistics*.
- Bro, R., & Smilde, A. K. (2014). Principal component analysis. *Analytical Methods*.
- Eriksson, L. et al. (2013). *Multi- and Megavariate Data Analysis*.
- Sartorius. (2026). *SIMCA Multivariate Data Analysis Software, Version 18.2*.

---

<p align="center">
  **📊 Data • 🔬 Analysis • 🌍 Discovery**
</p>

<p align="center">
  *Exploring the hidden patterns behind global sports profiles.*
</p>
