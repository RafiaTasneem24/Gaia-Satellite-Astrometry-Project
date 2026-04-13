# Gaia-Satellite-Astrometry-Project
The goal of the Gaia satellite astrometry project is to survey almost two billion celestial objects in order to create the most accurate three-dimensional picture of our galaxy. The findings of the Gaia dataset's preprocessing and exploratory data analysis (EDA) are presented in this study.Data
preparation methods like binning, normalization, discretization, and binarization were applied to
the dataset through a variety of activities, including early data exploration. The results provide an
understanding on the properties of celestial objects and events that the Gaia project has been
observing.

## Objectives
- Perform exploratory data analysis (EDA) on astronomical data  
- Identify patterns, correlations, and relationships between variables  
- Apply data preprocessing techniques to improve data quality  
- Prepare the dataset for future modeling and analysis  

---

## Dataset Description
The dataset consists of astronomical measurements collected from the Gaia mission, including:
- Celestial coordinates (RA_ICRS, DE_ICRS)  
- Stellar attributes (e.g., magnitude, parallax)  
- Motion and distance-related variables  

These features provide insights into the structure and behavior of celestial objects.

---

## Exploratory Data Analysis (EDA)

### 🔹 Data Understanding
- Identified numerical and categorical variables  
- Analyzed attribute types and dataset structure  

### 🔹 Statistical Analysis
- Computed summary statistics (mean, median, variance, std)  
- Visualized distributions using histograms  
- Analyzed categorical data using frequency distributions  

### 🔹 Relationship Analysis
- Used **scatter plots** and **correlation matrices**  
- Identified:
  - Positive correlations (e.g., related magnitude variables)  
  - Negative correlations (e.g., parallax vs magnitude)  

### 🔹 Clustering & Outlier Detection
- Applied **K-Means clustering**  
- Detected clusters and anomalies in:
  - Stellar attributes  
  - Spatial coordinates  
- Identified outliers and unusual data patterns  

---

## Data Preprocessing Techniques

### 🔹 Binning
- Applied **equi-width** and **equi-depth binning**  
- Reduced noise and improved data interpretability  

### 🔹 Normalization
- **Min-Max Normalization**  
- **Z-Score Normalization**  
- Standardized numerical features for fair comparison  

### 🔹 Discretization
- Converted continuous variables into categorical groups  
- Example: Mass categorized into Small, Medium, Large  

### 🔹 Binarization
- Transformed categorical variables into binary format  
- Enabled compatibility with machine learning algorithms  

---

##  Tools & Technologies
- **Python (Pandas, NumPy, Matplotlib, Seaborn)** *(if used)*  
- **Data Analysis & Visualization Techniques**  
- **Machine Learning (K-Means Clustering)**  

---

##  Key Insights
- Strong correlations exist between several stellar attributes  
- Distinct clusters indicate patterns in celestial object distribution  
- Outliers highlight rare or unique astronomical observations  
- Data preprocessing significantly improves data usability  

---

## Business / Scientific Value
- Enhances understanding of astronomical data patterns  
- Supports future predictive modeling and analysis  
- Helps in scientific research related to space and celestial objects  

---

## Note
This project is based on publicly available Gaia dataset observations and is used for academic and analytical purposes.

---

## Future Improvements
- Apply supervised machine learning models  
- Perform deep learning-based astronomical analysis  
- Build interactive dashboards for visualization  
- Use larger datasets for more accurate insights  

---

## Author
**Rafia Tasneem**  
Master’s Graduate – Data Science  

---


