<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Data and AI Platform Ecosystem Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutaa2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-AI-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Data-AI-Platform?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Data & AI Platform

## 🏆 Top Enterprise Data & AI Platform Ecosystem (2026)

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on End-to-End Lakehouse & Data Platforms, Visual & Code-First Data Science, MLOps & GenAI Lifecycles, Workflow & Pipeline Orchestration, Data Governance & Enterprise BI*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data & AI Platforms**. These unified platforms combine data ingestion, open lakehouse storage, visual and programmatic data preparation, distributed ML training, MLOps experiment tracking, LLM/agent orchestration, metadata governance, and self-service Business Intelligence—enabling enterprises to take raw operational data through to production AI applications.

**Examples** include Microsoft Fabric, Google Cloud Vertex AI & BigQuery, Oracle Connected Intelligence (OCI Data & AI), IBM watsonx, Palantir Foundry, Databricks, Snowflake, Alteryx, C3 AI, and Dataiku.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting, visual & low-code data/AI workflow builders (n8n, Dify, Apache NiFi), open lakehouse and distributed compute engines (Apache Iceberg, Apache Spark, Ray, Trino), MLOps and model serving stacks (MLflow, Kubeflow, ZenML, vLLM), and data catalog/BI tools (OpenMetadata, DataHub, Apache Superset) — ideal for data architects, AI/ML platform engineers, analytics leaders, and data scientists.

🤝 Contributions welcome! Open a PR to add or update entries.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)

---

## 🌐 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global Enterprise Data & AI Platform market (encompassing cloud data warehouses, lakehouses, MLOps, and enterprise GenAI platforms) is estimated at **$130B–$160B+ in 2026**, growing at a **20%+ CAGR** as organizations consolidate fragmented data stacks into unified AI-ready architectures.
- **Market Structure:** The sector is **moderately concentrated at the top**—dominated by hyperscalers (Microsoft, Google, Oracle, IBM) and category-defining independent platforms (Databricks, Snowflake, Palantir)—yet **moderately fragmented** across specialized layers such as MLOps, data integration, orchestration, and open-source lakehouse tooling rather than a pure winner-take-all market.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Market Cap / Valuation, descending).*

