# 📞 Salla Call Center Performance Dashboard

An interactive Power BI dashboard designed to monitor, track, and analyze key performance metrics for Salla's call center operations across various projects and months.
![salla-call-center-data-analysis](sallah2.png)

## 📌 Project Overview
This project focuses on evaluating call center efficiency, agent performance, and service speed. By transforming raw operational data into actionable visual insights, management can easily identify bottlenecks and track operational excellence.

## 📊 Key Metrics Analyzed
- **Handling Ratio (98.7%):** Percentage of handled calls vs. incoming volume.
- **Service Level (91.1%):** Percentage of calls answered within SLA time targets.
- **Abandonment Rate (1.3%):** Ratio of disconnected calls prior to agent pickup.
- **ASA - Average Speed of Answer (9.22s):** Average waiting time before call setup.

- ## 📊 Dashboard Preview
1
![salla-call-center-data-analysis](sallah1.png)

2
![salla-call-center-data-analysis](sallah2.png)

3
![salla-call-center-data-analysis](sallah3.png)


## 📐 Main DAX Formulas Applied
```dax
// Handling Ratio
Handling Ratio = DIVIDE([Total Calls Handled], [Total Calls Offered], 0)

// Service Level
Service Level = DIVIDE([Calls Answered Within SLA], [Total Answered Calls], 0)

// Abandonment Rate
Abandonment Rate = DIVIDE([Abandoned Calls], [Total Calls Offered], 0)

// Average Speed of Answer (ASA)
ASA = DIVIDE([Total Waiting Time], [Total Answered Calls], 0)

## 📊 Dashboard Preview
1
![salla-call-center-data-analysis](sallah1.png)

2
![salla-call-center-data-analysis](sallah2.png)

3
![salla-call-center-data-analysis](sallah3.png)

👤 Author​Abdallah Abdelaziz Data Analyst www.linkedin.com/in/abdallah-abdelaziz-5b3b3b240
