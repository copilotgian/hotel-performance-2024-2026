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

<b>Standardized text and categories:</b> Enforced consistent naming and spelling across booking platforms (Booking.com, Agoda, Direct Website), room types (Standard Queen, Deluxe King, etc.), and project years (2024–2025 and 2025–2026) so Power BI would not split identical categories into duplicates.

Validated data types</b>: Verified that revenue, booking counts, room nights, and check-in dates were properly formatted as numerical and date values to ensure accurate aggregations and monthly time-series calculations. 

### 2. Exploratory Data Analysis (Microsoft Excel)
Built helper forumlas and summary checks in Columns U to AL of the Excel workbook to explore the raw booking data before designing the dashboard. Specifically, I segmented bookings by Project Year (2024–2025 vs. 2025–2026), separated Foreign and Local guest segments, tracked monthly room nights, and validated revenue and Average Daily Rate (ADR) across room categories.

Conducting this preliminary exploration in Excel surfaced the core business patterns later highlighted in Power BI—specifically the December–March peak season, the September–October slowdown, and the property's heavy reliance on OTAs like Booking.com and Agoda.

### 3. Data Transformation and Visualization (Power BI)
<b>Power Query & Data Modeling:</b> Imported the cleaned Excel dataset into Power BI, validated field data types (currency for revenue, percentages for occupancy, whole numbers for bookings), and applied visual-level filters to exclude `"Unknown"` entries.

<b>KPIs:</b> Created core measures to track Total Revenue ($1.43M), Occupancy Rate (16.70%), Total Bookings (2,968), and Average Daily Rate (ADR) by room type. 

## Root Cause Analysis
### <i>The Core Problem: Overall occupancy sits at 16.70%, leaving more than 80% of annual room capacity unused.</i>

<b>Root Cause 1 — Heavy Seasonal Drop in Foreign Travelers: </b> Demand relies heavily on Foreign guests, who peak between December and March (522–564 room nights/month) before dropping sharply in September (144) and October (133). Local guest demand remains relatively flat year-round (~100–215 room nights/month) and cannot offset the international off-peak slowdown.

<b> Root Cause 2 — Over-Reliance on Third-Party OTAs:</b> Booking.com and Agoda generate the largest share of reservations, while the Direct Website lags behind. Because third-party OTAs charge commission fees on every booking, this channel mix compresses net profit margins even as top-line revenue grows.

<b>Root Cause 3 — Concentration in Lower-Rate Standard Rooms:</b> Standard Queen (1,135 bookings) and Deluxe King (900 bookings) account for over two-thirds of total volume, while higher-ADR rooms like the Executive Penthouse and Family Suite see minimal bookings—capping average revenue per reservation.

## Key Insights 
<b>Overall Revenue & Occupancy Gap:</b> Across 2024–2025 and 2025–2026, the property recorded 2,968 total bookings and $1.43M in total revenue ($1,433,701), while overall occupancy sits at 16.70%—meaning most room capacity remains unused across the year.

<b>Steady Year-Over-Year Revenue Growth:</b> Annual revenue rose by roughly 10%, from $682.77K in 2024–2025 to $750.93K in 2025–2026, showing positive top-line momentum even with low overall occupancy.

<b>Strong Seasonality Driven by Foreign Guests:</b> Monthly room nights peak between December and March (with foreign arrivals reaching over 500 room nights in peak months: 522 in January, 561 in March, and 564 in December) and drop sharply in September and October (with local nights falling to 137 in October). Local guests stay much more consistent year-round (~137–310 room nights/month).

<b>Heavy Reliance on Third-Party OTAs:</b> Booking.com is the #1 booking platform overall, followed by Agoda. Together, third-party OTAs and non-direct channels generate far more volume than the Direct Website, leaving profit margins exposed to commission fees.

<b>Volume vs. High-ADR Room Mix:</b> Standard Queen (1,135 bookings, $384,092) and Deluxe King (900 bookings, $412,237) drive over two-thirds of total booking volume (2,035 of 2,968 bookings) and over half of total revenue, despite having the lowest Average Daily Rates ($109 and $156). Meanwhile, Executive Penthouse ($407 ADR, 111 bookings) and Family Suite ($271 ADR, 278 bookings) command the highest nightly rates at lower booking volume.

## Actionable Recommendations
### Shift Demand Toward Direct Website Bookings
<b>Recommendation:</b> Offer small direct-booking perks—such as complimentary breakfast, flexible check-in/out, or repeat-guest discounts—exclusively on the Direct Website.

<i> Why:</i> Because Booking.com and Agoda lead booking volume, commission fees reduce net profit on every reservation. Moving even a modest share of repeat guests to the Direct Website helps protect profit margins toward the 30% direct-booking target.

### Run Targeted Local Staycation Promos During September–October
<b>Recommendation:</b> Launch localized weekend or staycation packages specifically in September and October.

<i>Why:</i> Foreign travel drops sharply during those two months, pulling overall occupancy down to 16.70%. Because local guests maintain steadier baseline demand throughout the year, targeted local promotions can fill empty rooms in the low season without discounting peak-season rates.

### Introduce Pre-Arrival Suite Upsells in Peak Months
<b>Recommendation:</b> Offer pre-arrival room upgrade options moving Standard Queen ($109 ADR) and Deluxe King ($156 ADR) guests into Premier Ocean View ($213), Family Suite ($271), or Executive Penthouse ($407) rooms during high-demand months (December–March).

<i>Why:</i> Standard and Deluxe rooms represent 2,035 of 2,968 bookings (~69%), while suites earn two to nearly four times as much per night. Upselling existing bookings boosts revenue per stay without needing extra rooms.

### Re-Engage Mid-Tier Channels (Expedia, Corporate, Walk-In, Airbnb)
<b>Recommendation:</b> Review rate parity, corporate or long-stay packages, and booking visibility on secondary channels.

<i>Why:</i> Diversifying beyond the top two OTAs reduces single-channel dependency and helps lift overall occupancy from 16.70% toward the 25% target.





