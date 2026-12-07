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

<details>
<summary><img src="./assets/ff-icon-metabase.png" width="20" height="20" alt="">&nbsp; <strong>SuperQuinquin · Retail Analytics &amp; Metabase Dashboards</strong></summary>

- I lead the reporting work for a Lille cooperative supermarket. I worked with stakeholders to define **29 KPIs** across three dashboards for members, governance and store operations.
- I mapped table relationships and transaction grain in **Odoo ERP** so we could tie each metric back to its source.
- I build reusable **PostgreSQL** queries with CTEs, multi-table joins and conditional aggregation across **354,000+ POS transactions**.
- I use dynamic filters and year-over-year comparisons in **Metabase** and reconcile reporting figures against the underlying transaction data.

</details>

### University of Mons (UMONS) · AI & NLP Researcher

*Mons, Belgium · June–September 2026 · Research internship, ISIA Lab*

<details>
<summary><img src="./assets/ff-icon-pytorch.png" width="20" height="20" alt="">&nbsp; <strong>VisIA · French Speech Understanding for an Accessible Voice Assistant</strong></summary>

- I benchmarked **CRF, CamemBERT and multilingual mT5** for extracting search queries from noisy French speech transcripts for an assistant designed for blind and visually impaired people.
- I audited **15,000 synthetic transcripts** using LaBSE and E5 embeddings and group-aware splits to reduce leakage between data partitions.
- The CRF reached **97.3% exact-span F1** for query extraction. I built a separate LaBSE and MLP baseline for seven user intents.
- A **Logic Tensor Network** improved intent classification macro-F1 from **93.5% to 94.9%** and roughly halved rule violations on the evaluation data.

</details>

### Jaffer Business Systems · AI Engineer & Microsoft BI Consultant

*Karachi, Pakistan · 2024–2025*

At JBS, I led two AI assistant projects and worked on conversational AI, Azure data integration and Power BI reporting for enterprise clients.

<details>
<summary><img src="./assets/ff-icon-crewai.png" width="20" height="20" alt="">&nbsp; <strong>Finnovate · Multi-Agent Financial Text-to-SQL Assistant</strong></summary>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/ff-finnovate-flow-mobile.png">
  <img src="./assets/ff-finnovate-flow.png" width="100%" alt="Finnovate takes a finance question, generates and verifies SQL, queries curated Azure SQL views via ODBC, then interprets the results.">
</picture>

- I led development of an assistant that let finance teams ask KPI and reporting questions in plain language.
- I used **CrewAI and LangChain** to coordinate agents that generated SQL, checked it before execution and interpreted results against the original question.
- I queried curated **Azure SQL** views via ODBC and integrated SAP S/4HANA and Oracle CRM data through SSIS ETL. I deployed the FastAPI and React application with Docker on Azure Container Apps.
- The assistant achieved **91% accuracy across about 1,200 evaluated queries** and reduced manual reporting effort by **about 60%**.

</details>

<details>
<summary><img src="./assets/ff-icon-langchain.png" width="20" height="20" alt="">&nbsp; <strong>Enterprise HR Policy Assistant · Hybrid RAG</strong></summary>

- I led development of an internal assistant that answered employee questions across **350+ HR policy documents**.
- I chunked and embedded the documents with **Azure OpenAI**, then indexed passages and metadata in **ChromaDB**.
- I combined dense vector search with **BM25** and used a **cross-encoder** to rerank the passages before generating an answer.
- In **RAGAS** evaluations, context precision rose from **0.71 to 0.88** and recall from **0.79 to 0.92**.

</details>

<details>
<summary><img src="./assets/ff-icon-voice.png" width="20" height="20" alt="">&nbsp; <strong>Telenor · Real-Time Conversational Voice Agents</strong></summary>

- I built multilingual voice agents for customer calls using **Twilio and WebSockets** to stream live audio.
- I integrated **Azure Speech** for speech recognition and synthesis, with OpenAI models handling intent routing and dialogue.
- I used retrieval and function calling so the agent could pull relevant information and carry out supported tasks during the conversation.
- The **FastAPI** streaming system reached **92% intent accuracy** and **1.8 seconds median latency** in evaluation.

</details>

<details>
<summary><img src="./assets/ff-icon-crewai.png" width="20" height="20" alt="">&nbsp; <strong>Insurance Document Intelligence · Five Specialist AI Agents</strong></summary>

