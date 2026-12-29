# 📊 PhonePe Pulse Data Visualization Dashboard

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red)
![MySQL](https://img.shields.io/badge/Database-MySQL-orange)
![Plotly](https://img.shields.io/badge/Visualization-Plotly-green)

## 📌 Project Overview
The PhonePe Pulse Data Visualization project analyzes digital payment trends across India using the PhonePe Pulse dataset. The project converts raw transaction data into meaningful insights through interactive dashboards.

This dashboard helps explore:
- Transaction patterns across states
- User engagement trends
- Insurance adoption
- Device usage patterns

The analysis helps identify growth opportunities and understand digital payment adoption across India.

---

## 🛠️ Technology Stack

- **Python**
- **Pandas**
- **MySQL**
- **Streamlit**
- **Plotly**
- **GitHub**

---

## 📂 Data Source

The dataset used in this project comes from the official PhonePe Pulse GitHub repository.

https://github.com/PhonePe/pulse

The dataset contains:
- Aggregated transaction data
- User statistics
- Insurance transaction data
- State and district level insights

---

## ⚙️ Project Workflow

1️⃣ Extract JSON data from the PhonePe Pulse repository  
2️⃣ Transform and clean the data using Python  
3️⃣ Store structured data in MySQL tables  
4️⃣ Perform analysis using SQL queries  
5️⃣ Build an interactive Streamlit dashboard  
6️⃣ Generate insights through visualizations  

---

## 📊 Dashboard Features

The Streamlit dashboard includes:

✔ Interactive India Map  
✔ State-level transaction analysis  
✔ User growth trends  
✔ Insurance adoption insights  
✔ Device usage analysis  
✔ Case study visualizations  

Users can filter data based on:
- Category (Transactions / Users / Insurance)
- Year
- Quarter

---

## 📈 Case Studies Included

### Case Study 1  
**Device Dominance and User Engagement Analysis**

### Case Study 2  
**Insurance Penetration and Growth Potential Analysis**

### Case Study 3  
**Transaction Analysis for Market Expansion**

### Case Study 4  
**User Engagement and Growth Strategy**

### Case Study 5  
**Insurance Transactions Analysis**

Each case study includes:
- SQL queries
- Data analysis
- Visualizations
- Business insights

---

## 🔍 Key Insights

- Maharashtra and Karnataka show the highest transaction values.
- Xiaomi and Samsung dominate smartphone usage among PhonePe users.
- Digital payments are growing rapidly across India.
- Insurance adoption is increasing but still has strong growth potential.
- Urban regions show higher engagement compared to rural regions.

---

## 💡 Business Recommendations

- Expand marketing efforts in high transaction states.
- Partner with smartphone manufacturers for promotional campaigns.
- Promote insurance services through targeted in-app offers.
- Increase awareness in regions with lower digital adoption.

---

## 📌 Conclusion

This project demonstrates how data analytics and visualization techniques can transform raw digital payment data into actionable insights.

The PhonePe Pulse dashboard provides an interactive platform to explore digital transaction trends and understand user behavior across India.
---

## 📸 Dashboard Preview

### Home Page

_Dashboard screenshot to be added._

---

## ▶️ Setup and Run

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/raginiboya/phonepe-pulse-dashboard.git
   cd phonepe-pulse-dashboard
   pip install -r requirements.txt
   ```

2. Install MySQL and create the database used by the scripts:

   ```sql
   CREATE DATABASE phonepe;
   ```

3. Download the PhonePe Pulse dataset from the official repository (https://github.com/PhonePe/pulse) into the `data/` folder, then run the `extract_*.py` scripts to load the aggregated, map, and top transaction/user/insurance tables into MySQL.

4. Set your MySQL password as an environment variable (the code reads it from `PHONEPE_DB_PASSWORD`; never hardcode it):

   ```bash
   # macOS/Linux
   export PHONEPE_DB_PASSWORD="your-mysql-password"
   # Windows PowerShell
   $env:PHONEPE_DB_PASSWORD="your-mysql-password"
   ```

5. Start the dashboard:

   ```bash
   streamlit run phonepe_dashboard.py
   ```

## 🙏 Data Source & Attribution

The raw data comes from the official [PhonePe Pulse](https://github.com/PhonePe/pulse) open dataset, and any upstream data/LICENSE files in this repository belong to that project. The extraction scripts, SQL analysis, case studies, and Streamlit/Plotly dashboard in this repository are my own work built on top of that dataset.

---

### 👩‍💻 Author

**Ragini Boya**  
Data Science Project – PhonePe Pulse Dashboard
