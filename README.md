# 🌾 Agriculture Analytics using Excel & Power BI

## 📌 Project Overview

Agriculture Analytics is a data-driven analytics project focused on analyzing how environmental factors such as soil quality and rainfall influence crop productivity across different regions. The project leverages district-level agricultural datasets from ICRISAT to study cultivation patterns, production trends, and yield variability across states and districts.

The project transforms large-scale raw agricultural datasets into structured analytical models to generate meaningful insights and support data-driven agricultural decision-making.

---

# 🎯 Objective

The primary objective of this project was to:

* Analyze district-level agricultural productivity trends across regions
* Study the impact of soil quality and rainfall on crop yield
* Identify region-wise crop productivity patterns
* Compare cultivated area, production, and yield across crops
* Recommend suitable crops based on environmental conditions
* Generate actionable insights for agricultural planning and decision-making

---

# 📂 Datasets Used

## 1️⃣ ICRISAT District-Level Crop Dataset

* Total Records: 177,606
* Contains:

  * Year
  * State
  * District
  * Crop
  * Area
  * Production
  * Yield

## 2️⃣ ICRISAT Soil Dataset

* Total Records: 312
* Contains:

  * State
  * District
  * Soil Type Percent

## 3️⃣ ICRISAT Rainfall Dataset

* Total Records: 312
* Contains:

  * Year
  * State
  * District
  * Annual Rainfall

---

# 🛠 Data Cleaning & Transformation

The raw datasets were highly unstructured and contained wide crop columns, inconsistent formatting, and redundant fields. Data cleaning and transformation were performed using Power Query.

### Data Preparation Steps

* Promoted first row as headers
* Corrected data types for all fields
* Removed unnecessary columns such as State Code and District Code
* Unpivoted wide crop columns into long analytical format
* Extracted Crop and Measure fields from Attribute column
* Cleaned inconsistent text and removed unit values
* Handled missing and invalid records
* Pivoted measure values into Area, Production, and Yield columns
* Created structured fact and dimension tables using star schema modeling

---

# 🧱 Data Modeling

A star schema data model was implemented for efficient filtering, scalability, and analytical reporting.

## Fact Table

### ICRISAT District-Level Data

Contains:

* Year
* State
* District
* Crop
* Area
* Production
* Yield

---

## Dimension Tables

### Dim_State

Unique list of states

### Dim_District

Unique list of districts

### Dim_Year

Unique list of years

### Dim_Crop

Unique list of crops

---

# 📊 Analytical Features

* Region-wise crop productivity analysis
* Soil and rainfall impact analysis
* Crop yield trend analysis
* State and district-level performance comparison
* Environmental condition-based crop recommendation
* Agricultural productivity pattern identification

---

# ⚡ DAX Calculations & Business Logic

## Soil Categorization

Created soil quality categories:

* Very Good
* Good
* Moderate
* Poor

## Rainfall Categorization

Created rainfall categories:

* Dry
* Medium
* High

## Crop Recommendation Framework

Developed a rule-based crop recommendation framework using:

* Soil quality
* Rainfall patterns
* Environmental conditions

This enabled district-wise crop suitability analysis and decision-support insights.

---

# 📈 Key Insights

* Rainfall variability significantly impacts crop productivity trends
* Soil quality plays a major role in agricultural yield performance
* Certain districts consistently demonstrate higher productivity levels
* Environmental conditions influence crop suitability across regions
* Region-wise productivity comparisons help identify high-potential agricultural zones

---

# 🚀 Business Impact

This solution can support:

* Data-driven agricultural planning
* Crop suitability assessment
* Productivity optimization
* Risk reduction in crop selection
* Regional agricultural decision-making

Potential stakeholders include:

* Agricultural planners
* Government organizations
* Supply chain teams
* Policy makers

---

# 🧠 Skills Demonstrated

* Data Cleaning & Transformation
* Data Modeling
* Star Schema Design
* DAX Calculations
* Analytical Thinking
* Business Insight Generation
* Dashboard Storytelling
* Decision-Support Analytics

---

# 🛠 Tools & Technologies

* Excel
* Power BI
* Power Query
* DAX

---

# 📌 Project Outcome

The project successfully transformed large-scale raw agricultural datasets into a structured analytical model capable of generating actionable insights and supporting data-driven agricultural decision-making. The final dashboard enables users to analyze crop productivity trends, evaluate environmental impact, and identify suitable crops for different regions based on soil and rainfall conditions.
