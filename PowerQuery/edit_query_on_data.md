# Power Query Edit Queries Checkpoint (4:42:00)

Jump directly into the **Edit Queries / Power Query** section of Luke Barousse's *Power BI for Data Analytics - Full Course for Beginners* at **4 hours 42 minutes**:

- **Direct timestamp link:** [Power BI for Data Analytics - Full Course for Beginners (4:42:00)](https://www.youtube.com/watch?v=FwjaHCVNBWA&t=16920s)

## Quick Prep Before You Hit Play

1. Open your working `.pbix` file in Power BI Desktop (for example, your renamed multi-source report with `monthly_files_3months`, `Nominal GDP sector c...`, and `products_biquery`).
2. Keep a backup copy of the `.pbix` file before editing query steps so you can roll back easily if needed.
3. Click **Home → Transform data** to open the **Power Query Editor**.

## What to Watch For in Power Query

- **Applied Steps order:** Always select the **last step** at the bottom of **APPLIED STEPS** before adding, renaming, reordering, or transforming columns unless you intentionally want to insert an intermediate step.
- **Data type changes:** Watch whether a type change creates a new step or edits `Table.TransformColumnTypes`; delete the step or adjust the formula bar if a replacement goes wrong.
- **Storage mode impact:** Remember that **Import** tables store snapshots inside the `.pbix`, while **DirectQuery** tables (such as BigQuery) query live without caching full row grids locally.
- **Close & Apply:** Review the preview grid first, then click **Close & Apply** to push your changes to the report model.
