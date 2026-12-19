# Hotel Performance (2024-2026)

## Project Summary
This analysis evaluates information regarding reservation in terms of room type, seasonal demand, and guest origin (local and foreign), while focusing on hotel room sales and booking trends for a 17-room boutique hotel. The primary goal of this analysis is to identify recurring patterns across these segments and translate them into actionable strategies that can enhance sales, strengthen marketing effectiveness, increase occupancy, and improve profit margins.

<img width="704" height="108" alt="Core Question 1" src="https://github.com/user-attachments/assets/200a99c6-7fa3-4ac7-9f95-97e2b32d4bd9" />

## Problem Statements and Core Question
#### Occupancy
Currently, overall occupancy has been an average of 65% over the past two years. The target occupancy for 2026–2027 should be at least 70.0%.

<img width="456" height="232" alt="problem statement booking channel" src="https://github.com/user-attachments/assets/15e42694-199d-4a17-8378-a26798b95024" />

#### Booking Channels
Nearly 67% of tracked bookings come from third-party online travel agencies (OTAs), led by Booking.com and Agoda, while non-OTA bookings reach 33%, leaving our Direct Website bookings at just 17%. Increasing direct website bookings to at least 30% will help protect profit margins from OTA commission fees. 

<img width="260" height="235" alt="problem statement annual revenue" src="https://github.com/user-attachments/assets/078d8f0d-02ad-4bdc-89f7-9766ee13b051" />

#### Annual revenue
Annual net revenue, which includes food and beverage (F&B) ancillary spend, grew by 7.3%,  from $674K to $723K and should reach at least $800K+ as occupancy increases past 70% for the following year.

#### Core question
The main question this dashboard answers is how the hotel can bring in more revenue, keep more profit from bookings, and fill more rooms during slower months.

## Dataset Overview
This dataset is synthetically generated using AI, modeled on real-world booking and sales patterns from sales from Palassa Private Residences and publicly available hospitality datasets on Kaggle.

## Methodology

<img width="1340" height="704" alt="methodology 1" src="https://github.com/user-attachments/assets/3a29ce1b-1ffc-4b2c-a871-61f2bdede215" />

#### Data Cleaning and Preprocessing (Microsoft Excel)
Handled missing or "Unknown" entries by auditing raw hotel booking records and filtering out `"Unknown"` values across guest types, booking platforms, and trend lines to prevent incomplete records from distorting visualizations.

Enforced consistent naming and spelling across booking platforms (Booking.com, Agoda, Expedia, Airbnb, Corporate, Walk-in, and Direct Website), room types (Standard Queen, Deluxe King, Premier Ocean View, Family Suite, and Executive Penthouse), and project years (2024–2025 and 2025–2026) so that Power BI would not split identical categories into duplicates.

Verified that revenue, booking counts, room nights, and check-in dates were properly formatted as numerical and date values to ensure accurate aggregations and monthly time-series calculations. 

<img width="1321" height="707" alt="methodology 2" src="https://github.com/user-attachments/assets/1f6c842f-6717-48c6-b329-b9cc33dd90e3" />

#### Exploratory Data Analysis (Microsoft Excel)
Built helper formulas and summary checks in Columns U to AL of the Excel workbook to explore the raw booking data before designing the dashboard. Specifically, I segmented bookings by Project Year (2024–2025 vs. 2025–2026), separated Foreign and Local guest segments, tracked monthly room nights, and validated revenue and Average Daily Rate (ADR) across room categories.

#### Data Transformation and Visualization (Power BI)
<img width="1148" height="629" alt="2024-2026" src="https://github.com/user-attachments/assets/58d8e8ca-5a1d-4f35-87e7-402f4d74aa55" /><img width="704" height="108" alt="Core Question 1" src="https://github.com/user-attachments/assets/0c432ac1-f03e-46b6-9497-b88b95b18b31" />

<b>Power Query & Data Modeling:</b> Imported the cleaned Excel dataset into Power BI, validated and changed field data types (currency for revenue, percentages for occupancy, whole numbers for bookings), and applied visual-level filters to exclude `"Unknown"` entries on the Guest Type donut visual.

<b>KPIs & Visuals:</b> Created core measures and visuals to track Total Revenue (₱25.14M), Occupancy Rate (65%), Total Bookings (2,968), Top Room Type (Standard Queen), primary Booking Platform (Booking.com), Average Daily Rate (ADR) by room type, Annual Revenue, and a Foreign vs. Local Guest Type donut chart (2.8K classified bookings: 63.9% Local / 36.1% Foreign, excluding Unknown).

## Root Cause Analysis
<i>The Core Problem: Overall occupancy sits at 65%, leaving more than 35% of annual room capacity unused and room for stronger channel and rate optimization.</i>

