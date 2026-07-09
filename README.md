# 🛍️ Customer Segmentation using K-Means Clustering

> An end-to-end Machine Learning project that segments mall customers into meaningful groups using the **K-Means Clustering** algorithm.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

Customer segmentation is one of the most common applications of **unsupervised machine learning**. Instead of predicting an output, the algorithm discovers hidden patterns in customer behavior.

In this project, the **K-Means Clustering** algorithm is used to divide mall customers into groups based on their:

- Age
- Annual Income
- Spending Score

The discovered customer segments can help businesses understand their customers and build targeted marketing strategies.

---

## 🎯 Project Objectives

- Perform Exploratory Data Analysis (EDA)
- Understand customer demographics
- Preprocess and standardize the data
- Apply K-Means clustering
- Find the optimal number of clusters using the Elbow Method
- Visualize customer segments
- Interpret customer groups for business applications

---

## 📂 Dataset

**Dataset:** Mall Customers Dataset

| Feature | Description |
|----------|-------------|
| CustomerID | Unique customer identifier |
| Gender | Male / Female |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1-100) | Spending behavior assigned by the mall |

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

# 🔄 Machine Learning Pipeline

```text
Raw Dataset
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Feature Selection
      │
      ▼
Feature Scaling
(StandardScaler)
      │
      ▼
Elbow Method
      │
      ▼
Optimal K Selection
      │
      ▼
K-Means Clustering
      │
      ▼
Cluster Visualization
      │
      ▼
Customer Segmentation
```

---

# 📊 Exploratory Data Analysis

Performed:

- Dataset Inspection
- Missing Value Analysis
- Statistical Summary
- Distribution Analysis
- Scatter Plots
- Box Plots

---

# ⚙️ Data Preprocessing

- Removed unnecessary columns
- Selected numerical features
- Applied **StandardScaler** for feature scaling

---

# 🤖 Machine Learning

### Algorithm

- K-Means Clustering

### Steps

- Initialize centroids
- Assign customers to nearest centroid
- Update centroid positions
- Repeat until convergence

---

# 📈 Model Selection

The optimal number of clusters was determined using the **Elbow Method**.

The model was then trained using:

```python
KMeans(
    n_clusters=5,
    random_state=42
)
```

---

# 📊 Current Results

✔ Feature Scaling Completed

✔ Elbow Method Implemented

✔ K-Means Model Trained

✔ Customer Clusters Generated

✔ Cluster Visualization Completed

---

# 📷 Output

### Elbow Method

> *(Screenshot will be added.)*

---

### Customer Segmentation

> *(Screenshot will be added.)*

---

# 📁 Repository Structure

```
Customer-Segmentation-with-Clustering
│
├── Customer Segmentation with Clustering.ipynb
├── Mall_Customers.csv
├── README.md
├── .gitignore
└── images/
```

---

# 🚀 Future Improvements

The following features are currently under development:

- Cluster-wise customer analysis
- Business interpretation of each cluster
- Silhouette Score evaluation
- Business recommendations
- Improved visualizations
- Interactive dashboard

---

# 💡 Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning
- Data Visualization
- Feature Scaling
- Unsupervised Machine Learning
- K-Means Clustering
- Elbow Method
- Customer Segmentation

---

# ▶️ Getting Started

Clone the repository

```bash
git clone https://github.com/KGaurav1207/Customer-Segmentation-with-Clustering.git
```

Move into the project directory

```bash
cd Customer-Segmentation-with-Clustering
```

Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn notebook
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 📚 Key Learnings

Through this project, I gained practical experience with:

- Understanding customer behavior using clustering
- Choosing the optimal number of clusters
- Feature scaling using StandardScaler
- Reading and implementing Scikit-Learn documentation
- Visualizing machine learning results
- Building an end-to-end unsupervised learning workflow

---

# 📌 Project Status

🟢 **In Progress**

Upcoming updates:

- Business Insights
- Silhouette Score
- Cluster Analysis
- Final Report
- Enhanced Visualizations

---

## 👨‍💻 Author

**Kumar Gaurav**

- GitHub: https://github.com/KGaurav1207

---

⭐ **If you found this project helpful, consider giving it a star!**