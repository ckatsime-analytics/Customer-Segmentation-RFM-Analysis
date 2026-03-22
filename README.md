# Customer Segmentation using RFM Analysis

## Project Overview

This project focuses on customer segmentation for an online retail business using RFM (Recency, Frequency, Monetary) analysis. The goal is to group customers based on their purchasing behavior and generate actionable business insights to support targeted marketing and customer retention strategies.

---

## Objectives

* Analyze customer purchasing patterns
* Segment customers into meaningful groups
* Identify high-value customers
* Detect customers at risk of churn
* Support data-driven marketing decisions

---

## Methodology

1. **Data Cleaning & Preprocessing**

   * Removed missing and invalid values
   * Handled outliers using winsorization

2. **Feature Engineering (RFM)**

   * **Recency**: Days since last purchase
   * **Frequency**: Number of transactions
   * **Monetary**: Total spending

3. **RFM Scoring**

   * Assigned scores using quartiles
   * Combined scores to form overall RFM score

4. **Customer Segmentation**

   * Champions
   * Loyal Customers
   * Potential Loyalists
   * At Risk
   * Lost Customers

---

## Key Insights

* **Champions** are the most valuable customers with high spending and frequent purchases
* **Loyal Customers** generate consistent revenue and should be retained
* **At Risk Customers** show declining activity and may churn
* **Lost Customers** require re-engagement strategies
* A small group of customers contributes a large portion of revenue

---

## Business Recommendations

* Offer **loyalty programs** for high-value customers
* Provide **targeted discounts** to At Risk customers
* Run **re-engagement campaigns** for Lost Customers
* Focus marketing efforts on profitable segments

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn
* Scikit-learn
* Google Colab

---

## 📁 Project Structure

* `customer_segmentation_rfm.ipynb` – Main analysis notebook
* `Online Retail dataset` – Dataset used for analysis

---

## 🚀 How to Run

1. Clone the repository
2. Open the notebook in Google Colab or Jupyter Notebook
3. Run all cells step by step

---

## 👤 Author

**Coster Katsime**
BBA – Business Analytics Fresher
📧 [ckatsime@gmail.com](mailto:ckatsime@gmail.com)

---

## ⭐ Acknowledgement

This project is developed as part of academic learning and demonstrates practical application of data analytics in a business context.



