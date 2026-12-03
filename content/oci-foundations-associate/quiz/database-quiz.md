## Q1
Which Autonomous Database workload type is optimized for analytical
queries that scan large volumes of data, such as BI reporting?

### Option A
Autonomous Transaction Processing (ATP)

### Option B
Autonomous Data Warehouse (ADW) [CORRECT]

### Option C
Autonomous JSON Database

### Option D
Base Database Service

### Explanation
Autonomous Data Warehouse (ADW) is tuned for OLAP-style analytical
workloads, while ATP is tuned for high-concurrency transactional (OLTP)
workloads using the same underlying database engine.

===

## Q2
A company wants an entire Exadata Cloud infrastructure dedicated
exclusively to its organization, rather than sharing infrastructure with
other tenants. Which Autonomous Database deployment option satisfies
this?

### Option A
Serverless (Shared Infrastructure)

### Option B
Dedicated Infrastructure (Exadata Dedicated) [CORRECT]

### Option C
Always Free Autonomous Database

### Option D
MySQL HeatWave

### Explanation
Dedicated Infrastructure provisions an entire Exadata Cloud
infrastructure exclusively for one customer, offering stronger isolation
than the multi-tenant Serverless (Shared) option.

===

## Q3
Which managed MySQL offering adds an in-memory query accelerator that
runs analytics directly on the same data used for transactions, without a
separate ETL pipeline to a data warehouse?

### Option A
Base Database Service

### Option B
NoSQL Database Service

### Option C
MySQL HeatWave [CORRECT]

### Option D
Exadata Database Service

### Explanation
MySQL HeatWave combines standard MySQL for OLTP with an in-memory,
massively parallel HeatWave query accelerator for analytics on the same
data, eliminating the need to ETL data into a separate analytics system.
