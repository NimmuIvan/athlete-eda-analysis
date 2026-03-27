# 🧠 Athlete Performance Analysis (EDA + Hypothesis Testing)

## 📌 Project Overview

This project explores physiological data of athletes to uncover patterns, relationships, and differences between **endurance** and **non-endurance** sports.

The analysis combines **Exploratory Data Analysis (EDA)** with **statistical hypothesis testing** to derive meaningful insights.

---

## 🎯 Objectives

* Perform detailed EDA on athlete data
* Identify relationships between physiological variables
* Compare endurance vs non-endurance athletes
* Analyse hemoglobin concentration distribution
* Conduct hypothesis testing to validate insights

---

## 📊 Dataset

The dataset contains athlete measurements including:

* Red blood cell count (`rcc`)
* White blood cell count (`wcc`)
* Hematocrit (`hc`)
* Hemoglobin (`hg`)
* Ferritin (`ferr`)
* BMI (`bmi`)
* Body fat (`pcBfat`)
* Lean body mass (`lbm`)
* Height (`ht`)
* Weight (`wt`)

A new feature was created:

* `sport_type` → Endurance vs Non-Endurance

---

## Exploratory Data Analysis

The following techniques were used:

* Pair plots (relationship detection)
* Correlation heatmap (feature relationships)
* Distribution plots (histogram)
* Strip plot, swarm plot (data spread)
* Violin plot & box plot (distribution comparison)

---

## Key Insights

* Several physiological variables show moderate to strong correlations
* Hemoglobin distribution appears approximately normal
* Endurance and non-endurance athletes show **overlapping distributions**
* No strong visual separation between the two groups

---

##  Hypothesis Testing

### Hypothesis

* **H0 (Null Hypothesis):** No difference in mean hemoglobin levels
* **H1 (Alternative Hypothesis):** There is a difference

### Test Used

* Independent Two-Sample t-test

### Results

* T-statistic ≈ 0.87
* P-value ≈ 0.38

### Conclusion

Since **p > 0.05**, we **fail to reject the null hypothesis**.

There is **no statistically significant difference** in hemoglobin levels between endurance and non-endurance athletes.

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* SciPy
* Jupyter Notebook

---

## 📁 Project Structure

```
athlete-eda-analysis/
│
├── data/
│   └── ais_data.csv
│
├── notebooks/
│   └── analysis.ipynb
│
└── README.md
```

---

## How to Run

1. Clone the repository
2. Open the notebook in Jupyter
3. Run all cells

---

## Author

**Nimmu Ivan**
Data Analyst | Power BI | Python | Snowflake

---

## Final Note

This project demonstrates:

* Strong EDA skills
* Data storytelling
* Statistical thinking
* Practical hypothesis testing

---
