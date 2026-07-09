# Customer Segmentation using K-Means Clustering

## 📌 Project Overview

This project applies the **K-Means Clustering** algorithm to segment mall customers based on their demographic and spending behavior. The goal is to identify meaningful customer groups that can help businesses understand customer behavior and make targeted marketing decisions.

The project demonstrates the complete machine learning workflow, including data exploration, preprocessing, clustering, and visualization.

---

## 🎯 Objectives

- Explore and understand customer data.
- Perform Exploratory Data Analysis (EDA).
- Prepare the data for clustering.
- Apply the K-Means clustering algorithm.
- Determine the optimal number of clusters using the Elbow Method.
- Visualize customer segments.
- Interpret the resulting customer groups.

---

## 📂 Dataset

**Dataset:** Mall Customers Dataset

Features:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Dataset overview
- Statistical summary
- Missing value check
- Gender distribution
- Age distribution
- Annual Income distribution
- Spending Score distribution
- Scatter plots
- Box plots

---

## ⚙ Data Preprocessing

- Removed unnecessary columns
- Selected relevant features
- Standardized numerical features using `StandardScaler`

---

## 🤖 K-Means Clustering

The K-Means algorithm was used to group customers with similar characteristics.

Steps performed:

- Feature Scaling
- Model Training
- Elbow Method
- Final K-Means Model
- Cluster Assignment
- Cluster Visualization

---

## 📈 Results

The Elbow Method suggested an optimal value of:

**K = 5**

Customer segments were visualized using scatter plots with cluster centroids.

---

## 📷 Project Preview

> *(Screenshots will be added after completing the project.)*

---

## 🚀 Future Improvements

The following features will be added:

- Cluster-wise customer analysis
- Business insights and recommendations
- Silhouette Score evaluation
- Improved visualizations
- Detailed project report

---

## 📁 Project Structure

```
Customer-Segmentation-with-Clustering/
│
├── Customer Segmentation with Clustering.ipynb
├── Mall_Customers.csv
├── README.md
├── .gitignore
```

---

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/KGaurav1207/Customer-Segmentation-with-Clustering.git
```

Go to the project directory:

```bash
cd Customer-Segmentation-with-Clustering
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Customer Segmentation with Clustering.ipynb
```

---

## 📚 Learning Outcomes

Through this project, I learned:

- Exploratory Data Analysis (EDA)
- Data preprocessing
- Feature scaling
- K-Means clustering
- Elbow Method
- Cluster visualization
- Customer segmentation

---

## 👨‍💻 Author

**Kumar Gaurav**

GitHub: https://github.com/KGaurav1207