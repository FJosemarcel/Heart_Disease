# Heart_Disease Project

## Project Introduction
Heart disease remains one of the leading causes of death worldwide, making early detection and prevention critical. This project leverages data analysis and machine learning techniques to explore key risk factors, uncover patterns, and build predictive models that can help identify individuals at risk of developing heart disease.

Using a structured dataset containing medical attributes such as age, cholesterol levels, blood pressure, and other clinical indicators, the project focuses on data cleaning, exploratory data analysis (EDA), and model development. The goal is to provide insights that support better healthcare decisions and demonstrate how data-driven approaches can contribute to improving patient outcomes.

## Project Statement
Heart disease is a major global health challenge, often diagnosed at advanced stages when treatment options become limited and less effective. There is a need for reliable, data-driven methods to assist in early detection by identifying individuals at high risk based on clinical and lifestyle factors.

This project aims to analyze patient health data  that can accurately assess the likelihood of heart disease. By uncovering key patterns and relationships within the data, the project seeks to support proactive healthcare decisions and contribute to improved patient outcomes.

## Objective
To analyze healthcare data to identify key risk factors and patterns associated with heart disease. The project aims to develop a data-driven solution that supports early detection and improves decision-making for better prevention and patient outcomes.

## Data Description
The dataset used in this project contains patient health and lifestyle information aimed at identifying the risk of heart disease. It combines demographic data, medical indicators, and behavioral factors to support analysis and predictive modeling.

**Key features in the dataset include**:

* Patient_ID: Unique identifier for each patient
* Age: Age of the patient
* Gender: Gender of the patient
* BMI: Body Mass Index, indicating body fat based on height and weight
* Blood_Pressure: Measurement of blood pressure levels
* Cholesterol: Cholesterol level in the body
* Diabetes: Indicates whether the patient has diabetes (Yes/No)
* Smoker: Smoking status of the patient
* Exercise_Freq: Frequency of physical activity
* Hospital_Visits: Number of hospital visits over a period
* Medication_Adherence: Level of compliance with prescribed medications
* Heart_Disease: Target variable indicating the presence or absence of heart disease

## Data Cleaning ##
To ensure the dataset is accurate, consistent, and suitable for analysis, the following data cleaning steps were performed:

* **Handling Missing Values**: Checked for null or missing entries and handled them using imputation (median for numerical features and mode for categorical features) 
* **Removing Duplicates**: Identified and removed duplicate records to avoid biased analysis.
* **Data Type Correction**: Ensured each column had the appropriate data type (e.g., numerical values for BMI and cholesterol, categorical types for gender and smoking status).
* **Standardizing Categorical Values**: Cleaned and standardized categorical entries (e.g., “Male” vs “M”, “Yes” vs “1”) for consistency.

## Exploratory Data Analysis ##

* ### Age Distribution ###

<img width="377" height="468" alt="download" src="https://github.com/user-attachments/assets/124032f8-bffb-4be2-ace2-0e898942c243" />

Patients Age is evenly spread across all age making is a uniform distribution. There was no visual record of skewness. Hence, Age can be on of the factors influencing  of Heart Disease.

* ### Count of Patient_ID by Gender ###


<img width="386" height="468" alt="download" src="https://github.com/user-attachments/assets/3bd4d0e2-35d9-4251-bb4d-991ced43d6c6" />

The recorded number of total patient is 1000. The Gender count is recorded and the total number of male is higher than the total number of female with just slight difference.

* ### Count of Hosiptal Visit by Gender ###

<img width="377" height="468" alt="download" src="https://github.com/user-attachments/assets/20fc5c7a-13d1-49b9-bcf0-d7b5f19544cc" />

Female Patients recorded higher number of hospital Visit and lower petients with heart disease has compared to male Patients which recorded  lower hospital Visit and higher Record of Heart disease.

* ### Weight Status by Heart Disease ### 
<img width="385" height="468" alt="download" src="https://github.com/user-attachments/assets/b8e1aa2f-8d78-42a3-81a6-43520a6012bb" />

Patients who are Non-Obesed were recorded to be higher than those who are Obesed. However the Obesed Patients had fewer number of people diagonsed with heart disease and higher number of patients without heart disease.Futhermore, Non-Obesed Patients had fewer numbers of people diagnosed with heart disease as compared to those with no heart disease.

## Conculsion ##

The analysis of the heart disease dataset reveals important patterns related to gender, BMI, hospital visits, and lifestyle factors. Male patients, despite fewer hospital visits, show a higher incidence of heart disease, while females tend to visit hospitals more frequently but have lower heart disease rates. Obesity alone does not appear to be a strong predictor of heart disease in this dataset, suggesting that multiple factors—including age, lifestyle, and comorbidities—play significant roles in determining heart health.


## Recommendations ##

* **Preventive Health Programs**: Encourage regular check-ups, especially for male patients who may underutilize hospital visits despite higher risk.
* **Targeted Awareness Campaigns**: Educate patients on lifestyle factors (smoking, exercise, diet) that contribute to heart disease risk, beyond just BMI.
* **Customized Care Plans**: Design interventions based on combined risk factors, rather than focusing solely on obesity.
* **Data Monitoring**: Continuously track patient metrics such as blood pressure, cholesterol, and hospital visits to update risk assessments dynamically.



## Business Actionable Insights ##

* Healthcare providers can **prioritize male patients** for early heart disease screening programs due to higher risk.
* Hospitals can **optimize resource allocation** by identifying patient groups (e.g., females with frequent hospital visits) who benefit from preventive care programs.
* Insurance companies can **refine risk models** by incorporating lifestyle and clinical factors beyond traditional BMI-based risk assessments.
* Pharmaceutical and wellness companies can **develop targeted interventions** or campaigns for at-risk groups to improve patient outcomes and reduce long-term costs.


## Tools & Technologies Used ##

* **Python** – Core language for data analysis and modeling
* **Pandas & NumPy** – Data manipulation and cleaning
* **Matplotlib & Seaborn** – Data visualization
* **Jupyter Notebook** – Interactive analysis and documentation
* **GitHub** – Version control and project hosting





