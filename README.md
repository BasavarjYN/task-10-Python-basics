# task-10-Python-basics
## Exploratory Data Analysis (EDA) & Outlier Detection using Python

---

## 📌 Objective
The objective of this task is to perform Exploratory Data Analysis (EDA) on a housing dataset to:
- Understand the structure and distribution of data
- Identify missing values
- Detect and handle outliers using the IQR method
- Analyze correlations between numerical features
- Export a cleaned dataset for further analysis

---

## 🛠 Tools & Technologies Used
- Python  
- Jupyter Notebook / Google Colab  
- Libraries:
  - pandas
  - numpy
  - matplotlib

---

## 📁 Dataset Description
The dataset contains housing-related attributes such as:
- Number of bedrooms and bathrooms  
- Living area and lot area  
- Year built and renovation year  
- Location details (latitude, longitude, postal code)  
- Distance from airport and nearby schools  
- Target variable: Price  

---

## 🔍 Step-by-Step Process

### 1️⃣ Data Loading & Inspection
- Loaded the dataset using `pandas.read_csv()`
- Checked dataset structure using:
  - `.shape`
  - `.info()`
  - `.head()`

### 2️⃣ Descriptive Statistics
- Generated summary statistics using `.describe()` to understand:
  - Mean, median, minimum, maximum
  - Standard deviation and quartiles

### 3️⃣ Missing Value Analysis
- Calculated percentage of missing values for each column
- Identified columns that required cleaning or attention

### 4️⃣ Data Visualization
- Used histograms to analyze data distribution
- Used boxplots to visually identify outliers

### 5️⃣ Outlier Detection (IQR Method)
- Selected numerical column (Price)
- Calculated:
  - Q1 (25th percentile)
  - Q3 (75th percentile)
  - IQR = Q3 − Q1
- Defined boundaries:
  - Lower Bound = Q1 − 1.5 × IQR
  - Upper Bound = Q3 + 1.5 × IQR

### 6️⃣ Outlier Flag Creation
- Created a new column `Price_outlier` to mark outliers as True or False

### 7️⃣ Outlier Handling
- Removed extreme outliers to reduce skewness
- Decision taken based on business relevance of housing prices

### 8️⃣ Correlation Analysis
- Created correlation matrix for numerical variables
- Identified strong and weak correlations between features

### 9️⃣ Export Cleaned Dataset
- Saved the cleaned dataset as `cleaned_dataset.csv`

---

## 📤 Deliverables
- task10_eda.ipynb – Jupyter Notebook with full EDA code  
- cleaned_dataset.csv – Dataset after outlier handling  
- eda_findings.txt – Summary of EDA insights  
- README.md – Task documentation  

---

## 📈 Key Learnings
- Importance of EDA before modeling
- Practical use of IQR-based outlier detection
- Understanding skewness and data spread
- Difference between correlation and causation
- Why all outliers should not be removed blindly

---

## 🧠 Interview Questions Covered
- Why is EDA important?
- Explain the IQR method
- What is skewness?
- Correlation vs causation
- Why should some outliers be retained?

---

## ✅ Final Outcome
- Hands-on experience with real-world EDA
- Improved data cleaning and analysis skills
- Job-ready analytical workflow using Python
