# 03 — ETL and Data Warehouse Interview Q&A

Simple, honest answers for a junior data engineer. Practice speaking the "Say this" lines out loud.

### Q1. What is the difference between ETL and ELT?
**Say this:** "In ETL, we extract data, transform it first, and then load it into the target. In ELT, we load the raw data first and transform it inside the warehouse. ELT is common with cloud warehouses because they have strong compute power. I learned both concepts in training and used ETL style in my practice projects."
**Matlab (Hindi):** ETL me pehle data saaf karke warehouse me dalte hain. ELT me pehle raw data dalte hain, phir warehouse ke andar hi transform karte hain.
**Example:** My project github.com/waghsudhir007/etl-sales-pipeline follows ETL — extract sales data, clean it in Python, then load it.
**Follow-up trap:** They may ask which one is better — answer: it depends on data size, tools, and where transformation is cheaper and easier.

### Q2. What is the difference between batch and real-time processing?
**Say this:** "Batch processing handles data in groups at a fixed time, like every hour or every day. Real-time or streaming processing handles data continuously, as soon as it arrives. Batch is simpler and cheaper, real-time is needed when delay is not acceptable. I have built practice projects for both styles."
**Matlab (Hindi):** Batch matlab data jama karke ek time par process karna. Real-time matlab data aate hi turant process karna, jaise live order ya fraud alert.
**Example:** github.com/waghsudhir007/etl-sales-pipeline is batch, and github.com/waghsudhir007/realtime-order-stream-pipeline is my streaming practice project.
**Follow-up trap:** They may ask for a real-time use case — give fraud detection, live dashboard, or order tracking.

### Q3. What is a fact table and a dimension table?
**Say this:** "A fact table stores measurable numbers, like sales amount, quantity, and order count. A dimension table stores descriptive details, like customer name, product name, and date. We join facts with dimensions to answer business questions. I used this design in my retail warehouse project."
**Matlab (Hindi):** Fact table me numbers hote hain jinpar calculation hota hai. Dimension table me us number ki detail hoti hai — kis customer ne, konsa product, kab kharida.
**Example:** In github.com/waghsudhir007/retail-data-warehouse, sales amount is in the fact table and customer and product details are in dimension tables.

### Q4. What is the difference between star schema and snowflake schema?
**Say this:** "In a star schema, one fact table connects directly to dimension tables, and dimensions are not split further. In a snowflake schema, dimensions are normalized and split into smaller tables. Star schema is simpler and faster for reporting, so it is used more in warehouses. I have practiced star schema in my project."
**Matlab (Hindi):** Star schema simple hota hai — beech me fact, aas-paas dimensions. Snowflake schema me dimension ko aur chhote tables me tod dete hain, isliye join zyada lagte hain.
**Example:** github.com/waghsudhir007/retail-data-warehouse uses a star schema for sales reporting.
**Follow-up trap:** They may ask why star is faster — answer: fewer joins, so queries are simpler and quicker.

### Q5. What is SCD Type 1 and SCD Type 2?
**Say this:** "SCD means Slowly Changing Dimension, for data that changes slowly, like customer address. Type 1 overwrites the old value, so history is lost. Type 2 keeps history by adding a new row with start and end dates. I learned this in training and understand when to use each type."
**Matlab (Hindi):** Type 1 me purani value mita kar nayi likh dete hain. Type 2 me purani row band karke nayi row banate hain, taaki purana record bhi mil sake.
**Follow-up trap:** They may ask which type for customer address change — answer: Type 2 if history is needed for old reports, Type 1 if only latest value matters.

### Q6. What is incremental load?
**Say this:** "Incremental load means loading only new or changed data, not the full data every time. We track it using a date column, an ID, or a last-loaded timestamp. This saves time and cost, especially for large tables. I practiced this idea in my ETL project."
**Matlab (Hindi):** Har baar pura data dobara load karne ki jagah sirf naya ya badla hua data load karna hi incremental load hai.
**Example:** In github.com/waghsudhir007/etl-sales-pipeline, only new sales records after the last run date need to be loaded.
**Follow-up trap:** They may ask the opposite — full load means reloading the complete table, used for small tables or first-time load.

### Q7. What is CDC?
**Say this:** "CDC means Change Data Capture. It captures insert, update, and delete changes from a source database. Instead of copying the full table, we move only the changes to the target. I am learning CDC concepts in training, I have not used it in production."
**Matlab (Hindi):** Source database me jo change hua — naya record, update, ya delete — sirf wahi change pakad kar target me bhejna CDC hai.
**Follow-up trap:** They may ask how CDC is done — answer: using database logs, timestamps, or tools that read transaction logs.

### Q8. What data quality checks do you do in a pipeline?
**Say this:** "I check for null values in important columns, duplicate records, and correct data types. I also check row counts between source and target, and valid ranges, like amount should not be negative. If a check fails, bad records should be logged or quarantined, not silently loaded. I added basic checks in my practice projects."
**Matlab (Hindi):** Data sahi hai ya nahi, ye check karna zaroori hai — khali value, duplicate, galat amount. Galat data ko alag rakhna chahiye, report kharab nahi karni chahiye.
**Example:** In github.com/waghsudhir007/sql-sales-analysis, I checked for duplicates and nulls before writing analysis queries.

### Q9. What is idempotency in a data pipeline?
**Say this:** "Idempotency means running the same pipeline again gives the same result, without duplicates. If a job fails and we rerun it, the data should not double. We achieve this with proper keys, delete-and-reload for a partition, or merge logic. This is important for safe retries."
**Matlab (Hindi):** Ek hi job do baar chale to data double nahi hona chahiye, result ek jaisa hi rehna chahiye. Isse fail hone par job dobara chalana safe hota hai.
**Follow-up trap:** They may ask why it matters — answer: because pipelines fail and retries are normal in real work.

### Q10. What is the difference between a surrogate key and a natural key?
**Say this:** "A natural key comes from the source, like customer ID or email. A surrogate key is a new ID created by the warehouse, usually a simple number. Surrogate keys help when source keys change or when we keep history with SCD Type 2. I used surrogate keys in my warehouse project."
**Matlab (Hindi):** Natural key source system se aati hai. Surrogate key warehouse khud banata hai, taaki history aur change ko aasani se sambhal sakein.
**Example:** In github.com/waghsudhir007/retail-data-warehouse, dimension tables use surrogate keys linked from the fact table.

### Q11. What is the difference between OLTP and OLAP?
**Say this:** "OLTP systems handle daily transactions, like placing an order or updating a record. OLAP systems handle analysis and reporting on large historical data. OLTP needs fast small writes, OLAP needs fast big reads and aggregations. A data warehouse is an OLAP system."
**Matlab (Hindi):** OLTP roz ke kaam ke liye hai — order lena, payment karna. OLAP report aur analysis ke liye hai — pichhle saal ki total sales dekhna.
**Follow-up trap:** They may ask why we do not report directly on OLTP — answer: heavy reports will slow down daily transactions.

### Q12. How do you handle a pipeline failure?
**Say this:** "First, I check the logs to find where and why it failed — source, transformation, or load step. Then I fix the cause, like bad data, missing file, or connection issue, and rerun safely. The pipeline should have alerts, retries for temporary issues, and no duplicate data on rerun. My support experience helps me in calm troubleshooting and clear communication."
**Matlab (Hindi):** Pehle log dekh kar galti dhundho, phir karan theek karke job dobara chalao. Dobara chalane par duplicate data nahi aana chahiye, aur team ko alert milna chahiye.
**Example:** In github.com/waghsudhir007/live-api-data-pipeline, handling API failure and retry is part of the design.
