# Data Jobs Analysis — Tables & Matrix Report

A standalone **Power BI** report focusing on job-level details with a **Star rating** quick measure, conditional formatting, and an aggregated summary **Matrix** with **data bars**, **background color scaling**, and **sparklines**.

---

## Origin & Credits

This project was created following **Luke Barousse's** course:

* **Course:** *Power BI for Data Analytics - Full Course for Beginners*
* **Instructor:** Luke Barousse

---

## 1. Detailed Job Postings Table *(Table visual)*

A **Table** visual showing individual job postings with a custom quick measure and conditional formatting.

### Fields Included

* **`Salary star rating`** *(Quick measure — Star rating)*
* **`Job Title`** (`job_title_short`)
* **`Job Title(Full)`** (`job_title`)
* **`Company`** (`company_name` — sorted ascending `▲`)
* **`Yearly salary`** (`salary_year_avg` — **Median**)
* **`Job type`** (`job_schedule_type`)

### How to Create the `Salary star rating` Quick Measure

1. In the **Data** pane, right-click `job_postings_flat` → **New quick measure**.
2. Under **Calculation**, choose **Star rating**.
3. Configure the fields:
   * **Base value:** `Median of salary_year_avg`
   * **Number of stars:** `5`
   * **Value for lowest star rating:** `75000`
   * **Value for highest star rating:** `150000`
4. Click **Add**, rename the generated measure to `Salary star rating`, and drag it into the first column of the table.

### Conditional Formatting & Styling

1. **Yearly salary *(Data bars)*:** Click the dropdown arrow on **Yearly salary** in the **Columns** well → **Conditional formatting → Data bars** → choose a light blue bar color.
2. **Job type *(Icons)*:** Click the dropdown arrow on **Job type** → **Conditional formatting → Icons** → set rules (e.g., green up-arrow circle for `Full-time`, gray circle for blank/other values).
3. **Alternating row shading:** Go to **Format visual** (paintbrush icon) → **Visual → Style presets** and select **Default**.

---

## 2. Job Summary Matrix with Sparklines *(Matrix visual)*

A **Matrix** visual summarizing counts, median pay, and hiring trends by role.

### Fields Included

* **Rows:** **`Job title`** (`job_title_short` — expandable with `+` icons)
* **Values:**
  * **`Job count`** (`Count of job_title_short`, sorted descending `▼` — Total: `479K`)
  * **`Median of yearly salary`** (Total: `$113K`)
  * **`Median of hourly salary`** (Total: `$48`)
  * **`Job trends`** *(Sparkline)*

### Conditional Formatting & Sparklines

1. **Job count *(Background color)*:** Click the dropdown arrow on **Job count** → **Conditional formatting → Background color** → set a light-to-dark blue gradient.
2. **Median of yearly salary & Median of hourly salary *(Data bars)*:** Apply **Conditional formatting → Data bars** to both columns to visually compare pay across roles.
3. **Job trends *(Sparkline)*:**
   * Click the dropdown arrow on **`Job count`** in the **Values** well and select **Add a sparkline**.
   * **Y-axis:** `Count of job_title_short`
   * **X-axis:** `job_posted_date` (**Month** or continuous date)
   * Click **Create**, then rename the new column header to **`Job trends`**.
   * *(Optional)* Under **Format visual → Visual → Sparklines**, turn on **Markers** to highlight key points such as the high point.

---

## Troubleshooting Tips

* **Table row order mismatch:** Check the small sort arrow (`▲` / `▼`) under the column header—click it to flip between ascending (`A → Z`) and descending (`Z → A`).
* **Missing alternating gray rows:** Under **Format visual → Visual → Style presets**, select **Default** (or check **Values → Alternating background color**).
* **Selected row stays gray:** Click an empty area of the report canvas to clear any active row selection.

---

## Tools Used

* **Power BI Desktop**