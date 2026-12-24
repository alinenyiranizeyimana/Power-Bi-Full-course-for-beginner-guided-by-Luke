# Data Jobs Analysis — Power BI Chart Types

A five-page **Power BI** report exploring global data job postings across salaries, degree requirements, remote work availability, job types, geographic locations, 2024 hiring trends, and additional analytical visuals.

---

## Origin & Credits

This project was created following **Luke Barousse's** course:

* **Course:** *Power BI for Data Analytics - Full Course for Beginners*
* **Instructor:** Luke Barousse

---

## Page 1: `Column and Bar chart`

This page compares median salaries, degree requirements, and top hiring locations across core data roles.

### 1. The top highest paying jobs *(Clustered bar chart)*

1. Insert a **Clustered bar chart** in the top-left corner.
2. Set the fields:
   * **Y-axis:** `job_title_short` (renamed to `Job title`)
   * **X-axis:** `salary_year_avg` — set summarization to **Median** (renamed to `Job yearly median salary ($USD)`)
3. Open **Filters on this visual**:
   * Drag `job_title_short` → **Filter type:** `Advanced filtering` → **contains** `Data` → click **Apply filter**.
4. Format the visual:
   * **Title:** `The top highest paying jobs`
   * **X-axis title:** `Job yearly median salary ($USD)`
   * Sort descending by **Median of `salary_year_avg`**.

### 2. Job with no degree required *(Stacked column chart)*

1. Insert a **Stacked column chart** in the top-right corner.
2. Set the fields:
   * **X-axis:** `job_title_short` (filtered to the 6 core data roles containing `Data`)
   * **Y-axis:** `job_title_short` — set summarization to **Count**
   * **Legend:** `job_no_degree_mention` (renamed to `No degree mentioned`, values: `False` / `True`)
3. Format the visual:
   * **Title:** `Job with no degree required`
   * **Y-axis title:** `Job title`
   * **Legend position:** Bottom left

### 3. The top paying jobs where they are located *(Clustered column chart)*

1. Insert a **Clustered column chart** in the bottom-left corner.
2. Set the fields:
   * **X-axis:** `job_country` (Country)
   * **Y-axis:** `salary_year_avg` — set summarization to **Median** (renamed to `Median of yearly salary`)
   * **Legend:** `job_title_short` (renamed to `Job title`)
3. Open **Filters on this visual**:
   * `job_title_short` → **Advanced filtering** → **contains** `Data`
   * `job_country` → **Filter type:** `Top N` → **Top** `4` → **By value:** `Count of job_country` → click **Apply filter** (displays `United Kingdom`, `United States`, `France`, `India`).
4. Format the visual:
   * **Title:** `The top paying jobs where they are located`
   * **Legend position:** Bottom left

### 4. Top job proportion with no degree required *(100% stacked bar chart)*

1. Insert a **100% stacked bar chart** in the bottom-right corner.
2. Set the fields:
   * **Y-axis:** `job_title_short` (filtered to the 6 core data roles containing `Data`)
   * **X-axis:** `job_title_short` — set summarization to **Count**
   * **Legend:** `job_no_degree_mention` (renamed to `No degree mentioned`, values: `False` / `True`)
3. Format the visual:
   * **Title:** `Top job proportion with no degree required`
   * **X-axis title:** `Job Count`
   * **Legend position:** Bottom left

---

## Page 2: `Line and Area Chart`

This page visualizes monthly 2024 hiring trends, role composition over time, and the relationship between yearly and hourly median pay.

### 1. Trend of jobs in 2024 *(Line chart — Monthly hierarchy)*

1. Insert a **Line chart** in the top-left corner.
2. Set the fields:
   * **X-axis:** `job_posted_date` (**Date Hierarchy** → **Month**)
   * **Y-axis:** `job_title_short` — set summarization to **Count** (renamed to `Job count`)
3. Format the visual:
   * **Title:** `Trend of jobs in 2024`
   * Under **Format visual → Visual → Lines**: set **Join type** to `Miter` and **Interpolation type** to `Linear` (for sharp, straight segments instead of curves).
   * Under **Analytics** (magnifying glass icon): optionally toggle **Min line** **On**.

