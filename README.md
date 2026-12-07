# UPI_Transaction_Analysis
Interactive Excel Dashboard analyzing 502K+ UPI transactions (₹44.25 Cr), uncovering trends across apps, banks, states, transaction types, hourly patterns, and fraud metrics.

# 📊 PhonePe UPI Transactions Analysis Dashboard (Excel)

![Dashboard Preview]<img width="1920" height="1080" alt="Dashboard_image" src="https://github.com/user-attachments/assets/8ddbc5b1-9a2e-4ddf-b939-2b4e891e26ec" />
C:\Users\Deep\Desktop\Become Data Analyst\UPI Transaction Analysis

## 📌 Project Overview
This interactive Microsoft Excel dashboard provides a comprehensive real-time overview and analysis of **502,887 UPI transactions** totaling **₹44.25 Crore**. Designed with a clean, modern UI inspired by PhonePe, it allows stakeholders to dynamically filter and explore transaction volumes, peak hours, top-performing apps, banking partners, regional performance, and fraud detection metrics.

---

## 🎯 Key Performance Indicators (KPIs)
* **Total Transactions:** `5,02,887`
* **Total Transaction Amount:** `₹44.25 Cr`
* **Total Cashback Distributed:** `₹34.63 L`
* **Overall Success Rate:** `91.00%`
* **Suspected Fraud Cases:** `17,089`

---

## 📈 Dashboard Highlights & Visuals
1. **Transaction Amount Over Time (Daily):** Area chart tracking daily transaction volume trends across the month (Days 1 to 30).
2. **Transaction by UPI App (Donut Chart):** Market share breakdown showing **PhonePe (49.75%)**, **Google Pay (21.31%)**, **Paytm (14.34%)**, **Amazon Pay (4.92%)**, **BHIM (3.84%)**, **Cred Pay (2.95%)**, and **WhatsApp Pay (2.89%)**.
3. **Transaction by Status (Donut Chart):** Breakdown of transaction outcomes — **Success (91.1%)**, **Failed (7.0%)**, **Pending (2.0%)**, and **Refunded (0.0%)**.
4. **Transaction Amount by State (Map & Bar Chart):** Geographic distribution highlighting top states like Maharashtra, Karnataka, Delhi, Rajasthan, and Uttar Pradesh.
5. **Transaction Amount by Bank:** Horizontal bar chart comparing top banks including HDFC Bank, Canara Bank, ICICI Bank, SBI, and Kotak Mahindra Bank.
6. **Transaction Amount by Transaction Type:** Compares **P2M (Peer-to-Merchant)** vs. **P2P (Peer-to-Peer)**, Bill Payments, Online Shopping, Recharge, Subscriptions, and Wallet Transfers.
7. **Hourly & Day-wise Patterns:** Identifies peak transaction hours throughout the day (0 to 23 hours) and a heatmap matrix comparing activity across days of the week.

---

## 🎛️ Interactive Features (Filter Panel)
The dashboard includes dynamic **Excel Slicers** on the left panel for instant data slicing by:
* **City** (Ahmedabad, Bengaluru, Chennai, Delhi, Hyderabad, Jaipur, Kolkata, Mumbai, Pune, Surat, etc.)
* **Gender** (Male, Female, Other)
* **Merchant Category** (Electronics, Fashion, Food & Dining, Grocery, Healthcare, Travel, Utilities, etc.)
* **Merchant Name** (Amazon, Flipkart, Swiggy, Zomato, Uber, Reliance, etc.)

---

## 🛠️ Tools & Techniques Used
* **Microsoft Excel:** Data Cleaning, Formatting, and Dashboard Design
* **Pivot Tables & Pivot Charts:** For dynamic data aggregation and visualization
* **Excel Formulas:** `GETPIVOTDATA`, `INT`, `TIMEVALUE`, Custom Number Formatting (`₹#,##0.00,," Cr"`)
* **Slicers:** For interactive multi-dimensional filtering

---

## 💡 Key Business Insights
* **Market Dominance:** PhonePe leads the UPI ecosystem with nearly **50%** of the total transaction share, followed by Google Pay and Paytm.
* **Merchant vs. Peer:** **P2M (Peer-to-Merchant)** transactions generate the highest monetary value compared to P2P transfers.
* **Peak Activity:** Transaction volumes surge significantly during evening hours (**6:00 PM to 9:00 PM**), indicating high consumer spending during post-work hours.
* **Reliability:** A strong **91% success rate** demonstrates high system stability, though ~17K suspected fraud flags highlight areas for stricter security monitoring.

---

## 🚀 How to Use
1. Download the `.xlsx` file from this repository.
2. Open it in **Microsoft Excel** (2016 or later recommended).
3. Use the **Filter Panel** on the left to slice the data by City, Gender, or Merchant details.
4. *(Tip)* Press `Ctrl + Shift + F1` in Excel for a full-screen dashboard experience!
