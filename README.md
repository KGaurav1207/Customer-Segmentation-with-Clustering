# 🛍️ Customer Segmentation using K-Means Clustering

A Machine Learning project that applies the **K-Means Clustering** algorithm to segment mall customers based on their purchasing behavior and demographic information. The project follows a complete machine learning workflow from **data exploration** to **customer segmentation** and **cluster visualization**.

---

## 📖 Project Overview

Businesses often have customers with different purchasing habits. Treating every customer the same leads to inefficient marketing strategies.

This project uses **unsupervised machine learning** to identify groups of customers with similar characteristics. These customer segments can help businesses design personalized marketing campaigns, improve customer satisfaction, and increase sales.

---

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA)
- Understand customer demographics and spending behavior
- Preprocess and standardize the dataset
- Apply the K-Means clustering algorithm
- Determine the optimal number of clusters using the Elbow Method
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

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 🔄 Project Workflow

```
Dataset
   │
   ▼
Data Exploration
   │
   ▼
Data Preprocessing
   │
   ▼
Feature Scaling
   │
   ▼
Elbow Method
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

## 📊 Exploratory Data Analysis

Performed the following analyses:

- Dataset inspection
- Summary statistics
- Missing value detection
- Gender distribution
- Age distribution
- Annual Income distribution
- Spending Score distribution
- Scatter plots
- Box plots

---

## ⚙️ Data Preprocessing

- Removed unnecessary features
- Selected numerical features
- Standardized the data using **StandardScaler**

---

## 🤖 Machine Learning Model

Algorithm Used:

**K-Means Clustering**

Steps:

- Train K-Means model
- Calculate WCSS (Inertia)
- Determine optimal K using the Elbow Method
- Train final clustering model
- Assign cluster labels
- Visualize clusters

---

## 📈 Results

- Determined the optimal number of clusters using the Elbow Method.
- Successfully grouped customers into meaningful clusters.
- Visualized clusters along with their centroids.

> **Current Optimal Number of Clusters:** **K = 5**

---

## 📷 Project Screenshots

### Elbow Method

*(Screenshot will be added.)*

---

### Customer Segmentation

*(Screenshot will be added.)*

---

## 📌 Current Progress

- ✅ Data Exploration
- ✅ Data Cleaning
- ✅ Feature Engineering
- ✅ Feature Scaling
- ✅ K-Means Clustering
- ✅ Elbow Method
- ✅ Cluster Visualization

### 🚧 Upcoming Improvements

- Cluster-wise statistical analysis
- Business interpretation of each cluster
- Silhouette Score evaluation
- Business recommendations
- Improved visualizations
- Final project report

---

## 📁 Repository Structure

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

## ▶️ Installation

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

Open

```
Customer Segmentation with Clustering.ipynb
```

---

## 📚 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Scaling
- Unsupervised Machine Learning
- K-Means Clustering
- Elbow Method
- Data Visualization
- Customer Segmentation
- Business-Oriented Data Analysis

---

## 🔮 Future Scope

Possible future enhancements include:

- PCA for dimensionality reduction
- Interactive dashboards using Plotly
- Automatic cluster evaluation
- Real-world customer recommendation system
- Deployment using Streamlit

---

## 👨‍💻 Author

**Kumar Gaurav**

GitHub: **https://github.com/KGaurav1207**

---

⭐ If you found this project useful, consider giving it a star.