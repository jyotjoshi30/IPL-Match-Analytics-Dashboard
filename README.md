# 🏏 IPL Match Analytics Dashboard (2008–2024)

An interactive Business Intelligence and Exploratory Data Analysis (EDA) dashboard built in **Microsoft Excel**, analyzing **1,095 Indian Premier League matches** across **17 seasons (2008–2024)**.

---

### 📌 Business Objective
Multi-season sports datasets span changing tournament formats, franchise rebrands, and shifting toss strategies. The goal of this project was to transform raw match-level logs (`matches_2008-2024`) into a clean, slicer-driven executive dashboard (`Dashboard`) capable of answering franchise performance, toss strategy, and championship consistency questions in one click.

---

### 🗂️ Workbook Architecture
* **`Dashboard`:** Executive visual layer featuring **10 interactive Pivot Charts** connected to a dynamic **Season Slicer (`2008–2024`)**.
* **`Pivot_Table`:** Analytical engine housing **11 Pivot Tables** aggregating match wins, toss decisions, Player of the Match leaders, result types, finals, and umpire appearances.
* **`matches_2008-2024` (`Table1`):** Structured 20-column master dataset (`ID`, `Season`, `City`, `Date`, `Match_Type`, `Player_of_Match`, `Venue`, `Team1`, `Team2`, `Toss_Winner`, `Toss_Decision`, `Winner`, `Result`, `Result_Margin`, `Target_Runs`, `Target_Overs`, `Super_Over`, `Method`, `Umpire1`, `Umpire2`).

---

### 📊 Key Insights & Metrics (2008–2024)
* **Most Successful Franchises:** **Mumbai Indians** lead overall match victories (**144 wins**), followed closely by **Chennai Super Kings (138 wins)** and **Kolkata Knight Riders (131 wins)**. Both MI and CSK share the record for most IPL titles (**5 championships each**), ahead of KKR (**3 titles**).
* **Toss Strategy Shift:** Captains overwhelmingly preferred chasing, opting to **field first in 704 matches (64.3%)** versus **batting first in 391 matches (35.7%)**.
* **Match Outcomes & Close Finishes:** Out of 1,095 matches, **578 (52.8%) were won by wickets** (chasing), **498 (45.5%) by runs** (defending), **14 ended in ties/Super Overs**, and **5 had no result**.
* **Top Match-Winners:** **AB de Villiers (25)** leads all-time Player of the Match awards, followed by **Chris Gayle (22)**, **Rohit Sharma (19)**, **David Warner (18)**, and **Virat Kohli (18)**.
* **Franchise Trend Deep-Dive:** Includes a dedicated season-by-season trajectory tracking **Mumbai Indians' wins (2008–2024)** alongside match officiating leaders (`AK Chaudhary` with 115 matches as Umpire 1; `S Ravi` with 83 as Umpire 2).

---

### 🛠️ Excel Skills Demonstrated
* **Data Structuring:** Excel Tables (`Table1`), schema standardization, and multi-tab separation between raw data, pivot calculations, and presentation layers.
* **Data Aggregation:** 11 multi-dimensional Pivot Tables with custom sorting and Top-10 value filters.
* **Interactive Visualization:** 10 Pivot Charts linked via a master **Season Slicer** for single-year and multi-year filtering.

---

### 🖼️ Dashboard Preview
*(Take 2 screenshots of your `Dashboard` tab in Excel, save them inside a `screenshots/` folder in this repository, and they will render automatically below)*

![IPL Executive Dashboard Overview](screenshots/dashboard_overview.png)
![IPL Toss, Finals & Franchise Trends](screenshots/dashboard_trends.png)