- I built five **CrewAI** agents for clause extraction, translation, reporting, document retrieval and policy compliance.
- I wrote PDF parsing and retrieval tools to extract information from insurance contracts and give agents access to the relevant source text.
- I combined document RAG with rule-based checks for workflows that required consistent interpretation of policies.
- I evaluated responses with **RAGAS and an LLM judge** and delivered the application with FastAPI, React, Docker and Azure CI/CD.

</details>

<details>
<summary><img src="./assets/ff-icon-azure.png" width="20" height="20" alt="">&nbsp; <strong>Azure Data Integration · Enterprise ETL &amp; Warehousing</strong></summary>

- I integrated source systems including **SAP S/4HANA and Oracle CRM** through SSIS and API or OData integrations.
- I built **Azure Data Factory and Synapse** pipelines to ingest data into ADLS, run transformations and handle incremental loads.
- I added data quality checks and built dimensional models with fact tables, surrogate keys and data marts for reporting.
- I developed **SSAS Tabular** models and curated SQL views for use in BI and analytics applications.

</details>

<details>
<summary><img src="./assets/ff-icon-powerbi.png" width="20" height="20" alt="">&nbsp; <strong>Shell Pakistan · SAP Analytics &amp; Power BI</strong></summary>

- I translated business reporting requirements into Power BI reports using **SAP S/4HANA** data.
- I used **Power Query** to transform source tables and dimensional modeling to organize the reporting data.
- I built **DAX** measures, KPI cards and drill-down views so users could go from headline measures to supporting details.
- I documented the report logic and prepared user guides to help teams work with the dashboards.

</details>

<details>
<summary><img src="./assets/ff-icon-powerbi.png" width="20" height="20" alt="">&nbsp; <strong>Enterprise Project Management · Power BI Analytics</strong></summary>

- I built dashboards for project performance, resource allocation, timelines and costs.
- I designed **Power BI semantic models** and **DAX** measures to make management reporting consistent across views.
- I added drill-through pages so managers could inspect an individual project or resource behind an aggregate KPI.
- I implemented **row-level security** and optimized data refresh for the reporting workflow.

</details>

## Selected projects

My projects at JUNIA and outside work range from cloud data platforms to accessible AI assistants. Click a project name to see what I built.

### Data platforms & analytics

<details>
<summary><img src="./assets/ff-icon-databricks.png" width="20" height="20" alt="">&nbsp; <strong>BigMedia · Databricks Lakehouse &amp; AI Analytics</strong></summary>

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/ff-bigmedia-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ff-bigmedia.png">
  <source media="(max-width: 600px)" srcset="./assets/ff-bigmedia-mobile.gif">
  <img src="./assets/ff-bigmedia.gif" width="100%" alt="BigMedia moves 18 datasets through Bronze ingestion, Silver PySpark transformations and Gold dimensional models to Power BI and a LangGraph SQL assistant.">
</picture>

- I integrated **18 video-on-demand datasets** into a Bronze–Silver–Gold **Delta Lake** and used PySpark to clean and deduplicate them.
- I designed the Gold warehouse with **six dimensions and three fact tables** for consistent analysis across sources.
- I used **Lakeflow** to orchestrate ingestion and transformations and **Unity Catalog** to govern the Delta tables.
- I built **Power BI** analytics, a **LangGraph Text-to-SQL assistant** over curated views and a recommendation system for the media catalog.

</details>

<details>
<summary><img src="./assets/ff-icon-googlecloud.png" width="20" height="20" alt="">&nbsp; <strong>Google Cloud · AdventureWorks Data Warehouse</strong></summary>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/ff-gcp-flow-mobile.png">
  <img src="./assets/ff-gcp-flow.png" width="100%" alt="AdventureWorks data enters Cloud Storage from SQL Server, is loaded into BigQuery and modeled with Dataform, and feeds Looker Studio reports. Airflow orchestrates the pipeline.">
</picture>

- I built a Python ELT pipeline for AdventureWorks sales, customer, product and purchasing data from **SQL Server** into **Cloud Storage and BigQuery**.
- I orchestrated incremental loads and transformations with Dockerized **Apache Airflow** DAGs, task dependencies and retries.
- I wrote **Dataform SQLX** models with star schemas, **SCD Type 2** history, incremental merges and data quality assertions.
- I used BigQuery partitioning and clustering and built **Looker Studio** reports for revenue, profitability and customer segmentation.

</details>

