# Portfolio Data Quality & Comparison Analysis

## Project Overview

This project uses Microsoft Excel to assess and compare the holdings of two S&P 500 exchange-traded funds (ETFs): the Vanguard S&P 500 ETF (VOO) and the iShares Core S&P 500 ETF (IVV).

The project focuses on preparing and validating financial datasets, evaluating portfolio composition, and communicating comparative findings through an Excel dashboard.

## Project Objectives

- Acquire, clean, and standardize holdings data from two independent sources.
- Develop validation checks to assess data completeness, consistency, and uniqueness.
- Compare portfolio holdings, sector allocations, and investment concentration.
- Build an Excel dashboard to summarize and communicate key findings.

## Data Sources

- **Vanguard:** VOO portfolio holdings, reporting date October 31, 2026.
- **iShares:** IVV portfolio holdings, reporting date December 10, 2026.
- **GICS classification reference:** Used to standardize sector classifications where source data was incomplete.

The two holdings datasets have reporting dates 40 days apart, which is an important consideration when interpreting the comparison.

## Data Preparation & Validation

The original datasets were preserved in the workbook, while separate cleaned datasets were created with a consistent structure and standardized field names.

Preparation included:
- Standardizing column names and data structures.
- Removing non-equity records and fields that were not comparable between datasets.
- Resolving ticker-format inconsistencies to improve matching accuracy.
- Filling missing sector classifications using a GICS reference.
- Developing validation checks for missing values, duplicate records, and numerical consistency.

## Analytical Methods

Using Excel formulas and dynamic array functions, I compared the two portfolios across several dimensions:

- **Holdings overlap:** Identified shared and unique securities across the two funds.
- **Sector allocation:** Compared portfolio weights across sectors.
- **Largest holdings:** Examined differences in the funds' largest individual positions.
- **Investment concentration:** Compared the combined portfolio weights of the ten largest holdings.
- **Information technology sector:** Conducted a deeper comparison of the funds' largest technology holdings.

## Key Findings

- The portfolios shared 499 equity holdings, representing 98.62% of VOO's holdings and 99.20% of IVV's holdings.
- The Jaccard similarity coefficient was 97.84%, indicating substantial overlap between the two portfolios.
- Information technology was the largest sector in both funds, accounting for 37.37% of VOO and 34.20% of IVV.
- The largest individual holding-weight difference was 2.59 percentage points.
- The ten largest holdings represented 37.25% of VOO and 35.71% of IVV.

## Dashboard Preview

<!-- Add dashboard screenshot here after uploading it to the repository. -->

## Limitations

- The holdings datasets have different reporting dates, so portfolio changes between reporting periods may contribute to observed differences.
- The analysis represents a snapshot of the two portfolios rather than a time-series comparison.
- Sector classifications and other source fields may reflect differences in reporting conventions between providers.

## Tools Used

- Microsoft Excel
- Excel formulas and dynamic array functions
- PivotTables and charts
- Data validation and conditional formatting

## Project Files

The accompanying Excel workbook contains the original datasets, cleaned datasets, validation checks, comparative analysis, project documentation, and final dashboard.
