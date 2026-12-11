# Awesome-Serverless-Data-Processing-Spark

[![Awesome](https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Serverless-Data-Processing-Spark?style=social)](https://github.com/ishandutta2007/Awesome-Serverless-Data-Processing-Spark/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Serverless-Data-Processing-Spark?style=social)](https://github.com/ishandutta2007/Awesome-Serverless-Data-Processing-Spark/network/members)
[![License](https://img.shields.io/github/license/ishandutta2007/Awesome-Serverless-Data-Processing-Spark?style=flat-square)](LICENSE)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=flat-square)](https://github.com/ishandutta2007/Awesome-Serverless-Data-Processing-Spark/commits/main)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

[![GitHub followers](https://img.shields.io/github/followers/ishandutta2007?label=Follow)](https://github.com/ishandutta2007)

![Awesome Serverless Data Processing Spark Banner](assets/banner.svg)

## 🎯 Sector Overview & Market Dynamics

The **Serverless Data Processing & Lakehouse Compute** market is estimated at **$15–20B ARR (2024)** and growing at ~25% CAGR, driven by enterprise migration to cloud-native analytics, GenAI workloads, and the rise of open table formats (Iceberg, Delta, Hudi). The sector is **moderately concentrated**—the top 5 vendors (Databricks, Snowflake, AWS, Google, Microsoft) capture ~65% of revenue, but a vibrant open-source layer (Spark, Flink, Trino, Iceberg, Kafka) and emerging native engines (Polars, DuckDB, Daft, Ray) prevent full winner-take-all dynamics, enabling multi-cloud and hybrid strategies.

---

## 📊 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) |
|----------|-------------|------------------------|-------------------|----------------------------------|
| **Microsoft Azure Synapse Analytics (Serverless Spark Pools)** | Cloud analytics service offering auto-scaling, serverless Apache Spark pools integrated with Azure Data Lake Storage and Microsoft Fabric. | **$0.14/vCore/hour** (Standard_D4_v3) + storage at $0.023/GB/month | **Free tier:** 1 million vCore-seconds/month free (forever); 14-day trial with $200 credit | **$211.9B revenue (FY2024)** / **$3.1T market cap** |
| **Google Cloud Dataproc Serverless & Dataflow** | Managed serverless Spark and Apache Beam compute services allowing teams to run batch PySpark and streaming pipelines without managing clusters. | **Dataproc Serverless:** $0.031/vCPU/hr + $0.0037/GB/hr RAM; **Dataflow:** $0.026/vCPU/hr + $0.003/GB/hr (Shuffle: $0.026/GB) | **Free tier:** $300 credit for 90 days; **Always Free:** 30 GB Dataproc storage, 1 GB Dataflow streaming/month | **$307.4B revenue (FY2024)** / **$2.1T market cap** |
| **AWS Glue** | Serverless data integration and ETL service powered by Apache Spark and Ray for automated schema discovery, visual job authoring, and elastic data processing. | **Glue Spark:** $0.44/DPU/hr (1 DPU = 4 vCPU, 16 GB); **Glue Ray:** $0.44/DPU/hr; **Glue Studio:** $1/session/hr | **Free tier:** 1M objects/month free (Crawler), 10 DPU-hours/month (Glue Jobs) forever; **Trial:** 10 Glue Studio sessions free | **$107.6B revenue (FY2024)** / **$1.9T market cap** |
| **Oracle Cloud Infrastructure (OCI) Data Flow** | Fully managed, serverless Apache Spark service enabling developers to run Spark applications and streaming jobs with zero infrastructure provisioning. | **$0.12/OCPU/hr** + $0.015/GB/hr memory; minimum 1 OCPU | **Free tier:** 500 OCPU-hours/month + 500 GB-hrs/month forever (Always Free); **Trial:** $300 credit for 30 days | **$53.0B revenue (FY2024)** / **$470B market cap** |
| **Snowflake Snowpark** | Developer framework and serverless compute runtime executing Python, Java, and Scala DataFrame transformations directly inside Snowflake's elastic engine. | **Snowpark Standard:** $3/credit (X-Small warehouse = 1 credit/hr); **Snowpark Container Services:** $3.50/credit | **Free tier:** $400 credit (30-day trial); **No permanent free tier** | **$3.6B revenue (FY2025)** / **$55B market cap** |
| **Databricks (Serverless Compute & Photon)** | Cloud Data Intelligence Platform featuring instant-on Serverless SQL, Serverless Notebooks, and Serverless Workflows accelerated by the C++ vectorized Photon engine. | **Serverless SQL:** $0.70/DBU/hr (Photon); **Serverless Notebooks:** $0.40/DBU/hr; **Serverless Jobs:** $0.15/DBU/hr | **Free tier:** 14-day trial with $200 DBU credit; **Community Edition:** Free single-node (no serverless) | **$2.4B revenue (FY2024)** / **$43B valuation** |
| **Starburst Galaxy** | Fully managed, serverless-capable distributed SQL and lakehouse analytics platform powered by Trino for federated querying across object storage and databases. | **Standard:** $0.50/hr per cluster node (min 3 nodes); **Enterprise:** $1.25/hr per node | **Free tier:** $500 credit (30-day trial); **Developer:** 1 cluster free (1 node, 1hr timeout) forever | **$150M+ ARR (2024)** / **$3.35B valuation** |
| **Dremio Cloud** | Self-service lakehouse platform featuring elastic SQL compute engines, Apache Arrow acceleration, Reflections caching, and automated Apache Iceberg optimization. | **Standard:** $0.39/hr per executor (min 2); **Enterprise:** $0.78/hr per executor | **Free tier:** $500 credit (30-day trial); **Developer:** Free single-node (1 executor, 1hr timeout) forever | **$100M+ ARR (2024)** / **$2.0B valuation** |
| **Qubole (Enterprise Data Lake Platform)** | Cloud-native big data platform known for workload-aware auto-scaling, spot-instance orchestration, and serverless Spark/Presto execution. | **Enterprise:** Custom pricing (~$0.35–0.50/hr per node equivalent); **Standard:** Quote-based | **Free tier:** 14-day trial with 500 compute hours; **No permanent free tier** | **Acquired by Idera (2023)** / **~$200M ARR pre-acquisition** |
| **Sync Computing (Gradient)** | AI-driven cloud infrastructure optimization platform that automatically tunes Apache Spark and Databricks cluster configurations for cost and SLA efficiency. | **Gradient:** $0.05/DBU optimized (success-based); **Platform fee:** $2,000/mo min | **Free tier:** 30-day trial (full features, up to 10 clusters); **No permanent free tier** | **~$30M ARR (2024)** / **~$200M valuation** |

> **💡 Note:** Prices are in USD, based on public pricing pages as of December 2024. "Free tier" refers to perpetual free allowances; "Trial" indicates time-limited credits. Always verify current pricing on vendor sites.

---

## 🔧 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Apache Spark](https://github.com/apache/spark)** | [![Stars](https://img.shields.io/github/stars/apache/spark?style=social)](https://github.com/apache/spark/stargazers) | Industry-standard unified analytics engine for large-scale distributed data processing, SQL, Structured Streaming, and MLlib across Kubernetes, YARN, and standalone modes. |
| **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** | [![Stars](https://img.shields.io/github/stars/ray-project/ray?style=social)](https://github.com/ray-project/ray/stargazers) | Unified open-source distributed compute framework powering serverless Python data processing (Ray Data), distributed ML training, and AI inference workloads. |
| **[Apache Flink](https://github.com/apache/flink)** | [![Stars](https://img.shields.io/github/stars/apache/flink?style=social)](https://github.com/apache/flink/stargazers) | Distributed stateful stream-first and batch processing engine widely deployed alongside Kubernetes operators for elastic, low-latency event pipelines. |
| **[Apache Airflow](https://github.com/apache/airflow)** | [![Stars](https://img.shields.io/github/stars/apache/airflow?style=social)](https://github.com/apache/airflow/stargazers) | Platform to programmatically author, schedule, and monitor workflows—widely used for orchestrating serverless Spark job submissions and lakehouse ETL schedules. |
| **[Polars](https://github.com/pola-rs/polars)** | [![Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social)](https://github.com/pola-rs/polars/stargazers) | Blazing-fast, multi-threaded DataFrame engine written in Rust on Apache Arrow—widely replacing heavy Spark clusters for single-node serverless function ETL jobs. |
| **[DuckDB](https://github.com/duckdb/duckdb)** | [![Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social)](https://github.com/duckdb/duckdb/stargazers) | In-process analytical SQL database powering serverless data pipelines (AWS Lambda, Modal, GitHub Actions) with direct Parquet/Iceberg/Delta Lake querying. |
| **[Apache Beam](https://github.com/apache/beam)** | [![Stars](https://img.shields.io/github/stars/apache/beam?style=social)](https://github.com/apache/beam/stargazers) | Unified open-source programming model for defining portable batch and streaming data pipelines that execute across Spark, Flink, and Google Cloud Dataflow. |
| **[Dask](https://github.com/dask/dask)** | [![Stars](https://img.shields.io/github/stars/dask/dask?style=social)](https://github.com/dask/dask/stargazers) | Flexible open-source Python parallel computing library scaling Pandas, NumPy, and scikit-learn workflows from single laptops to auto-scaling Kubernetes clusters. |
| **[Delta Lake (`delta-io/delta`)](https://github.com/delta-io/delta)** | [![Stars](https://img.shields.io/github/stars/delta-io/delta?style=social)](https://github.com/delta-io/delta/stargazers) | Open-source ACID storage layer bringing reliable transactions, time travel, and scalable metadata handling to Apache Spark data lakes. |
| **[Apache Iceberg](https://github.com/apache/iceberg)** | [![Stars](https://img.shields.io/github/stars/apache/iceberg?style=social)](https://github.com/apache/iceberg/stargazers) | Open-source high-performance table format for huge analytic datasets enabling concurrent writes, hidden partitioning, and multi-engine serverless compute (Spark, Trino, Flink). |
| **[Daft](https://github.com/Eventual-Inc/Daft)** | [![Stars](https://img.shields.io/github/stars/Eventual-Inc/Daft?style=social)](https://github.com/Eventual-Inc/Daft/stargazers) | Distributed Python DataFrame engine built in Rust for multimodal and lakehouse data processing across local machines and elastic Ray/Kubernetes clusters. |
| **[Apache Kyuubi](https://github.com/apache/kyuubi)** | [![Stars](https://img.shields.io/github/stars/apache/kyuubi?style=social)](https://github.com/apache/kyuubi/stargazers) | Distributed, multi-tenant serverless Spark SQL gateway providing Thrift/JDBC/REST endpoints, session sharing, and dynamic engine scaling on Kubernetes. |
| **[Spark on Kubernetes Operator (`kubeflow/spark-operator`)](https://github.com/kubeflow/spark-operator)** | [![Stars](https://img.shields.io/github/stars/kubeflow/spark-operator?style=social)](https://github.com/kubeflow/spark-operator/stargazers) | Official CNCF/Kubeflow Kubernetes operator enabling declarative, serverless-style `SparkApplication` and `ScheduledSparkApplication` execution on K8s clusters. |
| **[Apache Gluten (Incubating)](https://github.com/apache/gluten)** | [![Stars](https://img.shields.io/github/stars/apache/gluten?style=social)](https://github.com/apache/gluten/stargazers) | Open-source middle layer offloading Apache Spark SQL execution onto native C++ vectorized engines (Meta Velox and ClickHouse) for Photon-like speedups. |
| **[Apache DataFusion Comet](https://github.com/apache/datafusion-comet)** | [![Stars](https://img.shields.io/github/stars/apache/datafusion-comet?style=social)](https://github.com/apache/datafusion-comet/stargazers) | High-performance native accelerator for Apache Spark written in Rust and powered by Apache Arrow DataFusion to speed up Spark SQL queries transparently. |
| **[Dagster](https://github.com/dagster-io/dagster)** | [![Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social)](https://github.com/dagster-io/dagster/stargazers) | Asset-centric data orchestration integrating PySpark, DuckDB, Polars, and dbt pipelines with rich observability. |
| **[Apache Celeborn](https://github.com/apache/celeborn)** | [![Stars](https://img.shields.io/github/stars/apache/celeborn?style=social)](https://github.com/apache/celeborn/stargazers) | Elastic, high-performance remote shuffle service for Apache Spark and Flink—essential for disaggregated serverless Spark compute nodes with ephemeral local disks. |
| **[Apache Hudi](https://github.com/apache/hudi)** | [![Stars](https://img.shields.io/github/stars/apache/hudi?style=social)](https://github.com/apache/hudi/stargazers) | Open-source transactional data lakehouse platform providing incremental upserts, record-level indexing, and streaming ingestion on Apache Spark. |
| **[Apache Uniffle](https://github.com/apache/uniffle)** | [![Stars](https://img.shields.io/github/stars/apache/uniffle?style=social)](https://github.com/apache/uniffle/stargazers) | Cloud-native remote shuffle service designed to decouple Spark shuffle storage from compute executors, preventing out-of-disk failures and enabling spot-instance scaling. |
| **[Karpenter (`aws/karpenter-provider-aws`)](https://github.com/aws/karpenter-provider-aws)** | [![Stars](https://img.shields.io/github/stars/aws/karpenter-provider-aws?style=social)](https://github.com/aws/karpenter-provider-aws/stargazers) | Kubernetes node autoscaler widely paired with `spark-operator` to provision right-sized spot/on-demand nodes on demand and terminate them immediately after Spark jobs finish. |
| **[Apache Livy](https://github.com/apache/livy)** | [![Stars](https://img.shields.io/github/stars/apache/livy?style=social)](https://github.com/apache/livy/stargazers) | Open-source REST service for Apache Spark enabling remote submission of Spark batch jobs, interactive Scala/Python/R snippets, and session management. |
| **[Volcano](https://github.com/volcano-sh/volcano)** | [![Stars](https://img.shields.io/github/stars/volcano-sh/volcano?style=social)](https://github.com/volcano-sh/volcano/stargazers) | CNCF cloud-native batch scheduling system for Kubernetes providing gang scheduling, fair-share queues, and bin-packing for high-throughput Spark workloads. |
| **[MinIO](https://github.com/minio/minio)** | [![Stars](https://img.shields.io/github/stars/minio/minio?style=social)](https://github.com/minio/minio/stargazers) | High-performance, S3-compatible object storage serving as the durable storage tier for disaggregated Kubernetes Spark clusters. |

### 🛠️ Additional Strong Open-Source Options

- **[Apache Zeppelin](https://github.com/apache/zeppelin)** — Self-hosted interactive multi-language notebooks supporting PySpark, Spark SQL, Scala, and Flink sessions.
- **[Spark History Server / Dr. Elephant](https://github.com/linkedin/dr-elephant)** — Monitoring Spark stage metrics, skew diagnostics, and automated job tuning recommendations.
- **[Trino](https://github.com/trinodb/trino)** — Distributed SQL query engine for federated queries across Iceberg, Delta, Hudi, and 50+ connectors (formerly PrestoSQL).
- **[Apache DataFusion](https://github.com/apache/datafusion)** — Extensible query engine written in Rust, powering Comet, Ballista, and many embedded analytics workloads.
- **[Ballista](https://github.com/datafusion-contrib/ballista)** — Distributed compute platform built on Apache DataFusion and Apache Arrow for running SQL and DataFrame workloads on Kubernetes.
- **[DataFusion Comet](https://github.com/apache/datafusion-comet)** — Native Spark accelerator using DataFusion (already listed above).
- **[Bodo](https://github.com/bodo-ai/bodo)** — Python-native supercomputing engine compiling Pandas/NumPy to MPI-parallel binaries for HPC-scale analytics.
- **[Ibis](https://github.com/ibis-project/ibis)** — Portable Python DataFrame API compiling to 20+ backends (DuckDB, Polars, Spark, Flink, BigQuery, Snowflake, etc.).
- **[Fugue](https://github.com/fugue-project/fugue)** — Unified interface for distributed computing (Spark, Dask, Ray, DuckDB, Polars) with SQL and Python APIs.
- **[Hamilton](https://github.com/dagworks-inc/hamilton)** — Micro-framework for building maintainable, testable dataflows that run on Pandas, Polars, Spark, Ray, Dask.

---

## 🏗️ Building a Complete Open-Source Serverless Spark Stack

Combine these components for a production-grade, fully open-source serverless data processing platform:

| Layer | Recommended Projects |
|-------|---------------------|
| **Compute Orchestration** | `kubeflow/spark-operator` + `aws/karpenter-provider-aws` (elastic scale-to-zero K8s Spark compute) |
| **Remote Shuffle** | `apache/celeborn` or `apache/uniffle` (disaggregated shuffle for ephemeral executors) |
| **Native Acceleration** | `apache/gluten` (Velox/ClickHouse) or `apache/datafusion-comet` (Rust/DataFusion) |
| **SQL Gateway** | `apache/kyuubi` (multi-tenant serverless Spark SQL over Thrift/JDBC/REST) |
| **Table Format** | `apache/iceberg` + `delta-io/delta` (ACID, time-travel, multi-engine) |
| **Object Storage** | `minio/minio` (S3-compatible, high-throughput) |
| **Batch Scheduling** | `volcano-sh/volcano` (gang scheduling, fair-share, bin-packing) |
| **Orchestration** | `apache/airflow` or `dagster-io/dagster` (DAGs, asset-centric, observability) |
| **Interactive** | `apache/livy` or `apache/zeppelin` (REST/Notebook interfaces) |

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Keep descriptions factual and link to official sites/repos.
4. Open a PR with a clear title and description.

---

## ⚖️ Disclaimer

This list is curated for informational purposes. Pricing, features, and free tiers change frequently—always verify with the vendor/project before making decisions. Inclusion does not imply endorsement. The author is not affiliated with any listed company or project.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Data-Processing-Spark&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Data-Processing-Spark&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Data-Processing-Spark&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Data-Processing-Spark&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained. Thank you! 🙏
