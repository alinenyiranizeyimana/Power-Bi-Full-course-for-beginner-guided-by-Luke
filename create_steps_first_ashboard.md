# Data Jobs Dashboard (Power BI)

An interactive **Power BI** dashboard exploring global data job postings across three core roles: **Data Engineer**, **Data Analyst**, and **Data Scientist**.

![Data Jobs Dashboard](dashboard-screenshot.png)

---

## Origin & Credits

This project was created following **Luke Barousse's** course:
- **Course:** *Power BI for Data Analytics - Full Course for Beginners*
- **Instructor:** Luke Barousse

---

## Dashboard Overview

- **Total Job Count:** `340K` postings (filtered to the 3 selected roles)
- **Average Yearly Salary:** `$116K`
- **Average Hourly Salary:** `$47.73`
- **Visuals:**
  - **KPI Cards:** Job count, average yearly salary, and average hourly salary
  - **The top data jobs:** Horizontal bar chart comparing job counts by role
  - **Location of data jobs:** Map visual showing the geographic distribution of postings

---

## How to Recreate This Dashboard

### 1. Import and Prepare the Data
1. Open **Power BI Desktop** and load your job postings dataset.
2. In **Data** / **Column tools**, check the data types and default formatting for:
   - `salary_year_avg` → **Whole number**, Format: **Currency (`$`)**, Summarization: **Average**, Decimals: `0`
   - `salary_hour_avg` → **Decimal number**, Format: **Currency (`$`)**, Summarization: **Average**
   - `job_country` → Set **Data category** to **Country** (so the Map visual plots locations accurately)

### 2. Apply the Page Filter
1. Open the **Filters** pane on the right.
2. Drag **`job_title_short`** into **Filters on this page**.
3. Select **Basic filtering** and check:
   - `Data Analyst`
   - `Data Engineer`
   - `Data Scientist`

### 3. Add the Title & Rename the Page
1. Double-click the page tab at the bottom and rename it to **`Jobs data`**.
2. Insert a **Text box** at the top of the canvas and enter **`Data Jobs Dashboard`**.

### 4. Build the KPI Cards
Create three **Card** visuals across the top row:

1. **Job Count (`340K`)**
   - Field: `job_title_short` (Summarization: **Count**)
   - Label: `Job count`
2. **Average Yearly Salary (`$116K`)**
   - Field: `salary_year_avg` (Summarization: **Average**)
   - Label: `Average of yearly salary`
   - Formatting: Under **Format visual → General → Data format**, ensure it uses **Currency** with `0` decimal places (click **Reset to default** if a visual-level override hides the `$` symbol).
3. **Average Hourly Salary (`$47.73`)**
   - Field: `salary_hour_avg` (Summarization: **Average**)
   - Label: `Average of hourly salary`

### 5. Build the Bar Chart ("The top data jobs")
1. Add a **Clustered bar chart** on the bottom-left.
2. Set the fields:
   - **Y-axis:** `job_title_short` *(use `job_title_short`, not `job_title`, so it matches the page filter and shows only the 3 selected roles)*
   - **X-axis:** `job_title_short` (Summarization: **Count**)
3. Set the chart **Title** to `The top data jobs` and the **X-axis title** to `Job count`.

### 6. Build the Map Visual ("Location of data jobs")
1. Add a **Map** visual on the bottom-right.
2. Set the fields:
   - **Location:** `job_country`
   - **Bubble size:** `job_title_short` (Summarization: **Count**)
3. Set the visual **Title** to `Location of data jobs`.

---

## Troubleshooting Tips
- **Missing `$` symbol on a Card visual:** Check **Format visual → General → Data format**. If a visual-level override is set to `Decimal number`, click **Reset to default** so it inherits the `Currency` format from **Column tools**.
- **Bar chart shows extra job titles:** Verify the **Y-axis** uses `job_title_short` rather than the granular `job_title` column.

---

## Tools Used
- **Power BI Desktop**