| Platform | Company Size (Market Cap / Valuation) | Description | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Fabric](https://microsoft.com)** | ~$3.1T+ Market Cap (~$245B+ rev) | All-in-one SaaS analytics and AI platform consolidating OneLake storage, Synapse Data Engineering/Science, Real-Time Intelligence, Data Factory, and Power BI. | Starts at ~$0.36/hr (~$263/mo) for F2 SKU (2 CUs, pausable) | **Free Trial Only:** 60 days with F64-equivalent capacity, 1 TB OneLake storage (Copilot & Private Link excluded) |
| **[Google Cloud Vertex AI & BigQuery](https://google.com)** | ~$2.3T+ Market Cap (~$350B+ rev) | Unified enterprise AI and serverless data warehouse ecosystem offering end-to-end ML training, Model Garden, Agent Builder, Feature Store, and petabyte-scale BigQuery analytics. | BigQuery: $6.25/TiB queried (on-demand); Vertex AI: ~$0.10+/node-hr | **Always Free (BigQuery):** 1 TiB/mo query processing, 10 GiB/mo storage; **Free Trial:** $300 credits for 90 days |
| **[Oracle Connected Intelligence (OCI Data & AI Platform)](https://oracle.com)** | ~$450B+ Market Cap (~$53B+ rev) | Unified enterprise data and AI suite combining Autonomous Data Warehouse, OCI Data Science, OCI Generative AI, GoldenGate real-time integration, and Oracle Analytics Cloud. | Starts at ~$0.32/OCPU/hr (OCI Data Science) & ~$1.34/OCPU/hr (ADW) | **Always Free:** 2 Autonomous DB instances (20 GB storage, 1 OCPU each); **30-day Free Trial:** $300 credit (up to 4,700 OCI Data Science hours) |
| **[IBM watsonx (`watsonx.ai`, `watsonx.data`, `watsonx.governance`)](https://ibm.com)** | ~$200B+ Market Cap (~$62B+ rev) | Enterprise AI and data platform uniting an open lakehouse architecture, foundation model studio, prompt/agent tooling, and end-to-end AI risk and compliance governance. | Pay-as-you-go starts at ~$0.50–$1.50/CUH (watsonx.ai) & ~$0.25/RU (watsonx.data) | **Free / Lite Plan:** watsonx.ai: 300k tokens/mo, 20 CUH/mo, 100 docs/mo, 1 user; watsonx.data: 500 RUs (30-day active window) |
| **[Palantir Foundry & AIP](https://palantir.com)** | ~$150B+ Market Cap (~$2.8B+ rev) | Enterprise data operating system and AI platform linking multi-source data pipelines, semantic Ontologies, operational workflows, and governed LLM agents. | Enterprise contracts start at ~$250,000–$500,000+/yr | **AIP Developer Tier (Forever):** Free with hard-coded compute, storage, and API caps (no overage charges) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | ~$62B+ Private Valuation | Cloud-native unified data and AI platform built on Delta Lake, Apache Spark, Photon compute, Unity Catalog governance, Mosaic AI model lifecycle, and AI/BI Genie. | Starts at $0.15/DBU (Jobs) & $0.22/DBU (SQL) | **Free Edition (Forever):** Serverless only, 1 SQL warehouse (2X-Small), 5 concurrent job tasks, 3 apps; **Free Trial:** 14–30 days with $400 credits |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | ~$55B+ Market Cap (~$3.4B+ rev) | Enterprise cloud data platform offering elastic multi-cluster compute, Snowpark Python/Java pipelines, Cortex AI/LLM services, Apache Iceberg tables, and cross-cloud data sharing. | Starts at $2.00/credit (Standard Edition; X-Small = 1 credit/hr) | **Free Trial Only:** 30 days with $400 usage credits (no credit card required for standard features) |
| **[Alteryx AI Platform for Enterprise Analytics](https://alteryx.com)** | ~$4.4B Acquisition Valuation | Self-service data analytics and automation platform renowned for drag-and-drop data blending, spatial analytics, predictive modeling, and automated reporting workflows. | Starts at $250/user/mo billed annually ($3,000/user/yr, Starter, 1–10 users) | **Free Trial Only:** 30 days (Alteryx One: Designer Cloud + Desktop, up to 10 invited users) |
| **[C3 AI Platform](https://c3.ai)** | ~$4.0B+ Market Cap (~$310M+ rev) | Model-driven enterprise AI application development suite providing unified data integration, feature stores, predictive analytics, and pre-built industry AI applications. | Starts at $1,000/mo (C3 Code, 1,000 credits); Enterprise pilots ~$250,000 | **No Free Tier or Self-Serve Trial:** Requires enterprise sales demo / paid pilot |
| **[Dataiku](https://dataiku.com)** | ~$3.7B+ Private Valuation | Collaborative Everyday AI platform enabling data scientists and business analysts to build visual and code-based data preparation flows, AutoML models, and LLM Mesh applications. | Enterprise custom quote (typically $4,000+/user/yr) | **Free Edition (Forever):** Self-hosted, up to 3 users, local compute only; **Cloud Trial:** 14 days, up to 5 users, 4 CPUs / 32 GiB RAM |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform with native AI/LLM agent nodes, 400+ integrations, and visual low-code orchestration for enterprise data and AI pipelines.

- **[Dify (`langgenius/dify`)](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Open-source LLM app development and agentic workflow platform combining visual prompt orchestration, RAG pipelines, model management, and observability.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  High-throughput, memory-efficient LLM inference and serving engine powered by PagedAttention, continuous batching, and OpenAI-compatible APIs.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern, enterprise-ready open-source business intelligence and data visualization platform with SQL Lab, interactive dashboards, and broad lakehouse connectivity.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Battle-tested open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data and ML workflows as Python DAGs.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Ubiquitous open-source unified analytics engine for large-scale distributed data engineering, SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.

- **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Leading open-source unified compute framework for scaling Python and AI workloads—powering distributed data processing (Ray Data), model training, hyperparameter tuning, and Ray Serve.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Industry-standard open-source MLOps and GenAI lifecycle platform providing experiment tracking, centralized model registry, prompt/agent evaluation, and standardized model serving.

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern Python-native workflow orchestration platform for building, observing, and recovering resilient data and AI pipelines.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data integration platform offering 350+ connectors and a low-code Connector Builder to sync databases, SaaS APIs, and files into lakehouses and vector stores.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Modern, asset-centric open-source data and AI orchestrator designed for building, testing, and observing software-defined tables, feature pipelines, and ML models with built-in lineage.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform for data discovery, end-to-end lineage, data quality, observability, and governance.

- **[Kubeflow (`kubeflow/kubeflow`)](https://github.com/kubeflow/kubeflow)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers)  
  CNCF open-source Cloud-Native AI/ML platform on Kubernetes delivering multi-user Jupyter/VS Code workspaces, Kubeflow Pipelines, distributed training operators, and KServe model inference.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Standard open-source analytics engineering framework enabling teams to transform data warehouse and lakehouse tables using modular SQL, Git version control, and automated data tests.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Fast distributed SQL query engine for petabyte-scale lakehouse analytics across Iceberg, Delta Lake, Hive, and federated data sources.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata platform built for real-time data discovery, lineage, governance, and AI/ML asset observability.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Foundational open-source lakehouse table format bringing ACID transactions, schema/partition evolution, time travel, and multi-engine interoperability to cloud object storage.

- **[Delta Lake (`delta-io/delta`)](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage framework enabling ACID transactions, scalable metadata handling, and unified batch/streaming data lakes.

- **[Feast (`feast-dev/feast`)](https://github.com/feast-dev/feast)** [![GitHub_Stars](https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white)](https://github.com/feast-dev/feast/stargazers)  
  Open-source feature store for machine learning managing and serving consistent offline and low-latency online features to models.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Scalable open-source visual dataflow automation and integration system engineered for routing, transforming, and mediating enterprise data streams with end-to-end provenance.

- **[ZenML (`zenml-io/zenml`)](https://github.com/zenml-io/zenml)** [![GitHub_Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible open-source MLOps and LLMOps framework for creating portable, production-ready ML and AI pipelines across cloud and local stacks.

- **[Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open-source multi-modal catalog for data and AI providing unified governance across tables, files, functions, and ML models.

- **[Apache Polaris (`apache/polaris`)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source Iceberg REST catalog providing unified multi-engine data governance and RBAC permissions.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-AI-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-AI-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Data & AI Platform**! 🙏

If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new platforms or open-source projects
- 📢 **Sharing** it with your data engineering, MLOps, and AI teams
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Data-AI-Platform&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Data-AI-Platform_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Data-AI-Platform_growth.svg">
  </picture>
</a>
