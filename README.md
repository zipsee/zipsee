### Bhargav Dundu

Data engineer, 4+ years at Infosys. Most of that time has gone into AWS data lakes for a
US asset and wealth management client: Glue and EMR jobs in PySpark, S3 laid out raw →
curated → consumption, Athena on top, Terraform and Jenkins around it. I also work with
Databricks and Delta Lake.

Client code stays with the client, so the repos here rebuild the same patterns on public
or synthetic data.

**Things I've shipped at work**

- Moved the heaviest Glue jobs to EMR with Spark tuning, about 25% faster end to end
- Hive-style partitioning plus Parquet cut Athena query times by around 30%
- EMR right-sizing, Spot and S3 Intelligent-Tiering took roughly 25% off the AWS bill
- Event-driven ingestion (S3 → Lambda → SNS/SQS) replaced most of a manual daily routine
- A Python data quality framework with CloudWatch alarms that keeps pipelines near a 99.5% SLA

**Projects**

- [aws-financial-data-lake](https://github.com/zipsee/aws-financial-data-lake): S3 →
  Lambda → Step Functions → Glue PySpark → Athena, with quarantine paths and Terraform
- [api-to-s3-elt](https://github.com/zipsee/api-to-s3-elt): paginated API ingestion into
  date-partitioned S3 where a rerun overwrites instead of duplicating
- [dataops-incident-copilot](https://github.com/zipsee/dataops-incident-copilot): pipeline
  with quality checks and a read-only triage agent (in progress)
- The full plan is in [data-engineering-portfolio](https://github.com/zipsee/data-engineering-portfolio)
- Streaming and CDC experiments (Kafka, Flink, Debezium, Airflow) live on my other account,
  [bhargavdundu90-dev](https://github.com/bhargavdundu90-dev)

**Stack:** Python, PySpark, SQL · AWS Glue, EMR, Lambda, S3, Athena, Step Functions,
Lake Formation · Databricks, Delta Lake · Terraform, Jenkins, GitHub Actions · some Azure
Data Factory and ADLS

AWS Certified Data Engineer – Associate · AWS Certified Cloud Practitioner

Open to new roles and available to join immediately.
[LinkedIn](https://www.linkedin.com/in/bhargavdundu/) · bhargavdundu90@gmail.com
