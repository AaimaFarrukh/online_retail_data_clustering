# 🛍️ Customer Segmentation with Machine Learning (K-Means + RFM)

This project applies **K-Means clustering** on the **Online Retail II dataset** to identify meaningful customer segments using **RFM analysis** (Recency, Frequency, Monetary Value).  

By combining **data cleaning, feature engineering, and clustering**, the project shows how businesses can design **personalized strategies** to improve retention, re-engagement, and growth.  

---

## 🔍 Project Workflow

1. **Data Cleaning**
   - Removed invalid stock codes, missing customer IDs, negative quantities, and zero prices.

2. **Feature Engineering**
   - **Recency** → Days since last purchase  
   - **Frequency** → Count of unique transactions  
   - **Monetary** → Total spend  

3. **Outlier Detection**
   - Used **IQR method** to capture extreme spenders & frequent buyers.

4. **Clustering**
   - Applied **K-Means**  
   - Selected optimal *k* using **Elbow Method** & **Silhouette Score**

5. **Visualization**
   - Explored clusters with **3D scatter plots, boxplots, and violin plots**  

---

## 📊 Customer Segments

- **Retain (Blue)** → High-value, less recent → focus on loyalty  
- **Re-Engage (Orange)** → Inactive, low-value → campaigns & discounts  
- **Nurture (Green)** → New/low-value but recent → build engagement  
- **Reward (Red)** → Loyal, high-value → exclusives & recognition  

---

## 💡 Outlier Insights

- **Pamper (-1)** → Infrequent but big spenders → luxury/personalized offers  
- **Upsell (-2)** → Frequent buyers, low spend → bundling & upselling  
- **Delight (-3)** → Top-tier buyers → VIP programs  

---

## ⚙️ Tech Stack

- **Python**  
- **Pandas** – data manipulation  
- **Matplotlib & Seaborn** – visualization  
- **Scikit-learn** – clustering & evaluation  

---

## Business Value

- This clustering-based segmentation helps businesses:

- Retain high-value customers

- Re-engage inactive buyers

- Nurture new customers

- Reward loyal champions

Leading to better targeting, improved retention, and revenue growth.te=42)
rfm_df['Cluster'] = kmeans.fit_predict(rfm_df[['Recency','Frequency','Monetary']])