### 2. Trend of jobs in 2024 using drill *(Line chart — Continuous date with Trend line)*

1. Duplicate the first line chart and place it next to it.
2. Replace the **Date Hierarchy** on the **X-axis** with the raw **`job_posted_date`** column (continuous date).
3. Under **Format visual → Visual → X-axis**, confirm **Type** is set to **Continuous**.
4. Open **Analytics** (magnifying glass icon) and toggle **Trend line** **On**.
5. Under **Format visual → Visual**, toggle **Data labels** **On**.
6. Set the **Title** to `Trend of jobs in 2024 using drill`.

### 3. Trend of jobs in 2024 using drill *(Stacked area chart)*

1. Insert a **Stacked area chart** in the top-right corner.
2. Set the fields:
   * **X-axis:** `job_posted_date` (continuous date)
   * **Y-axis:** `job_title_short` — set summarization to **Count** (renamed to `Job count`)
   * **Legend:** `job_title_short` (renamed to `Job Title`)
3. Set the **Title** to `Trend of jobs in 2024 using drill`.

### 4. Trend of jobs in 2024 using drill *(100% stacked area chart)*

1. Insert a **100% stacked area chart** directly below the stacked area chart.
2. Use the exact same fields:
   * **X-axis:** `job_posted_date` (continuous date)
   * **Y-axis:** `job_title_short` — set summarization to **Count** (renamed to `Job count`)
   * **Legend:** `job_title_short` (renamed to `Job Title`)
3. Set the **Title** to `Trend of jobs in 2024 using drill`.

### 5. Salary vs hourly paid jobs *(Line and clustered column chart)*

1. Insert a **Line and clustered column chart** in the bottom-left corner.
2. Set the fields:
   * **X-axis:** `job_title_short`
   * **Column y-axis:** `salary_year_avg` — set summarization to **Median** (renamed to `Median Yearly Salary ($USD)`)
   * **Line y-axis:** `salary_hour_avg` — set summarization to **Median** (renamed to `Median Hourly Salary ($USD)`)
3. Format the visual:
   * **Title:** `Salary vs hourly paid jobs`
   * **Data labels:** Toggle **On** (optional: enable **Background** on the line series so hourly labels stand out cleanly).
   * **Y-axis → Range:** Set **Maximum** to `150000` (if you want the columns to fill the vertical height).
   * **Legend → Options:** Position at **Top left** or **Bottom left**.
   * **Lines → Line:** Set **Width** to `3 px` for readability.

---

## Page 3: `Pie`

This page shows the proportion of jobs that require no degree, remote work availability, a scatter plot comparing median hourly vs. yearly pay across roles, and a treemap of job schedule types.

### 1. Portions of job don't require degree *(Pie chart)*

1. Insert a **Pie chart** in the top-left corner.
2. Set the fields:
   * **Legend:** `job_no_degree_mention` (`True` / `False`)
   * **Values:** `job_title_short` — set summarization to **Count**
3. Format the visual:
   * **Title:** `Portions of job don't require degree`
   * **Legend:** Toggle **Off**
   * **Detail labels:** Toggle **On** → set **Label contents** to `Category, percent of total` and **Percentage decimal places** to `0`.

### 2. Portions of remote job *(Donut chart)*

1. Insert a **Donut chart** in the top-right corner.
2. Set the fields:
   * **Legend:** `job_work_from_home` (`True` / `False`)
   * **Values:** `job_title_short` — set summarization to **Count**
3. Format the visual:
   * **Title:** `Portions of remote job`
   * **Legend:** Toggle **Off**
   * **Slices → Spacing:** Adjust **Inner radius** (e.g., `60%` for a thicker ring, or higher for a thinner ring).
   * **Detail labels:** Toggle **On** → set **Percentage decimal places** to `0`.
   * *(Optional)* Turn the center total label (`393K`) **On** or **Off** depending on your preference.

### 3. Hourly vs yearly salary of data jobs *(Scatter chart)*

