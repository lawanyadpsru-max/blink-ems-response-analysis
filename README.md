# blink-ems-response-analysis
A data-driven healthcare operations case study evaluating urban emergency response times, fleet positioning, and Basic Life Support (BLS) readiness.

## 📌 Project Overview
Urban emergency medical services (EMS) often face severe delays due to traffic congestion, poor fleet distribution, and fragmented dispatch systems. This project evaluates the operational feasibility, response-time dynamics, and healthcare delivery impact of a **10-minute rapid ambulance dispatch model**—inspired by quick-commerce micro-station logistics.

## 🎯 Key Objectives
- **Response Time Benchmarking:** Compare traditional urban ambulance turnaround times against the 10-minute rapid dispatch target across different city zones and peak traffic hours.
- **Fleet & Micro-Station Positioning:** Analyze optimal ambulance placement (hub-and-spoke / dark-store inspired micro-stations) to maximize population coverage within a 3–5 km radius.
- **Clinical & Operational Readiness:** Evaluate Basic Life Support (BLS) equipment standardization, paramedic staffing, and hospital handover workflows.
- **Unit Economics & Scalability:** Identify key cost drivers, utilization rates, and operational bottlenecks in sustaining low-cost emergency transport.

## 📊 Key Metrics & KPIs Tracked
| Metric | Description | Target / Benchmark |
| :--- | :--- | :--- |
| **Dispatch-to-Arrival Time** | Total time from emergency call/app request to ambulance arrival at patient location | ≤ 10 Minutes |
| **Golden Hour Handover** | Total time from pickup to hospital emergency department admission | ≤ 30–45 Minutes |
| **Fleet Utilization Rate** | Percentage of active shift hours spent responding to calls vs. idle standby | 45% – 65% |
| **First-Attempt Acceptance** | Percentage of emergency requests accepted without rerouting or cancellation | ≥ 95% |
| **BLS Compliance Score** | Audit score of essential life-saving equipment (oxygen, AED, trauma kit) readiness | 100% |

## 🗂️ Repository Structure
```text
├── data/               # Primary survey data, simulated dispatch logs, and zone metrics
├── scripts/            # Python & SQL scripts for data cleaning and turnaround analysis
├── dashboards/         # Power BI / Excel visual dashboards and summary charts
├── reports/            # Final healthcare operations case study report & presentation
└── README.md           # Project documentation and key findings
