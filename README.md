# Zomato AI Data Engineering Pipeline

An end-to-end data engineering project that builds a scalable analytics pipeline for Zomato-style food delivery data using **AWS S3, Snowflake, dbt, Apache Airflow, Python, OpenAI, and Streamlit**.

The project demonstrates how raw operational data can be ingested, transformed, orchestrated, tested, and exposed through analytics and AI-powered applications.

## Project Architecture

```text
Raw Zomato Data
       ↓
Amazon S3
       ↓
Snowflake RAW Layer
       ↓
dbt Staging Layer
       ↓
dbt Analytics Marts
       ↓
Apache Airflow
       ↓
AI / GenAI Layer
       ↓
Streamlit Applications
```

## Tech Stack

* **Python**
* **SQL**
* **Amazon S3**
* **AWS IAM**
* **Snowflake**
* **dbt**
* **Apache Airflow**
* **Docker**
* **OpenAI API**
* **Streamlit**
* **Git & GitHub**

## Data Pipeline

The pipeline processes large-scale food delivery datasets containing:

* Customers
* Restaurants
* Food items
* Menus
* Orders
* Order items
* Customer reviews

The project works with approximately:

* **10M order records**
* **23M order-item records**
* **300K customer reviews**

## 1. Data Ingestion — AWS S3

Raw CSV datasets are stored in an Amazon S3 data lake.

The files are organized using a folder structure such as:

```text
raw/
├── restaurants/
├── users/
├── food/
├── menu/
├── orders/
├── order_items/
└── reviews/
```

AWS IAM policies and Snowflake Storage Integration are used so Snowflake can securely access the S3 bucket without storing AWS credentials directly in the application.

## 2. Data Warehouse — Snowflake

Snowflake acts as the central cloud data warehouse.

The project follows a layered architecture:

```text
RAW → STAGING → MARTS
```

### RAW Layer

Raw CSV files are loaded from Amazon S3 into Snowflake using:

```sql
COPY INTO
```

This layer keeps the source data close to its original structure.

### STAGING Layer

dbt staging models clean and standardize the raw data.

Transformations include:

* Handling missing values
* Standardizing data types
* Cleaning inconsistent fields
* Normalizing email fields
* Converting currency values
* Creating derived business attributes
* Preparing datasets for analytics

## 3. Data Transformation — dbt

dbt is used to transform warehouse data using modular SQL models.

The project follows a medallion-style architecture:

```text
Bronze → Silver → Gold
```

### Silver Layer

Contains cleaned staging models.

### Gold Layer

Contains business-ready fact tables, dimension tables, and analytical marts.

Examples include:

```text
dim_customer
dim_restaurants
dim_food
dim_date

fct_orders
fact_order_items
```

Business marts are created for areas such as:

* Revenue analysis
* Restaurant performance
* Delivery performance
* Cancellation rates
* Customer behavior
* Review insights

## 4. Incremental Data Processing

Large fact tables are processed using dbt incremental models.

Instead of rebuilding millions of records every time the pipeline runs, only new or updated records are processed.

This improves:

* Pipeline performance
* Warehouse efficiency
* Processing time
* Scalability

## 5. Data Quality Testing

dbt tests are implemented to validate data quality.

Tests include:

* `unique`
* `not_null`
* `relationships`
* `accepted_values`
* Reconciliation tests

These checks help ensure reliable data before it reaches downstream analytics.

## 6. Workflow Orchestration — Apache Airflow

Apache Airflow orchestrates the complete pipeline.

The DAG coordinates tasks such as:

```text
Load Raw Data
      ↓
Run dbt Models
      ↓
Run Data Quality Tests
      ↓
Enrich Reviews with AI
      ↓
Build AI Analytics Mart
```

Airflow runs inside Docker containers, making the orchestration environment reproducible.

## 7. AI Review Enrichment

Customer reviews are processed using an LLM to convert unstructured review text into structured information.

For example:

```text
Customer Review
       ↓
OpenAI LLM
       ↓
Sentiment + Topic
```

The resulting structured fields can be stored in Snowflake and analyzed alongside traditional warehouse data.

Examples include:

```text
Sentiment: Positive
Topic: Delivery

Sentiment: Negative
Topic: Food Quality
```

## 8. RAG — Chat With Customer Reviews

The project also implements a Retrieval-Augmented Generation workflow.

Customer reviews are converted into embeddings.

When a user asks a question, the application retrieves relevant reviews and provides them as context to the LLM.

```text
User Question
      ↓
Embedding Search
      ↓
Relevant Reviews
      ↓
LLM
      ↓
Grounded Answer
```

This allows users to ask questions such as:

> What are customers complaining about most?

or

> What do customers say about delivery times?

## 9. Text-to-SQL

The project includes a natural-language interface for querying the Snowflake warehouse.

For example:

```text
User:
Which city generated the highest revenue?

        ↓

LLM generates SQL

        ↓

Snowflake executes query

        ↓

Results displayed to user
```

A validation layer restricts the generated SQL to safe read-only queries.

## 10. Streamlit Applications

Streamlit provides the front-end interface for the AI applications.

Users can interact with:

* Review analytics
* RAG-based review search
* Natural-language warehouse queries
* AI-generated insights

## Key Engineering Concepts Demonstrated

This project helped me gain hands-on experience with:

* End-to-end ETL/ELT pipelines
* Cloud data warehouses
* Data lakes
* Dimensional data modelling
* Incremental data processing
* Data quality testing
* Workflow orchestration
* Secure cloud integrations
* Dockerized data platforms
* Retrieval-Augmented Generation
* LLM-based data enrichment
* Text-to-SQL
* AI-powered analytics

## Repository Structure

```text
zomato-ai-data-engineering-pipeline/

├── ai/
│   ├── enrich_reviews.py
│   ├── rag_chat.py
│   └── text_to_sql.py
│
├── airflow/
│   ├── dags/
│   ├── Dockerfile
│   └── docker-compose.yaml
│
├── aws/
│   └── iam/
│
├── snowflake/
│   ├── 01_setup.sql
│   ├── 02_storage_integration.sql
│   ├── 03_stage_and_formats.sql
│   ├── 04_raw_tables.sql
│   └── 05_copy_into.sql
│
├── zomato/
│   ├── models/
│   │   ├── staging/
│   │   └── marts/
│   └── macros/
│
└── docs/
    └── architecture.png
```

## Skills Demonstrated

**Data Engineering:** ETL/ELT, batch pipelines, data modelling, dimensional modelling, incremental processing

**Cloud:** AWS S3, IAM, Snowflake

**Analytics Engineering:** dbt, SQL, data marts, data testing

**Programming:** Python, Pandas

**Orchestration:** Apache Airflow

**DevOps:** Docker, Git, GitHub

**Generative AI:** OpenAI API, RAG, embeddings, text-to-SQL

## What I Learned

Through this project, I gained practical experience designing an end-to-end data platform that combines traditional data engineering with Generative AI.

The project helped me understand how data moves from raw source files through cloud storage, data warehousing, transformation, testing, orchestration, and finally into analytics and AI applications.

It also gave me hands-on exposure to designing scalable transformations for large datasets and integrating LLM capabilities with structured enterprise data.


