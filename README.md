
# Power BI Road Accident Analysis

## Project Overview

This project explores road accident data in the United
Kingdom using Microsoft Power BI to identify accident
patterns, casualty trends and road safety indicators.

The dashboard provides interactive visualisations and
key performance indicators to support data-driven
analysis of road accidents.

---

## Project Objectives

- Analyse road accident and casualty trends.
- Identify patterns in accident severity.
- Compare current-year and previous-year performance.
- Analyse casualties across different vehicle categories.
- Investigate geographical accident distributions.
- Apply DAX calculations for analytical reporting.
- Explore interactive business intelligence dashboards.

---

## Dataset

The project uses United Kingdom road accident data
containing information related to:

- Accident date
- Accident severity
- Number of casualties
- Vehicle type
- Road type
- Geographical location
- Urban and rural areas
- Lighting conditions

---

## Key Performance Indicators

| KPI | Description |
|---|---|
| Total Accidents | Total recorded road accidents |
| Total Casualties | Total reported casualties |
| Fatal Casualties | Casualties associated with fatal accidents |
| Serious Casualties | Casualties associated with serious accidents |
| Slight Casualties | Casualties associated with slight accidents |
| YoY Accident Growth | Year-over-year change in accidents |
| YoY Casualty Growth | Year-over-year change in casualties |

---

## Dashboard Features

### Accident and Casualty Analysis

- Total accidents and casualties
- Accident severity distribution
- Casualties by vehicle type
- Casualties by road type

### Temporal Analysis

- Monthly casualty trends
- Current-year and previous-year comparisons
- Year-over-year growth calculations

### Geographical Analysis

- Urban and rural accident distribution
- Location-based accident analysis
- Geographical casualty distribution

### Environmental Analysis

- Daylight and night-time casualty comparison
- Road condition analysis

---

## DAX Measures

### Current-Year Casualties

```dax
CY Casualties =
TOTALYTD(
    SUM(Data[Number_of_Casualties]),
    'Calendar'[Date]
)
```

### Previous-Year Casualties

```dax
PY Casualties =
CALCULATE(
    SUM(Data[Number_of_Casualties]),
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### Year-over-Year Casualty Growth

```dax
YoY Casualties =
([CY Casualties] - [PY Casualties])
    / [PY Casualties]
```

### Current-Year Accident Count

```dax
CY Accidents Count =
TOTALYTD(
    COUNT(Data[Accident_Index]),
    'Calendar'[Date]
)
```

### Previous-Year Accident Count

```dax
PY Accidents Count =
CALCULATE(
    COUNT(Data[Accident_Index]),
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### Year-over-Year Accident Growth

```dax
YoY Accidents =
([CY Accidents Count] - [PY Accidents Count])
    / [PY Accidents Count]
```

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development |
| DAX | Calculated measures and KPIs |
| Data Modelling | Analytical data organisation |
| PowerPoint | Dashboard background design |
| Data Visualisation | Interactive analytical reporting |

---

## Analytical Workflow

```text
Road Accident Dataset
          |
          v
Data Preparation
          |
          v
Data Modelling
          |
          v
DAX Measures and KPI Calculations
          |
          v
Interactive Power BI Dashboard
          |
          v
Road Safety Insights
```

---

## Project Files

The downloadable project archive contains:

- Road Accidents Dashboard.pbix
- Final Dashboard Image.PNG
- Background For RA.jpg
- Background For Power BI Project.pptx

The PBIX file contains the Power BI dashboard.

---

## Installation and Usage

1. Install Microsoft Power BI Desktop.
2. Download and extract the project archive.
3. Open Road Accidents Dashboard.pbix.
4. Configure the dataset source if required.
5. Explore the dashboard using available filters
   and interactive visualisations.

---

## Business Applications

- Road safety analysis
- Transportation analytics
- Accident monitoring
- Casualty trend analysis
- Geographical risk analysis
- Infrastructure planning
- Business intelligence reporting

---

## Limitations

- Analysis depends on the quality and completeness
  of the underlying dataset.
- Historical accident patterns may not accurately
  represent future accident trends.
- The dashboard provides descriptive analytics
  rather than predictive modelling.
- Dataset refresh may require additional
  source configuration.

---

## Future Enhancements

- Integrate additional road accident datasets.
- Incorporate weather and traffic information.
- Explore predictive accident severity modelling.
- Implement automated dataset refresh.
- Develop additional statistical analyses.
- Integrate machine learning predictions into
  Power BI dashboards.

---

## Key Learning Areas

- Business Intelligence
- Data Analysis
- Data Modelling
- DAX Calculations
- Time Intelligence
- KPI Development
- Interactive Dashboard Design
- Analytical Reporting

---

## Repository Maintainer

Rana Nandy

Bachelor of Technology in Computer Science and Engineering

SRM Institute of Science and Technology (SRMIST)

Technical Interests: Artificial Intelligence,
Machine Learning, Data Analytics and Data Engineering.

