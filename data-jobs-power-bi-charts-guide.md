# Data Jobs Analysis — Power BI Chart Types

A multi-page **Power BI** report exploring global data job postings, median salaries, degree requirements, and 2024 hiring trends across core data roles.

![Column and Bar chart page](column-and-bar-chart.png) ![Line and Area Chart page](line-and-area-chart.png)

---

## Origin & Credits

This project was created following **Luke Barousse's** course:

* **Course:** *Power BI for Data Analytics - Full Course for Beginners*
* **Instructor:** Luke Barousse

---

## Dataset & Preparation

1. Load the **`job_postings_flat`** dataset into **Power BI Desktop**.
2. Verify column data types and default formatting in **Column tools**:
   * `salary_year_avg` → **Whole number**, Format: **Currency (`$`)**, Default summarization: **Median** (or set per visual)
   * `salary_hour_avg` → **Decimal number**, Format: **Currency (`$`)**, Default summarization: **Median**
   * `job_posted_date` → **Date** (supports both **Date Hierarchy** and **Continuous** timeline)
   * `job_no_degree_mention` → **True/False** (Boolean)
   * `job_country` → Set **Data category** to **Country**

---

## Page 1: `Column and Bar chart`

Rename the first page tab to **`Column and Bar chart`**. This page contains four visuals comparing salaries, geographic locations, and degree requirements across data roles (`Senior Data Scientist`, `Senior Data Engineer`, `Data Engineer`, `Data Scientist`, `Senior Data Analyst`, `Data Analyst`).

### 1. The top highest paying jobs (Clustered bar chart)

* **Visual type:** Clustered bar chart (top-left)
* **Y-axis:** `job_title_short` (renamed to `Job title`)
* **X-axis:** `salary_year_avg` → **Median** (renamed to `Job yearly median salary ($USD)`)
* **Filters on this visual:**
  * `job_title_short` → **Advanced filtering** → `contains` **`Data`**
* **Formatting:**
  * Title: `The top highest paying jobs`
  * Sort descending by median yearly salary

### 2. Job with no degree required (Stacked column chart)

* **Visual type:** Stacked column chart (top-right)
* **X-axis:** `job_title_short`
* **Y-axis:** `job_title_short` → **Count**
* **Legend:** `job_no_degree_mention` (renamed to `No degree mentioned`, showing `False` / `True`)
* **Filters on this visual:**
  * `job_title_short` → **Advanced filtering** → `contains` **`Data`**
* **Formatting:**
  * Title: `Job with no degree required`
  * Legend position: Bottom left

### 3. The top paying jobs where they are located (Clustered column chart)

* **Visual type:** Clustered column chart (bottom-left)
* **X-axis:** `job_country`
* **Y-axis:** `salary_year_avg` → **Median** (renamed to `Median of yearly salary`)
* **Legend:** `job_title_short` (renamed to `Job title`)
* **Filters on this visual:**
  * `job_title_short` → **Advanced filtering** → `contains` **`Data`**
  * `job_country` → **Top N** → Show **Top `4`** by **Value**: `Count of job_country` *(displays United Kingdom, United States, France, India)*
* **Formatting:**
  * Title: `The top paying jobs where they are located`
  * Legend position: Bottom left

### 4. Top job proportion with no degree required (100% Stacked bar chart)

* **Visual type:** 100% Stacked bar chart (bottom-right)
* **Y-axis:** `job_title_short`
* **X-axis:** `job_title_short` → **Count** (renamed to `Job Count`)
* **Legend:** `job_no_degree_mention` (renamed to `No degree mentioned`, showing `False` / `True`)
* **Filters on this visual:**
  * `job_title_short` → **Advanced filtering** → `contains` **`Data`**
* **Formatting:**
  * Title: `Top job proportion with no degree required`
  * Legend position: Bottom left

---

## Page 2: `Line and Area Chart`

Create a second page tab and rename it to **`Line and Area Chart`**. This page focuses on 2024 monthly trends and yearly vs. hourly median pay.