1. Insert a **Scatter chart** in the bottom-left corner.
2. Set the fields:
   * **Values (Details):** `job_title_short`
   * **X-Axis:** `salary_year_avg` — set summarization to **Median** (renamed to `Median yearly salary`)
   * **Y-Axis:** `salary_hour_avg` — set summarization to **Median** (renamed to `Median hourly salary`)
3. Format the visual:
   * **Title:** `Hourly vs yearly salary of data jobs`
   * **Category label:** Toggle **On** (displays role names such as `Cloud Engineer`, `Data Engineer`, `Data Analyst`, etc.).
   * **Analytics** (magnifying glass icon) → **Trend line:** Toggle **On** (adds the dashed regression line).

### 4. The type of jobs *(Treemap)*

1. Insert a **Treemap** in the bottom-right corner.
2. Set the fields:
   * **Category:** `job_schedule_type` (displays `Full-time`, `Contractor`, `Internship`, `Part-time`, `Temp work`)
   * **Values:** `job_title_short` — set summarization to **Count** (renamed to `Job count`)
3. Format the visual:
   * **Title:** `The type of jobs`
   * **Data labels:** Toggle **On** (displays percentages such as `90%` for `Full-time`).
   * **Legend:** Toggle **On** at the bottom left.

---

## Configuring Edit Interactions (Page 3)

Use **Edit interactions** to control how each visual responds when you click a category in another visual (such as clicking **Full-time** in **The type of jobs** treemap).

### How to Set It Up

1. Select the source visual (for example, **The type of jobs** treemap).
2. In the top ribbon, go to **Format → Edit interactions**.
3. Small control icons will appear above the other visuals on the page:
   * **Filter *(funnel icon)*:** Recalculates the target visual using *only* the selected category (slices resize to add up to 100% for that selection).
   * **Highlight *(bar chart icon)*:** Keeps the target visual at its full-dataset size, dims unselected portions, and highlights the share belonging to your selection (this is the default on the Pie and Donut charts).
   * **None *(circle with slash)*:** Disconnects the target visual completely so clicking the source visual has no effect.
4. Click the icon you want on each visual:
   * **Portions of job don't require degree (Pie):** **Highlight** (or switch to **Filter** if you want the slices to recalculate to 100% for the selected job type).
   * **Portions of remote job (Donut):** **Highlight** (or **Filter** for within-category % recalculation).
   * **Hourly vs yearly salary of data jobs (Scatter):** **Filter** (re-plots median salaries for the selected category) or **None** (keeps overall medians static).
5. When finished, click **Format → Edit interactions** again to hide the icons.

---

## Page 4: `Maps` (ArcGIS & Global Postings)

This page compares geographic job postings, degree requirements by country, and median yearly salaries worldwide.

### 1. Countries that don't mention degree as requirement. *(Map visual)*

1. Insert a **Map** visual in the top-left corner.
2. Set **Location** to `job_country` (Data category: **Country**).
3. Set **Legend** to `job_no_degree_mention` (`True` / `False`) and **Bubble size** to `job_title_short` (Count).
4. Set the **Title** to `Countries that don't mention degree as requirement.`.

### 2. Where jobs are located globally? *(Filled map visual)*

1. Insert a **Filled map** visual in the top-right corner.
2. Set **Location** to `job_country` and **Legend** to `job_country` (or color scale by `salary_year_avg` Median).
3. Set the **Title** to `Where jobs are located globally?`.

### 3. Where are the highest paying jobs *(ArcGIS for Power BI)*

1. Insert the **ArcGIS for Power BI** visual in the bottom-left corner.
2. Drag `job_country` into **Location** and `salary_year_avg` (Median) into **Color**.
3. Set the **Title** to `Where are the highest paying jobs`.

### ArcGIS Toolbar Icons & Changing Map Colors

On the left side of the **ArcGIS for Power BI** visual, use the floating toolbar:

