# Network Operations Performance Dashboard

## Project Overview

This project analyses a fictional network operations dataset to evaluate service ticket performance, engineer workload, ticket resolution, and Service Level Agreement (SLA) compliance.

The project simulates a real-world Network Operations Centre (NOC) environment, where operational data can be used to monitor service performance, identify workload patterns, and support data-driven decision-making.

## Objectives

- Monitor total service tickets and ticket closure rates.
- Analyse ticket distribution across network engineers.
- Evaluate engineer ticket-handling performance.
- Measure SLA compliance and identify breached tickets.
- Explore operational trends and potential areas for improvement.

## Tools and Technologies

- **Microsoft Power BI** – Data modelling, DAX calculations, and dashboard development.
- **Microsoft Excel** – Dataset storage and initial data preparation.
- **DAX** – Measures and performance calculations.
- **GitHub** – Project documentation and version control.

## Dataset

The project uses a synthetic dataset containing 300 fictional network support tickets and a separate engineer reference table.

The dataset includes:
- Ticket IDs and timestamps
- Assigned network engineers
- Network types and fault categories
- Ticket priorities and statuses
- Resolution times and SLA targets
- SLA outcomes
- Customer segments and regions

*Note: All data is fictional and created for learning and portfolio demonstration purposes. No confidential employer or customer information is included.*

## Key Performance Indicators

The dashboard currently includes the following measures:

| KPI | Description |
|---|---|
| Total Tickets | Total number of recorded tickets |
| Closed Tickets | Tickets successfully closed |
| Closure Rate | Percentage of tickets closed |
| Open Tickets | Tickets currently marked open |
| In Progress Tickets | Tickets currently being worked on |
| SLA Met Tickets | Tickets recorded as meeting SLA |
| SLA Breached Tickets | Tickets recorded as breaching SLA |
| SLA Compliance Rate | Proportion of tickets meeting SLA |

## Current Progress

- [x] Dataset imported into Power BI
- [x] Data model relationship established
- [x] Core ticket performance measures created
- [x] Engineer ticket performance analysis started
- [x] SLA performance measures created
- [ ] Complete dashboard visualisation
- [ ] Validate and investigate missing SLA outcomes
- [ ] Document final insights and recommendations

## Project Structure

```text
network-operations-performance/
│
├── README.md
├── Network_Operations_Practice_Dataset.xlsx
└── Network_Operations_Performance.pbix
```

## Learning Outcomes

This project demonstrates practical application of data analytics concepts, including:

- Data modelling and relationships
- DAX measures and calculations
- KPI development
- Operational performance analysis
- Data quality investigation
- Dashboard development and reporting

## Author
Ejang Devine Gift
Aspiring Data Analyst with a bachelor in Software Engineering and practical experience in Network Operations and service performance reporting.

