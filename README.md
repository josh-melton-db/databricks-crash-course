# Databricks Comprehensive Training - 3 Days

## Overview

A hands-on, three-day training program covering the full Databricks Data Intelligence Platform. Using a realistic IoT manufacturing dataset, participants will learn data engineering, analytics, AI/BI, GenAI, and platform operations.

**Dataset:** IoT sensor data from manufacturing equipment with dimensional models for factories, devices, and inspection records.

## Getting Started

1. **Run Setup First**: Import and run [setup/setup_and_run.py](setup/) to create your training environment
2. **Follow Day by Day**: Each session builds on previous ones
3. **Hands-On Learning**: Every session includes a notebook with exercises

## Training Schedule

### Day 1: Data Analytics & Exploration

| Time  | Session | Description | Notebook |
|-------|---------|-------------|----------|
| 8:30  | **Databricks Overview** | Platform navigation, Catalog Explorer, data discovery | 1 Databricks Overview |
| 9:30  | **Lakeflow Designer** | Visual data prep flows backed by `*.designer.ipynb` notebooks | 2 Lakeflow Designer |
| 10:30  | **Dashboards & Genie Overview** | AI/BI dashboards and Genie Agents / Genie One | 3 Dashboards and Genie Overview |
| 12:00 | *Lunch* | | |
| 1:00  | **Notebooks & Data Processing** | Python, PySpark, and Genie Code in notebooks | 4 Notebooks |
| 2:00  | **Data Transformation** | Lakeflow Spark Declarative Pipelines (medallion) | 5 Data Transformation |
| 3:00  | **Orchestration** | Lakeflow Jobs — schedule and automate workflows | 6 Orchestration |

### Day 2: Advanced Analytics & Machine Learning

| Time  | Session | Description | Notebook |
|-------|---------|-------------|----------|
| 8:30  | **Semantic Modeling** | Unity Catalog metric views with agent metadata | 1 Semantic Modeling |
| 10:00 | **Dashboards Deep Dive** | AI/BI parameters, filters, and publishing | 2 Dashboards Deep Dive |
| 11:00 | **Genie Deep Dive** | Configure Genie Agents with instructions and benchmarks | 3 Genie Deep Dive |
| 12:00 | *Lunch* | | |
| 1:00  | **Agent Bricks** | Knowledge Assistants and AI Functions | 4 Agent Bricks |
| 2:00  | **MLflow and MLOps** | MLflow 3, UC Model Registry, and aliases | 5 MLflow and MLops |
| 3:00  | **ML and AI Inference** | Batch, streaming, and serverless Model Serving | 6 ML and AI Inference |

### Day 3: Production & Operations

| Time  | Session | Description | Notebook |
|-------|---------|-------------|----------|
| 8:30  | **Apps** | Build and deploy Databricks Apps | 1 Apps |
| 9:30  | **Performance Tuning** | SQL optimization, liquid clustering, predictive optimization | 2 Performance Tuning |
| 10:30 | **CI/CD and DevOps** | Git folders and Declarative Automation Bundles | 3 CI_CD and DevOps |
| 11:30 | **Monitor and Govern** | System tables, costs, and Unity Catalog governance | 4 Monitor and Govern |
| 12:00 | *Lunch* | | |
| 1:00  | **Lab / Capstone** | Apply Day 1–3 skills to an end-to-end scenario | (open lab) |

## Project Structure

