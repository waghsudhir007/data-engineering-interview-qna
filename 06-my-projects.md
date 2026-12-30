# My Projects

Questions about Sudhir's own GitHub projects. Speak honestly about what is real, what is sample data, and what is the next step.

### Q1. Explain your ETL project.
**Say this:** "I built an ETL pipeline for sales orders. It extracts orders, cleans and validates them, and loads good records into the target table. In my test run, 310 orders were read, 300 were loaded, and 14 were rejected with clear reasons. I also added reconciliation, so source and target totals are checked after loading."
**Matlab (Hindi):** Ye mera sales orders ka ETL project hai. Galat records reason ke saath reject hote hain, aur last me totals match karke check hota hai.
**Example:** github.com/waghsudhir007/etl-sales-pipeline
**Follow-up trap:** "Why were records rejected?" — For problems like missing values or invalid data, and every rejection has a written reason.

### Q2. Explain your data warehouse and SCD Type 2 project.
**Say this:** "I built a retail data warehouse using a star schema, with one fact table for sales and dimension tables like customer and product. For customer changes, I used SCD Type 2, which keeps old and new rows with start and end dates. In my project there are 62 customer rows for 60 customers, because some customers changed and their history is saved."
**Matlab (Hindi):** Star schema me beech me fact table aur aas-paas dimension tables hote hain. SCD Type 2 me purani aur nayi dono history date ke saath rehti hai.
**Example:** github.com/waghsudhir007/retail-data-warehouse
**Follow-up trap:** "Why not just update the customer row?" — Then old reports would change. History keeps old reports correct.

### Q3. Explain your real-time order stream and fraud rules project.
**Say this:** "I built a pipeline that processes orders as a live stream and checks fraud rules on every order. My rules check high-value orders, bulk orders, and velocity, which means too many orders in a short time. In my test, 60 orders were processed and 3 fraud alerts were created, and a live dashboard shows the results. The orders are simulated, but the streaming processing and rules are real."
**Matlab (Hindi):** Orders live stream ki tarah aate hain aur har order par fraud rules check hote hain. Orders simulated hain, lekin processing asli hai — ye honestly bolna hai.
**Example:** github.com/waghsudhir007/realtime-order-stream-pipeline
**Follow-up trap:** "Did you use Kafka?" — Not yet. My design follows the same concept, and Kafka is my next step to learn and add.

### Q4. Explain your live API data pipeline project.
**Say this:** "I built a pipeline that calls the real CoinGecko API every 60 seconds and collects Bitcoin and Ethereum prices. It removes duplicates before loading, so the same price is not saved twice. If the API fails, I log the failure honestly and never fill fake data."
**Matlab (Hindi):** Ye pipeline asli CoinGecko API se har 60 second me BTC aur ETH price leti hai. API fail ho to log hota hai, fake data kabhi nahi bharta.
**Example:** github.com/waghsudhir007/live-api-data-pipeline
**Follow-up trap:** "What if the API gives an error for a long time?" — The pipeline keeps logging failures and retries, and old data stays safe in the table.

### Q5. What did you find in your SQL sales analysis project?
**Say this:** "I analysed 300 sample sales orders using SQL queries. Total revenue was INR 9,800,244. Electronics gave about 73.43 percent of revenue, which is a big dependency on one category. Nagpur was the top city by revenue in this sample data."
**Matlab (Hindi):** 300 sample orders par SQL analysis kiya. Electronics se sabse zyada revenue aaya aur Nagpur top city raha — ye sample data hai, honestly bolo.
**Example:** github.com/waghsudhir007/sql-sales-analysis
**Follow-up trap:** "Is this real company data?" — No, it is sample data I created for learning, and I have labelled it clearly.

### Q6. Explain your sales dashboard and DAX project.
**Say this:** "I built a sales performance dashboard with filters, so users can see results by category, city, and time period. I documented the DAX measures clearly, like total revenue and other KPIs, so anyone can understand how each number is calculated. The goal was simple — correct numbers that a manager can check quickly."
**Matlab (Hindi):** Dashboard me filters hain taaki category, city aur time ke hisaab se result dikhe. DAX measures likh kar samjhaye hain taaki har number clear ho.
**Example:** github.com/waghsudhir007/sales-performance-dashboard
**Follow-up trap:** "How do you know dashboard numbers are correct?" — I compare dashboard totals with SQL query totals on the same data.

### Q7. Why did you use SQLite, and why do you also give SQL Server scripts?
**Say this:** "I used SQLite as the default because it needs no installation, so anyone can run my projects and test them easily. I practice on SQL Server with SSMS on my own laptop, so I also included T-SQL scripts for SQL Server in each repo. This way the project is tested and also ready for a real company setup."
**Matlab (Hindi):** SQLite bina install kiye chalta hai, isliye koi bhi project test kar sakta hai. Apne laptop par SSMS practice karta hu, isliye T-SQL scripts bhi diye hain.
**Follow-up trap:** "Is SQLite used in big companies?" — Mostly for small or local use. For big data, companies use systems like SQL Server, Snowflake, or similar tools.

### Q8. What would you improve or scale next in your projects?
**Say this:** "Next, I want to add Kafka to my streaming project, so orders come through a real message system. I also want to learn Snowflake properly and move one warehouse project there. I am honest that these are my next steps, not things I have already done in a company."
**Matlab (Hindi):** Aage Kafka aur Snowflake seekh kar projects me add karna hai. Ye next step hai, abhi company experience nahi hai — honestly bolo.
**Follow-up trap:** "Why Kafka?" — It handles high-volume streaming reliably and is widely used for real-time pipelines.
