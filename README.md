# Smart City Bike Sharing Analysis Using Power BI

A Power BI project that analyses bike station data from several cities to understand station availability, demand and operating status.

**Prepared by:** Hariharakumar S.
**Project:** Data Analytics Module 2 Assignment: Data Transformation, Modeling and Visualization with Power BI

---

## Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Tools Used](#tools-used)
- [Data Model](#data-model)
- [Dashboard Pages](#dashboard-pages)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Project Files](#project-files)
- [How to Open the Project](#how-to-open-the-project)

---

## Project Overview

Public bike-sharing systems produce continuous data from many stations. This project cleans and models that data in Power BI and builds an interactive dashboard that shows how many bikes are available, which stations are in high demand, and which cities have closed stations.

## Dataset

One record per bike station, with these fields:

| Field | Meaning |
|---|---|
| Name, Address, Position | Station name, address and coordinates |
| Banking | Card payment or payment kiosk available |
| Bonus | Bonus reward station |
| Status | OPEN or CLOSED |
| Contract Name | City or bike-sharing contract |
| Bike Stands | Total dock capacity |
| Available Bike Stands | Empty docks |
| Available Bikes | Bikes ready to use |
| Last Update | Date and time of the record |

The prepared data covers 2,856 stations in 25 cities and contracts, with update dates from 2022 to 2025.

## Tools Used

- Microsoft Excel: headings standardised with the PROPER function
- Power Query: data cleaning and transformation
- Power BI: data model, DAX measures and dashboard

## Data Model

| Table | Role |
|---|---|
| Bikestation_DB | Fact table with capacity, available bikes, empty docks, status and demand level |
| Bikestation_Location | Station location details, linked through Station_Key |
| Calendar | Date, month, quarter and year |
| Measure Table | All DAX measures |

Calculated columns: **Availability Ratio** (available bikes divided by dock capacity) and **Demand Level** (High at 0.40 or below, Mid up to 0.80, Low above). Bikes above dock capacity are capped at capacity.

## Dashboard Pages

| Page | What it shows |
|---|---|
|<img width="1327" height="742" alt="Network Overview" src="https://github.com/user-attachments/assets/78d95165-cb07-4d1f-ac31-3b7572606092" />|
| Network Overview | Station, bike and capacity totals, stations per city, capacity by city, demand levels, highest and lowest availability cities |
|<img width="1330" height="742" alt="Demand and Availability" src="https://github.com/user-attachments/assets/c46d958c-1001-4323-b2f1-738ac6a835d9" />|
| Demand Hotspots | High and low demand stations, map of stations by demand level, city table with closed stations and availability |
|<img width="1332" height="742" alt="Trend   Features" src="https://github.com/user-attachments/assets/c361e8be-5474-42fd-b1a0-e3eaba3fc073" />|
| Trends and Features | Availability by year, availability by card payment and bonus reward, bikes versus dock capacity by city |

All pages have navigation buttons and filters for city, station status, quarter, year and demand level.

## Key Findings

| Measure | Value |
|---|---|
| Total stations | 2,856 |
| Open / closed stations | 2,650 / 206 |
| Bikes available / dock capacity | 23,171 / 57,263 |
| Network availability | 40.3% |
| High / Mid / Low demand stations | 1,745 / 775 / 336 |

- Highest availability: Jcdecauxbike (88.6%, 12 stations), Lund (54.6%), Ljubljana (50.6%).
- Lowest availability: Cergy-Pontoise (22.7%), Santander (23.1%), Rouen (24.5%).
- Availability by year: 34.9% (2022), 25.4% (2023), 28.9% (2024), 41.0% (2025). Most records are from 2025, so earlier years are indicative only.
- Many closed stations: Vilnius (36 of 37), Cergy-Pontoise (32 of 46), Rouen (18 of 28), Santander (12 of 18), Marseille (52 of 130).
- Bike shortage with stations open: Luxembourg and Creteil.

## Recommendations

1. Rebalance bikes toward High demand stations, starting with Luxembourg and Creteil.
2. Reopen or investigate closed stations in Vilnius, Cergy-Pontoise, Rouen, Santander and Marseille.
3. Share good practice from Lund, Ljubljana, Namur and Seville.
4. Improve data quality: one record per station, bikes never above capacity, regular snapshots across months and years.

## Project Files

| Item | Description |
|---|---|
| Power BI file (`.pbix`) | Data model, measures and the three-page dashboard |
| Excel data file (`.xlsx`) | Source data with standardised headings |
| One-page report (`.pdf` / `.docx`) | Summary of insights and recommendations |
| `Screenshots/` | Dashboard pages, data model, DAX and cleaning steps |
| `README.md` | This file |

## How to Open the Project

1. Install Power BI Desktop.
2. Open the `.pbix` file.
3. Use the navigation buttons at the top to move between pages and the filters on the left to explore the data.

## Note

The dataset has no revenue, distance or cost fields, so availability, demand level and station status were used as the performance measures.
