# 🌍 Exploratory Multivariate Analysis of Global Sports Profiles

<p align="center">
  <img src="https://img.shields.io/badge/SIMCA-18.2-6C3483?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Method-PCA-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Countries-73-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Sports-16-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <b>Discovering Global Sports Patterns Through Multivariate Data Analysis</b>
</p>

---

## 📑 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Project Objectives](#-project-objectives)
- [🛠️ Software & Technologies](#️-software--technologies)
- [📊 Dataset Description](#-dataset-description)
- [⚙️ Methodology](#️-methodology)
- [📈 Results & Visualizations](#-results--visualizations)
- [🔍 Key Findings](#-key-findings)
- [📂 Repository Contents](#-repository-contents)
- [🏁 Conclusion](#-conclusion)
- [👨‍💻 Author](#-author)
- [📚 References](#-references)

---

## 📌 Overview

This project presents an exploratory multivariate analysis of global sports profiles using **SIMCA 18.2**.

The study investigates how countries differ in their sports characteristics and explores the relationships between various sports using **Principal Component Analysis (PCA)**.

A dataset containing **73 countries and 16 sports variables** was analyzed to identify regional patterns, similarities between countries, relationships among sports, and potential outliers.

The analysis transforms complex multivariate data into meaningful visual representations, providing a clearer understanding of global sports patterns.

## 🎯 Project Objectives

The main objectives of this project are:

- 🔹 Apply Principal Component Analysis (PCA) to global sports data.
- 🔹 Reduce the dimensionality of 16 sports variables.
- 🔹 Identify similarities and differences between countries.
- 🔹 Explore geographical patterns in national sports profiles.
- 🔹 Investigate relationships between different sports.
- 🔹 Evaluate model quality using explained variance.
- 🔹 Detect potential outliers using Hotelling's T² diagnostics.
- 🔹 Develop an integrated interpretation of global sports profiles.

## 🛠️ Software & Technologies

| Tool / Technique | Purpose |
|---|---|
| SIMCA 18.2 | Multivariate data analysis |
| PCA-X | Principal Component Analysis |
| Score Plot | Country grouping and pattern identification |
| Loading Plot | Sports variable interpretation |
| Hotelling's T² | Outlier diagnostics |

## 📊 Dataset Description

The dataset consists of 73 observations representing countries, described by 16 sports variables.

### Dataset Summary

| Parameter | Description |
|---|---|
| Observations | 73 Countries |
| Variables | 16 Sports |
| Classification | 6 World Regions |
| Software | SIMCA 18.2 |
| Model Type | PCA-X |
| Components Displayed | PC1 and PC2 |

### 🏅 Sports Variables

The analysis includes the following 16 sports:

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

Regional classification is used to color and interpret the visualizations. It is not used to fit separate PCA models.

## ⚙️ Methodology

The project follows a structured multivariate analysis workflow.

### 1️⃣ Data Preparation

The dataset was imported into SIMCA 18.2, with the 16 sports variables defined as X-variables and the 73 countries as observations.

### 2️⃣ PCA Model Development

A single PCA-X model containing all observations was developed to investigate the overall variation within the dataset.

### 3️⃣ Model Evaluation

The first two principal components were examined to evaluate the amount of variance explained by the model.

### 4️⃣ Score Plot Analysis

The Score Plot was used to investigate similarities and differences between countries based on their PCA scores.

### 5️⃣ Loading Plot Analysis

The Loading Plot was used to identify the sports contributing to the variation represented by each principal component.

### 6️⃣ Outlier Detection

Hotelling's T² diagnostics were used to evaluate unusual observations and examine their distance from the model center.

### 7️⃣ Integrated Interpretation

The results from the Score Plot, Loading Plot, and Hotelling's T² diagnostics were combined to develop an overall interpretation of global sports profiles.

## 📈 Results & Visualizations

### 1. PCA Model Summary

The developed PCA model explains **58.5% of the total variance** using two principal components.

| Component | Explained Variance |
|---|---:|
| PC1 | 41.3% |
| PC2 | 17.2% |
| **Cumulative** | **58.5%** |

### 2. Score Plot – Global Sports Profiles

The Score Plot illustrates the distribution of 73 countries according to their first two principal component scores.

Countries located close to each other have similar sports profiles within the analyzed dataset.

![PCA Score Plot](./Scores.png)

### 3. Loading Plot – Sports Contributions

The Loading Plot illustrates the contribution and direction of the 16 sports variables within the PCA model.

**Key observations:**

- Swimming, Tennis, Diving, and Table Tennis have strong positive loadings on PC1.
- Cricket, Squash, Rugby, and Golf contribute positively to PC2.
- Volleyball, Soccer, Basketball, and Handball contribute negatively to PC2.

![PCA Loading Plot](./Loadings.png)

### 4. Hotelling's T² – Outlier Diagnostics

Hotelling's T² was used to evaluate observations and identify potentially unusual country profiles.

Two diagnostic confidence limits were considered:

- 🟠 95% Confidence Limit.
- 🔴 99% Confidence Limit.

No observation exceeded the 99% critical limit.

**Line Plot:**

![Hotelling's T2 Line Plot](./Hotellings-Line.png)

**Column Plot:**

![Hotelling's T2 Column Plot](./Hotellings-Column.png)

### 5. Integrated Analysis

The combined interpretation of PCA scores and loadings reveals regional, cultural, and historical patterns in global sports profiles.

The results indicate that countries exhibit different combinations of sports characteristics rather than being randomly distributed across the PCA space.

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

### 📌 Main Insights

- 🌍 Countries demonstrate recognizable regional patterns in their sports profiles.
- 📊 PC1 represents a general variation across most sports.
- 🏏 PC2 highlights differences between groups of sports with contrasting loadings.
- 🏊 Swimming, Tennis, Diving, and Table Tennis have the strongest positive contributions to PC1.
- 🔎 Hotelling's T² diagnostics indicate no strong outliers according to the 99% threshold.
- 📈 PCA provides a useful visual representation of complex sports data.

## 📂 Repository Contents

| File | Description |
|---|---|
| `README.md` | Project documentation |
| `SCADA-P2.pdf` | Complete project report |
| `SCADA_Sports.usp` | SIMCA project file |
| `Scores.png` | PCA Score Plot |
| `Loadings.png` | PCA Loading Plot |
| `Hotellings-Line.png` | Hotelling's T² Line Plot |
| `Hotellings-Column.png` | Hotelling's T² Column Plot |

## 🏁 Conclusion

This project demonstrates how Principal Component Analysis can be used to explore complex global sports data and reveal meaningful relationships between countries and sports variables.

Using SIMCA 18.2, the analysis successfully reduced 16 sports variables into two principal components explaining 58.5% of the total variance.

The combination of Score Plots, Loading Plots, and Hotelling's T² diagnostics provides an integrated understanding of global sports profiles and their underlying patterns.

The findings highlight the importance of multivariate data analysis in transforming complex datasets into interpretable information.

---

## 👨‍💻 Author

**Ahmed Mohamed Ahmed**

🎓 Mechatronics Engineering Department

🏛️ Egyptian Academy for Engineering & Advanced Technology

📚 Course: SCADA and Automation Systems – MEC 483

**Project Supervisor:**
- Dr. Mahmoud Abuhattab
- ENG. Abdulrahman Goda

## 📚 References

1. Jolliffe, I. T. (2002). *Principal Component Analysis*, 2nd Edition. Springer.
2. Abdi, H., & Williams, L. J. (2010). Principal component analysis. *WIREs Computational Statistics*.
3. Bro, R., & Smilde, A. K. (2014). Principal component analysis. *Analytical Methods*.
4. Pearson, K. (1901). On lines and planes of closest fit to systems of points in space.
5. Hotelling, H. (1933). Analysis of a complex of statistical variables into principal components.
6. Eriksson, L. et al. (2013). *Multi- and Megavariate Data Analysis*.
7. Sartorius (2026). *SIMCA Multivariate Data Analysis Software, Version 18.2*.

---

<p align="center">
  <b>📊 DATA ANALYSIS • 🔬 MULTIVARIATE MODELING • 🌍 DISCOVERY</b>
</p>

<p align="center">
  <i>Exploring the hidden patterns behind global sports profiles.</i>
</p>