```
databricks-crash-course/
├── README.md                          # This file
├── QUICKSTART.md                      # 5-minute setup guide
├── setup/                             # Run this first!
│   ├── setup_and_run.py               # Creates all training resources
│   ├── util/
│   │   ├── data_generator.py          # IoT data generation
│   │   ├── onboarding_setup.py        # Setup helpers
│   │   └── resource_creation.py       # Resource creation utilities
│   └── scripts/
│       └── test.py                    # Validation scripts
├── Day 1/                             # Data Analytics & Exploration
│   ├── 1 Databricks Overview.ipynb
│   ├── 2 Lakeflow Designer.ipynb
│   ├── 3 Dashboards and Genie Overview.ipynb
│   ├── 4 Notebooks.ipynb
│   ├── 5 Data Transformation.ipynb
│   └── 6 Orchestration.ipynb
├── Day 2/                             # Advanced Analytics & Machine Learning
│   ├── 1 Semantic Modeling.ipynb
│   ├── 2 Dashboards Deep Dive.ipynb
│   ├── 3 Genie Deep Dive.ipynb
│   ├── 4 Agent Bricks.ipynb
│   ├── 5 MLflow and MLops.ipynb
│   └── 6 ML and AI Inference.ipynb
├── Day 3/                             # Production & Operations
│   ├── 1 Apps.ipynb
│   ├── 2 Performance Tuning.ipynb
│   ├── 3 CI_CD and DevOps.ipynb
│   ├── 4 Monitor and Govern.ipynb
│   └── App/                           # Sample Databricks App
├── DATA_MODEL.md                      # Schema documentation
└── requirements.txt
```

## Setup - Run This First!

Before starting the training, run the setup to create your environment:

1. Import `setup/setup_and_run.py` into Databricks workspace
2. Attach to **serverless** compute (or ML Runtime 14.3+ with Unity Catalog if serverless is unavailable)
3. Configure catalog/schema names (or use defaults)
4. Click "Run All" (takes 3–5 minutes)

### Resources Created

**Dimension Tables (Star Schema)**
- `dim_factories` - 5 manufacturing facilities
- `dim_models` - 14 IoT device models
- `dim_devices` - Device master data with relationships

**Fact Tables**
- `sensor_bronze` - ~400K IoT sensor readings
- `inspection_bronze` - ~1.6K inspection records

**Processed Tables**
- `anomaly_detected` - Detected anomalies (Silver)
- `inspection_silver` - Enriched with time series features (Silver)
- `inspection_gold` - Business aggregations (Gold)

**Unity Catalog Volumes**
- `sensor_data` - Raw sensor CSV files
- `inspection_data` - Raw inspection CSV files
- `checkpoints` - Pipeline checkpoints

## Dataset: IoT Manufacturing

The training uses realistic IoT sensor data from manufacturing equipment (jet engine turbines):

**Sensors Measure:**
- Temperature & Air Pressure
- Rotation Speed & Airflow Rate
- Density & Delay metrics

**Dimensions:**
- 5 Factories across different regions
- 14 Device models across product families
- 60 Active devices

**Use Cases:**
- Defect prediction and anomaly detection
- Factory performance analysis
- Device health monitoring
- Predictive maintenance

## Learning Path

### Progressive Skill Building

**Day 1** focuses on core analytics and data engineering:
- Discover data with Catalog Explorer and Genie Code
- Build **visual data prep** flows in Lakeflow Designer (`*.designer.ipynb`)
- Create AI/BI dashboards and chat with Genie One / Genie Agents
- Process data with notebooks and Genie Code
- Build Lakeflow Spark Declarative Pipelines
- Orchestrate with Lakeflow Jobs (including Visual data prep tasks)

**Day 2** advances to the semantic layer, GenAI, and ML:
- Unity Catalog semantics — metric views with agent metadata
- Advanced AI/BI dashboard features
- Configure Genie Agents with instructions, SQL examples, and benchmarks
- Build GenAI apps with Agent Bricks and AI Functions
- Full ML lifecycle with MLflow 3 and inference

**Day 3** covers production operations:
- Build and deploy Databricks Apps
- Performance optimization (liquid clustering, predictive optimization)
- Version control and Declarative Automation Bundles (DABs)
- System monitoring, cost analysis, and Unity Catalog governance

## Prerequisites

- Databricks workspace with Unity Catalog enabled
- Permissions to create catalogs, schemas, tables, and volumes
- Basic SQL and Python knowledge (helpful but not required)
- No prior Databricks experience needed!

## Sample Queries

After setup completes, try these queries:

