# Smoking and Health Analysis Dashboard

## Project Overview

The Smoking and Health Analysis Dashboard is a data visualization project developed using Microsoft Power BI. It focuses on analyzing patient demographics, smoking habits, and health-related indicators to identify patterns and trends within the dataset.

The dashboard uses 10,000 patient records to examine smoking status, cigarette consumption, age groups, diagnosed organ conditions, cholesterol levels, and smoking exposure.

The objective is to present the data in a clear and interactive format, making it easier to explore relationships between smoking behavior and recorded health indicators.

## Project Objectives

- Analyze the distribution of patients based on smoking status.
- Examine average daily cigarette consumption across smoking categories.
- Identify the distribution of current smokers across different age groups.
- Analyze patient records based on diagnosed organ conditions.
- Compare average cholesterol levels across blood pressure risk categories.
- Examine recorded patient conditions across different smoking exposure levels.
- Enable interactive analysis using demographic and smoking-related filters.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Microsoft Excel | Dataset storage and data source |
| Power Query | Data cleaning and transformation |
| DAX | Calculations and analytical measures |

## Dataset Description

**Dataset:** `Smoking_Health_Analysis.xlsx`

The dataset contains 10,000 patient records with information covering demographic characteristics, smoking behavior, and health indicators.

### Dataset Attributes

| Column | Description |
|---|---|
| Patient_ID | Unique patient identifier |
| Age | Patient age |
| Gender | Gender category |
| Region | Geographical region |
| Diagnosis_Date | Date of diagnosis |
| Smoking_Status | Current, former, or never smoked |
| Cigarettes_Per_Day | Daily cigarette consumption |
| Years_Smoking | Number of years smoking |
| Diagnosed_Organ | Organ associated with the recorded diagnosis |
| Health_Condition | Recorded health condition |
| Total_Cholesterol_mg_dL | Total cholesterol level |
| Systolic_BP_mmHg | Systolic blood pressure |
| Diastolic_BP_mmHg | Diastolic blood pressure |
| BMI | Body Mass Index |
| Resting_Heart_Rate_bpm | Resting heart rate |

## Dashboard Components

The dashboard consists of six visualizations designed to examine different aspects of the dataset.

### 1. Average Cigarettes Per Day by Smoking Status

Displays the average daily cigarette consumption across current smokers, former smokers, and individuals who have never smoked.

### 2. Total Patients by Smoking Status

A doughnut chart representing the distribution of patients across three smoking categories:
- Current Smoker
- Former Smoker
- Never Smoked

### 3. Current Smokers by Age Group

Compares the number of current smokers across four age groups:
- 18–29
- 30–44
- 45–59
- 60+

### 4. Total Patients by Diagnosed Organ

A horizontal bar chart showing patient distribution across recorded organ categories, including lungs, heart, liver, kidneys, and no recorded organ condition.

### 5. Average Cholesterol by BP Risk Category

Compares average cholesterol levels across three blood pressure risk categories:
- High
- Elevated
- Lower Range

### 6. Patients with Recorded Condition by Smoking Exposure Level

Displays patient counts across different smoking exposure categories:
- No Recorded Exposure
- Low
- Moderate
- High

## Interactive Filters

The dashboard includes interactive slicers that allow users to filter and examine specific segments of the dataset.

**Gender**
- Female
- Male
- Other

**Region**
- Central
- East
- North
- South
- West

**Smoking Status**
- Current Smoker
- Former Smoker
- Never Smoked

**Age Group**
- 18–29
- 30–44
- 45–59
- 60+

These filters allow users to compare patient groups and explore the visualizations based on selected criteria.

## Key Observations

Based on the dashboard visualizations:

- Never-smoked patients account for the largest share of the patient population.
- The 60+ age group has the highest number of current smokers.
- Lungs and no recorded organ condition represent the largest categories in the diagnosed-organ visualization.
- Average cholesterol levels are relatively similar across the displayed blood pressure risk categories.
- No recorded exposure accounts for the largest category in the smoking exposure visualization.

These observations represent patterns within the dataset and do not establish direct causal relationships between smoking and health conditions.

## Project Structure

```text
Smoking-and-Health-Analysis/
│
├── Smoking and Health analysis Dashboard.pbix
│
├── DASHBOARD.png
│
└── README.md
```
