# India Carbon Market Intelligence

### Exploratory Data Analysis of India's Voluntary Carbon Market

## 1. Project Overview

**India Carbon Market Intelligence** is an exploratory data analysis project focused on India's Voluntary Carbon Market (VCM).

The project analyses publicly available carbon-project records compiled from four carbon registries: Verra, Gold Standard, Universal Carbon Registry (UCR), and Indian Carbon Registry (ICR).

Using Microsoft Excel, Power Query and Power BI, the project explores project distribution, categories, geographical coverage, methodologies, registry status, reported carbon-credit information and data quality.

The objective is to transform raw registry records into meaningful insights through data preparation, analysis and interactive visualisation.

## 2. Project Objectives

- Analyse the distribution of carbon projects across four registries.
- Identify the most common project categories.
- Examine geographical coverage across Indian states.
- Explore project methodologies and registry status.
- Analyse available carbon-credit issuance, retirement and remaining-credit figures.
- Assess missing information and data-quality limitations.
- Develop an interactive Power BI dashboard to communicate findings.

## 3. Dataset Description

The compiled dataset contains **2,026 project records** from four carbon registries.

### Registry-wise Distribution

| Registry | Project Records | Share |
|---|---:|---:|
| Verra | 1,276 | 63.0% |
| Gold Standard | 729 | 36.0% |
| Universal Carbon Registry (UCR) | 19 | 0.9% |
| Indian Carbon Registry (ICR) | 2 | 0.1% |
| **Total** | **2,026** | **100%** |

### Dataset Fields

The original dataset contains 14 fields, including:

- Project ID and project name
- Registry
- State and project type
- Methodology
- Registry status
- Credits issued, retired and remaining
- Credit information date
- Crediting end year

The prepared dataset contains additional fields for data-quality checks and analytical classification.

**Credit information snapshot:** 31 August 2026, where available.

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Initial data inspection and analysis |
| Power Query | Data cleaning, transformation and preparation |
| Power BI | Interactive dashboard development |
| DAX | Measures and calculations |
| CSV | Dataset storage and data exchange |

## 5. Data Cleaning & Preparation

The raw dataset was reviewed and prepared before analysis.

Key preparation activities included:

- Checked project IDs for missing and duplicate values.
- Trimmed unnecessary whitespace from text fields.
- Reviewed repeated project names without automatically deleting records.
- Examined missing values in state, methodology and credit-related columns.
- Created additional fields to identify missing information and data availability.
- Categorised geographical records into single-state, multiple-state and state-not-recorded groups.
- Preserved missing credit values instead of treating them as zero.

### Data Preparation Summary

| Check | Result |
|---|---:|
| Original records | 2,026 |
| Prepared records | 2,026 |
| Missing project IDs | 0 |
| Duplicate project IDs | 0 |
| Exact duplicate source rows | 0 |
| Text whitespace corrections | 65 |
| Unique repeated project names flagged | 35 |

All records were retained. Repeated project names were flagged for review rather than automatically removed.

## 6. Key Findings

### 6.1 Registry Distribution

- Verra accounts for 1,276 records (approximately 63%).
- Gold Standard accounts for 729 records (approximately 36%).
- UCR and ICR account for the remaining records.

### 6.2 Project Categories

Renewable energy is the largest project category, with **824 records**.

Other major categories include:

- Forestry & land use
- Cookstoves & clean cooking
- Agriculture & soil

### 6.3 Geographical Coverage

- 975 projects are classified as single-state projects.
- 177 projects cover multiple states.
- 874 projects do not have recorded state information.

Among single-state records, the highest project counts are observed in:

1. Maharashtra
2. Tamil Nadu
3. Gujarat
4. Karnataka
5. Rajasthan

State-level comparisons are based only on projects classified as single-state records.

### 6.4 Credit Information

The dataset contains the following reported credit figures:

| Credit Metric | Reported Value |
|---|---:|
| Credits issued | 316.29 million |
| Credits retired | 216.46 million |
| Credits remaining | 99.83 million |

Only 598 records contain issuance information.

These figures represent reported values in the compiled dataset and should not be interpreted as complete Indian voluntary carbon market totals.

### 6.5 Data Quality

The analysis identified significant information gaps:

