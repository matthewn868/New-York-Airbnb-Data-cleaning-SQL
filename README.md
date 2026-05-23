# New York Airbnb 2019 — Data Cleaning (SQL)

## Overview
Raw data is almost never ready for analyast to use. This project focuses on cleaning and standardizing 
the New York City Airbnb 2019 dataset using MySQL, transforming 48,895 messy listings 
into a reliable, analysis-ready dataset.

## Problem
The raw dataset contained duplicate listings, inconsistent values, and unvalidated 
fields that would produce inaccurate results if analyzed without treatment.

## What I Did
- Created a staging table to preserve the original raw data before any modifications
- Used ROW_NUMBER() window functions with PARTITION BY to detect duplicate records 
  across all key columns
- Built a secondary staging table to safely remove duplicates without touching source data
- Validated neighbourhood and review fields for consistency
- Confirmed final cleaned dataset integrity before handoff to analysis

## Tools
- MySQL
- MySQL Workbench

## Dataset
New York City Airbnb Open Data 2019
- 48,895 listings
- 5 NYC boroughs
- 16 columns including price, room type, neighbourhood, and review metrics

## Skills Demonstrated
- Staging table methodology
- Common Table Expressions (CTEs)
- Window functions (ROW_NUMBER, PARTITION BY)
- Duplicate detection and removal
- Data validation and quality checks
