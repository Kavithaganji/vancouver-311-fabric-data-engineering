# Vancouver 311 Service Request Analytics

## Project Overview

This project aims to build an end-to-end data engineering
solution using Microsoft Fabric to analyze service requests
received by the City of Vancouver.

The solution will ingest data from a public REST API,
implement Medallion Architecture, automate data processing
and deliver business insights through Power BI.

## Business Objectives

- Identify the most common service requests.
- Analyze service request trends across neighbourhoods.
- Evaluate department performance.
- Monitor pending and closed service requests.
- Analyze service request closure times.

## Data Source

City of Vancouver Open Data Portal

[311 Service Requests Dataset](https://opendata.vancouver.ca/explore/dataset/3-1-1-service-requests/information/)

## Technology Stack

- Microsoft Fabric
- Python
- PySpark
- Spark SQL
- OneLake
- Delta Lake
- Fabric Data Factory
- Power BI
- GitHub

## Medallion Architecture

| Layer | Purpose | Format |
|-------|---------|--------|
| Bronze | Raw API responses | JSON |
| Silver | Cleaned and transformed data | Delta |
| Gold | Business-ready fact and dimension tables | Delta |
| Control | Watermarks and audit logs | Delta |

## Project Progress

- [x] Fabric workspace creation
- [x] Lakehouse creation
- [x] GitHub repository setup
- [ ] API ingestion
- [ ] Pagination and rate limiting
- [ ] Incremental loading
- [ ] Bronze layer implementation
- [ ] Silver layer implementation
- [ ] Gold layer implementation
- [ ] Semantic model
- [ ] Power BI dashboard
- [ ] Pipeline orchestration
- [ ] Monitoring and error handling

## Data Attribution

Data provided by the City of Vancouver under the
Open Government Licence – Vancouver.
