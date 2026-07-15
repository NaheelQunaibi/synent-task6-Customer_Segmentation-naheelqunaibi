# synent-task6-Customer_Segmentation-naheelqunaibi
# Customer Segmentation with K-Means Clustering

This project applies **unsupervised machine learning** to segment customers of a mall based on their annual income and spending behavior. Using **K-Means clustering**, we uncover 5 distinct customer groups that can drive targeted marketing strategies and improve customer relationship management.

---

## Table of Contents
- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results & Insights](#-results--insights)
- [Installation & Usage](#-installation--usage)
- [Dependencies](#-dependencies)
- [License](#-license)

---

## Project Overview

**Goal:** Group mall customers into meaningful segments based on their purchasing patterns to enable personalized marketing and business decisions.

**Key Steps:**
- Data preprocessing and normalization
- Optimal cluster selection via the Elbow Method
- K-Means clustering with validation using Silhouette Score
- Visualization of segments and business interpretation

---

## Dataset

**Source:** [Mall Customer Dataset (Kaggle)](https://www.kaggle.com/datasets/wasiqaliyasir/simple-mall-customers-dataset)

- **Rows:** 200  
- **Columns:**  
  - `CustomerID` – dropped (irrelevant identifier)  
  - `Gender` – encoded as binary (0 = Male, 1 = Female)  
  - `Age` – customer age  
  - `Annual Income (k$)` – yearly income in thousands  
  - `Spending Score (1-100)` – behavioral score assigned by the mall

No missing values.

---

## Methodology

### 1. Data Preprocessing
- Encoded `Gender` using `replace`
- Dropped `CustomerID`
- Extracted `Annual Income` and `Spending Score` as core features
- Normalized features with `StandardScaler` (mean=0, variance=1)

### 2. Clustering
- **Algorithm:** K-Means
- **Optimal K:** 5 (determined via Elbow Method)
- **Validation:** Silhouette Score = **0.5547** (indicates well-separated clusters)

### 3. Visualization
- Scatter plot of clusters with centroids
- Pairplot and EDA for initial data exploration

---

## Results & Insights

The 5 identified customer segments are:

| Cluster | Income | Spending | Customer Type | Business Strategy |
|---------|--------|----------|---------------|-------------------|
| **0** | High | High | **Premium Spenders** | VIP loyalty programs, exclusive offers, premium service |
| **1** | Medium | Medium | **Average Consumers** | Maintain satisfaction with consistent service and standard promotions |
| **2** | Low | High | **Aspirational/Impulsive** | Flash sales, discounts, "buy now, pay later" options |
| **3** | High | Low | **Income-Rich, Spend-Shy** | Personalized recommendations, cross-selling, curated discovery campaigns |
| **4** | Low | Low | **Frugal Budgeters** | Minimal marketing spend, low-cost retention offers (e.g., dollar deals) |

**Key Insight:**  
The segmentation allows the mall to allocate marketing resources efficiently, tailor communication to each group, and increase overall customer lifetime value.

---

## Installation & Usage

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab
