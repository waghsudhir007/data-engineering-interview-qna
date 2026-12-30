# 04 — Cloud and Tools Interview Q&A

Simple, honest answers for a junior data engineer. These tools are concepts learned in training, not production experience — say that clearly.

### Q1. What is Snowflake and why is it used?
**Say this:** "Snowflake is a cloud data warehouse for storing and analysing large data. It separates storage and compute, so we can scale each one separately. It is easy to manage because we do not handle servers ourselves. I am learning Snowflake in training and I understand its basic concepts."
**Matlab (Hindi):** Snowflake cloud par chalne wala data warehouse hai. Data rakhna aur query chalana alag-alag scale ho sakta hai, isliye ye flexible hai.
**Follow-up trap:** They may ask if you used it in production — answer honestly: no, learning in training with practice concepts.

### Q2. What is a virtual warehouse in Snowflake?
**Say this:** "A virtual warehouse in Snowflake is the compute resource that runs queries. We can start it, stop it, and change its size based on workload. Bigger warehouse means more power and more cost. Different teams can use different warehouses on the same data."
**Matlab (Hindi):** Virtual warehouse Snowflake ki query chalane wali taakat hai. Kaam zyada ho to bada karo, kaam na ho to band karo taaki paisa bache.
**Follow-up trap:** They may ask why separate warehouses help — answer: one heavy query does not slow down other users.

### Q3. What is the difference between Azure and AWS?
**Say this:** "Azure is Microsoft's cloud platform and AWS is Amazon's cloud platform. Both provide storage, compute, databases, and data services with different names. The core concepts are similar, only service names and screens are different. I am learning Azure concepts in training, and I understand AWS at a basic level."
**Matlab (Hindi):** Dono hi badi cloud companies hain — Azure Microsoft ka, AWS Amazon ka. Kaam ek jaisa hai, bas service ke naam alag hote hain.
**Example:** Azure Data Factory is similar in purpose to AWS Glue for ETL work.

### Q4. What is Databricks and Spark?
**Say this:** "Apache Spark is an engine for processing very large data in parallel across many machines. Databricks is a cloud platform built around Spark that makes it easier to use. It is used for big data ETL, data engineering, and machine learning work. I am learning these concepts in training, not from production work."
**Matlab (Hindi):** Spark bade data ko tod-tod kar ek saath process karta hai, isliye tez hai. Databricks usi Spark ko cloud par aasani se chalane ka platform hai.
**Follow-up trap:** They may ask when Spark is needed — answer: when data is too large for one machine or normal SQL tools.

### Q5. What is dbt and what is its role?
**Say this:** "dbt is a tool for transforming data inside the warehouse using SQL. We write SQL models, and dbt handles the order of running them and their dependencies. It also helps with testing and documentation of transformations. I am learning dbt concepts in training."
**Matlab (Hindi):** dbt warehouse ke andar SQL se data transform karne ka tool hai. Konsi table pehle banegi, konsi baad me — ye order dbt khud sambhalta hai.
**Follow-up trap:** They may ask if dbt extracts data — answer: no, dbt mainly does transformation, extraction is done by other tools.

### Q6. What is Apache Airflow and what is its role?
**Say this:** "Airflow is a tool to schedule and monitor data pipelines. We define tasks and their order in a DAG, which is a directed acyclic graph. Airflow runs tasks on time, shows failures, and supports retries. I understand the concept from training and practice study."
**Matlab (Hindi):** Airflow pipeline ko time par chalane aur dekhne ka tool hai. Kaunsa kaam pehle, kaunsa baad me — ye DAG me likhte hain.
**Example:** A daily ETL like github.com/waghsudhir007/etl-sales-pipeline would normally be scheduled by a tool like Airflow in a company.
**Follow-up trap:** They may ask if Airflow processes data itself — answer: no, Airflow orchestrates tasks, other tools do the actual processing.

### Q7. What is Kafka? Explain the basics.
**Say this:** "Kafka is a platform for streaming data in real time. Producers send messages to topics, and consumers read those messages. It can handle very high volume and keeps messages for a configured time. I am learning Kafka basics in training, I have not used it in production."
**Matlab (Hindi):** Kafka live data ko ek jagah se dusri jagah bhejne ka system hai. Bhejne wala producer, lene wala consumer, aur beech me topic hota hai.
**Example:** My github.com/waghsudhir007/realtime-order-stream-pipeline practices streaming ideas; Kafka is the tool companies often use for this at scale.
**Follow-up trap:** They may ask producer vs consumer — answer clearly with one order example.

### Q8. What is the difference between a data lake, data warehouse, and lakehouse?
**Say this:** "A data lake stores raw data in files, in many formats, at low cost. A data warehouse stores clean, structured data for reporting. A lakehouse combines both — raw storage with warehouse-like table management and query features. I learned these concepts in training."
**Matlab (Hindi):** Data lake me raw data sasta rakha jata hai. Warehouse me saaf data report ke liye hota hai. Lakehouse dono ke fayde ek saath deta hai.
**Follow-up trap:** They may ask an example tool for each — answer: cloud storage for lake, Snowflake for warehouse, Databricks-style platforms for lakehouse.

### Q9. What is the role of Power BI in a data engineering stack?
**Say this:** "Power BI is the reporting and dashboard layer, used by business users to see data. Data engineers prepare clean tables, and Power BI connects to them for charts and KPIs. Good modelling and measures make dashboards fast and correct. I am learning Power BI and built a sales dashboard project."
**Matlab (Hindi):** Power BI report aur dashboard dikhane ka kaam karta hai. Data engineer peeche saaf data taiyar karta hai, Power BI usi ko sundar report me dikhata hai.
**Example:** My project github.com/waghsudhir007/sales-performance-dashboard shows sales KPIs with filters and DAX measures.

### Q10. What is Azure Data Factory or AWS Glue?
**Say this:** "Azure Data Factory and AWS Glue are cloud ETL services. They help move and transform data from sources to targets, with scheduling and monitoring. Data Factory is more visual and pipeline-based, Glue is more code and Spark-based. I am learning these concepts in training, without production experience."
**Matlab (Hindi):** Ye dono cloud par ETL karne ki services hain — data ek jagah se uthakar saaf karke dusri jagah dalna, time par chalana aur monitor karna.
**Follow-up trap:** They may ask which cloud you know better — answer honestly: learning Azure concepts in training, basics of AWS.

### Q11. What is partitioning and clustering?
**Say this:** "Partitioning splits a large table into smaller parts, usually by date. Queries then read only needed parts, so they become faster and cheaper. Clustering organises data inside partitions by commonly filtered columns. I learned these as performance and cost concepts in training."
**Matlab (Hindi):** Badi table ko date jaise hisso me baantna partitioning hai. Query sirf zaroori hissa padhti hai, isliye tez chalti hai aur kharcha kam hota hai.
**Example:** In github.com/waghsudhir007/sql-sales-analysis, filtering sales by date shows why date partitioning helps.
**Follow-up trap:** They may ask a good partition column — answer: date is common because reports usually filter by date.

### Q12. How do you think about cloud cost in data engineering?
**Say this:** "Cloud cost depends on storage, compute time, and data scanned by queries. We save cost by loading only needed data, partitioning tables, and stopping compute when not in use. Writing efficient queries and avoiding full table scans also helps. As a junior, I will follow team standards and check cost before running heavy jobs."
**Matlab (Hindi):** Cloud me jitna data padho aur jitni der machine chalao, utna paisa lagta hai. Zaroori data hi padho, kaam khatam ho to compute band karo — paisa bachega.
**Follow-up trap:** They may ask one cost-saving example — answer: partition by date so a one-day query does not scan full history.