### 1. Trend of jobs in 2024 (Line chart — Date Hierarchy)

* **Visual type:** Line chart (top-left)
* **X-axis:** `job_posted_date` (**Date Hierarchy** → **Month**)
* **Y-axis:** `job_title_short` → **Count** (renamed to `Job count`)
* **Formatting:**
  * Title: `Trend of jobs in 2024`
  * **Lines → Line:** Set **Interpolation type** to **Linear** and **Join type** to **Miter** for crisp straight segments instead of rounded curves.
  * **Analytics pane:** Add a **Min line** (dashed reference line) to highlight the lowest posting month.

### 2. Trend of jobs in 2024 using drill (Line chart — Continuous date + Trend line)

* **Visual type:** Line chart (top-center)
* **X-axis:** `job_posted_date` *(use the raw continuous date field instead of Date Hierarchy so the **Trend line** option unlocks)*
* **Y-axis:** `job_title_short` → **Count** (renamed to `Job count`)
* **Formatting:**
  * Title: `Trend of jobs in 2024 using drill`
  * **X-axis → Type:** **Continuous**
  * **Analytics pane:** Toggle **Trend line** **On** (dashed black line)
  * **Data labels:** Turn **On** to display monthly counts directly on the peaks/troughs

### 3. Trend of jobs in 2024 using drill (Stacked area chart)

* **Visual type:** Stacked area chart (top-right)
* **X-axis:** `job_posted_date` (Continuous)
* **Y-axis:** `job_title_short` → **Count** (renamed to `Job count`)
* **Legend:** `job_title_short` (renamed to `Job Title`)
* **Formatting:**
  * Title: `Trend of jobs in 2024 using drill`
  * Legend position: Bottom left

### 4. Salary vs hourly paid jobs (Line and clustered column chart)

* **Visual type:** Line and clustered column chart (bottom-left)
* **X-axis:** `job_title_short`
* **Column y-axis:** `salary_year_avg` → **Median** (renamed to `Median of yearly salary ($USD)`)
* **Line y-axis:** `salary_hour_avg` → **Median** (renamed to `Median of salary_hour_avg`)
* **Formatting (recommended to match the course styling):**
  * Title: `Salary vs hourly paid jobs`
  * **Data labels:** Toggle **On** for both series (enable **Background** on the hourly salary line labels for readability)
  * **Y-axis → Range:** Optionally set **Maximum** to `150000` so the bars fill the height cleanly
  * **Lines → Line:** Set **Width** to `3 px`–`4 px`
  * **Legend → Options:** Place at **Top left** (or **Bottom left**)

### 5. Trend of jobs in 2024 using drill (100% Stacked area chart)

* **Visual type:** 100% Stacked area chart (bottom-right)
* **X-axis:** `job_posted_date` (Continuous)
* **Y-axis:** `job_title_short` → **Count** (renamed to `Job count`)
* **Legend:** `job_title_short` (renamed to `Job Title`)
* **Formatting:**
  * Title: `Trend of jobs in 2024 using drill`
  * Legend position: Bottom left

---

## Key Troubleshooting Notes

* **Line chart looks curved instead of straight:** Under **Format visual → Visual → Lines → Line**, set **Join type** to `Miter` and **Interpolation type** to `Linear` (toggle `Smooth` → `Linear` if cached).
* **Trend line option missing in Analytics pane:** Power BI hides **Trend line** when using a categorical **Date Hierarchy**. Switch the X-axis to the raw continuous `job_posted_date` field.
* **Misleading drop on Day 31:** Aggregating by **Day** (1–31) causes a sharp drop on day 31 because only 7 months have 31 days. Drill back up to **Month** or use a continuous date axis.
* **GitHub file size:** Do **not** zip raw CSVs or large `.pbix` files to push to GitHub. Add large datasets and caches to `.gitignore` and commit only lightweight project files, screenshots, and this `README.md`.

---

## Tools Used

* **Power BI Desktop**