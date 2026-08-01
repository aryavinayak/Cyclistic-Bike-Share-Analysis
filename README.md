📥 [Download Cleaned Master Workbook (.xlsx)](https://github.com/aryavinayak/Cyclistic-Bike-Share-Analysis/raw/main/CYCLISTIC%20BIKE%20SHAREMASTER%20SHEET.xlsx)
# Cyclistic-Bike-Share-Analysis
Google Data Analytics Capstone Case Study analyzing 12 months of Divvy bike-share data.
# 🚴 Cyclistic Bike-Share Case Study: How Does a Bike-Share Navigate Speedy Success?

**Author:** Vinayak Mulgir  
**Track:** Google Data Analytics Professional Certificate Capstone Project  
**Tools Used:** Google Sheets, Connected Sheets (BigQuery), SQL, Data Visualization  

---

## 📌 Executive Summary
Cyclistic’s finance analysts have concluded that converting casual riders into annual members is key to future growth. As a junior data analyst, the goal of this project is to analyze **12 months of bike-share usage data** to identify how casual riders and annual members use Cyclistic bikes differently. 

By uncovering these usage patterns, the marketing team can design targeted strategies to convert casual riders into loyal annual members.

------

## 📁 1. Raw Data Overview & Storage

* **Data Origin:** Official Public Divvy Trip Data (Cyclistic Dataset) covering 12 consecutive months.
* **Format:** Compressed `.zip` archives containing raw `.csv` files.
* **Volume:** Up to ~679,000+ rows per month during peak summer months.
* **Schema:** `ride_id` (STRING), `rideable_type` (STRING), `started_at` (TIMESTAMP), `ended_at` (TIMESTAMP), `start_station_name`, `start_station_id`, `end_station_name`, `end_station_id`, `start_lat`, `start_lng`, `end_lat`, `end_lng`, `member_casual` (STRING).
* **Storage Note:** Raw datasets were processed directly via Google Cloud BigQuery and Connected Sheets due to Excel/Sheets local row constraints.

---. **BigQuery Connection:** Ingested full 12-month dataset into Cloud BigQuery for high-volume handling.
2. **Controlled Extraction:** Handled Connected Sheets extraction limits by configuring custom 250,000-row representative samples for peak summer months (July/August).
3. **Locale & Data Parsing Fixes:**
   * Resolved US date format (`MM/DD/YYYY`) vs system locale conflicts by switching Spreadsheet Settings to **United States**.
   * Standardized raw numeric timestamp serials (`45694.64`) and text strings into uniform `Date time` formats.
   * Fixed `00:00:00` display errors on `COUNTA of ride_id` by re-formatting text masks to standard Integers.
4. **Calculated Columns:**
   * **Ride Duration:** Introduced `=(ended_at - started_at) * 1440` for total trip minutes.
   * **Date Dimensions:** Extracted weekday name (`=TEXT(C2, "dddd")`) and numeric index (`=WEEKDAY(C2)`).
   * **Haversine Trip Distance:** Implemented trigonometric spherical earth distance in kilometers while wrapping null end-coordinates in `IF` logic to prevent 8,600+ km Atlantic Ocean anomalies.
5. **Pivot Architecture & Master Consolidation:**
   * Generated monthly pivot breakdowns grouped by `rideable_type`, `day_of_week`, and `member_casual`.
   * Created a dual-sheet **Master Executive Dashboard**:
     * **Sheet 1 (Granular Daily Master):** Complete daily breakdowns without double-counted subtotal rows.
     * **Sheet 2 (Summary Totals Dashboard):** Clean month-by-month high-level metrics for chart building.

---

## 🎓 3. Key Technical Skills & Learnings

* **BigQuery & Connected Sheets Management:** Learned how enterprise cloud warehouses handle millions of rows and how row-limit capping affects browser performance.
* **Advanced Data Cleaning & Type Casting:** Mastered converting mixed plain-text string timestamps and raw Unix serial numbers into true datetime objects.
* **Geospatial Math (Haversine Formula):** Applied spherical trigonometry formulas to derive real-world physical distances from latitude/longitude coordinates.
* **Data Pipeline Optimization & Error Handling:** Handled missing spatial data (`NULL` lat/lng), prevented `0,0` coordinate skewing, and eliminated double-counting errors by removing subtotal rows.
* **Dashboard Architecture & UX:** Built executive-ready dashboards with clear visual hierarchy, merged vertical anchors, and chart-optimized summary layouts.

---

## 📝 2. Chronological Step-by-Step Workflow

## 🧭 The 6 Phases of Data Analysis

### 1. ❓ ASK
* **Primary Business Task:** How do annual members and casual riders use Cyclistic bikes differently?
* **Key Stakeholders:**
  * **Lily Moreno:** Director of Marketing (Responsible for campaigns)
  * **Cyclistic Executive Team:** Decision-makers approving marketing strategy
  * **Cyclistic Marketing Analytics Team:** Primary analytics group

---

### 2. 🗂️ PREPARE
* **Data Source:** 12 months of official Cyclistic trip data (Divvy dataset).
* **Data Integrity (ROCCC):**
  * **Reliable & Original:** First-party data collected directly from bike docks.
  * **Comprehensive & Current:** Covers full monthly cycles across the entire year.
  * **Cited:** Publicly available under license.
* **Data Organization:** Each month’s file contains trip details including `ride_id`, `rideable_type`, `started_at`, `ended_at`, station names/IDs, and rider classification (`member_casual`).

---

### 3. 🧹 PROCESS
Due to high data volume (e.g., peak summer month reaching **679,000+ rows**), BigQuery and Connected Sheets were utilized alongside standard Google Sheets.

#### Data Cleaning & Transformation Checklist:
1. **Timestamp Normalization:** Resolved locale date-parsing errors (`MM/DD/YYYY` vs `DD/MM/YYYY`) by converting all string timestamps to standard `Date time` serial formats.
2. **Calculated Columns Added:**
   * **`ride_length`**: Calculated trip duration in minutes using `=(ended_at - started_at) * 1440`.
   * **`weekday`**: Extracted day name using `=TEXT(started_at, "dddd")`.
   * **`day_of_week`**: Numeric day index (1 = Sunday, 7 = Saturday) via `=WEEKDAY(started_at, 1)`.
   * **`distance`**: Calculated trip distance in km using standard Haversine distance formula:
     `=6371 * 2 * ASIN(SQRT(SIN(RADIANS(lat2-lat1)/2)^2 + COS(RADIANS(lat1))*COS(RADIANS(lat2))*SIN(RADIANS(lng2-lng1)/2)^2))`
3. **Data Quality Fixes:**
   * Handled missing/null end-coordinates to prevent outlier distance spikes (e.g., 8,600+ km anomalies).
   * Excluded trips with negative ride lengths or zero/blank values.

---

### 4. 📊 ANALYZE
Analysis was conducted across all 12 months by generating granular daily pivot summaries and high-level monthly aggregate tables.

#### Key Findings & Business Insights:

1. **Ride Duration (Casual vs. Member):**
   * **Casual Riders:** Consistently log significantly higher **average ride lengths** (~20–30+ minutes), indicating leisure, sightseeing, and weekend recreation.
   * **Annual Members:** Exhibit shorter, predictable ride lengths (~10–15 minutes), pointing to structured daily commuting routines.

2. **Weekly Usage Patterns:**
   * **Members:** Peak volume occurs on **weekdays (Tuesday – Thursday)** during morning/evening commute hours.
   * **Casuals:** Peak volume surges on **weekends (Saturday & Sunday)** near parks and waterfront stations.

3. **Seasonal Trends:**
   * Peak riding activity for both segments surges during summer months (**June – August**), while winter months (**Jan – Feb**) experience a drop in casual volume.

---

### 5. 🎨 SHARE
* Consolidated monthly summaries into a central **Master Executive Dashboard**.
* Standardized table formatting and structure for seamless visualization in Google Sheets / Tableau.

#### Summary Pivot Preview:
| Month | User Type | Ride Pattern | Avg Ride Duration | Peak Days | Primary Motivation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Year-Round** | **Casual** | Long, flexible rides | High (~20-30 min) | Saturday / Sunday | Leisure / Tourism |
| **Year-Round** | **Member** | Short, rapid rides | Low (~10-15 min) | Tue / Wed / Thu | Daily Commute |

---

### 6. 💡 ACT (Top 3 Recommendations)

Based on the analytical findings, here are 3 actionable recommendations for Lily Moreno:

1. **Weekend & Summer Pass Conversion Campaign:**
   * Target casual riders who frequently ride on weekends during summer with a specialized discount when upgrading to an Annual Membership.

2. **Commuter Incentive Trial:**
   * Offer casual riders a "Workweek Pass" trial that credits their rides toward a discounted full-year membership.

3. **In-App & Station Digital Ads:**
   * Position targeted digital ads near popular weekend tourist/park stations highlighting the cost savings of annual memberships for riders taking trips over 20 minutes.
