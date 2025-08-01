# Weather Data Statistical Analysis
**Statistical Methods Project – International University**

---

## 📌 Project Description
This project performs statistical analysis on Seattle weather data to understand climate characteristics, handle noisy and missing data, test for normal distribution, perform hypothesis testing, and estimate confidence intervals for key weather features such as:

- **Maximum Temperature (`temp_max`)**
- **Minimum Temperature (`temp_min`)**
- **Wind Speed (`wind`)**

---

## 👨‍💻 Team Members
- **Trinh Tien Dat – ITDSIU20109**  
- **Phan Trong Tin – ITDSIU20088**  
- **Pham Quang Tuong – ITDSIU20108**

---

## 📁 Dataset
- **Source**: [Seattle Weather Dataset – Kaggle](https://www.kaggle.com/)  
- **Description**:  
  Each row represents a single day and includes rainfall, maximum and minimum temperatures, wind speed, weather conditions, and more.

---

## 🧪 Steps Performed

### 1. 🔍 Detecting Outliers and Missing Values
- Generated **Boxplots** to identify outliers  
- Calculated **IQR (Interquartile Range)**, lower bound, and upper bound to filter noisy data  
- Checked and handled missing values  

### 2. 📊 Normality Testing
- Used **Shapiro-Wilk test** to check normal distribution  
- Plotted **Q-Q plots** and **histograms**  
- Applied **square root** and **logarithmic transformations** (data still not perfectly normal)  

### 3. 🧠 Hypothesis Testing
- Performed **one-sample t-tests** to test population mean assumptions  
- Conducted **independent sample t-tests** to compare attribute pairs (e.g., `temp_max` vs. `wind`)  

### 4. 📈 Confidence Interval Estimation
- Since data is not normally distributed → used **Bootstrapping**  
- Computed **95% confidence intervals** for mean values of `temp_max`, `temp_min`, and `wind`

---

## 🧾 Conclusions
Through this analysis, we successfully:  
- Systematically cleaned and preprocessed the dataset  
- Evaluated data distribution and applied transformation techniques  
- Conducted hypothesis testing with clear statistical conclusions  
- Built confidence intervals for average weather characteristics  

This project demonstrates a **sample workflow for statistical analysis** that can be applied to real-world environmental data problems.

---

## 🧠 Knowledge & Tools Applied
- **Data Processing**: `pandas`, `numpy`  
- **Data Visualization**: `matplotlib`, `seaborn`  
- **Descriptive Statistics & Outlier Analysis**  
- **Hypothesis Testing**: `scipy.stats`  
- **Bootstrapping**
