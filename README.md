# Awesome-Serverless-Data-Processing-Spark

# Top Serverless Data Processing (Spark) Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Serverless Apache Spark, Distributed Batch & Stream Processing, Kubernetes Spark Operators, Native Vectorized Engines & Lakehouse Compute*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Data Processing (Spark)**. These systems execute large-scale ETL/ELT pipelines, distributed SQL analytics, streaming transformations, and machine learning feature engineering on elastic, zero-cluster-management compute engines.

**Examples** include Oracle Data Flow, Databricks, AWS Glue, Google Cloud Dataflow, Azure Synapse Spark, Snowflake Snowpark, Qubole, Starburst, Dremio, and Sync Computing (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Apache Spark and its next-generation alternatives, Kubernetes Spark operators, C++/Rust native vectorized Spark accelerators (Gluten/Velox/Comet), interactive Spark gateways (Livy/Kyūbi), and open table formats — ideal for data engineers, lakehouse architects, and platform teams building elastic compute engines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Infrastructure (OCI) Data Flow](https://oracle.com)**  
  Fully managed, serverless Apache Spark service enabling developers to run Spark applications and streaming jobs with zero infrastructure provisioning.

- **[Databricks (Serverless Compute & Photon)](https://databricks.com)**  
  Cloud Data Intelligence Platform featuring instant-on Serverless SQL, Serverless Notebooks, and Serverless Workflows accelerated by the C++ vectorized Photon engine.

- **[AWS Glue](https://amazon.com)**  
  Serverless data integration and ETL service powered by Apache Spark and Ray for automated schema discovery, visual job authoring, and elastic data processing.

- **[Google Cloud Dataproc Serverless & Dataflow](https://google.com)**  
  Managed serverless Spark and Apache Beam compute services allowing teams to run batch PySpark and streaming pipelines without managing clusters.

- **[Azure Synapse Analytics (Serverless Spark Pools)](https://microsoft.com)**  
  Cloud analytics service offering auto-scaling, serverless Apache Spark pools integrated with Azure Data Lake Storage and Microsoft Fabric.

- **[Snowflake Snowpark](https://snowflake.com)**  
  Developer framework and serverless compute runtime executing Python, Java, and Scala DataFrame transformations directly inside Snowflake's elastic engine.

- **[Qubole (Enterprise Data Lake Platform)](https://qubole.com)**  
  Cloud-native big data platform known for workload-aware auto-scaling, spot-instance orchestration, and serverless Spark/Presto execution.

- **[Starburst Galaxy](https://starburst.io)**  
  Fully managed, serverless-capable distributed SQL and lakehouse analytics platform powered by Trino for federated querying across object storage and databases.

- **[Dremio Cloud](https://dremio.com)**  
  Self-service lakehouse platform featuring elastic SQL compute engines, Apache Arrow acceleration, Reflections caching, and automated Apache Iceberg optimization.

- **[Sync Computing (Gradient)](https://synccomputing.com)**  
  AI-driven cloud infrastructure optimization platform that automatically tunes Apache Spark and Databricks cluster configurations for cost and SLA efficiency.

## Open-Source GitHub Projects

- **[Apache Spark](https://github.com)**  
  Industry-standard unified analytics engine for large-scale distributed data processing, SQL, Structured Streaming, and MLlib across Kubernetes, YARN, and standalone modes.

- **[Spark on Kubernetes Operator (`kubeflow/spark-operator`)](https://github.com)**  
  Official CNCF/Kubeflow Kubernetes operator enabling declarative, serverless-style `SparkApplication` and `ScheduledSparkApplication` execution on K8s clusters.

- **[Apache Celeborn](https://github.com)**  
  Elastic, high-performance remote shuffle service for Apache Spark and Flink—essential for disaggregated serverless Spark compute nodes with ephemeral local disks.

- **[Apache Uniffle](https://github.com)**  
  Cloud-native remote shuffle service designed to decouple Spark shuffle storage from compute executors, preventing out-of-disk failures and enabling spot-instance scaling.

- **[Apache Gluten (Incubating)](https://github.com)**  
  Open-source middle layer offloading Apache Spark SQL execution onto native C++ vectorized engines (Meta Velox and ClickHouse) for Photon-like speedups.

- **[Apache DataFusion Comet](https://github.com)**  
  High-performance native accelerator for Apache Spark written in Rust and powered by Apache Arrow DataFusion to speed up Spark SQL queries transparently.

- **[Apache Kyuubi](https://github.com)**  
  Distributed, multi-tenant serverless Spark SQL gateway providing Thrift/JDBC/REST endpoints, session sharing, and dynamic engine scaling on Kubernetes.

- **[Apache Livy](https://github.com)**  
  Open-source REST service for Apache Spark enabling remote submission of Spark batch jobs, interactive Scala/Python/R snippets, and session management.

- **[Apache Beam](https://github.com)**  
  Unified open-source programming model for defining portable batch and streaming data pipelines that execute across Spark, Flink, and Google Cloud Dataflow.

- **[Apache Flink](https://github.com)**  
  Distributed stateful stream-first and batch processing engine widely deployed alongside Kubernetes operators for elastic, low-latency event pipelines.

- **[Ray (`ray-project/ray`)](https://github.com)**  
  Unified open-source distributed compute framework powering serverless Python data processing (Ray Data), distributed ML training, and AI inference workloads.

- **[Dask (`dask/dask`)](https://github.com)**  
  Flexible open-source Python parallel computing library scaling Pandas, NumPy, and scikit-learn workflows from single laptops to auto-scaling Kubernetes clusters.

- **[Polars](https://github.com)**  
  Blazing-fast, multi-threaded DataFrame engine written in Rust on Apache Arrow—widely replacing heavy Spark clusters for single-node serverless function ETL jobs.

- **[DuckDB](https://github.com)**  
  In-process analytical SQL database powering serverless data pipelines (AWS Lambda, Modal, GitHub Actions) with direct Parquet/Iceberg/Delta Lake querying.

- **[Daft](https://github.com)**  
  Distributed Python DataFrame engine built in Rust for multimodal and lakehouse data processing across local machines and elastic Ray/Kubernetes clusters.

- **[Delta Lake (`delta-io/delta`)](https://github.com)**  
  Open-source ACID storage layer bringing reliable transactions, time travel, and scalable metadata handling to Apache Spark data lakes.

- **[Apache Iceberg](https://github.com)**  
  Open-source high-performance table format for huge analytic datasets enabling concurrent writes, hidden partitioning, and multi-engine serverless compute (Spark, Trino, Flink).

- **[Apache Hudi](https://github.com)**  
  Open-source transactional data lakehouse platform providing incremental upserts, record-level indexing, and streaming ingestion on Apache Spark.

- **[Karpenter](https://github.com)**  
  Open-source Kubernetes node autoscaler widely paired with `spark-operator` to provision right-sized spot/on-demand nodes on demand and terminate them immediately after Spark jobs finish.

- **[Volcano](https://github.com)**  
  CNCF cloud-native batch scheduling system for Kubernetes providing gang scheduling, fair-share queues, and bin-packing for high-throughput Spark workloads.

### Additional Strong Open-Source Options

- **[Apache Airflow](https://github.com)** for orchestrating serverless Spark job submissions, dependency DAGs, and lakehouse ETL schedules.
- **[Dagster](https://github.com)** for asset-centric data orchestration integrating PySpark, DuckDB, Polars, and dbt pipelines with rich observability.
- **[Apache Zeppelin](https://github.com)** for self-hosted interactive multi-language notebooks supporting PySpark, Spark SQL, Scala, and Flink sessions.
- **[Spark History Server / Dr. Elephant](https://github.com)** for monitoring Spark stage metrics, skew diagnostics, and automated job tuning recommendations.
- **[MinIO](https://github.com)** for high-performance, S3-compatible object storage serving as the durable storage tier for disaggregated Kubernetes Spark clusters.

**Frameworks for building custom systems**: Combine **Apache Spark + Spark Operator + Karpenter** (elastic scale-to-zero Kubernetes Spark compute), **Apache Celeborn** (disaggregated remote shuffle), **Apache DataFusion Comet** or **Gluten** (native Rust/C++ query acceleration), **Apache Kyuubi** (multi-tenant serverless SQL gateway), and **Apache Iceberg + MinIO** (open lakehouse storage) for a complete open-source Serverless Data Processing (Spark) stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
