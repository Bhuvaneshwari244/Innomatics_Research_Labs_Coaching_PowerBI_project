# 🏨 Hotel Reservation Analysis | Power BI Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Transformation-5B9A32" />
  <img src="https://img.shields.io/badge/DAX-Data%20Analysis-blue" />
  <img src="https://img.shields.io/badge/Business-Intelligence-purple" />
  <img src="https://img.shields.io/badge/Project-Data%20Analytics-orange" />
</p>

## 🟦 1. Project Overview

The **Hotel Reservation Analysis** project is a Business Intelligence and Data Analytics project developed using Microsoft Power BI.

The objective is to analyze hotel reservation data, understand booking patterns, evaluate cancellation behavior, explore customer preferences, and identify meaningful business insights.

Using Power Query, DAX calculations, data modeling, and interactive visualizations, the project transforms raw reservation data into an informative dashboard that supports data-driven decision-making.

This project was completed as part of the **Innomatics Research Labs – Power BI Coaching Program**.

## 🎯 2. Project Objectives

- Analyze hotel reservation and booking trends.
- Understand customer booking behavior.
- Evaluate hotel booking and cancellation patterns.
- Analyze customer demographics and preferences.
- Explore seasonal booking trends.
- Identify important business performance indicators.
- Develop an interactive Power BI dashboard.
- Generate meaningful insights for business decision-making.

## 🛠️ 3. Technologies & Tools Used

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| Data Modeling | Organizing data and relationships |
| Power BI Visualizations | Data presentation and analysis |

## 🧠 4. Techniques & Methods Used

### 🔹 4.1 Data Import Techniques

**Methods:**
- CSV / Excel Data Import
- Power BI Get Data
- Data Source Connection

**Purpose:** Import hotel reservation data into Power BI for further analysis.

### 🔹 4.2 Data Cleaning & Transformation

**Tool: Power Query Editor**

**Techniques:**

| Technique | Method |
|---|---|
| Remove Duplicates | Remove Rows → Remove Duplicates |
| Handle Missing Values | Replace Values / Remove Rows |
| Change Data Types | Data Type Transformation |
| Remove Unnecessary Columns | Choose / Remove Columns |
| Rename Columns | Rename |
| Create Calculated Columns | Custom Column |
| Data Formatting | Format and Replace Values |

**Purpose:** Prepare consistent and structured data for analysis.

### 🔹 4.3 Data Modeling

**Techniques:**
- Table Relationships
- Primary Key and Foreign Key concepts
- Relationship Cardinality
- Filter Direction
- Logical Data Organization

**Purpose:** Establish meaningful relationships between tables where required and support accurate reporting.

### 🔹 4.4 DAX (Data Analysis Expressions)

DAX is used to create calculated measures and columns for business analysis.

**Important DAX Functions:**

| Function | Purpose |
|---|---|
| `SUM()` | Calculate total values |
| `COUNT()` | Count numerical or date values |
| `COUNTA()` | Count non-empty values |
| `COUNTROWS()` | Count table rows |
| `AVERAGE()` | Calculate average |
| `CALCULATE()` | Evaluate expressions under modified filters |
| `FILTER()` | Apply filtering conditions |
| `DIVIDE()` | Perform safe division |
| `DISTINCTCOUNT()` | Count unique values |
| `IF()` | Apply conditional logic |
| `RELATED()` | Retrieve related table values |
| `SUMX()` | Perform row-wise calculations and sum results |

**Example DAX Syntax:**

Total Bookings:

```dax
Total Bookings =
COUNTROWS('Hotel')
```

Total Cancellations:

```dax
Total Cancellations =
CALCULATE(
    COUNTROWS('Hotel'),
    'Hotel'[is_canceled] = 1
)
```

Cancellation Rate:

```dax
Cancellation Rate =
DIVIDE(
    [Total Cancellations],
    [Total Bookings],
    0
) * 100
```

Average Daily Rate:

```dax
Average ADR =
AVERAGE('Hotel'[adr])
```

*Note: These are illustrative DAX examples. Adjust table and column names to match the actual dataset.*

