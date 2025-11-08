# Customer Segmentation Analysis using Machine Learning and Power BI

## 📘 Project Overview
This project focuses on performing **Customer Segmentation** using the **K-Means Clustering algorithm** in Python and visualizing insights through **Power BI**.  
The dataset used is the **Mall Customers Dataset**, which contains information about customers' gender, age, annual income, and spending score.

The goal is to group customers into meaningful clusters based on their purchasing behavior, helping businesses make data-driven marketing and product decisions.

---

## 🧠 Machine Learning Implementation (Jupyter Notebook)

### Steps in Jupyter Notebook
1. **Importing Libraries**
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   from sklearn.cluster import KMeans
   import seaborn as sns
   ```

2. **Loading the Dataset**
   ```python
   data = pd.read_csv("Mall_Customers.csv")
   ```

3. **Data Exploration & Cleaning**
   - Check for null values: `data.isnull().sum()`  
   - Basic statistics: `data.describe()`  
   - Drop unnecessary columns if needed.

4. **Feature Selection**
   ```python
   X = data.iloc[:, [3, 4]].values  # Using Annual Income and Spending Score
   ```

5. **Finding Optimal K (Elbow Method)**
   ```python
   wcss = []
   for i in range(1, 11):
       kmeans = KMeans(n_clusters=i, init='k-means++', random_state=42)
       kmeans.fit(X)
       wcss.append(kmeans.inertia_)

   plt.plot(range(1, 11), wcss)
   plt.title('The Elbow Method')
   plt.xlabel('Number of clusters')
   plt.ylabel('WCSS')
   plt.show()
   ```

6. **Applying K-Means Algorithm**
   ```python
   kmeans = KMeans(n_clusters=5, init='k-means++', random_state=42)
   y_kmeans = kmeans.fit_predict(X)
   data['Cluster'] = y_kmeans
   ```

7. **Visualizing the Clusters**
   ```python
   plt.figure(figsize=(8,6))
   plt.scatter(X[y_kmeans == 0, 0], X[y_kmeans == 0, 1], s=100, label='Cluster 0')
   plt.scatter(X[y_kmeans == 1, 0], X[y_kmeans == 1, 1], s=100, label='Cluster 1')
   plt.scatter(X[y_kmeans == 2, 0], X[y_kmeans == 2, 1], s=100, label='Cluster 2')
   plt.scatter(X[y_kmeans == 3, 0], X[y_kmeans == 3, 1], s=100, label='Cluster 3')
   plt.scatter(X[y_kmeans == 4, 0], X[y_kmeans == 4, 1], s=100, label='Cluster 4')
   plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1], s=300, c='yellow', label='Centroids')
   plt.title('Customer Segmentation using K-Means')
   plt.xlabel('Annual Income (k$)')
   plt.ylabel('Spending Score (1–100)')
   plt.legend()
   plt.show()
   ```

8. **Save the Clustered Dataset**
   ```python
   data.to_csv("Mall_Customers_with_Clusters.csv", index=False)
   ```

---

## 📊 Power BI Visualization

### Steps in Power BI
1. **Import Data**
   - Open Power BI Desktop → *Get Data → CSV → Mall_Customers_with_Clusters.csv*

2. **Clean & Transform Data**
   - Ensure data types (numeric for Income, Score).
   - Rename columns for readability.

3. **Build Visualizations**
   - **Pie Chart:** Gender distribution.  
   - **Scatter Plot:** Annual Income vs Spending Score (colored by Cluster).  
   - **Bar Chart:** Average Spending Score by Cluster.  
   - **KPI Cards:**  
     - Highest Spending Cluster (e.g., Cluster 0)  
     - Average Income  
     - Total Customers  

4. **Format Dashboard**
   - Add title: *Customer Segmentation Dashboard*  
   - Use consistent colors for clusters and clean layout.

---

## 📈 Insights
- Cluster **0** represents **high-income, high-spending customers** – the ideal target group for premium products.
- Cluster **4** represents **low-income, low-spending customers** – minimal marketing priority.
- Other clusters show varying spending habits based on income.

---

## 🧩 Tools & Technologies
- **Python**: Data preprocessing and clustering (K-Means)  
- **Libraries**: Pandas, Matplotlib, Seaborn, Scikit-learn  
- **Power BI**: Dashboard creation and KPI visualization

---

## 📁 Files in This Project
- `Mall_Customers.csv` → Original dataset  
- `Mall_Customers_with_Clusters.csv` → Processed dataset with cluster labels  
- `Customer_Segmentation.ipynb` → Jupyter notebook code  
- `Customer_Segmentation_Dashboard.pbix` → Power BI dashboard  
- `README.md` → Project documentation (this file)

---

## 💡 Conclusion
This project successfully demonstrates how **machine learning (K-Means)** and **data visualization (Power BI)** can be combined to identify key customer segments.  
The insights derived from clustering can help businesses optimize marketing strategies, improve customer satisfaction, and boost overall profitability.
