<div align="center">

# 🚕 NYC Taxi End-to-End Data Engineering Pipeline

**Real-Time Streaming, Medallion Lakehouse Processing, Dimensional Modeling & Interactive Analytics**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-Structured%20Streaming-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![dbt](https://img.shields.io/badge/dbt-Dimensional%20Modeling-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-Orchestration-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://airflow.apache.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data%20Warehouse-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

*An end-to-end modern data stack ingesting streaming NYC Yellow/Green Taxi trip events, transforming them through Bronze/Silver layers in PySpark, modeling a Star Schema in dbt, orchestrating workflows via Airflow, and visualizing KPIs in a live dashboard.*

[Architecture](#-system-architecture) • [Tech Stack](#-tech-stack) • [Project Structure](#-project-structure) • [Quick Start](#-quick-start) • [Data Warehouse Schema](#-data-warehouse-schema) • [Testing & CI](#-testing--ci)

</div>

---

## 📖 Overview

The **NYC Taxi Pipeline** demonstrates a production-grade data engineering workflow built on **Medallion Architecture** and **Dimensional Modeling** principles. It simulates real-time taxi trip telemetry, processes raw streams into cleansed analytical datasets, enforces automated data quality checks, builds a Kimball-style Star Schema in PostgreSQL using `dbt`, and serves live operational metrics through a Python dashboard.

---

## 🏗️ System Architecture

```text
┌───────────────────┐     ┌──────────────────────────┐     ┌──────────────────────────┐
│  Trip Producer    │────▶│  Spark Bronze Stream     │────▶│  Spark Silver & Window   │
│  (producer.py)    │     │  (bronze_stream.py)      │     │  (silver_job.py / agg)   │
└───────────────────┘     └──────────────────────────┘     └────────────┬─────────────┘
                                                                        │
                                                                        ▼
┌───────────────────┐     ┌──────────────────────────┐     ┌──────────────────────────┐
│  Live Dashboard   │◀────│  dbt Star Schema Marts   │◀────│  PostgreSQL Warehouse    │
│  (dashboard/app)  │     │  (fact_trips & dims)     │     │  (load_silver + quality) │
└───────────────────┘     └──────────────────────────┘     └──────────────────────────┘
                                       ▲
                                       │ Orchestrated by
                          ┌──────────────────────────┐
                          │  Apache Airflow DAG      │
                          │  (taxi_pipeline.py)      │
                          └──────────────────────────┘