* **Layers *(stacked layers icon)*:** Opens the **Layers** pane for the map.
  * Select the **Symbology** tab and choose the active layer.
  * Open **Style options** (or **More options → Symbol system**) to change **Fill color**, **Color ramp**, outline colors, or **Reverse ramp colors**.
* **Basemap / Map tools:** Switch basemaps, search locations, or select regions directly on the map.

---

## Page 5: Additional Charts *(Ribbon, Waterfall, Funnel & Box and Whisker)*

### How to Add Additional Charts in Power BI

1. **Built-in visuals:** Select the icon directly inside **Visualizations → Build visual** (e.g., **Ribbon chart**, **Waterfall chart**, **Funnel chart**).
2. **Custom/AppSource visuals (e.g., Box and Whisker):**
   * Click **`...` (Get more visuals)** at the bottom of the **Visualizations** pane.
   * Select **Get more visuals** to open **AppSource** (Microsoft Marketplace).
   * Search for **Box and Whisker** (or any additional visual you need), click **Add**, then select it from the **Visualizations** pane.

### 1. Ribbon_Median of yearly salary *(Ribbon chart)*

1. Insert a **Ribbon chart** in the top-left corner.
2. Set the fields:
   * **X-axis:** `job_posted_date` (**Date Hierarchy** → **Quarter**)
   * **Y-axis:** `salary_year_avg` — set summarization to **Median**
   * **Legend:** `job_title_short` (Job title)
3. Set the **Title** to `Ribborn_Median of yearly salary`. Shows how salary ranks shift across quarters.

### 2. Sum of Amount *(Waterfall chart)*

1. Insert a **Waterfall chart** in the top-right corner.
2. Set the fields:
   * **Category:** `Comp` (`Basic salary`, `Benefit value`, `Stock options`, `Bonus`, `Taxes`, `Total`)
   * **Y-axis:** `Amount` (Sum)
3. Set the **Title** to `Sum of Amount`. Breaks down increases (blue), decreases (red), and the final total (purple).

### 3. Sum of Applicants *(Funnel chart)*

1. Insert a **Funnel chart** in the bottom-left corner.
2. Set the fields:
   * **Category:** `Stage` (`Viewed job posting` → `Clicked apply` → `Started application` → `Submitted` → `Interviewed` → `Hired`)
   * **Values:** `Applicants` (Sum)
3. Set the **Title** to `Sum of Applicants`. Visualizes candidate drop-off and overall conversion rate (`2.4%`).

### 4. Median of salary_year_avg *(Box and Whisker chart)*

1. Add the **Box and Whisker** custom visual from **AppSource** (`...` → **Get more visuals**).
2. Place it in the bottom-right corner and set:
   * **Category:** `job_title_short`
   * **Value:** `salary_year_avg` (Median)
3. Set the **Title** to `Median of salary_year_avg`. Shows quartiles, median dots, and salary spread across roles.

---

## Troubleshooting Tips

* **Curved instead of straight lines:** Under **Format visual → Visual → Lines**, change **Join type** from `Round` to `Miter` and confirm **Interpolation type** is `Linear`.
* **Missing Trend line option:** Power BI only shows **Trend line** in the **Analytics** pane when the **X-axis** uses a **Continuous** date/numeric field rather than a categorical **Date Hierarchy**.
* **Misleading drop on day 31:** If a daily line chart drops sharply at day 31, it's because only 7 months have 31 days. Drill back up to **Month** or use the continuous `job_posted_date` field.
* **Legend showing extra bars on the country chart:** A **Clustered column chart** with `job_title_short` in the **Legend** draws one bar per role inside each country cluster. Remove the **Legend** field if you want a single bar per country.
* **Highlight vs. Filter on Pie/Donut charts:** **Highlight** shows how much of the *overall* dataset slice comes from the clicked category; **Filter** recalculates the percentage *within* the clicked category.
* **Map visual retirement banner:** Legacy **Map** / **Filled map** visuals may show a retirement warning. Use the **Upgrade map** button or rebuild with **ArcGIS for Power BI**.

---

## Tools Used

* **Power BI Desktop**
* **ArcGIS for Power BI**
* **Microsoft AppSource** (custom visuals)
