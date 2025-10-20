#Task 1 — Data Cleaning & Preprocessing (Titanic Dataset)

##Overview
This project demonstrates **Exploratory Data Analysis (EDA)**, **Data Cleaning**, and **Preprocessing** steps on the **Titanic Dataset** to prepare it for machine learning tasks.

It includes:
- Handling missing values  
- Encoding categorical features  
- Feature engineering  
- Correlation analysis  
- (Optional) Model training to verify data readiness  

---

## Files Included:
EDA.ipynb, Jupyter notebook containing all the code for EDA, data cleaning, correlation, and optional model accuracy check 
Titanic-Dataset.csv: Original raw dataset 
cleaned_titanic.csv :Final cleaned and preprocessed dataset 
requirements.txt :List of Python libraries required to run this notebook 
README.md : Documentation explaining the project.

## Steps Performed

### 1. Data Loading
Loaded the Titanic dataset using **pandas** and explored its structure with `.info()` and `.describe()`.

### 2. Exploratory Data Analysis (EDA)
- Checked for missing values and data types  
- Generated descriptive statistics  
- Visualized distributions of key features  

### 3. Data Cleaning
- Filled missing `Age` values using median grouped by `Pclass` and `Sex`  
- Filled missing `Embarked` values with mode  
- Created a new column `HasCabin` for Cabin availability  
- Dropped irrelevant columns such as `Name`, `Ticket`, and `Cabin`

### 4. Feature Engineering
- Created new features like `FamilySize` and extracted `Title` from names  
- Applied one-hot encoding for categorical columns (`Sex`, `Embarked`, `Title`)

### 5. Correlation Analysis
- Generated a correlation matrix using `sns.heatmap()` to visualize relationships between numeric variables.

### 6. (Optional) Model Preparation
- Split data into training and test sets  
- Trained a Random Forest classifier  
- Calculated and displayed accuracy to verify preprocessing success

### 7. Save Cleaned Data
Exported the final cleaned dataset as: cleaned_titanic.csv

