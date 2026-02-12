# 📊 Customer Segmentation using RFM Analysis

## 📌 Project Overview
This project performs Customer Segmentation using RFM (Recency, Frequency, Monetary) Analysis on an E-commerce dataset.

The objective is to analyze customer purchasing behavior and divide customers into meaningful segments such as:
- Champions
- Loyal Customers
- At Risk Customers
- Others

This segmentation helps businesses improve marketing strategies, retention, and revenue growth.

------------------------------------------------------------

## 📂 Dataset Used
Dataset: Online Retail II (UCI / Kaggle)

The dataset includes:
- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

------------------------------------------------------------

## 🛠 Tools & Technologies
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

------------------------------------------------------------

## 🔄 Project Workflow

1. Data Cleaning
   - Removed cancelled invoices
   - Dropped missing CustomerID values
   - Converted InvoiceDate to datetime format

2. Feature Engineering
   - Created TotalPrice column (Quantity × UnitPrice)

3. RFM Calculation
   - Recency: Days since last purchase
   - Frequency: Number of unique invoices
   - Monetary: Total amount spent

4. RFM Scoring
   - Applied quantile-based binning using qcut
   - Assigned scores from 1 to 4

5. Customer Segmentation
   Customers were grouped into:
   - Champions
   - Loyal
   - At Risk
   - Others

6. Visualization
   - Created bar chart for segment distribution

7. Export
   - Generated rfm_segments.csv

------------------------------------------------------------

## 📊 RFM Definitions
Recency (R): How recently a customer made a purchase  
Frequency (F): How often a customer purchases  
Monetary (M): How much money a customer spends  

------------------------------------------------------------

## 💡 Business Actions

Champions:
- Offer loyalty rewards
- Provide early product access
- Run referral programs

Loyal Customers:
- Upsell premium products
- Offer membership programs
- Provide personalized recommendations

At Risk Customers:
- Send re-engagement emails
- Offer discount campaigns
- Provide limited-time offers

Others:
- Run awareness campaigns
- Offer introductory discounts
- Use cross-selling strategies

------------------------------------------------------------

## 📁 Deliverables
- task15_rfm.ipynb
- rfm_segments.csv
- segment_actions.txt

------------------------------------------------------------

## 📈 Outcome
This project demonstrates how RFM analysis helps:
- Understand customer behavior
- Improve retention strategies
- Increase revenue through targeted marketing

------------------------------------------------------------

## 🚀 How to Run
1. Clone the repository
2. Upload dataset to working directory
3. Open task15_rfm.ipynb
4. Run all cells

------------------------------------------------------------

## 👤 Author
Prathamesh G Navle
