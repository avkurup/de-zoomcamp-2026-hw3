\# DE Zoomcamp 2026 - Homework 3: Data Warehousing



\## Setup

\- Data: NYC Yellow Taxi Trip Records (Jan-Jun 2024)

\- Cloud: Google Cloud Platform (BigQuery + GCS)

\- Loaded 6 parquet files into GCS using the provided `load\_yellow\_taxi\_data.py` script



\## SQL Queries



\### External Table

```sql

CREATE OR REPLACE EXTERNAL TABLE `ny\_taxi.external\_yellow\_taxi`

OPTIONS (

&nbsp; format = 'PARQUET',

&nbsp; uris = \['gs://YOUR\_BUCKET\_NAME/yellow\_tripdata\_2024-\*.parquet']

);

```



\### Materialized Table

```sql

CREATE OR REPLACE TABLE `ny\_taxi.yellow\_taxi\_materialized` AS

SELECT \* FROM `ny\_taxi.external\_yellow\_taxi`;

```



\### Q1: What is count of records for the 2024 Yellow Taxi Data?

```sql

SELECT COUNT(\*) FROM `ny\_taxi.yellow\_taxi\_materialized`;

-- Answer: 20,332,093

```



\### Q2: What is the estimated amount of data that will be read when this query is executed on the External Table and the Table?

```sql

SELECT COUNT(DISTINCT PULocationID) FROM `ny\_taxi.external\_yellow\_taxi`;

-- Estimated: 0 MB



SELECT COUNT(DISTINCT PULocationID) FROM `ny\_taxi.yellow\_taxi\_materialized`;

-- Estimated: 155.12 MB

```

\### Q3. Why are the estimated number of Bytes different?



BigQuery is a columnar database, and it only scans the specific columns requested in the query. Querying two columns (PULocationID, DOLocationID) requires reading more data than querying one column (PULocationID), leading to a higher estimated number of bytes processed.





\### Q4: Records with fare\_amount = 0

```sql

SELECT COUNT(\*) FROM `ny\_taxi.yellow\_taxi\_materialized`

WHERE fare\_amount = 0;

-- Answer: 8,333

```



\### Q5: Partitioned + Clustered Table

```sql

CREATE OR REPLACE TABLE `ny\_taxi.yellow\_taxi\_partitioned\_clustered`

PARTITION BY DATE(tpep\_dropoff\_datetime)

CLUSTER BY VendorID

AS SELECT \* FROM `ny\_taxi.external\_yellow\_taxi`;

```



\### Q6: Comparing estimated bytes

```sql

SELECT DISTINCT VendorID

FROM `ny\_taxi.yellow\_taxi\_materialized`

WHERE tpep\_dropoff\_datetime BETWEEN '2024-03-01' AND '2024-03-15';

-- Estimated: 310.24 MB



SELECT DISTINCT VendorID

FROM `ny\_taxi.yellow\_taxi\_partitioned\_clustered`

WHERE tpep\_dropoff\_datetime BETWEEN '2024-03-01' AND '2024-03-15';

-- Estimated: 26.84 MB

```



\### Q7. Where is the data stored in the External Table you created? 

Answer: GCP Bucket



\### Q8. It is best practice in Big Query to always cluster your data

Answer: False

