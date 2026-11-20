# CloudWatch Logs Export to S3 and Query with Athena

## 📌 Project Overview
This project demonstrates how to export Amazon CloudWatch Logs to Amazon
 S3 and analyze them using Amazon Athena with SQL queries.

We exported application logs from CloudWatch to S3, created an external table
 in Athena on top of S3 data, and queried the logs to find INFO and ERROR messages.

## 🏗️ Architecture
CloudWatch Logs -> S3 Bucket (Export) -> Athena External Table -> SQL Queries

## 🛠️ AWS Services Used
- **Amazon CloudWatch Logs** - To store application logs
- **Amazon S3** - To store exported logs
- **Amazon Athena** - To query logs using SQL

## 📝 Steps FolloW

1. Create CloudWatch Log Group & Log Stream
- Created a Log Group in CloudWatch
- Created Log Stream and published sample logs like:
    - `INFO CloudWatch Agent started`
    - `INFO Sample application event`

2. Export Logs to S3
- Selected the Log Group in CloudWatch
- Used Export to S3 option
- Exported logs to S3 bucket

3. Create Athena Table
- Opened Amazon Athena Query Editor
- Created Database and External Table on S3 data

    Table Name: `cloudwatch_logs_all`
    Column Name: `log_line`

```sql
   CREATE EXTERNAL TABLE cloudwatch_logs_all (
   log_line STRING
)
   ROW FORMAT DELIMITED
   LINES TERMINATED BY '\n'
   LOCATION 's3://cw-s3-athena-archive/exportedlogs/'

4. Query Logs with Athena

Get all logs:
   sql
   SELECT * FROM cloudwatch_logs_all LIMIT 10;
   Result: 2 rows (INFO logs)

Find ERROR logs:
sql
SELECT * FROM cloudwatch_logs_all WHERE log_line LIKE '%ERROR%';
Result: 0 rows (No errors found, system is healthy)

Find INFO logs:
sql
SELECT * FROM cloudwatch_logs_all WHERE log_line LIKE '%INFO%';
Result: 2 rows

✅ Output / Result
Successfully exported CloudWatch logs to S3
Successfully created Athena table 
cloudwatch_logs_all
Successfully queried logs using SQL
Confirmed no ERROR logs, only INFO logs found

📸 Screenshots
CloudWatch LogsS3 Exported File
Athena Table Created
Athena Query - INFO Results
Athena Query - ERROR Results (0)

🎯 Conclusion
   This project shows how CloudWatch + S3 + Athena can be used for serverless
   log analysis without managing any servers.

---UDAY