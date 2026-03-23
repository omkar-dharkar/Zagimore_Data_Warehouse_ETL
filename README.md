# Data Warehouse ETL Project

This repository demonstrates a complete ETL (Extract, Transform, Load) workflow using SQL DDL scripts and Python orchestration code. It moves data from an operational schema into a staging area and finally into a structured data warehouse.

---

## :file_folder: File Structure of the database

- **`zagimore.ddl`**  
  Defines the operational schema (e.g., `vendor`, `product`, `customer`, `store`) for raw data ingestion.

- **`staging_full.ddl`**  
  Sets up the staging environment tables in which raw data is cleansed and pre-processed before loading into the warehouse.

- **`snapshotsaggregates.ddl`**  
  Builds snapshot and aggregate tables (e.g., `productCategoryDimension`) for summarizing data across time.

- **`procedures.ddl`**  
  Contains stored procedures (e.g., `DailyStoreRefresh`) to automate incremental updates of dimension and fact tables.

- **`etlcode.ddl`**  
  Implements the extract step, creating an `IntermediateFactTable` to consolidate sales metrics from the operational schema.

- **`warehouse_creation.ddl`**  
  Creates the final data warehouse schema, including dimension tables (`Customer_Dimension`, `Store_Dimension`, `Calendar_Dimension`, etc.) and fact tables (`Revenue`, `UnitsSold`).

- **`sliteapproach.py`**  
  Python script using `sqlite3` to orchestrate the ETL process: executes DDL scripts, populates the calendar dimension in Python, and loads staging and warehouse databases.

- **`pymyapproach.py`**  
  Python script using `pymysql` for MySQL: automates database creation, executes DDL files, handles calendar population (via SQL or Python fallback), and refreshes staging and warehouse schemas.

---

## :rocket: Getting Started

### Prerequisites

- **Python 3.x**  
- **SQLite3** or **MySQL** server  
- If using MySQL, install dependencies:  
  ```bash
  pip install pymysql
  ```

### Running the ETL (SQLite)

1. Ensure you have Python 3 and `sqlite3` available.  
2. From the project root:
   ```bash
   python sliteapproach.py
   ```
3. This will create three databases:
   - `dharkao_zagimore.db` (operational)
   - `dharkao_datastaging_zagimore.db` (staging)
   - `dharkao_warehouse_zagimore.db` (data warehouse)

### Running the ETL (MySQL)

1. Update your MySQL credentials in `pymyapproach.py` under the `db_config` dictionary.  
2. Run:
   ```bash
   python pymyapproach.py
   ```
3. The script will create and populate the corresponding MySQL databases:
   - `dharkao_zagimore`
   - `dharkao_datastaging_zagimore`
   - `dharkao_warehouse_zagimore`

### Manual SQL Execution

If you prefer manual control, execute the DDL scripts in the following order against your database server:

```bash
-- 1. Operational schema
psql -f zagimore.ddl

-- 2. Staging schema
psql -f staging_full.ddl
psql -f snapshotsaggregates.ddl
psql -f procedures.ddl

-- 3. ETL extract
psql -f etlcode.ddl

-- 4. Warehouse schema
psql -f warehouse_creation.ddl
```

*(Replace `psql` with `mysql` or your client of choice.)*

---

<details>
  <summary>🔍 Show ETL & Schema Diagrams</summary>

  <p align="center">
    <img src="images/ETLProcess.png" alt="ETL Pipeline" width="300"/><br/>
    <em>Figure 1. ETL Pipeline Diagram</em>
  </p>

  <p align="center">
    <img src="images/zagimore.png" alt="Staging Schema" width="300"/><br/>
    <em>Figure 2. Staging Environment Schema</em>
  </p>

  <p align="center">
    <img src="images/staging.png" alt="Staging Schema" width="300"/><br/>
    <em>Figure 2. Staging Environment Schema</em>
  </p>

  <p align="center">
    <img src="images/warehouse.png" alt="Data Warehouse Schema" width="300"/><br/>
    <em>Figure 3. Data Warehouse Schema</em>
  </p>

  <hr/>

  <p align="center">
    <em>Figure 4. DailyStoreRefresh Stored Procedure Workflow</em>
  </p>

```sql
CREATE procedure DailyStoreRefresh()
BEGIN

INSERT INTO Store_Dimension(StoreId,StoreZip,RegioniD,RegionName,ExtractionTimestamp, PDLoaded, DVF,DVU, CurrentStatus)
SELECT s.storeid, s.storezip, r.regionid, r.regionname,NOW(),False, NOW(), '2040-01-01','C'
FROM dharkao_zagimore.store s, dharkao_zagimore.region r
WHERE s.regionid = r.regionid
AND s.StoreId not in (SELECT StoreId FROM dharkao_zagimore_ds.Store_Dimension);

INSERT INTO dharkao_zagimore_dw.Store_Dimension (StoreKey, StoreId,StoreZip,RegioniD,RegionName, DVF,DVU, CurrentStatus)
SELECT StoreKey, StoreId,StoreZip,RegioniD,RegionName,DVF,DVU, CurrentStatus
from Store_Dimension
WHERE PDLoaded=False;

UPDATE Store_Dimension
SET PDLoaded=True;
END

```
</details>




---

### 5. Collapsible “Details” sections  

<details>
<summary>🔍 Manual SQL Execution</summary>

```bash
psql -f zagimore.ddl
psql -f staging_full.ddl
...

---

## :handshake: Contributing

Contributions, issues, and feature requests are welcome! Feel free to open a pull request.
