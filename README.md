# vendor-performance-analysis

This project focuses on evaluating vendor performance through data-driven insights. It involves cleaning, analyzing, and transforming procurement, sales, and inventory data to identify top-performing vendors and uncover key business insights related to purchase contribution, order frequency, cost efficiency, and inventory trends.

The insights generated support strategic procurement decisions, vendor evaluation, cost optimization, and business intelligence initiatives.

---

## 📊 Dashboard Preview

### Executive Summary

<img width="1152" height="750" alt="Screenshot 2026-08-18 212445" src="https://github.com/user-attachments/assets/a2d90973-7f46-4a46-a329-9451f74ae85d" />


### Vendor Performance

<img width="1157" height="743" alt="Screenshot 2026-08-18 212507" src="https://github.com/user-attachments/assets/4dd2e1d3-9d0f-45f6-8334-3b74262d0e51" />


### Insights & Recommendations

<img width="1154" height="749" alt="Screenshot 2026-08-18 212716" src="https://github.com/user-attachments/assets/c70dd10a-b867-49ba-9323-db81a3ad948a" />


## 🛠️ Technologies Used

* **Python:** Data cleaning, exploratory data analysis (EDA), and data analysis
* **SQLite:** Database management and SQL-based analysis
* **Power BI:** Interactive dashboards and business visualizations
* **Excel:** Data preprocessing, analysis, and supporting calculations
* **Figma:** Dashboard prototyping and visualization planning
* **Git/GitHub:** Version control and project management

---

## 📊 Features

* Conduct **Exploratory Data Analysis (EDA)** on vendor, purchase, sales, and inventory datasets
* Analyze **vendor performance** and identify top-performing vendors
* Identify key procurement indicators such as **purchase contribution, order frequency, and cost efficiency**
* Analyze **inventory trends** and vendor-related performance metrics
* Develop an interactive **Power BI dashboard** for vendor performance analysis
* Generate actionable insights to support **procurement optimization and cost reduction**
* Present findings through a structured **final report**

---

## 📁 Dataset

The complete dataset is not included in this GitHub repository because of its large file size.

The project uses datasets related to:

* Purchases
* Sales
* Beginning Inventory
* Ending Inventory
* Purchase Prices
* Vendor Invoices
* Vendor Sales Summary

The notebooks and analysis files contain the workflow used to process and analyze the data.

> **Note:** To reproduce the complete analysis, the required dataset should be placed in the appropriate `Data` folder.

---

## 📂 Project Structure

```text
Vendor_Performance_Analytics/
│
├── Data/
│   └── Vendor_Performance_Final.xlsx
│
├── Notebook/
│   ├── Data_Ingestion.ipynb
│   ├── SQL_Analysis.ipynb
│   ├── Vendor_Performance_Analysis.ipynb
│   └── Vendor_Performance_Final.xlsx
│
├── PowerBI/
│   ├── Vendor_Performance.pbix
│   └── Vendor_Performance.pdf
│
├── Reports/
│   └── Vendor_Performance_Report.pdf
│
├── README.md
└── .gitignore
```

### Folder Description

| Folder/File  | Description                          |
| ------------ | ------------------------------------ |
| `Data/`      | Supporting data used for the project |
| `Notebook/`  | Python and SQL analysis notebooks    |
| `PowerBI/`   | Power BI dashboard and exported PDF  |
| `Reports/`   | Final project report                 |
| `README.md`  | Project documentation                |
| `.gitignore` | Files excluded from GitHub           |

---

## ⚙️ Project Workflow

### 1. Data Ingestion

The raw procurement, sales, inventory, and vendor datasets are loaded and prepared for analysis.

### 2. Data Cleaning & Preparation

Data is cleaned and transformed to handle missing values, duplicates, inconsistent formats, and other data quality issues.

### 3. SQL Analysis

SQLite is used to organize the data and perform analytical queries to extract important vendor and procurement insights.

### 4. Exploratory Data Analysis

Python is used to explore vendor performance, purchasing behavior, sales trends, inventory levels, and cost-related metrics.

### 5. Power BI Dashboard

The processed data is used to create an interactive Power BI dashboard that provides a visual overview of vendor performance and key business metrics.

### 6. Business Insights

The analysis identifies patterns and trends that can support better vendor selection, procurement planning, inventory management, and cost optimization.

---

## 📈 Dashboard

The Power BI dashboard provides insights into:

* Vendor performance
* Purchase contribution
* Sales performance
* Order frequency
* Freight and procurement costs
* Inventory trends
* Vendor-related KPIs

The Power BI file is available in the `PowerBI/` folder.

---

## 📑 Project Report

A detailed project report containing the analysis, findings, and business recommendations is available in:

```text
Reports/Vendor_Performance_Report.pdf
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open the notebooks inside the `Notebook/` folder.
3. Place the required datasets in the `Data/` folder.
4. Run the data ingestion and analysis notebooks.
5. Open `PowerBI/Vendor_Performance.pbix` using Power BI Desktop.
6. Explore the dashboard and review the final report.

---

## 💡 Key Business Outcomes

The project helps organizations:

* Evaluate vendor performance using data-driven metrics
* Identify high-performing and underperforming vendors
* Improve procurement decision-making
* Monitor inventory and purchasing trends
* Identify opportunities for cost reduction
* Improve vendor management and strategic sourcing

---

## 👨‍💻 Project

**Vendor Performance Analysis**

Built using **Python, SQL, Excel, Power BI, and Git/GitHub**.
