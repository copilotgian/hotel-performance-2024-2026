# Hotel Performance (2024-2026)

## Project Summary
This analysis evaluates information regarding reservation in terms of room type, seasonal demand, and guest origin (local and foreign), while focusing on hotel room sales and booking trends for a 17-room boutique hotel. The primary goal of this analysis is to identify recurring patterns across these segments and translate them into actionable strategies that can enhance sales, strengthen marketing effectiveness, increase occupancy, and improve profit margins.

<img width="1148" height="629" alt="2024-2026" src="https://github.com/user-attachments/assets/58d8e8ca-5a1d-4f35-87e7-402f4d74aa55" />

## Problem Statements and Core Question
#### Occupancy
Currently, overall occupancy has been an average of 65% over the past two years. The target occupancy for 2026–2027 should be at least 70.0%.

#### Booking Channels
Nearly 67% of tracked bookings come from third-party online travel agencies (OTAs), led by Booking.com and Agoda, while non-OTA bookings reach 33%, leaving our Direct Website bookings at just 17%. Direct website bookings should be at least 30% to protect profit margins from commission fees. 

#### Annual revenue
Annual net revenue, which includes food and beverage (F&B) ancillary spend, grew by 7.3%,  from $674K to $723K and should reach at least $800K+ as occupancy increases past 70% for the following year.

#### Core question
The main question this dashboard answers is how the hotel can bring in more revenue, keep more profit from bookings, and fill more rooms during slower months.

## Dataset Overview
This dataset is synthetically generated using AI, modeled on real-world booking and sales patterns from sales from Palassa Private Residences and publicly available hospitality datasets on Kaggle.

## Methodology
#### Data Cleaning and Preprocessing (Microsoft Excel)
Handled missing or "Unknown" entries by auditing raw hotel booking records and filtering out `"Unknown"` values across guest types, booking platforms, and trend lines to prevent incomplete records from distorting visualizations.

Enforced consistent naming and spelling across booking platforms (Booking.com, Agoda, Direct Website), room types (Standard Queen, Deluxe King, etc.), and project years (2024–2025 and 2025–2026) so Power BI would not split identical categories into duplicates.

Verified that revenue, booking counts, room nights, and check-in dates were properly formatted as numerical and date values to ensure accurate aggregations and monthly time-series calculations. 

#### Exploratory Data Analysis (Microsoft Excel)
Built helper forumlas and summary checks in Columns U to AL of the Excel workbook to explore the raw booking data before designing the dashboard. Specifically, I segmented bookings by Project Year (2024–2025 vs. 2025–2026), separated Foreign and Local guest segments, tracked monthly room nights, and validated revenue and Average Daily Rate (ADR) across room categories.

Conducting this preliminary exploration in Excel surfaced the core business patterns later highlighted in Power BI—specifically the December–March peak season, the September–October slowdown, and the property's heavy reliance on OTAs like Booking.com and Agoda.

#### Data Transformation and Visualization (Power BI)
<b>Power Query & Data Modeling:</b> Imported the cleaned Excel dataset into Power BI, validated field data types (currency for revenue, percentages for occupancy, whole numbers for bookings), and applied visual-level filters to exclude `"Unknown"` entries.

<b>KPIs:</b> Created core measures to track Total Revenue ($1.43M), Occupancy Rate (16.70%), Total Bookings (2,968), and Average Daily Rate (ADR) by room type. 

## Root Cause Analysis
<i>The Core Problem: Overall occupancy sits at 16.70%, leaving more than 80% of annual room capacity unused.</i>

#### Heavy Seasonal Drop in Foreign Travelers
Demand relies heavily on Foreign guests, who peak between December and March (522–564 room nights/month) before dropping sharply in September (144) and October (133). Local guest demand remains relatively flat year-round (~100–215 room nights/month), which isn't enough to make up the gap.

#### Over-Reliance on Third-Party OTAs
Booking.com and Agoda generate the largest share of reservations, while the Direct Website lags behind. Because third-party OTAs charge commission fees on every booking, we keep less profit from each stay even when total sales go up.

#### Concentration in Lower-Rate Standard Rooms
Standard Queen (1,135 bookings) and Deluxe King (900 bookings) account for over two-thirds of total volume, while higher-ADR rooms like the Executive Penthouse and Family Suite see minimal bookings, which limits how much we earn per guest.

## Key Insights 
#### Overall Revenue & Occupancy Gap
Across 2024–2025 and 2025–2026, the property recorded 2,968 total bookings and $1.43M in total revenue ($1,433,701), while overall occupancy sits at 16.70%—meaning most room capacity remains unused across the year.

#### Steady Year-Over-Year Revenue Growth
Annual revenue rose by roughly 10%, from $682.77K in 2024–2025 to $750.93K in 2025–2026, showing positive top-line momentum even with low overall occupancy.

#### Strong Seasonality Driven by Foreign Guests
Monthly room nights peak between December and March (with foreign arrivals reaching over 500 room nights in peak months: 522 in January, 561 in March, and 564 in December) and drop sharply in September and October (with local nights falling to 137 in October). Local guests stay much more consistent year-round (~137–310 room nights/month).

#### Heavy Reliance on Third-Party OTAs
Booking.com is the #1 booking platform overall, followed by Agoda. Together, third-party OTAs and non-direct channels generate far more volume than the Direct Website, leaving profit margins exposed to commission fees.

#### Volume vs. High-ADR Room Mix
Standard Queen (1,135 bookings, $384,092) and Deluxe King (900 bookings, $412,237) drive over two-thirds of total booking volume (2,035 of 2,968 bookings) and over half of total revenue, despite having the lowest Average Daily Rates ($109 and $156). Meanwhile, Executive Penthouse ($407 ADR, 111 bookings) and Family Suite ($271 ADR, 278 bookings) command the highest nightly rates at lower booking volume.

## Actionable Recommendations
#### Shift Demand Toward Direct Website Bookings
Offer small direct-booking perks, such as complimentary breakfast, flexible check-in/out, or returning-guest discounts—exclusively on the Direct Website.

#### Run Local Promos During September–October
Offer weekend or staycation promos aimed for locals, specifically for September and October.

#### Offer Easy Room Upgrades Before Check-in during Busy Months
Offer room upgrade options moving Standard Queen ($109 ADR) and Deluxe King ($156 ADR) guests into Premier Ocean View ($213), Family Suite ($271), or Executive Penthouse ($407) rooms during high-demand months (December–March).

#### Grow Smaller Booking Channels (Expedia, Corporate, Walk-In, Airbnb)
Review and update rate parity, corporate or long-stay packages, and booking visibility on secondary channels.



