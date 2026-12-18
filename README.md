# Hotel Performance
## 2024-2026

## Problem Statement tutorial
This is my problem statement
I can drag screenshots here and it will show in text here.
Always toggle between edit and preview.
You can add your data on the top with the plus sign.

## Project Summary
Focusing on hotel room sales and booking trends, this analysis evaluates information regarding reservation in terms of room type, seasonal demand, and guest origin (local and foreign). The primary goal of this analysis it to identify recurring patterns across these segments and translate them into actionable strategies that can enhance sales, strengthen marketing effectiveness, increase occupancy, and improve profit margins.

## Problem Statements and Core Question
<b>Occupancy</b>: Currently, overall occupancy has been 16.7% over the past two years. This should be at least 25%.

<b>Booking Channels</b>: Over 80% of bookings come from third-party online travel agencies (OTAs) rather than our direct website. Direct website bookings should be at least 30% to protect profit margins.

<b>Annual revenue</b>: Annual revenue grew by 10% (682k to 750k) and should reach at least 850k by 2027.

<b>Core question</b>: The main question this dashboard answers is how the hotel can bring in more revenue, keep more profit from bookings, and fill more rooms during slower months.

## Dataset Overview
This dataset is synthetically generated using AI, modeled on real-world booking and sales patterns from sales from Palassa Private Residences and publicly available hospitality datasets on Kaggle.

## Methodology
### 1. Data Cleaning and Preprocessing (Microsoft Excel)
Handled missing or "Unknown" entries by auditing raw hotel booking records and filtering out `"Unknown"` values across guest types, booking platforms, and trend lines to prevent incomplete records from distorting visualizations.

### Standardized text and categories
Enforced consistent naming and spelling across booking platforms (Booking.com, Agoda, Direct Website), room types (Standard Queen, Deluxe King, etc.), and project years (2024–2025 and 2025–2026) so Power BI would not split identical categories into duplicates.

### Validated data types
Verified that revenue, booking counts, room nights, and check-in dates were properly formatted as numerical and date values to ensure accurate aggregations and monthly time-series calculations. 

### 2. Exploratory Data Analysis (Microsoft Excel)
Built helper forumlas and summary checks in Columns U to AL of the Excel workbook to explore the raw booking data before designing the dashboard. Specifically, I segmented bookings by Project Year (2024–2025 vs. 2025–2026), separated Foreign and Local guest segments, tracked monthly room nights, and validated revenue and Average Daily Rate (ADR) across room categories.

Conducting this preliminary exploration in Excel surfaced the core business patterns later highlighted in Power BI—specifically the December–March peak season, the September–October slowdown, and the property's heavy reliance on OTAs like Booking.com and Agoda.

## Key Insights 
## Actionable Recommendations





