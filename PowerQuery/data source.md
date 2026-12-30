# Multi-Source Report Guide: Pages, Import vs. DirectQuery & BigQuery

This report combines three data sources across separate pages:
- **Web data source** — Wikipedia table (Import)
- **Folder data source** — Combined Excel files (Import)
- **Bi query data source** — Google BigQuery table (DirectQuery or Import)

## How to Read Each Page (What You Are Seeing)

1. **Web data source**
   - Displays a cached snapshot scraped from Wikipedia at last refresh.
   - Good for reference/comparison visuals, but vulnerable to layout or table-index edits on the page.
2. **Folder data source**
   - Displays rows combined from your local folder files (for example, monthly Excel workbooks).
   - Accounts for most of the `.pbix` file size when imported into the model.
3. **Bi query data source**
   - In **DirectQuery**, visuals send live queries to BigQuery when you filter, cross-filter, or open the page instead of storing the table's rows inside the `.pbix`.
   - In **Table view**, DirectQuery tables do not show a cached row grid the way Import tables do.

## Import vs. DirectQuery

| Feature | Import | DirectQuery |
| --- | --- | --- |
| **Where data lives** | Compressed copy inside the `.pbix` / semantic model | Stays in the source; only connection/schema metadata is saved |
| **Speed / interactivity** | Usually fastest (in-memory engine) | Depends on database speed, network, and query load |
| **Data freshness** | Updated on manual or scheduled refresh | Near real-time on interactions/requeries |
| **`.pbix` file size** | Grows with imported tables/columns | Much smaller for that table (composite files still include Import tables) |
| **DAX & Power Query** | Fullest support | More restrictions on calculated columns and M steps |

## Do We Use DirectQuery Only on BigQuery?

No. **Import** is the default for most sources (including Excel/CSV folders and Web tables). **DirectQuery** is available on many supported relational databases and cloud warehouses—such as SQL Server, PostgreSQL, MySQL, Oracle, Snowflake, Azure Synapse/SQL, Databricks, and Google BigQuery—not just BigQuery.

## How to Check a Table's Mode in Power BI Desktop

1. Open **Model view** (relationship icon on the left rail).
2. Click the table, open **Properties → Advanced → Storage mode**.
3. Confirm whether it is **Import**, **DirectQuery**, or **Dual** (used in composite models).