| Data Quality Check | Records |
|---|---:|
| Missing state information | 874 |
| Missing methodology information | 269 |
| Missing issuance information | 1,428 |
| Missing retirement information | 1,475 |
| Missing remaining-credit information | 785 |

These limitations have been considered when interpreting the results.

## 7. Power BI Dashboard

The project includes a five-page interactive Power BI dashboard developed to explore India's voluntary carbon market project records.

The dashboard includes interactive filters for registry, geographical category and registry status, with synchronised slicers across all five pages.

### 7.1 Market Overview

Provides an overall view of the compiled project dataset, including total projects, registries, project distribution and project categories.

![Market Overview](<6. dashboard screenshot/1. Market Overview.png>)

### 7.2 Geographical Analysis

Examines geographical coverage, single-state projects, multiple-state projects, missing state information and the top states by project count.

![Geographical Analysis](<6. dashboard screenshot/2. Geographical Analysis.png>)

### 7.3 Project Characteristics

Explores project categories, methodologies and registry status to understand the characteristics of the compiled carbon-project records.

![Project Characteristics](<6. dashboard screenshot/3. Project Characteristics.png>)

### 7.4 Credit Analysis

Presents reported credits issued, retired and remaining, along with the availability of credit information across project records.

![Credit Analysis](<6. dashboard screenshot/4. Credit Analysis.png>)

### 7.5 Data Quality

Highlights missing information and data completeness across geographical, methodology and credit-related fields.

![Data Quality](<6. dashboard screenshot/5. Data Quality.png>)

## 8. Data Limitations

This project is an exploratory analysis of compiled public registry records, not a complete census of India's voluntary carbon market.

Important limitations include:

- **Dataset coverage:** Records are compiled from four registries and may not represent every carbon project in India.
- **Geographical information:** 874 records have no state information, while 177 cover multiple states.
- **Methodology information:** 269 records have missing methodology details.
- **Credit information:** Credit data is incomplete. Populated credit figures in this extract are associated with Verra records.
- **Registration dates:** Registration dates are unavailable, so registration-year trend analysis could not be performed.
- **Registry status:** Status labels and reporting structures differ across registries.
- **Repeated project names:** Repeated names were flagged for review and were not assumed to represent duplicate projects.
- **Independent verification:** The analysis does not independently verify project implementation, additionality, credit quality, ownership or environmental and social outcomes.
- **Data snapshot:** Credit information is associated with 31 August 2026, where available, and may change as registries publish updates.

The findings should therefore be interpreted as insights from the available compiled dataset rather than definitive market-wide measurements.

## 9. Project Structure

```text
India-Carbon-Market-Intelligence/
│
├── 01_Raw_Data/
│   └── Indian_carbon_project_raw.csv
│
├── 02_Cleaned_Data/
│   └── india_carbon_projects_prepared.xlsx
│
├── 03_Data_Analysis/
│   └── india_carbon_market_analysis.xlsx
│
├── 04_PowerBI_Dashboard/
│   └── India_Carbon_Market_Intelligence.pbix
│
├── 05_Research_Report/
│   ├── India Carbon Market Intelligence Report.docx
│   └── India Carbon Market Intelligence Report.pdf
│
├── 06_Dashboard_Screenshots/
│   ├── 1. Market Overview.png
│   ├── 2. Geographical Analysis.png
│   ├── 3. Project Characteristics.png
│   ├── 4. Credit Analysis.png
│   └── 5. Data Quality.png
│
└── README.md
```

## 10. Conclusion

This project provided practical experience in data cleaning, data-quality assessment, exploratory analysis and interactive dashboard development.

It demonstrates how publicly available carbon-project records can be organised and analysed to understand project distribution, geographical coverage, registry characteristics and reported credit information.

The project also highlights the importance of data completeness, consistency and transparent reporting when analysing carbon markets.

Overall, it establishes a foundation for further research into India's carbon markets and demonstrates the application of data analytics tools to climate-tech and sustainability-related datasets.

## 11. Author

**Mansi Bisht**

- **GitHub:** [Mansi759](https://github.com/Mansi759)
- **Project:** India Carbon Market Intelligence

---

*Developed as a data analytics portfolio project exploring India's voluntary carbon market using publicly available registry records.*
