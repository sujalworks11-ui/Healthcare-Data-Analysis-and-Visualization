🏥 Healthcare Data Analysis and Visualization

📌 Project Overview

This project focuses on the exploratory data analysis (EDA) and visualization of a structured healthcare dataset. The primary objective is to investigate the factors that influence patient outcomes—specifically mortality and length of hospital stay. Through statistical summaries and visual explorations, this analysis identifies patterns in disease severity, physiological observations, and the impact of comorbidities on patient survival.

📊 Dataset

File: support2-1.csv
Type: Structured Data
Size: 9,105 patient records and 48 initial features.
Key Features: * Demographics: Age, Sex, Race.
Clinical Indicators: Disease group (e.g., Lung Cancer, Cirrhosis, ARF/MOSF w/Sepsis, Coma, CHF), number of comorbidities (num.co), dementia status, diabetes status, and cancer status.
Physiological Data: Mean blood pressure, white blood cell count, heart rate, respiratory rate, temperature, etc.
Target/Outcome Variables: Death status, hospital death, days from study entry to discharge (slos), and survival estimates.

🛠️ Technologies & Libraries Used

Python 3
Pandas - Data manipulation and cleaning
NumPy - Numerical computations
Matplotlib & Seaborn - Data visualization

🚀 Workflow & Methodology

Data Loading & Assessment: Initial exploration of dataset shape, duplicate checks, and unique value counts for categorical variables.
Data Cleaning: * Identified missing values across the dataset.
Dropped columns with excessive missing data (e.g., income, pafi, alb, bili, ph, glucose, bun, urine, etc.) to maintain data integrity.
Outlier Analysis: Evaluated the dataset for outliers using the Interquartile Range (IQR) method. Chose to retain outliers as dropping them would result in an 80% loss of valuable clinical data.
Exploratory Data Analysis (EDA): Generated descriptive statistics for both the initial and cleaned datasets.
Data Visualization: * Box Plots: Analyzed the days from study entry to discharge grouped by disease.
Grouped Bar Charts: Explored disease distribution segmented by gender and race.
Stacked/Multi-line Plots: Investigated the death status of diabetic vs. non-diabetic patients across different disease groups.
Feature Engineering: Converted categorical variables (Race, Disease Group, Gender) into dummy variables to perform a correlation analysis using heatmaps.

💡 Key Insights & Findings

Primary Drivers of Patient Outcomes: The analysis makes it clear that the disease type, patient age, and comorbidity status are the main factors determining patient outcomes.
High-Risk Categories: Patients suffering from severe systemic illnesses—especially those complicated by multi-organ failure (ARF/MOSF) and sepsis—exhibit a significantly higher probability of mortality and a shortened survival time.
Clinical Recommendations: Variations in vital signs and extreme physiological values align strongly with the most critical disease groups. Consequently, patients in these high-risk groups should be prioritized for intervention strategies, increased monitoring, and targeted resource allocation.

⚙️ How to Run the Notebook

Clone this repository to your local machine.
Ensure you have Jupyter Notebook or JupyterLab installed.
Install the required dependencies:

pip install pandas numpy matplotlib seaborn

Place the support2-1.csv dataset in the same directory as the notebook.
Open healthcare data analysis and visualization.ipynb and run the cells sequentially.
