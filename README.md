# Serverless Log & Support Ticket Data Pipeline

An event-driven, automated serverless ETL data pipeline built on AWS to ingest, transform, and consolidate IT support tickets and system log data into a centralized data lake. 

By eliminating manual data extraction and consolidation routines, this pipeline **reduced manual reporting effort by 45%** while significantly increasing data availability and freshness for downstream analytics.

---

## 🎯 Business Impact & Key Features

* **45% Reduction in Manual Effort:** Automated the end-to-end ingestion and transformation pipeline, replacing manual CSV/log dumps with real-time processing.
* **Higher Data Availability:** Transformed raw, disparate log and ticketing sources into a unified, query-ready format for BI reporting.
* **Cost-Efficient & Scalable:** Zero-server architecture—incurs costs only during data processing (pay-per-use).
* **Automated Data Schema Discovery:** Cataloged raw and processed datasets automatically for SQL queries via Athena.

---
## 🏗️ Architecture Diagram

[ Log & Ticket Sources ] 
         │
         ▼ (S3 Event Notifications / EventBridge)
    ┌──────────┐
    │  S3 Raw  │  ◄── Stores raw JSON tickets & system .log files
    └────┬─────┘
         │
         ▼ 
    ┌──────────┐
    │  Lambda  │  ◄── Validates incoming files & triggers Glue Workflow
    └────┬─────┘
         │
         ▼
  ┌──────────────┐
  │   AWS Glue   │  ◄── PySpark ETL: cleans, parses, transforms & joins data
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐
  │ S3 Processed │  ◄── Stores clean, partitioned Parquet/ORC data
  └──────┬───────┘
         │
         ├─────────────────────────────────────────┐
         ▼                                         ▼
  ┌──────────────┐                         ┌──────────────┐
  │ Glue Crawler │ ──(Updates Schema)──►   │ Glue Catalog │
  └──────────────┘                         └──────┬───────┘
                                                  │ (Reads Schema)
                                                  ▼
                                           ┌──────────────┐
                                           │  AWS Athena  │ ◄── SQL Analytics / BI Dashboards
                                           └──────────────┘
└──────────────┘

---

## 🛠️ Tech Stack & Services Used

* **Storage & Data Lake:** Amazon S3 (Raw, Staging, and Processed buckets)
* **Compute / Orchestration:** AWS Lambda (Event-driven triggers)
* **ETL & Data Cataloging:** AWS Glue (Crawlers, Glue Jobs, Data Catalog)
* **Querying / Analytics:** Amazon Athena
* **Language / Framework:** Python (PySpark / Boto3)
* **Security & Access:** AWS IAM (Least-privilege execution roles)

---

## ⚙️ How It Works

1. **Ingestion:** Raw support tickets (JSON/CSV) and system log files (`.log`/text) land in an Amazon S3 **Raw Data Bucket**.
2. **Triggering:** S3 Bucket Notifications (or EventBridge schedules) trigger an **AWS Lambda** function upon file creation.
3. **ETL Execution:**
   * Lambda initiates an **AWS Glue ETL Job** (PySpark/Python).
   * Glue extracts data, cleans missing/malformed records, parses unstructured log entries, maps ticket IDs with log timestamps, and converts the dataset to an optimized columnar format (e.g., **Apache Parquet**).
4. **Cataloging & Querying:**
   * Transformed data is written back to an **S3 Processed Bucket**.
   * An **AWS Glue Crawler** automatically updates the **AWS Glue Data Catalog** schema.
   * Analysts query processed data immediately using standard SQL in **Amazon Athena**.

---

## 📂 Repository Structure

```text
├── lambda/
│   └── trigger_glue_job.py      # Lambda function to validate event & trigger Glue ETL
├── glue_jobs/
│   └── process_logs_tickets.py  # PySpark ETL script for cleaning & transformation
├── schemas/
│   ├── tickets_schema.json      # Expected schema definition for ticket imports
│   └── logs_schema.json         # Log parsing regular expressions & schema maps
├── templates/
│   └── infrastructure.yaml      # AWS CloudFormation / SAM deployment template
└── README.md
