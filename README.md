# 🛒 Supermart Grocery Sales & Business Intelligence Dashboard
### Interactive Business Intelligence & Retail Performance Analysis

<p align="center">

**Sapphire IQ Innovations | Data Science Internship Project**

</p>

<p align="center">

![Google Sheets](https://img.shields.io/badge/Platform-Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Business Intelligence](https://img.shields.io/badge/Domain-Business%20Intelligence-2563EB?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Records-9%2C994-7C3AED?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge)

</p>

An interactive, multi-tab Business Intelligence dashboard developed in **Google Sheets** to analyze 9,994 grocery retail transactions across Tamil Nadu, India, covering 2015–2018.

The project transforms transaction-level retail data into an executive-oriented analytical system, enabling performance monitoring across sales, profitability, product categories, discount strategies, seasonality, and geographical markets.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dashboard at a Glance](#-dashboard-at-a-glance)
- [Dataset Overview](#-dataset-overview)
- [Workbook Architecture](#-workbook-architecture)
- [Analytical Framework](#-analytical-framework)
- [Business Insights](#-business-insights--recommendations)
- [Key Analytical Findings](#-key-analytical-findings)
- [Project Resources](#-project-resources--deliverables)
- [AI Acknowledgement](#-ai-acknowledgement)

---

## 🎯 Project Overview

**Objective:** Develop an interactive retail analytics dashboard that converts raw grocery sales records into meaningful business intelligence.

The dashboard provides a consolidated view of business performance through:

- Revenue and profitability monitoring.
- Yearly, quarterly, and monthly sales analysis.
- Product category and sub-category comparisons.
- Discount effectiveness and profit margin evaluation.
- Regional and city-level performance analysis.
- Interactive filtering for focused business exploration.

**Project Focus:** Data Analysis | Business Intelligence | KPI Development | Dashboard Engineering | Business Insights

---

## 📊 Dashboard at a Glance

The dashboard consolidates the following performance indicators:

| Key Performance Indicator | Actual Performance |
|:---|---:|
| 💰 Total Sales | **₹14,956,982** |
| 📈 Total Profit | **₹3,747,121.20** |
| 🎯 Overall Profit Margin | **25.05%** |
| 🛒 Total Orders | **9,994** |
| 🧾 Average Order Value | **₹1,496.60** |
| 🏷️ Average Discount | **22.68%** |

### Performance Highlights

| Metric | Finding |
|:---|:---|
| Sales Growth | +67.10% (2015–2018) |
| Profit Growth | +65.33% (2015–2018) |
| Highest Revenue Quarter | Q4 – ₹5.53M |
| Highest Revenue Month | November – ₹2.19M |
| Leading Category | Non-Veg – ₹2.27M |
| Leading Sub-Category | Health Drinks – ₹1.05M |
| Leading Region | West – ₹4.80M |

---

## 🗂️ Dataset Overview

**Dataset:** Supermart Grocery Sales – Retail Analytics Dataset

| Dataset Attribute | Description |
|:---|:---|
| Total Transactions | 9,994 |
| Time Period | 2015–2018 |
| First Transaction | January 3, 2015 |
| Last Transaction | December 30, 2018 |
| Unique Customers | 50 |
| Product Categories | 7 |
| Product Sub-Categories | 23 |
| Cities | 24 |
| Regions | 5 |
| State | Tamil Nadu |
| Missing Values | 0 |

### Data Structure

The transaction-level dataset contains 11 core analytical fields:

| Field | Description |
|:---|:---|
| Order ID | Unique transaction identifier |
| Customer Name | Customer identification |
| Category | Product category |
| Sub Category | Product sub-category |
| City | Transaction city |
| Order Date | Transaction date |
| Region | Geographical region |
| Sales | Transaction sales value |
| Discount | Applied discount |
| Profit | Transaction profit |
| State | State identification |

---

## 🏗️ Workbook Architecture

The workbook follows a structured, multi-layer architecture that separates transaction data, analytical aggregations, and dashboard presentation.

| Worksheet | Purpose |
|:---|:---|
| `Executive Dashboard` | Central dashboard with five KPI cards, interactive filters, navigation, and executive insights. |
| `Sales Overview` | Yearly, quarterly, and monthly sales and profit analysis. |
| `Product Performance` | Category and sub-category performance evaluation. |
| `ProfitDiscount` | Discount-tier analysis and profitability monitoring. |
| `Geographic Performance` | Regional contribution and city-level sales comparisons. |
| `Pivot Analysis` | Aggregated analytical tables supporting dashboard reporting. |
| `Supermart Grocery Sales - Retail Analytics Dataset` | Transaction-level source data and reference metrics. |

### Interactive Dashboard Features

- Year selection
- Quarter selection
- Region selection
- Category selection
- KPI performance cards
- Analytical charts and comparisons
- Cross-worksheet navigation

---

## ⚙️ Analytical Framework

The project follows a structured data-to-insights workflow.

**01. Data Ingestion & Quality Validation**

- Examined 9,994 transaction records.
- Checked data completeness and missing values.
- Reviewed date formatting and numerical fields.
- Identified the North region's single-record limitation.

**02. Data Organization & Aggregation**

- Organized transaction-level data.
- Developed analytical summary tables.
- Aggregated sales, profit, order volume, and profit margins.
- Structured analysis across product, geographical, and temporal dimensions.

**03. KPI Development & Dashboard Engineering**

- Developed five headline performance indicators.
- Created category, regional, seasonal, and profitability views.
- Incorporated interactive selection controls.
- Organized dashboard navigation and presentation.

**04. Business Intelligence & Insight Generation**

- Evaluated multi-year performance trends.
- Identified high-performing products and markets.
- Examined discount and profitability relationships.
- Developed data-supported business recommendations.

---

## 💡 Business Insights & Recommendations

### 1. Revenue Growth & Seasonal Performance

**Key Findings**

- Sales increased from ₹2.98M in 2015 to ₹4.98M in 2018.
- Revenue growth across the period was approximately 67.28%.
- Q4 generated ₹5.53M, contributing 36.94% of total revenue.
- November recorded the highest monthly sales at ₹2.19M.
- February recorded the lowest monthly sales at ₹0.46M.

**Business Recommendations**

- Prepare inventory and operational capacity ahead of the Q4 demand surge.
- Introduce targeted promotional campaigns during weaker sales periods.
- Use historical monthly trends for inventory and sales planning.

### 2. Product Category & Sub-Category Performance

**Key Findings**

- Non-Veg generated the highest category revenue at ₹2.27M.
- Snacks followed with ₹2.24M.
- Health Drinks led sub-category revenue at ₹1.05M.
- Soft Drinks generated ₹1.03M.
- Rice recorded the lowest sub-category revenue at approximately ₹0.50M.

**Business Recommendations**

- Prioritize high-performing product categories in sales planning.
- Explore cross-selling opportunities between high-performing beverages and other grocery categories.
- Evaluate lower-revenue sub-categories for product assortment and promotional opportunities.

### 3. Discount Strategy & Profitability

**Key Findings**

- Overall profit margin remained approximately 25.05%.
- Average discount across transactions was 22.68%.
- Profit margins across the five discount tiers ranged approximately from 24.84% to 25.60%.
- The 26%–30% discount tier recorded the highest margin at approximately 25.60%.

**Business Recommendations**

- Monitor discount effectiveness alongside profitability.
- Evaluate promotional strategies using both revenue and margin indicators.
- Investigate the 26%–30% discount tier for potential promotional opportunities.

### 4. Regional Performance & Market Distribution

**Key Findings**

- West generated ₹4.80M in sales, representing approximately 32.09% of total revenue.
- East contributed ₹4.25M, representing approximately 28.40%.
- West and East together accounted for approximately 60.49% of total sales.
- Kanyakumari was the leading city with ₹706.76K in sales.
- The North region contained only one transaction worth ₹1,254.

**Business Recommendations**

- Examine the sales strategies and product mix of the West and East regions.
- Evaluate opportunities to improve performance in Central and South.
- Investigate the limited North-region data before making regional investment decisions.
- Use city-level performance comparisons to support market planning.

---

## 📈 Key Analytical Findings

### Annual Sales Performance

| Year | Sales | Profit |
|:---:|---:|---:|
| 2015 | ₹2.98M | ₹0.75M |
| 2016 | ₹3.13M | ₹0.80M |
| 2017 | ₹3.87M | ₹0.95M |
| 2018 | ₹4.98M | ₹1.24M |

### Regional Sales Contribution

| Region | Sales | Orders |
|:---|---:|---:|
| West | ₹4.80M | 3,203 |
| East | ₹4.25M | 2,848 |
| Central | ₹3.47M | 2,323 |
| South | ₹2.44M | 1,619 |
| North | ₹0.001M | 1 |

### Discount & Profit Margin Analysis

| Discount Tier | Sales | Profit Margin |
|:---|---:|---:|
| 10%–15% | ₹3.30M | 25.05% |
| 16%–20% | ₹2.82M | 24.84% |
| 21%–25% | ₹3.02M | 24.87% |
| 26%–30% | ₹2.89M | 25.60% |
| 31%–35% | ₹2.93M | 24.92% |

---

## 📁 Project Resources & Deliverables

| Resource | Access |
|:---|:---|
| 📊 Interactive Google Sheets Dashboard | [Open Dashboard](https://docs.google.com/spreadsheets/d/119hgN8pwZRN5VmqfVAweEZJWKPBXUmLe9ScmXJaokrQ/edit?usp=sharing) |

**Primary Deliverable:** An interactive Google Sheets BI dashboard with structured analytical worksheets, KPI reporting, visual analysis, and business recommendations.

---

## 🤖 AI Acknowledgement

Gemini AI assistance within Google Sheets was utilized to support dashboard presentation, formula and pivot structuring, insight synthesis, and documentation refinement.

The analytical structure, calculations, KPI outputs, and resulting business interpretations were reviewed against the underlying dataset.

AI was used as an assistance tool within the development workflow rather than as a replacement for analytical verification.

---

## 👨‍💻 Project Information

| Attribute | Details |
|:---|:---|
| Project | Supermart Grocery Sales Dashboard |
| Organization | Sapphire IQ Innovations |
| Program | Data Science Internship |
| Platform | Google Sheets |
| Domain | Retail Analytics & Business Intelligence |
| Project Status | Completed |

---

<p align="center">

**Turning Retail Data into Actionable Business Intelligence.**

*Developed as part of the Sapphire IQ Innovations Data Science Internship.*

</p>
