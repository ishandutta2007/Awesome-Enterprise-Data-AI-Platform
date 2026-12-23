# Awesome-Enterprise-Data-AI-Platform

## Top Enterprise Data & AI Platform Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on End-to-End Lakehouse & Data Platforms, Visual & Code-First Data Science, MLOps & GenAI Lifecycles, Workflow & Pipeline Orchestration, Data Governance & Enterprise BI*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data & AI Platforms**. These unified platforms combine data ingestion, open lakehouse storage, visual and programmatic data preparation, distributed ML training, MLOps experiment tracking, LLM/agent orchestration, metadata governance, and self-service Business Intelligence—enabling enterprises to take raw operational data through to production AI applications.



**Examples** include Oracle Connected Intelligence (OCI Data & AI), Databricks, Snowflake, Palantir Foundry, Dataiku, C3 AI, Alteryx, IBM watsonx, Google Cloud Vertex AI, and Microsoft Fabric (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, visual & low-code data/AI workflow builders (KNIME, Apache NiFi, Dify, n8n), open lakehouse and distributed compute engines (Apache Iceberg, Apache Spark, Ray, Trino), MLOps and model serving stacks (MLflow, Kubeflow, ZenML, vLLM), and data catalog/BI tools (OpenMetadata, DataHub, Apache Superset) — ideal for data architects, AI/ML platform engineers, analytics leaders, and data scientists.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Oracle Connected Intelligence (OCI Data & AI Platform)](https://oracle.com)** | Unified enterprise data and AI suite combining Autonomous Data Warehouse, OCI Data Science, OCI Generative AI, GoldenGate real-time integration, and Oracle Analytics Cloud. | Starts at ~$0.32/OCPU/hr (OCI Data Science) & ~$1.34/OCPU/hr (ADW) | **Always Free:** 2 Autonomous DB instances (20 GB storage, 1 OCPU each); **30-day Free Trial:** $300 credit (up to 4,700 OCI Data Science hours) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | Cloud-native unified data and AI platform built on Delta Lake, Apache Spark, Photon compute, Unity Catalog governance, Mosaic AI model lifecycle, and AI/BI Genie. | Starts at $0.15/DBU (Jobs) & $0.22/DBU (SQL) | **Free Edition (Forever):** Serverless only, 1 SQL warehouse (2X-Small), 5 concurrent job tasks, 3 apps; **Free Trial:** 14–30 days with $400 credits |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Enterprise cloud data platform offering elastic multi-cluster compute, Snowpark Python/Java pipelines, Cortex AI/LLM services, Apache Iceberg tables, and cross-cloud data sharing. | Starts at $2.00/credit (Standard Edition; X-Small = 1 credit/hr) | **Free Trial Only:** 30 days with $400 usage credits (no credit card required for standard features) |
| **[Palantir Foundry & AIP](https://palantir.com)** | Enterprise data operating system and AI platform linking multi-source data pipelines, semantic Ontologies, operational workflows, and governed LLM agents. | Enterprise contracts start at ~$250,000–$500,000+/yr | **AIP Developer Tier (Forever):** Free with hard-coded compute, storage, and API caps (no overage charges) |
| **[Dataiku](https://dataiku.com)** | Collaborative Everyday AI platform enabling data scientists and business analysts to build visual and code-based data preparation flows, AutoML models, and LLM Mesh applications. | Enterprise custom quote (typically $4,000+/user/yr) | **Free Edition (Forever):** Self-hosted, up to 3 users, local compute only; **Cloud Trial:** 14 days, up to 5 users, 4 CPUs / 32 GiB RAM |
| **[C3 AI Platform](https://c3.ai)** | Model-driven enterprise AI application development suite providing unified data integration, feature stores, predictive analytics, and pre-built industry AI applications. | Starts at $1,000/mo (C3 Code, 1,000 credits); Enterprise pilots ~$250,000 | **No Free Tier or Self-Serve Trial:** Requires enterprise sales demo / paid pilot |
| **[Alteryx AI Platform for Enterprise Analytics](https://alteryx.com)** | Self-service data analytics and automation platform renowned for drag-and-drop data blending, spatial analytics, predictive modeling, and automated reporting workflows. | Starts at $250/user/mo billed annually ($3,000/user/yr, Starter, 1–10 users) | **Free Trial Only:** 30 days (Alteryx One: Designer Cloud + Desktop, up to 10 invited users) |
| **[IBM watsonx (`watsonx.ai`, `watsonx.data`, `watsonx.governance`)](https://ibm.com)** | Enterprise AI and data platform uniting an open lakehouse architecture, foundation model studio, prompt/agent tooling, and end-to-end AI risk and compliance governance. | Pay-as-you-go starts at ~$0.50–$1.50/CUH (watsonx.ai) & ~$0.25/RU (watsonx.data) | **Free / Lite Plan:** watsonx.ai: 300k tokens/mo, 20 CUH/mo, 100 docs/mo, 1 user; watsonx.data: 500 RUs (30-day active window) |
| **[Google Cloud Vertex AI & BigQuery](https://google.com)** | Unified enterprise AI and serverless data warehouse ecosystem offering end-to-end ML training, Model Garden, Agent Builder, Feature Store, and petabyte-scale BigQuery analytics. | BigQuery: $6.25/TiB queried (on-demand); Vertex AI: ~$0.10+/node-hr | **Always Free (BigQuery):** 1 TiB/mo query processing, 10 GiB/mo storage; **Free Trial:** $300 credits for 90 days |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS analytics and AI platform consolidating OneLake storage, Synapse Data Engineering/Science, Real-Time Intelligence, Data Factory, and Power BI. | Starts at ~$0.36/hr (~$263/mo) for F2 SKU (2 CUs, pausable) | **Free Trial Only:** 60 days with F64-equivalent capacity, 1 TB OneLake storage (Copilot & Private Link excluded) |



## Open-Source GitHub Projects



- **[KNIME Analytics Platform (`knime/knime-core`)](https://github.com)**  

  Flagship open-source visual data science, ETL, and AI workflow platform—serving as a premier self-hosted alternative to Alteryx and Dataiku with thousands of drag-and-drop nodes and Python/R integration.



- **[MLflow (`mlflow/mlflow`)](https://github.com)**  

  Industry-standard open-source MLOps and GenAI lifecycle platform providing experiment tracking, centralized model registry, prompt/agent evaluation, and standardized model serving.



- **[Kubeflow (`kubeflow/kubeflow`)](https://github.com)**  

  CNCF open-source Cloud-Native AI/ML platform on Kubernetes delivering multi-user Jupyter/VS Code workspaces, Kubeflow Pipelines, distributed training operators, and KServe model inference.



- **[Ray (`ray-project/ray`)](https://github.com)**  

  Leading open-source unified compute framework for scaling Python and AI workloads—powering distributed data processing (Ray Data), model training, hyperparameter tuning, and Ray Serve.



- **[Apache Spark (`apache/spark`)](https://github.com)**  

  Ubiquitous open-source unified analytics engine for large-scale distributed data engineering, SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.



- **[Apache Iceberg (`apache/iceberg`) & Delta Lake (`delta-io/delta`)](https://github.com)**  

  Foundational open-source lakehouse table formats bringing ACID transactions, schema/partition evolution, time travel, and multi-engine interoperability to cloud object storage.



- **[Apache Polaris (`apache/polaris`) & Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com)**  

  Vendor-neutral open-source lakehouse catalogs providing unified multi-engine data and AI governance, RBAC permissions, and Iceberg REST APIs.



- **[Dagster (`dagster-io/dagster`)](https://github.com)**  

  Modern, asset-centric open-source data and AI orchestrator designed for building, testing, and observing software-defined tables, feature pipelines, and ML models with built-in lineage.



- **[Apache Airflow (`apache/airflow`)](https://github.com)**  

  Battle-tested open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data and ML workflows as Python DAGs.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Standard open-source analytics engineering framework enabling teams to transform data warehouse and lakehouse tables using modular SQL, Git version control, and automated data tests.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Leading open-source ELT data integration platform offering 350+ connectors and a low-code Connector Builder to sync databases, SaaS APIs, and files into lakehouses and vector stores.



- **[Apache NiFi (`apache/nifi`)](https://github.com)**  

  Scalable open-source visual dataflow automation and integration system engineered for routing, transforming, and mediating enterprise data streams with end-to-end provenance.



- **[Dify (`langgenius/dify`)](https://github.com)**  

  Comprehensive open-source LLM application and AI agent platform featuring a visual workflow studio, RAG knowledge pipelines, model management, and observability.



- **[ZenML (`zenml-io/zenml`)](https://github.com)**  

  Extensible open-source MLOps and LLMOps pipeline framework standardizing portable ML workflows across local machines, Airflow, Kubeflow, Kubernetes, and cloud registries.



- **[vLLM (`vllm-project/vllm`)](https://github.com)**  

  High-throughput, memory-efficient open-source LLM and VLM inference serving engine featuring PagedAttention, continuous batching, and OpenAI-compatible APIs.



- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  

  Unified open-source metadata repository and governance platform providing automated column-level lineage, data discovery, quality profiling, and collaboration.



- **[DataHub (`datahub-project/datahub`)](https://github.com)**  

  Extensible, stream-based open-source metadata catalog originally developed at LinkedIn for enterprise data discovery, governance, impact analysis, and AI asset management.



- **[Trino (`trinodb/trino`)](https://github.com)**  

  High-concurrency distributed MPP SQL query engine enabling fast interactive federated analytics across data lakes, warehouses, and operational databases.



- **[Apache Superset (`apache/superset`)](https://github.com)**  

  Modern, enterprise-ready open-source Business Intelligence and data exploration platform featuring SQL Lab, semantic layers, RBAC, and rich interactive dashboards.



- **[Metabase (`metabase/metabase`)](https://github.com)**  

  User-friendly open-source BI and self-service analytics suite allowing non-technical teams to query data visually, build dashboards, and embed charts.



### Additional Strong Open-Source Options



- **[Kedro (LF AI & Data)](https://github.com)** — Open-source Python framework applying software engineering best practices to create reproducible, modular, and maintainable data science pipelines.

- **[Feast (`feast-dev/feast`)](https://github.com)** — Open-source feature store for machine learning managing and serving consistent offline and low-latency online features to models.
