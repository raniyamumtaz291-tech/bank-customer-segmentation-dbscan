# bank-customer-segmentation-dbscan
Bank Customer Segmentation using DBSCAN Clustering – An unsupervised machine learning project to identify customer transaction patterns, discover clusters and detect unusual transaction behaviour.
# 🏦 Bank Customer Segmentation Using DBSCAN Clustering

## 📌 Project Overview

This project focuses on analysing banking transaction data using **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**, an unsupervised machine learning algorithm.

The main objective is to identify groups of similar transaction patterns, discover meaningful clusters and detect unusual observations (noise points).

Unlike traditional clustering algorithms such as K-Means, DBSCAN does not require specifying the number of clusters in advance.

## 🎯 Objectives

- Analyse banking transaction data.
- Perform data preprocessing and exploratory data analysis (EDA).
- Apply DBSCAN clustering.
- Identify different transaction behaviour patterns.
- Detect noise points and unusual observations.
- Visualize the resulting clusters.
- Understand the practical applications of density-based clustering in banking.

## 📂 Dataset

**Dataset Name:** Bank Transactions Dataset

The dataset contains banking transaction records used to explore transaction patterns through clustering.

The dataset is stored in the `dataset` folder.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Methodology

### 1. Data Collection
Load the banking transaction dataset using Pandas.

### 2. Data Preprocessing
- Check missing values.
- Remove duplicate records where appropriate.
- Select relevant numerical features.
- Scale numerical features using StandardScaler.

### 3. Exploratory Data Analysis
Explore the dataset using statistical summaries and visualizations.

### 4. DBSCAN Clustering
Apply the DBSCAN algorithm using:
- `eps`: Determines the neighbourhood radius.
- `min_samples`: Minimum number of samples required to form a dense region.

### 5. Cluster Identification
Identify the clusters formed by DBSCAN and examine the observations labelled as noise (`-1`).

### 6. Visualization
Visualize the clustering results using scatter plots and other suitable graphs.

## 📊 Expected Results

The project aims to:

- Identify groups of similar banking transaction patterns.
- Discover dense regions in the dataset.
- Identify observations that do not belong to any cluster.
- Understand the strengths of DBSCAN for transaction data analysis.

**Note:** Noise points indicate observations that DBSCAN could not assign to a cluster. They should not automatically be considered fraudulent transactions.

## 🚀 How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/raniyamumtaz291-tech/bank-customer-segmentation-dbscan.git
```

**Step 2:** Navigate to the project folder.

```bash
cd bank-customer-segmentation-dbscan
```

**Step 3:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `bank_segmentation.ipynb` and run the cells.

## 📈 Algorithm Used

**DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**

DBSCAN groups data points based on their density and identifies points that do not belong to any cluster.

It is particularly useful when clusters have irregular shapes and the number of clusters is unknown.

## 💡 Real-World Applications

- Banking transaction analysis.
- Customer behaviour exploration.
- Unusual transaction pattern identification.
- Financial data analysis.
- Fraud investigation support.

## 🔮 Future Improvements

- Compare DBSCAN with K-Means and Hierarchical Clustering.
- Experiment with different `eps` and `min_samples` values.
- Use additional transaction features.
- Evaluate clustering quality using suitable metrics.
- Explore larger and more diverse banking datasets.

## 👩‍💻 Author

**Raniya Mumtaz**

Aspiring Data Science and Machine Learning Enthusiast.

## ⭐ Acknowledgement

This project was developed as a practical learning project to understand unsupervised machine learning and density-based clustering using Python.

If you find this project useful, feel free to star the repository!
