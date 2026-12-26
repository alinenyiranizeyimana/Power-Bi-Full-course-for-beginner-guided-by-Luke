# Data Jobs Analysis — Cards & Slicers Report

A two-page **Power BI** report showcasing **KPIs**, **Cards**, **Gauges**, **Multi-row cards**, and interactive **Slicers** (with **Sync slicers**, **Apply all slicers**, and **Clear all slicers** buttons).

---

## Origin & Credits

This project was created following **Luke Barousse's** course:

* **Course:** *Power BI for Data Analytics - Full Course for Beginners*
* **Instructor:** Luke Barousse

---

## Page 1: `Cards`

This page displays headline salary metrics, monthly KPI trends, salary distribution ranges, and role-level breakdowns using card-style visuals.

### 1. Median of yearly salary *(Card visual)*

1. Insert a **Card** visual in the top-left corner.
2. Drag `salary_year_avg` into **Fields** and set summarization to **Median** (renamed to `Median of yearly salary`).
3. Format the visual:
   * Under **Format visual → Visual → Callout value**, set **Decimal places** to `0` (displays **`$113K`** instead of `$113.25K`).
   * Keep **Display units** on **Auto** (or **Thousands**) so the `K` suffix stays visible.

### 2. Trend of salary over month KPI *(KPI visual)*

1. Insert a **KPI** visual next to the card.
2. Set the fields:
   * **Value:** `salary_year_avg` (**Median**)
   * **Trend axis:** `job_posted_date` (**Month**)
   * **Target:** Benchmark value or measure (if set to the same field as **Value**, the goal reads `Goal: $111,965 (+0%)` because it compares the latest month to itself).
3. Set the **Title** to `Trend of salary over month KPI`.

### 3. Salary Range Gauge *(Gauge visual)*

1. Insert a **Gauge** visual in the top-center/right area.
2. Set the fields:
   * **Value:** `salary_year_avg` — **Median** (`$113K`)
   * **Minimum value:** `salary_year_avg` — **Minimum** (`$15K`)
   * **Maximum value:** `salary_year_avg` — **Maximum** (`$920K`)
   * **Target value:** `salary_year_avg` — **Average** (`$121K`)
3. Set the **Title** to `Median of yearly salary, Min of salary, Max of salary and Average of salary`.

### 4. Select Job title *(Tile / Button Slicer — synced)*

1. Insert a **Slicer** visual in the top-right corner.
2. Drag `job_title_short` into **Field**.
3. Under **Format visual → Visual → Slicer settings → Options**, set **Style** to **Tile**.
4. Enable **Search** (from the `...` menu on the slicer) and **Show "Select all" option** under **Selection**.
5. Sync this slicer with the **`Slicers`** page (see the **Sync Slicers** section below).

### 5. Yearly & Hourly Salary by Role *(New Card visual)*

1. Insert the **Card (new)** visual in the bottom-left area.
2. Set the fields:
   * **Data (Values):**
     * `salary_year_avg` — **Median** (renamed to `Median of yearly salary`)
     * `salary_hour_avg` — **Median** (renamed to `Median of hourly salary`)
   * **Categories:** `job_title_short` (`Business Analyst`, `Cloud Engineer`, `Data Analyst`, etc.)
3. Format the visual:
   * To avoid narrow, rotated category labels overlapping on the left, adjust **Format visual → Visual → Categories** (set **Position** to **Top**) or widen the visual.

### 6. Role Salary & Job Count Summary *(Multi-row card visual)*

1. Insert a **Multi-row card** visual in the bottom-right area.
2. Add the following fields:
   * `job_title_short` (role header, e.g., `Senior Data Scientist`, `Machine Learning Engineer`, `Data Engineer`)
   * `salary_year_avg` — **Median** (`Median of yearly salary`)
   * `salary_hour_avg` — **Median** (`Median of hourly salary`)
   * `job_title_short` — **Count** (`Job count`)

---

## Page 2: `Slicers`

This page provides a dedicated slicer panel for filtering roles, posting dates, and salary ranges, paired with **Apply all slicers** and **Clear all slicers** buttons and a live summary chart.

### 1. Job title *(Dropdown Slicer)*

1. Insert a **Slicer** visual in the top-left corner.
2. Drag `job_title_short` into **Field**.
3. Under **Format visual → Visual → Slicer settings → Options**, set **Style** to **Dropdown**.

### 2. Select Job title *(Tile / Button Slicer — synced)*

1. Insert (or copy & sync) the **Select Job title** tile slicer next to the dropdown.
2. Confirm **Search** and **Select all** are enabled.

### 3. Action Buttons (`Apply all slicers` & `Clear all slicers`)

1. Go to the top ribbon: **Insert → Buttons**.
2. Add **Apply all slicers** (styled as an octagon button — lets users batch multiple slicer changes before refreshing visuals).
3. Add **Clear all slicers** (styled as a rounded blue button — resets all slicers on the page at once).
4. **Important:** In **Power BI Desktop**, hold **`Ctrl` + Left-click** to trigger buttons (single-click works automatically after publishing to the Power BI Service).

### 4. The top highest paying jobs *(Clustered bar chart)*

1. Insert a **Clustered bar chart** in the bottom-left area.
2. Set the fields:
   * **Y-axis:** `job_title_short`
   * **X-axis:** `salary_year_avg` — **Median** (`Job yearly median salary ($USD)`)
3. Set the **Title** to `The top highest paying jobs`.

### 5. Job posted date *(Between Range Slicer)*

1. Insert a **Slicer** visual on the right side.
2. Drag `job_posted_date` into **Field**.
3. Set **Style** to **Between** (displays the slider from `1/1/2024` to `12/31/2024`).

### 6. Yearly salary *(Between Range Slicer)*

1. Insert a **Slicer** visual below the date slicer.
2. Drag `salary_year_avg` into **Field**.
3. Set **Style** to **Between** (displays the slider from `$15,000` to `$920,000`).

---

## Using Sync Slicers

Use **Sync slicers** so a filter selected on one page (like `Select Job title` on the **`Slicers`** page) automatically applies to visuals on another page (like the **`Cards`** page).

1. In the top ribbon, go to **View → Sync slicers** to open the **Sync slicers** pane.
2. Select a slicer on your canvas (for example, **Select Job title**).
3. In the **Sync slicers** pane, check the boxes for each page:
   * **Sync column (circular arrows icon):** Keeps the filter selection synchronized across the checked pages.
   * **Visible column (eye icon):** Controls whether the slicer visual itself is shown or hidden on that page.
4. Repeat for any other slicers you want shared between **`Cards`** and **`Slicers`**.

---

## Troubleshooting Tips

* **Button doesn't work on single click:** In Power BI Desktop, use **`Ctrl` + Left-click** on **Clear all slicers** and **Apply all slicers** buttons. Also verify in the **Selection** pane that the button sits near the top of **Layer order** and **Action** is toggled **On**.
* **Extra decimals on Card (`$113.25K` → `$113K`):** Select the card, go to **Format visual → Visual → Callout value**, and set **Decimal places** to **`0`**. If it is still overridden, select the column in **Table view → Column tools** and change **Decimal places** from `Auto` to `0`.
* **KPI shows `+0%`:** Check that the **Target** field well isn't using the exact same measure/column as the **Value** field well.
* **Repeated vertical category labels on New Card visual:** Change the **Categories** header **Position** from **Left** to **Top**, or widen the visual container.

---

## Tools Used

* **Power BI Desktop**