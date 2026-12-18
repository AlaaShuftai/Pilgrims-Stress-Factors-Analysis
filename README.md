# Hajj & Umrah Pilgrim Stress Analysis

**Data Science | Exploratory Data Analysis | Machine Learning**

An academic team project exploring how physiological, environmental, and activity-related variables relate to stress during Hajj and Umrah rituals. The project uses a hypothetical dataset representing wearable-sensor and contextual measurements to explore patterns and compare multiclass stress prediction models.

## My Role & Contributions

**Alaa Eshfaq Shuftai — Data Science Team Member**

As part of a four-member team at Umm Al-Qura University, I contributed across the analytical workflow, from data exploration to predictive modeling and research documentation.

- **Data preparation and quality assessment:** inspected dataset structure, data types, and missing values using Pandas.
- **Exploratory and statistical analysis:** examined physiological distributions and calculated descriptive statistics and correlations to investigate relationships with stress.
- **Data visualization:** used Matplotlib and Seaborn to communicate patterns through histograms, scatter plots, box plots, and bar charts.
- **Temporal and geographic analysis:** compared average stress across time periods and examined GPS locations with repeated high-stress observations.
- **Machine learning:** contributed to feature selection, training, and comparison of Random Forest and XGBoost classifiers.
- **Model evaluation:** interpreted accuracy, precision, recall, and F1-score to assess predictive performance and class-level limitations.
- **Research and technical documentation:** contributed to communicating the methodology, analytical approach, and model evaluation in the project report and research paper.

## Dataset

| Attribute | Description |
| --- | --- |
| Records | 1,220 |
| Variables | 16 |
| Target | Stress level (1–10) |
| Data quality | No missing values reported |
| Data type | Hypothetical data created for testing and training |

The dataset includes heart rate, body temperature, respiratory rate, blood pressure, weather temperature, humidity, GPS coordinates, activity type, duration, intensity, time of day, demographic attributes, fitness level, stress level, and mood.

## Analytical Workflow

1. Inspect the dataset and assess missing values.
2. Calculate descriptive statistics and correlations.
3. Explore physiological patterns across Tawaf and Sa'i using visualizations.
4. Compare stress by time of day and identify the ten GPS locations with the most observations above stress level 8.
5. Train and evaluate two multiclass classification models using an 80/20 train-test split (`random_state=42`).

The models use four input features: heart rate, body temperature, humidity, and activity duration. The prediction target is the stress score from 1 to 10.

## Technologies

Python · Pandas · Matplotlib · Seaborn · Scikit-learn · XGBoost · Jupyter Notebook

## Repository Contents

| File | Description |
| --- | --- |
| [Analysis_of_Factors_Influencing_project.ipynb](Analysis_of_Factors_Influencing_project.ipynb) | Data exploration, visualization, and model training code |
| [Project_Report.pdf](Project_Report.pdf) | Detailed methodology and findings |
| [paper.pdf](paper.pdf) | Research paper prepared for the academic project |

## Getting Started

Install the required Python packages:

```bash
pip install pandas matplotlib seaborn scikit-learn xgboost notebook
```

Place `Balanced_Physiological_Environmental_Activity_Data (1).csv` in the notebook's working directory, then launch:

```bash
jupyter notebook Analysis_of_Factors_Influencing_project.ipynb
```

The CSV is not included in the supplied project files, so a full rerun requires access to the original dataset. Depending on the XGBoost version, target labels may need to be encoded from 1–10 to 0–9 before training and decoded after prediction. The original Random Forest code also does not fix the estimator's random seed, so exact results may vary.

## Limitations & Future Work

This project is an exploratory academic prototype, not a deployed wearable monitoring system or a clinically validated stress prediction tool. Future work could include validation on real-world sensor data, cross-validation, baseline comparisons, hyperparameter tuning, and evaluation of high-stress detection performance before considering real-time applications.

## Team & Academic Context

Bachelor of Science in Data Science — Umm Al-Qura University, Saudi Arabia.

- Reem Ahmad Alasiri — Team Leader
- **Alaa Eshfaq Shuftai**
- Asayel Saleem Alqurashi
- Faten Matouq Almowallad

Course instructor: Dr. Olfat Mirza.

This repository documents a collaborative academic project. The individual contributions above describe my involvement, while the overall analysis and deliverables represent the team's work.
