# Task 1: Data Cleaning & Preprocessing

## 📌 Objective
Learn how to clean and prepare raw data for Machine Learning.

## 🛠️ Tools Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

## 📂 Dataset
- Dataset used: **Titanic Dataset** (can be downloaded from [Kaggle](https://www.kaggle.com/competitions/titanic/data) or provided link).  

---

## 🔑 Steps Performed

1. **Load and Explore Data**  
   - Checked null values, data types, and summary statistics.  

2. **Handle Missing Values**  
   - Imputed numerical columns with **median**.  
   - Filled categorical columns with **mode**.  

3. **Encode Categorical Variables**  
   - Converted `Sex` using **Label Encoding**.  
   - Converted `Embarked` using **One-Hot Encoding**.  

4. **Feature Scaling**  
   - Applied **StandardScaler** on numerical features (`Age`, `Fare`).  

5. **Outlier Detection & Removal**  
   - Used **boxplots** and **IQR method** to detect and remove extreme values.  

6. **Final Output**  
   - Saved the cleaned dataset as `titanic_cleaned.csv`.  

---

## 📊 Visualizations
- Boxplots for outlier detection.  
- Distribution plots for numerical features before & after cleaning.  

---

## 🚀 How to Run

```bash
# Clone this repository
git clone https://github.com/your-username/data-cleaning-task.git

# Navigate to the folder
cd data-cleaning-task

# Install dependencies
pip install -r requirements.txt

# Run the script
python task1_cleaning.py
```

---

## 📌 Output

Cleaned dataset: `titanic_cleaned.csv`

Python script: `task1_cleaning.py`