### 🔹 4.5 Data Visualization Techniques

**Visuals Used / Relevant to the Analysis:**

| Visualization | Analytical Purpose |
|---|---|
| KPI Cards | Display important metrics |
| Bar Chart | Compare booking categories |
| Column Chart | Analyze category performance |
| Line Chart | Identify trends over time |
| Donut Chart | Show booking distribution |
| Pie Chart | Analyze proportions |
| Matrix | Compare multiple dimensions |
| Slicers | Interactive filtering |
| Table | Display detailed records |

### 🔹 4.6 Dashboard Interactivity

**Methods:**
- Slicers and Filters
- Cross-filtering
- Cross-highlighting
- Drill-down
- Tooltips
- Interactive Visual Exploration

**Purpose:** Allow users to explore reservation data dynamically.

## 🔄 5. Project Workflow

1. **Data Collection** – Understand the hotel reservation dataset.
2. **Data Import** – Import data into Power BI Desktop.
3. **Data Understanding** – Explore columns, data types, and attributes.
4. **Data Cleaning** – Handle missing values, duplicates, and inconsistencies.
5. **Data Transformation** – Prepare data using Power Query.
6. **Data Modeling** – Establish relationships where required.
7. **DAX Calculations** – Create calculated measures and KPIs.
8. **Data Visualization** – Select suitable charts and visuals.
9. **Dashboard Development** – Design an interactive dashboard.
10. **Business Analysis** – Interpret trends and generate insights.

## 📊 6. Dashboard Analysis

The dashboard focuses on the following analytical areas:

### 🔹 Booking Analysis
- Total reservations
- Booking distribution
- Reservation patterns
- Hotel-wise booking performance

### 🔹 Cancellation Analysis
- Total cancelled reservations
- Cancellation rate
- Booking status distribution
- Cancellation patterns

### 🔹 Customer Analysis
- Guest demographics
- Customer booking preferences
- Guest distribution
- Customer behavior patterns

### 🔹 Trend Analysis
- Monthly booking trends
- Year-wise reservation patterns
- Seasonal demand
- Changes in booking activity

## 🎨 7. Dashboard Design & Features

- Professional dashboard layout.
- Consistent color theme.
- KPI cards for key metrics.
- Interactive slicers and filters.
- Suitable chart selection.
- Clear labels and titles.
- Business-focused visual presentation.

## 📁 8. Repository Structure

```text
Innomatics_Research_Labs_Coaching_PowerBI_project/
│
├── Hotel Reservation Analysis/
│   ├── Power BI Dashboard (.pbix)
│   ├── Dataset
│   └── Supporting Project Files
│
└── README.md
```

## 🚀 9. How to Run the Project

1. Clone or download this repository.
2. Navigate to the `Hotel Reservation Analysis` folder.
3. Locate the Power BI `.pbix` file.
4. Open the file using Microsoft Power BI Desktop.
5. Refresh the data source if required.
6. Explore the dashboard using available filters and visualizations.

## 💡 10. Business Value

This project demonstrates how Business Intelligence can help hotel management:

- Understand reservation performance.
- Identify booking and cancellation patterns.
- Explore customer preferences.
- Analyze seasonal demand.
- Support better operational planning.
- Make informed, data-driven decisions.

## 🎓 11. Skills & Learning Outcomes

Through this project, I developed practical skills in:

- Microsoft Power BI
- Power Query Editor
- DAX Calculations
- Data Cleaning and Transformation
- Data Modeling
- KPI Development
- Data Visualization
- Interactive Dashboard Design
- Business Intelligence
- Analytical Thinking

## 👩‍💻 12. Author

**Bhuvaneshwari Rebba**

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learning

🔗 **GitHub:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

🎓 **Training:** Innomatics Research Labs

---

<p align="center">
  ⭐ If you find this project useful, feel free to explore the repository and give it a star!
</p>

<p align="center">
  <b>#PowerBI #DataAnalytics #BusinessIntelligence #DAX #PowerQuery #DataVisualization #DashboardDevelopment #InnomaticsResearchLabs</b>
</p>
