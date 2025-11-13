# Customer Segmentation using K-Means Clustering

## 🎯 Objective
The goal of this project is to segment customers based on their purchasing behavior using Recency, Frequency, and Monetary (RFM) metrics. The project applies the K-Means clustering algorithm to identify distinct customer groups and uses Principal Component Analysis (PCA) for visualization.

---

## 🧰 Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  

---

## 📊 Project Workflow
1. **Data Cleaning and Preprocessing:** Removed missing values and invalid records.  
2. **Feature Engineering:** Created RFM (Recency, Frequency, Monetary) metrics.  
3. **Feature Scaling:** Standardized data using `StandardScaler`.  
4. **Modeling:** Applied the K-Means clustering algorithm to group customers.  
5. **Visualization:** Used PCA for two-dimensional cluster representation.

---

## 📈 Results
- Segmented customers into four distinct groups:  
  - Loyal Customers  
  - Dormant Customers  
  - Occasional Buyers  
  - Recently Active Customers  

These insights can be used to support targeted marketing and retention strategies.

---

## ⚙️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Anushkasingh9/Customer-Segmentation-KMeans.git
   cd Customer-Segmentation-KMeans
