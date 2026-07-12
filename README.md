![Power BI](https://img.shields.io/badge/Power%20BI-Microsoft-F2C811)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-blue)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-green)

# 📊 Academic Performance Dashboard

![Dashboard](screenshots/Academic%20Performance%20Overview.png)

An interactive **Microsoft Power BI** dashboard developed to analyze academic performance using a relational dataset.

The project demonstrates the complete analytical workflow, including data modeling, DAX calculations, calendar table creation, interactive reporting, drill-through analysis, and forecasting.

---

## 📌 Business Problem

Educational institutions need an effective way to monitor student performance, compare academic results across classes and subjects, and identify trends over time.

The dashboard provides insights into academic performance while enabling users to explore data interactively through filters and drill-through functionality.

---

## 📊 Dashboard Overview

The report combines multiple related tables into a single analytical model, allowing users to monitor academic performance from different perspectives.

The dashboard enables analysis of:

- Student performance
- Class performance
- Subject performance
- Grade trends over time
- Distribution of grades
- Performance by assessment type

---

## 🛠 Tech Stack

- Microsoft Power BI
- DAX
- Data Modeling
- CSV
- Data Visualization

---

## 🗄 Dataset

The project uses a relational academic dataset consisting of:

- Students
- Teachers
- Subjects
- Classes
- Grades
- Periods

The dataset is available in the **data/** folder.

---

## 📐 Data Model

The report is built using a relational star-like data model with relationships between academic entities.

The model includes:

- Calendar table created using DAX
- One-to-many relationships
- Hierarchies
- Date table
- Time Intelligence support

---

## 📊 DAX Measures

Custom DAX measures were created for business analysis, including:

- Average Grade
- Exam Average Grade
- Negative Grades Count
- Time-based calculations
- Filter context manipulation
- Interactive KPI calculations

All DAX measures are available in:

```text
dax/Measures.txt
```

---

## 📈 Dashboard Features

The dashboard includes:

- Interactive slicers
- Drill-through pages
- Hierarchical navigation
- Forecasting (95% confidence interval)
- Time Intelligence
- KPI cards
- Matrix reports
- Line charts
- Column charts
- Dynamic filtering

---

## 📷 Dashboard Pages

- **Academic Performance Overview**
- **Analytics & Time Intelligence**
- **Class Performance**

Screenshots are available in the **screenshots/** folder.

---

## 📁 Repository Structure

```text
powerbi-academic-performance-dashboard/
│
├── dashboard/
│   └── Academic Performance Dashboard.pbix
│   
│
├── dax/
│   └── Measures.txt
│
├── data/
│   ├── classes.csv
│   ├── grades.csv
│   ├── periods.csv
│   ├── students.csv
│   ├── subjects.csv
│   └── teachers.csv
│
├── screenshots/
│   ├── Academic Performance Overview.png
│   ├── Analytics & Time Intelligence.png
│   └── Class Performance.png
│
└── README.md
```

---

## 📈 Skills Demonstrated

- Data Modeling
- DAX Development
- Time Intelligence
- Calendar Table Design
- Forecasting
- Drill-through Reports
- KPI Development
- Interactive Dashboards
- Business Intelligence
- Data Visualization

---

This project was developed as part of the GoIT Data Analytics course and demonstrates practical experience in data modeling, DAX development, and interactive dashboard creation using Microsoft Power BI.
