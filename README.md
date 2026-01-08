# Nairobi Customer Segmentation Engine (RFM Analysis)

<img width="1344" height="768" alt="image" src="https://github.com/user-attachments/assets/cef5ae85-9f79-48f7-b4e4-f72453291d97" />


## Introduction
In today’s competitive retail landscape, **"one-size-fits-all" marketing"** is no longer effective. This project builds an **Unsupervised Learning pipeline** to segment **1,000 supermarket customers** based on their behavioral patterns. By applying **K-Means Clustering**, we transform raw transactions into **distinct customer personas**, enabling **hyper-personalized marketing strategies**.

---

## Objectives
- **Behavioral Grouping:** Automatically categorize customers using the **RFM framework** (Recency, Frequency, Monetary).  
- **Dimensionality Reduction:** Use **PCA** to compress complex 3D behavior into a clear 2D visualization.  
- **Data-Driven Strategy:** Identify high-value customers such as **"VIP Whales"** and **"At-Risk"** customers to optimize marketing spend.

---

## The Technology Stack
- **Algorithm:** K-Means Clustering  
- **Dimensionality Reduction:** PCA  
- **Optimization:** The Elbow Method (Inertia analysis)  
- **Frameworks:** Scikit-Learn, Pandas, Seaborn, Matplotlib

---

## The Process
1. **RFM Engineering:** Transform raw transaction data into three metrics:  
   - **Recency:** Days since last visit  
   - **Frequency:** Total visits  
   - **Monetary:** Total spend in KSh  

2. **Feature Scaling:** Standardized the data using **StandardScaler** to ensure KSh values do not dominate over visit counts.  

3. **Optimal K Selection:** Applied the **Elbow Method** to determine that **4 clusters** provide the most stable grouping.  

4. **PCA Compression:** Reduced the 3D RFM data into **two Principal Components** for clear visualization.

---

## Customer Personas Identified
- 🏆 **Champions (VIPs):** Exceptional spenders (Avg. KSh 29,000+) driving the majority of revenue.  
- 🤝 **Loyalists:** Regular visitors who shop frequently and recently.  
- 🌱 **New/Occasional:** Recent shoppers who haven't yet developed a high-frequency habit.  
- ⚠️ **At-Risk:** Former regulars who haven't visited in over 80 days.

---

## Business Impact
By using this segmentation engine, the supermarket can:  
- **Protect Revenue:** Identify VIPs for exclusive rewards.  
- **Prevent Churn:** Automate SMS discounts for "At-Risk" customers.  
- **Increase Frequency:** Upsell to "Occasional" shoppers based on recent activity.
