# 🧠 NHANES Dataset Clustering Analysis

## 📌 Project Overview
This project performs clustering analysis on the **National Health and Nutrition Examination Survey (NHANES)** dataset to segment patient data into meaningful groups using machine learning techniques.

The workflow includes data preprocessing, feature scaling, clustering (KMeans & DBSCAN), and dimensionality reduction using PCA.

---

## 🎯 Objectives
- Clean and preprocess high-dimensional healthcare data  
- Identify meaningful clusters in patient data  
- Reduce dimensionality while retaining key information  
- Compare clustering techniques for better insights  

---

## 🛠️ Tech Stack
- Python 🐍  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  

---

## 📂 Dataset Details
- Dataset: NHANES  
- Original Shape: **(9813, 662)**  
- Features used for clustering: **661**  

---

## 🔄 Workflow

### 1. Data Preprocessing
- Loaded dataset and data dictionary  
- Handled missing values by filling with zeros  
- Cleaned dietary, demographic, and laboratory data  

### 2. Feature Engineering
- Selected numerical features  
- Dropped non-essential columns  

### 3. Data Scaling
- Applied **MinMaxScaler** (range: 0 to 1)  
- Ensured uniform feature contribution  

### 4. Clustering Techniques

#### ✅ KMeans Clustering
- Optimal clusters: **3**  
- Silhouette Score: **0.2277**  
- Balanced cluster distribution  

#### ✅ DBSCAN Clustering
- Clusters identified: **15**  
- Noise points: **170**  
- Captures density-based patterns  

### 5. Dimensionality Reduction (PCA)
- Original Features: **661**  
- Reduced to: **78 components**  
- Variance retained: **95.02%**  
- Reduction achieved: **88.2%**  

### 6. Visualization
- PCA used for 2D/3D cluster visualization  
- Scatter plots used for cluster interpretation  

---

## 📊 Key Findings
- Patient data successfully segmented into meaningful clusters  
- PCA effectively reduces dimensionality with minimal information loss  
- KMeans provides structured grouping  
- DBSCAN reveals natural clusters and noise  
- Important features influencing clusters were identified  

---

## 📈 Recommendations
- Use **KMeans** for balanced segmentation  
- Use **DBSCAN** for detecting natural patterns and anomalies  
- Use **PCA** for visualization and performance optimization  
- Perform deeper clinical analysis on clusters  

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/nhanes-clustering.git

# Navigate to project folder
cd nhanes-clustering

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