```sql
-- View manufacturing facilities
SELECT * FROM <catalog>.<schema>.dim_factories;

-- Sensor readings with device details
SELECT 
  s.device_id,
  m.model_name,
  f.factory_name,
  s.timestamp,
  s.temperature,
  s.rotation_speed
FROM <catalog>.<schema>.sensor_bronze s
JOIN <catalog>.<schema>.dim_devices d ON s.device_id = d.device_id
JOIN <catalog>.<schema>.dim_models m ON d.model_id = m.model_id
JOIN <catalog>.<schema>.dim_factories f ON d.factory_id = f.factory_id
ORDER BY s.timestamp DESC
LIMIT 100;

-- Defect rate by factory
SELECT 
  f.factory_name,
  f.region,
  SUM(CASE WHEN ig.defect = 1 THEN ig.count ELSE 0 END) as defects,
  SUM(ig.count) as total_inspections,
  ROUND(100.0 * SUM(CASE WHEN ig.defect = 1 THEN ig.count ELSE 0 END) / SUM(ig.count), 2) as defect_rate_pct
FROM <catalog>.<schema>.inspection_gold ig
JOIN <catalog>.<schema>.dim_factories f ON ig.factory_id = f.factory_id
GROUP BY f.factory_name, f.region
ORDER BY defect_rate_pct DESC;
```

## Key Technologies Covered

- **Unity Catalog**: Governance, access control, and semantics (metric views)
- **Delta Lake**: ACID transactions, time travel, liquid clustering
- **Lakeflow Designer**: Visual data prep flows backed by `*.designer.ipynb` notebooks
- **Lakeflow Spark Declarative Pipelines**: Streaming tables, materialized views, expectations
- **Lakeflow Jobs**: Multi-task orchestration (notebooks, pipelines, visual data prep)
- **Declarative Automation Bundles (DABs)**: Source-controlled deploy of jobs and assets
- **AI/BI Dashboards**: Interactive BI with parameters and filters
- **Genie**: Genie One (consumers), Genie Agents (curated chat), Genie Code (developers)
- **Agent Bricks**: Knowledge Assistants and related GenAI building blocks
- **MLflow 3**: Experiment tracking, UC Model Registry, Model Serving
- **Databricks Apps**: Deploy production web apps on the platform

## Daily Objectives

### Day 1 Objectives
- Navigate Databricks and discover data with Catalog Explorer and Genie Code
- Build visual data prep flows in Lakeflow Designer and understand `*.designer.ipynb`
- Create AI/BI dashboards and explore Genie Agents / Genie One
- Process data with notebooks (Python / PySpark)
- Build ETL with Lakeflow Spark Declarative Pipelines
- Orchestrate with Lakeflow Jobs (including Visual data prep tasks)

### Day 2 Objectives
- Design Unity Catalog metric views with agent metadata (synonyms, formats, comments)
- Build advanced AI/BI dashboards with parameters and filters
- Configure Genie Agents with instructions, examples, and benchmarks
- Build GenAI applications with Agent Bricks and AI Functions
- Track experiments and manage models with MLflow 3
- Deploy models for batch, streaming, and serverless real-time inference

### Day 3 Objectives
- Build and deploy Databricks Apps
- Optimize queries with liquid clustering and predictive optimization
- Implement Git folders and Declarative Automation Bundles
- Monitor system health and costs with system tables
- Implement governance policies with Unity Catalog

## Support & Resources

- **Instructor Support**: Available during sessions
- **Documentation**: [docs.databricks.com](https://docs.databricks.com)
- **Community**: [community.databricks.com](https://community.databricks.com)
- **Academy**: [academy.databricks.com](https://academy.databricks.com)

## Troubleshooting

**Issue: "Catalog not found"**
- Verify Unity Catalog is enabled
- Check catalog permissions
- Try using `CATALOG = 'main'`

**Issue: "Tempo import errors"**
- Prefer serverless; otherwise use ML Runtime 14.3+
- Verify dbl-tempo is installed

**Issue: "Setup takes too long"**
- Reduce NUM_ROWS and NUM_DEVICES
- Use larger compute if needed

---

**Ready to begin?** Start with [setup/setup_and_run.py](setup/) to create your training environment!
