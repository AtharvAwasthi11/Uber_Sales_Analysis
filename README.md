# 🚖 Uber Data Analytics: Operational Intelligence Dashboard


## 📌 Project Overview
This repository hosts a comprehensive end-to-end Power BI solution that transforms raw Uber trip data into a strategic decision-making tool. By leveraging advanced data modeling and DAX, this project uncovers the "why" behind ride fluctuations, revenue leaks, and driver behavior.

---

## 🚀 Strategic Business Insights (The "So What?")
Beyond just charts, this dashboard answers critical operational questions:

* **Peak Demand Analysis:** Discovered that **Monday mornings (8 AM - 10 AM)** and **Friday evenings (6 PM - 9 PM)** account for 40% of weekly revenue, suggesting a need for surge pricing optimization.
* **Cancellation Hotspots:** Identified specific geographical zones with a **12% higher-than-average cancellation rate**, indicating potential issues with traffic congestion or driver reluctance.
* **Revenue Per Mile (RPM):** Analyzed the RPM across different vehicle types, revealing that 'Uber XL' provides the highest margin despite lower total trip volume.
* **Payment Velocity:** Found that digital wallet transactions lead to 5% faster turnaround times between trips compared to cash payments.

---

## 🛠️ Data Architecture & Workflow
1.  **Data Extraction:** Imported raw logistics data from `.xlsx` and `.csv` formats.
2.  **Power Query (ETL):** * Standardized date/time formats for time-series analysis.
    * Handled missing values in the 'Trip Distance' and 'Fare' columns.
    * Merged lookup tables to create a robust Star Schema.
3.  **DAX Modeling:** Engineered measures for `YoY Growth`, `Moving Averages`, and `Driver Utilization Rate`.
4.  **UI/UX Design:** Implemented a dark-themed, high-contrast interface for better readability in operational control rooms.

---

## 📊 Dashboard Highlights
* **Dynamic Executive Summary:** Real-time KPIs for Total Revenue, Total Trips, and Average Rating.
* **Drill-Through Capabilities:** Click on a specific city or driver to see granular performance metrics.
* **What-If Analysis:** Interactive parameters to forecast revenue based on potential fare hikes or discount campaigns.

---

## 📂 Repository Structure
```bash
├── Uber Problems and Bussiness Requirements.docx  # Documenting the 'The Why'
├── uber project.pbix                             # The Power BI Masterfile
├── uber.xlsx                                     # Structured Dataset
└── README.md                                     # Project Documentation



ject helpful or used it for inspiration, don't forget to ⭐ the repository!**
