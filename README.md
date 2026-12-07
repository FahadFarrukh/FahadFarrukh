<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/ff-hero-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ff-hero.png">
  <source media="(max-width: 600px)" srcset="./assets/ff-hero-mobile.gif">
  <img src="./assets/ff-hero.gif" width="100%" alt="Fahad Farrukh, AI &amp; Data Engineer, based in Lille, France">
</picture>

I’m Fahad, an **AI & Data Engineer** based in Lille, France. I build generative AI applications, from RAG pipelines and conversational assistants to AI agents that automate workflows. On the data side, I build ETL pipelines and data warehouses with Azure and Databricks, and turn that data into Power BI dashboards.

I’m in my final year (**M2**) of the **Big Data master’s at JUNIA ISEN**. I earned my **BSc in Computer Science from DHA Suffa University** in 2024. 

[**Portfolio ↗**](https://fahadfarrukh.netlify.app/)　·　[**LinkedIn ↗**](https://www.linkedin.com/in/fahad-farrukh-ff26/)　·　[**Email ↗**](mailto:fahadfarrukh26@gmail.com)

[Experience](#experience) · [Selected projects](#selected-projects) · [Technical stack](#technical-stack)

## Experience

### SuperQuinquin · Data & AI Engineer, Technical Lead

*Lille, France · October 2026–present · Client project through JUNIA*

I lead the data and analytics work for a Lille cooperative supermarket. I worked with stakeholders to define **29 KPIs across three Metabase dashboards** for members, governance and store operations. I map Odoo ERP data and build reusable PostgreSQL queries with date filters, year-over-year comparisons and reconciliation checks across **354,000+ POS transactions**.

### University of Mons (UMONS) · AI & NLP Researcher

*Mons, Belgium · June–September 2026 · Research internship, ISIA Lab*

I worked on **VisIA**, a voice assistant for blind and visually impaired users. On noisy French speech transcripts, a CRF reached **97.3% exact-span F1** for query extraction. I audited **15,000 synthetic transcripts** for data leakage and benchmarked neuro-symbolic approaches. A Logic Tensor Network raised intent classification macro-F1 from **93.5% to 94.9%**.

### Jaffer Business Systems · AI Engineer & Microsoft BI Consultant

*Karachi, Pakistan · 2024–2025*

I built enterprise AI assistants alongside Azure data pipelines and Power BI models. I led **Finnovate**, a multi-agent Text-to-SQL assistant that achieved **91% accuracy across about 1,200 evaluated queries** and cut manual reporting effort by **about 60%**. I also led an HR policy assistant that used hybrid retrieval and reranking across **350+ documents**.

<details>
<summary><b>Explore the Jaffer Business Systems work</b></summary>

- **Financial reporting.** CrewAI and LangChain agents generated and verified SQL against curated Azure SQL views fed by SAP S/4HANA and Oracle CRM data.
- **HR policy search.** Dense retrieval, BM25 and cross-encoder reranking improved RAGAS context precision from **0.71 to 0.88** and recall from **0.79 to 0.92**.
- **Voice and document AI.** Built real-time voice agents for Telenor with Twilio and Azure Speech, and five specialist agents for insurance document processing.
- **Data integration and BI.** Built SSIS, Azure Data Factory and Synapse workflows, and developed Power BI reporting on SAP S/4HANA for Shell Pakistan.

</details>

I’ve brought the same pairing of AI and data engineering into my projects, from querying a Databricks warehouse in plain language to evaluating an assistant that works with speech and documents.

## Selected projects

### BigMedia · Databricks Lakehouse & AI Analytics

Integrated **18 video-on-demand datasets** into a Bronze–Silver–Gold Delta Lake with PySpark. The Gold warehouse has **six dimensions and three fact tables** and serves Power BI dashboards and a LangGraph Text-to-SQL assistant.

<details>
<summary><b>Trace the BigMedia data flow</b></summary>

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/ff-bigmedia-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ff-bigmedia.png">
  <source media="(max-width: 600px)" srcset="./assets/ff-bigmedia-mobile.gif">
  <img src="./assets/ff-bigmedia.gif" width="100%" alt="BigMedia data flow from Bronze ingestion through Silver PySpark transformations and Gold dimensional models to Power BI and a LangGraph SQL assistant.">
</picture>

Lakeflow orchestrates ingestion and transformation. Unity Catalog governs the Delta tables. The Gold layer also supports a recommendation system.

</details>

### Enterprise Intelligence Hub · Cloud-Native AI on Azure

My **M2 cloud computing project in progress** routes questions to document RAG, verified Text-to-SQL, or both. The deployment design pairs a web frontend on **Azure App Service** with a **FastAPI and LangGraph backend on Azure Container Apps**.

<details>
<summary><b>Explore the Azure architecture</b></summary>

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/ff-azure-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ff-azure.png">
  <source media="(max-width: 600px)" srcset="./assets/ff-azure-mobile.gif">
  <img src="./assets/ff-azure.gif" width="100%" alt="Azure App Service sends requests to a LangGraph backend on Container Apps, which routes them to document retrieval with Azure Blob Storage, verified queries with Azure SQL, or both.">
</picture>

The local demo combines policy PDFs with structured sales data. The deployment design uses Terraform and GitHub Actions for infrastructure and delivery, Key Vault and RBAC for access, and Azure Monitor for observability.

</details>

### OFA · Accessible Multimodal AI Assistant

Built a JUNIA capstone that combines **LangGraph, RAG and MCP tools** with OCR and voice input and output. A planner, retriever and verifier work together to retrieve French-language resources and ground responses. I evaluated faithfulness and retrieval quality with RAGAS and an LLM judge.

### Qwen2.5 · Banking77 Intent Classification

Fine-tuned a **1.5B-parameter Qwen model** with **4-bit QLoRA** to classify 77 banking intents. On **3,080 held-out queries**, it achieved **92.86% accuracy**, **0.928 macro-F1** and **100% valid JSON** output.

<details>
<summary><b>More data engineering projects</b></summary>

- **Azure Databricks Retail Lakehouse.** Built incremental ingestion on ADLS Gen2 with Auto Loader, PySpark and Delta MERGE, with SCD Type 2 dimensions and Power BI reporting.
- **Microsoft Fabric E-Commerce Lakehouse.** Orchestrated OneLake ingestion with Fabric Data Factory, built medallion transformations in PySpark and created a Power BI semantic model with DAX measures.
- **Google Cloud Data Warehouse.** Used Airflow and Dataform to load and model AdventureWorks data in BigQuery, with incremental builds, quality assertions and Looker Studio reporting.

</details>

[Browse more projects in my portfolio ↗](https://fahadfarrukh.netlify.app/#projects)

## Technical stack

I use **Python and SQL** across model evaluation, data transformation and deployed applications.

- **AI engineering.** LangGraph, LangChain, CrewAI, MCP, Azure OpenAI, hybrid retrieval, RAGAS and LLM evaluation.
- **ML and NLP.** PyTorch, Hugging Face, QLoRA, sequence labeling and neuro-symbolic learning.
- **Data engineering.** Databricks, PySpark, Delta Lake, Microsoft Fabric, Azure Data Factory, Synapse, SSIS and dimensional modeling.
- **Analytics and deployment.** Power BI, Metabase, DAX, PostgreSQL, Azure SQL, FastAPI, Docker, Terraform and GitHub Actions.

<details>
<summary><b>Certifications</b></summary>

- Data Engineering Professional Certificate — IBM
- Fabric Analytics Engineer Associate (DP-600) — Microsoft
- Power BI Data Analyst Associate (PL-300) — Microsoft
- RAG and Agentic AI Professional Certificate — IBM
- Data Architecture Professional Certificate — IBM
- Data Warehouse Engineer Professional Certificate — IBM
- Enterprise AI and Data Engineering with Databricks Specialization — Pragmatic AI Labs

</details>
