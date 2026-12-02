# 🛍️ Shopping Trends Data Analysis

An exploratory data analysis (EDA) project analyzing **3,900 retail transactions** ($233,081 in total purchase volume) to uncover customer demographics, seasonal demand shifts, product performance, and purchasing behavior using Python.

---

## 📌 Project Overview
Understanding customer purchasing patterns helps retail businesses optimize inventory, refine regional and seasonal marketing campaigns, and improve customer targeting. This project inspects, cleans, and analyzes customer transaction data across 10 key features (`Age`, `Gender`, `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Location`, `Size`, `Color`, and `Season`) to answer core business questions.

---

## 📂 Repository Structure
* `Shopping_Trends_Data_Analysis.ipynb` — End-to-end Jupyter Notebook covering data inspection, cleaning, KPI calculation, EDA, and visualizations
* `shopping_trends_updated-selected-columns.csv` — Raw dataset containing 3,900 customer transaction records across 10 columns
* `LICENSE` — Project license
* `README.md` — Project documentation

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib
* **Environment:** Jupyter Notebook / Google Colab

---

## 📊 Key Business Metrics (KPIs)
* **Unique Customers:** 3,900
* **Total Transactions:** 3,900 (0 missing values, 0 duplicate rows)
* **Total Purchase Amount:** $233,081.00
* **Average Purchase Amount:** $59.76
* **Median Purchase Amount:** $60.00 (Range: $20.00 – $100.00)

---

## 💡 Key Insights from the Analysis
* **Top Product Category:** **Clothing** leads total purchase volume at **$104,264** across 1,737 purchases (~44.5% of transactions), followed by **Accessories** ($74,200) and **Footwear** ($36,093).
* **Most Purchased Items:** **Blouse**, **Pants**, and **Jewelry** tie as the top-purchased items (171 orders each), closely followed by **Shirt** (169) and **Dress** (166).
* **Seasonal Performance:** **Fall** generates the highest total purchase amount (**$60,018**) and highest average basket size (**$61.56**), while **Spring** sees the highest transaction count (**999 purchases**).
* **Customer Demographics:** Male shoppers account for **68.0%** of transactions (2,652 purchases vs. 1,248 for Female shoppers), though Female shoppers have a slightly higher average spend (**$60.25** vs. **$59.54**). Customers aged **60+** (788 purchases) and **50–59** (771 purchases) represent the most active age segments.
* **Size & Color Preferences:** Size **M** dominates demand with **1,755 purchases** ($105,167 total), followed by Size **L** (1,053 purchases). **Olive** is the most frequently selected color (177 orders).
* **Top Geographic Markets:** **Montana** ($5,784 across 96 orders), **Illinois** ($5,617), and **California** ($5,605) lead total purchase amounts across all 50 U.S. states.

---

## 🚀 How to Run Locally
1. **Clone the repository:** `git clone https://github.com/technicalabinesh/Shopping-Trends-Data-Analysis.git`
2. **Navigate to the folder:** `cd Shopping-Trends-Data-Analysis`
3. **Install dependencies:** `pip install pandas numpy matplotlib jupyter`
4. **Launch the notebook:** `jupyter notebook Shopping_Trends_Data_Analysis.ipynb`

---

## 👤 Author
**Abinesh M**  
GitHub: [@technicalabinesh](https://github.com/technicalabinesh)

