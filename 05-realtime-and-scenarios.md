# Real-Time and Scenario Questions

Real work problems interviewers ask to check your thinking. Answer step by step, in simple words, and give an example from your projects where possible.

### Q1. When should you use streaming, and when is batch processing enough?
**Say this:** "I first ask how fast the business needs the data. If they need it in seconds, like fraud alerts, streaming is right. If a daily or hourly report is enough, batch is simpler, cheaper, and easier to fix. I will not use streaming just because it looks advanced."
**Matlab (Hindi):** Pehle poochho data kitni jaldi chahiye. Seconds me chahiye to streaming, daily report hai to batch hi kaafi aur simple hai.
**Example:** In my realtime-order-stream-pipeline, fraud alerts need fast action, so I processed orders as a stream. Daily sales reports in my ETL project work fine as batch.
**Follow-up trap:** "Is streaming always better?" — No, it is more complex and costly, so use it only when speed really matters.

### Q2. How do you handle late or duplicate data in a pipeline?
**Say this:** "For duplicates, I use a unique ID for every record and check it before loading, so the same record is not inserted twice. For late data, I keep a small waiting window and allow old partitions to be updated again. I also log late and duplicate records so we can see how often this happens."
**Matlab (Hindi):** Duplicate rokne ke liye unique ID check karo. Late data ke liye purana data dobara update karne ka option rakho aur sab log karo.
**Example:** In my live-api-data-pipeline, I remove duplicate price records before loading, so polling the API again does not create double rows.
**Follow-up trap:** "What if the same record comes with different values?" — Keep the latest version using updated time, and keep history if the business needs it.

### Q3. What will you do if the source system changes its schema?
**Say this:** "First, I will check what changed — a new column, a removed column, or a changed data type. Then I will update my pipeline and tests, and inform the report users before the change goes live. I will also add a schema check at the start, so next time the pipeline fails early with a clear message, not wrong data."
**Matlab (Hindi):** Pehle dekho kya change hua. Phir pipeline aur test update karo, users ko batao, aur shuru me schema check lagao taaki galat data na jaye.
**Follow-up trap:** "A new column is added, is that a problem?" — Usually not, if my code selects columns by name and ignores extra columns safely.

### Q4. What will you do if the source data itself is wrong?
**Say this:** "I will not silently fix or hide wrong source data. I will first prove it with a small sample and counts, then inform the source team with clear examples. In my pipeline, I will reject bad records with a reason and load the good records, so work does not stop fully."
**Matlab (Hindi):** Galat source data ko chhupao mat. Sample se proof do, source team ko batao, bad records reason ke saath alag rakho.
**Example:** In my etl-sales-pipeline, 310 orders were read, 300 were loaded, and 14 were rejected with reasons written clearly.
**Follow-up trap:** "Can you just correct the values yourself?" — Only with a clear business rule and approval, never by guessing.

### Q5. The dashboard numbers do not match the source. How will you debug it?
**Say this:** "I will check step by step — source count, pipeline count, warehouse count, and then dashboard filters. Most times the problem is a filter, a date range, duplicate rows, or a failed load. I will compare one small date or one city first, so I can find the exact difference."
**Matlab (Hindi):** Step by step count match karo — source, pipeline, warehouse, phir dashboard filter. Chhote date ya city se shuru karo, galti jaldi milegi.
**Example:** In my etl-sales-pipeline I added reconciliation, which means source and target totals are compared after every load.
**Follow-up trap:** "The total matches but one city is wrong?" — Then check grouping, joins, and city name spelling or mapping.

### Q6. A query is running very slowly. How will you make it faster?
**Say this:** "First, I will check how much data the query is reading and whether it is selecting only needed columns. Then I will check joins and filters, and add an index on the filter or join columns if needed. I will test the change and compare the time before and after."
**Matlab (Hindi):** Pehle dekho query kitna data padh rahi hai. Sirf zaroori column lo, join aur filter check karo, zaroorat ho to index lagao.
**Follow-up trap:** "Will you add indexes on every column?" — No, indexes make reading faster but writing slower, so I add them only where needed.

### Q7. Duplicate records are coming into the target table. How will you stop this?
**Say this:** "First, I will find why duplicates are coming — a re-run, a bad join, or the same file loaded twice. Then I will add a unique key or a check before insert, so the same record cannot load again. I will also make the pipeline safe to re-run, which is called idempotent."
**Matlab (Hindi):** Pehle reason dhundho — dobara run, galat join, ya same file do baar. Phir unique key lagao taaki pipeline dobara chalane par bhi duplicate na bane.
**Example:** My live-api-data-pipeline checks for existing records before loading, so running it again does not create duplicates.
**Follow-up trap:** "How will you clean duplicates already in the table?" — Keep one correct row per unique ID, verify counts, and take approval before deleting.

### Q8. How will you set up alerting and monitoring for a pipeline?
**Say this:** "I will monitor three things — did the pipeline run on time, how many records came, and did any records fail. If a run fails or the count is very different from normal, I will send an alert with a clear message. I will also keep logs, so anyone can see what happened and when."
**Matlab (Hindi):** Teen cheez dekho — pipeline time par chala, kitne records aaye, kitne fail hue. Problem ho to clear alert bhejo aur log rakho.
**Example:** In my live-api-data-pipeline, API failures are logged honestly. I never fill fake data when the API fails.
**Follow-up trap:** "Too many alerts are coming, what will you do?" — Keep alerts only for real problems and group small warnings, so important alerts are not ignored.