<img width="707" height="291" alt="root cause 1" src="https://github.com/user-attachments/assets/538c0503-eb8b-4b8a-b70d-132b462c5638" />

#### Heavy Seasonal Drop in Foreign Travelers
Demand relies heavily on Foreign guests, with room nights peaking between December and March before dropping sharply in September and October. Local guest demand is more consistent through-out the year, yet remains relatively flat and isn't enough to offset seasonal dips.

<img width="670" height="239" alt="root cause 2" src="https://github.com/user-attachments/assets/224c0a7f-5e9f-4add-adce-f42d9cd18bb5" />

#### Over-Reliance on Third-Party OTAs
Booking.com generates the largest share of reservations, while the Direct Website lags behind. Because third-party OTAs charge commission fees on every booking, we keep less profit from each stay even when total sales go up.

<img width="688" height="237" alt="root cause 3" src="https://github.com/user-attachments/assets/beb20523-2b3a-4395-a1d9-540a30644d33" />

#### Concentration in Lower-Rate Standard Rooms
Standard Queen and Deluxe King account for over two-thirds of total volume, while higher-ADR rooms like the Executive Penthouse and Family Suite see minimal bookings, which limits how much we earn per guest.

## Key Insights 
#### Overall Revenue & Occupancy Gap
Across 2024–2025 and 2025–2026, the property recorded 2,968 total bookings and ₱25.14M in total revenue (₱25,143,552.28), while overall occupancy sits at 65%—showing solid baseline demand alongside room capacity that can still be captured.

#### Steady Year-Over-Year Revenue Growth
Annual revenue rose by roughly 7%, from ₱12,130K in 2024–2025 to ₱13,013K in 2025–2026, showing positive top-line momentum even with low overall occupancy.

<img width="263" height="182" alt="key insight guest type" src="https://github.com/user-attachments/assets/baad7a58-8c1d-4fad-8af6-169bab573eff" />

#### Strong Seasonality Driven by Foreign Guests
Monthly room nights peak around December and dip in September–October. On the Guest Type donut chart (excluding Unknown), Local guests represent 64% (1.82K) and Foreign guests represent 36% (1.03K) of the 2.8K segmented total.  Local guests stay much more consistent year-round.

#### Heavy Reliance on Third-Party OTAs
Booking.com is the #1 booking platform overall (750 bookings), followed by Agoda (654). Together, third-party OTAs and non-direct channels generate far more volume than the Direct Website (499), leaving profit margins exposed to commission fees.

#### Volume vs. High-ADR Room Mix
Standard Queen and Deluxe King drive over two-thirds of total booking volume and over half of total revenue, despite having the lowest Average Daily Rates. Meanwhile, Executive Penthouse and Family Suite command the highest nightly rates at lower booking volume.

## Actionable Recommendations

<img width="462" height="230" alt="reco direct website" src="https://github.com/user-attachments/assets/e88497d0-a725-4621-a64c-0f260a9d0392" />

#### Shift Demand Toward Direct Website Bookings
Launch exclusive direct-booking perks (complimentary breakfast, flexible check-in/out, or a 10% returning-guest discount) on the Direct Website to increase direct website bookings from 17% to at least 30% and reduce OTA commission fees, within the next 12 months (by the end of 2026–2027).

<img width="1004" height="284" alt="reco locals" src="https://github.com/user-attachments/assets/07919f64-d1a2-4e49-ab29-36faac171cfb" />

#### Run Local Promos During September–October
Launch targeted weekend and staycation packages for local guests in September and October to increase room nights during the slow season by 15%–20% and help push annual occupancy from 65% toward 70%+, measured at the end of October 2027.

<img width="685" height="237" alt="reco peal upgrades" src="https://github.com/user-attachments/assets/b3ed151c-2df6-408d-8616-9b2ccf90e1e8" />

#### Offer Easy Room Upgrades Before Check-in during Busy Months
Send automated pre-check-in upgrade offers (discounted step-ups from Standard Queen and Deluxe King into Premier Ocean View, Family Suite, or Executive Penthouse) to convert at least 10% of standard-room bookings into higher-tier rooms during December–March (peak season 2026–2027).

<img width="688" height="237" alt="root cause 3" src="https://github.com/user-attachments/assets/8ad22112-a7ba-4b3d-b9d1-ba11b12b4cb2" />

#### Grow Smaller Booking Channels (Expedia, Corporate, Walk-In, Airbnb)
Standardize pricing, update listings, and roll out midweek corporate/long-stay packages on Expedia, Corporate, Walk-In, and Airbnb to boost secondary-channel bookings by 15% and rely less on Booking.com and Agoda within 6 to 12 months.


