# 🏥 Hospital Patient Experience & Operations Analytics Dashboard

**A Healthcare Data Analytics Project | MBA Healthcare Management**

---

## 📌 About the Project

This project focuses on analyzing hospital patient interactions and operational performance using a synthetic dataset of 100 patient records.

The main objective is to develop an Excel-based analytics dashboard that helps understand patient experience, identify departmental issues, monitor operational priorities, and evaluate hospital service-level targets.

The project demonstrates how healthcare data can be transformed into meaningful insights to support better hospital management and data-driven decision-making.

## 🎯 Project Objectives

- 📊 Analyze hospital patient interaction data.
- 🏥 Evaluate patient experience signals.
- 🔍 Identify departments with higher negative patient experience cases.
- 🚨 Analyze high and medium priority interactions.
- ⏱️ Monitor target Service Level Agreement (SLA) timelines.
- 👩‍⚕️ Examine shift-wise patient interaction patterns.
- 📋 Evaluate patient communication and structured handover.
- 💡 Generate insights for hospital operational improvement.

## 📂 Dataset Overview

The project uses a synthetic hospital patient-interaction dataset.

| Attribute | Description |
|---|---|
| Total Records | 100 |
| Total Columns | 29 |
| Patient IDs | PAT-001 to PAT-100 |
| Data Period | January–December 2026 |
| Main Domains | 20 |
| Departments | 9 |
| Priority Levels | High and Medium |
| Experience Signals | Negative and Neutral / operational |

### 📑 Key Dataset Variables

| Category | Variables |
|---|---|
| Patient Identification | Patient_ID, Record_ID, Record_Origin |
| Date & Time | Interaction_Date, Month_Num, Quarter, Day_of_Week, Is_Weekend, Interaction_Hour |
| Operational Details | Shift, Scenario, Variant |
| Healthcare Domains | Main_Domain, Sub_Category_1, Sub_Category_2 |
| Department | Responsible_Department |
| Priority | Priority_Level, Priority_Score |
| Service Level | Target_SLA_Minutes |
| Communication | Patient_Informed_Flag |
| Handover | Structured_Handover_Flag |
| Text Analysis | Issue_Summary_Text, Suggested_Follow_Up_Text |
| Patient Experience | Patient_Experience_Signal, Target_Is_Negative |

## 📈 Excel Dashboard Features

### 1. 📌 Key Performance Indicators

- Total Patient Records
- Negative Experience Cases
- Negative Experience Rate
- High Priority Cases
- Patient Informed Rate
- Structured Handover Rate
- Average Target SLA

### 2. 📊 Data Visualizations

- Patient Experience Distribution
- Priority Level Distribution
- Department-wise Negative Experience Analysis
- Shift-wise Patient Interaction Analysis

### 3. 🏥 Department Performance Analysis

Analyze department-level operational performance through:

- Total patient interaction records
- Negative experience cases
- Negative experience rate
- High priority cases
- Average target SLA

### 4. 🔎 Data Analysis

- Patient experience monitoring
- Department-wise performance comparison
- Priority-level analysis
- Shift-wise operational patterns
- Patient communication and handover indicators

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dashboard development and analysis |
| CSV | Dataset storage |
| AI Prompt Engineering | Synthetic dataset generation |
| GitHub | Project documentation and version control |

## 🔬 Project Methodology

The project follows these steps:

1. **Prompt Development:** Designed instructions for generating a synthetic hospital patient-interaction dataset.
2. **Dataset Generation:** Generated 100 patient interaction records across hospital operational domains.
3. **Data Understanding:** Examined dataset structure, variables, and categories.
4. **Data Organization:** Organized patient records into a structured CSV format.
5. **Dashboard Development:** Created KPI cards, summary tables, and charts using Microsoft Excel.
6. **Data Analysis:** Analyzed patient experience, departmental performance, and operational priorities.
7. **Insight Generation:** Identified potential areas for hospital service improvement.

## 📁 Repository Structure

```text
hospital-patient-analytics-dashboard/
│
├── README.md
│
├── dataset/
│   └── Hospital_100_Patients_ML_Dataset.csv
│
├── excel-dashboard/
│   └── Hospital_Patient_Analytics_Dashboard.xlsx
│
├── documentation/
│   └── PROMPT FOR DATABASE AND DATASET.docx
│
└── screenshots/
    └── dashboard-preview.png
```

## 💡 Key Learning Outcomes

Through this project, I explored:

- Healthcare Data Analytics
- Hospital Operations Management
- Patient Experience Analysis
- AI-assisted Dataset Generation
- Prompt Engineering
- KPI Development
- Excel Dashboard Development
- Data Visualization
- Business Intelligence Concepts

## 🏥 Healthcare Industry Relevance

Healthcare organizations generate large volumes of operational and patient-interaction data.

Analyzing this information can help hospital managers understand operational challenges, monitor departmental performance, identify recurring patient issues, and support continuous quality improvement.

This project demonstrates the application of data analytics in healthcare management.

## ⚠️ Disclaimer

- The dataset contains synthetic data created for educational purposes.
- No real patient information or identities are included.
- The analysis is intended for academic learning and demonstration.
- Target SLA represents a target timeline, not actual measured waiting time.
- Findings should not be interpreted as clinical outcomes or causal relationships.

## 👨‍💻 Author

**Athrv Arora**

MBA – Healthcare Management  
Chitkara Business School

**Areas of Interest:**

Healthcare Analytics | Data Analytics | AI in Healthcare | Hospital Operations Management

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

**Tags:** Healthcare Analytics · Hospital Management · Excel Dashboard · Patient Experience · Data Analytics · Prompt Engineering