<details>
<summary><img src="./assets/ff-icon-databricks.png" width="20" height="20" alt="">&nbsp; <strong>Azure Databricks · Incremental Retail Lakehouse</strong></summary>

- I used **Auto Loader** to ingest new AdventureWorks data from **ADLS Gen2** into Bronze Delta tables as files arrived.
- I built **PySpark** transformations for schema enforcement and deduplication, and applied change data capture with **Delta MERGE**.
- I modeled sales and inventory fact tables with conformed dimensions and **SCD Type 2** history in the Gold layer.
- I orchestrated the pipeline with **Lakeflow**, governed tables through **Unity Catalog** and built Power BI dashboards on the curated data.

</details>

<details>
<summary><img src="./assets/ff-icon-fabric.png" width="20" height="20" alt="">&nbsp; <strong>Microsoft Fabric · E-Commerce Lakehouse</strong></summary>

- I built **Fabric Data Factory** pipelines to ingest e-commerce data into **OneLake**.
- I used **PySpark** to standardize raw records in the Silver layer and build curated Gold tables and aggregations.
- I created a **Power BI semantic model** with **DAX** measures for sales and product performance.
- I configured automated refresh so the ingestion, transformation and reporting workflow could run on a schedule.

</details>

### AI engineering & machine learning

<details>
<summary><img src="./assets/ff-icon-azure.png" width="20" height="20" alt="">&nbsp; <strong>Enterprise Intelligence Hub · Cloud-Native AI on Azure</strong></summary>

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/ff-azure-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ff-azure.png">
  <source media="(max-width: 600px)" srcset="./assets/ff-azure-mobile.gif">
  <img src="./assets/ff-azure.gif" width="100%" alt="The App Service frontend sends requests to a LangGraph backend on Container Apps, which routes them to document retrieval with Azure Blob Storage, verified queries with Azure SQL, or both.">
</picture>

- For this **M2 cloud computing project in progress**, I built a local demo that answers questions about policy PDFs and structured sales data.
- **LangGraph** routes questions to document RAG, verified Text-to-SQL or both. The assistant returns supporting document sources or query results.
- The Azure deployment design pairs a web frontend on **App Service** with a **FastAPI** backend on **Container Apps**, using Blob Storage and Azure SQL for data.
- I designed the infrastructure and delivery workflow around **Terraform and GitHub Actions**, with Key Vault, role-based access and Azure Monitor.

</details>

<details>
<summary><img src="./assets/ff-icon-langchain.png" width="20" height="20" alt="">&nbsp; <strong>OFA · Accessible Multimodal AI Assistant</strong></summary>

- For my JUNIA capstone, I built a disability-support assistant grounded in **French-language resources**.
- I used **LangGraph** to coordinate planning, retrieval and verification, with **ChromaDB**, MCP tools and search integrations.
- I added **NVIDIA NeMo OCR** and voice input and output, alongside accessible display options for dyslexic and color-blind users.
- I used **RAGAS and an LLM judge** to assess answer faithfulness and the precision and recall of retrieved context.

</details>

<details>
<summary><img src="./assets/ff-icon-huggingface.png" width="20" height="20" alt="">&nbsp; <strong>Qwen2.5 · Banking77 Intent Classification</strong></summary>

- I fine-tuned **Qwen2.5-1.5B-Instruct** to classify **77 banking intents** from customer queries.
- I used **4-bit QLoRA**, Hugging Face PEFT and supervised fine-tuning to adapt the model.
- I prompted the model to return a structured JSON prediction and validated the output format on the held-out test set.
- Across **3,080 held-out queries**, the model achieved **92.86% accuracy**, **0.928 macro-F1** and **100% valid JSON**.

</details>

<details>
<summary><img src="./assets/ff-icon-python.png" width="20" height="20" alt="">&nbsp; <strong>Customer Churn Prediction · Stacked Machine Learning Models</strong></summary>

- I built a **Python** pipeline to predict customer churn and benchmark classifiers on the same task.
- I compared logistic regression, random forest, **XGBoost, LightGBM and CatBoost** and used Optuna to tune model settings.
- I combined model predictions with an **out-of-fold stacking ensemble** so the final model trained on predictions from unseen folds.
- The ensemble achieved **0.846 ROC-AUC**. I exported the trained models for reproducible inference.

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

<!-- Technology icon sources: Simple Icons (https://github.com/simple-icons/simple-icons), Devicon (https://devicon.dev/), and Microsoft Power BI and Fabric icon collections. -->
