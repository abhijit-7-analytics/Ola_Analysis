# 🚖 OLA Ride Analysis — Power BI Dashboard Project

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow?style=flat-square&logo=powerbi)
![Domain](https://img.shields.io/badge/Domain-Ride%20Hailing-green?style=flat-square)
![Records](https://img.shields.io/badge/Records-40%2C539-blue?style=flat-square)
![Period](https://img.shields.io/badge/Period-July%202024-orange?style=flat-square)

---

## 📌 Project Overview

A comprehensive **Business Intelligence & Data Analytics** project built on 40,539 Ola ride booking records from July 2024. The project transforms raw operational CSV data into a professional, interactive 5-page Power BI dashboard — covering booking performance, vehicle analysis, revenue distribution, cancellation root causes, and service quality ratings.

This project simulates a real-world analytics engagement at a ride-hailing company, following the complete BI lifecycle from data ingestion to stakeholder-ready insight communication.

---

## 🗂 Repository Structure

```
OLA-Ride-Analysis/
│
├── 📊 OLA_RIDE_ANALYSIS.pbix          # Power BI Dashboard File (5 pages)
├── 📄 Ola_Booking_40000.csv           # Source dataset (40,539 records)
├── 📋 OLA_Ride_Analysis_Case_Study.pdf # Full 15-page case study report
├── 📸 Screenshots/
│   ├── 01_Overall_Dashboard.png
│   ├── 02_Vehicle_Type_Dashboard.png
│   ├── 03_Revenue_Dashboard.png
│   ├── 04_Cancellation_Dashboard.png
│   └── 05_Ratings_Dashboard.png
└── 📖 README.md                        # This file
```

---

## 📊 Dataset Overview

| Attribute | Details |
|-----------|---------|
| **File** | `Ola_Booking_40000.csv` |
| **Total Records** | 40,539 bookings |
| **Analysis Period** | 01 July 2024 – 30 July 2024 |
| **Total Booking Value** | INR 14 Million |
| **Vehicle Types** | Prime Sedan, Prime SUV, Prime Plus, Mini, Auto, Bike, E-Bike |
| **Booking Statuses** | Success, Canceled by Driver, Canceled by Customer, Driver Not Found |
| **Payment Methods** | Cash, UPI, Credit Card, Debit Card |

### Key Columns
- `Booking_ID` — Unique ride identifier
- `Date` — Booking date (July 2024)
- `Vehicle_Type` — Category of vehicle booked
- `Booking_Status` — Final status of the booking
- `Booking_Value` — INR value of the booking
- `Distance` — Trip distance in kilometres
- `Payment_Method` — Mode of payment used
- `Customer_ID` — Anonymised customer identifier
- `Customer_Rating` — Rating given by customer (1–5)
- `Driver_Rating` — Rating given by driver (1–5)
- `Canceled_Rides_by_Customer` — Reason if customer cancelled
- `Canceled_Rides_by_Driver` — Reason if driver cancelled

---

## 🛠 Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Dashboard development, data modelling, interactive reports |
| **Power Query (M Language)** | Data transformation, type casting, date parsing, null handling |
| **DAX (Data Analysis Expressions)** | Calculated measures: KPIs, rates, averages, time intelligence |
| **Microsoft Excel / CSV** | Source data format and initial validation |

---

## 📐 Dashboard Architecture — 5 Pages

### Page 1 — Overall
> High-level monthly performance summary

- **KPI Cards**: Total Bookings (40.54K), Total Booking Value (14M)
- **Pie Chart**: Booking Status Breakdown (Success 62.18%, Canceled by Driver 17.79%, Canceled by Customer 10.06%, Driver Not Found 9.97%)
- **Line Chart**: Ride Volume Over Time (daily booking counts, July 1–30)
- **Slicer**: Date range slider

### Page 2 — Vehicle Type
> Vehicle category performance comparison

- **Matrix Table**: 7 vehicle types × 4 metrics
  - Total Booking Value | Success Booking Value | Avg. Distance Travelled | Total Distance Travelled

### Page 3 — Revenue
> Revenue stream and customer value analysis

- **Bar Chart**: Revenue by Payment Method (Cash ~7.5M | UPI ~5.2M | Credit Card ~0.9M | Debit Card ~0.4M)
- **Daily Bar Chart**: Revenue trend across all 30 days of July
- **Top 5 Customers Table**: Customer IDs ranked by Total Booking Value

### Page 4 — Cancellation
> Cancellation root cause identification

- **KPI Cards**: Total Bookings | Succeeded Bookings | Canceled Bookings | Cancellation Rate
- **Pie Chart 1**: Cancel Rides By Customer (5 reasons)
- **Pie Chart 2**: Cancel Rides By Driver (4 reasons)

### Page 5 — Ratings
> Service quality and satisfaction benchmarking

- **Customer Ratings Grid**: Avg. rating per vehicle type
- **Driver Ratings Grid**: Avg. rating per vehicle type

---

## 📈 Key Metrics At A Glance

| Metric | Value |
|--------|-------|
| Total Bookings | 40,539 |
| Total Booking Value | INR 14M |
| Successful Bookings | 25,207 (62.18%) |
| Canceled Bookings | 15,332 (27.85%) |
| Driver Not Found | ~4,040 (9.97%) |
| Top Vehicle (Revenue) | Prime Sedan — INR 3.28M |
| Top Payment Method | Cash — ~53% of revenue |
| Avg. Customer Rating | ~3.99 across all vehicles |
| Avg. Driver Rating | ~4.00 across all vehicles |
| Top Customer Value | CID792698 — INR 4,457 |

---

## 💡 Key Business Insights

1. **🔴 Cancellation is the #1 revenue leak** — 27.85% rate = ~INR 5.4M lost monthly
2. **⚠️ Driver manipulation** — 'Driver asked to cancel' accounts for 25.94% of customer cancellations (platform trust issue)
3. **💵 Cash dominance** — 53% of revenue in cash; UPI at 37% presents a digital shift opportunity
4. **🚗 Prime Sedan leads** — Highest booking value (INR 3.28M) and highest success booking value (INR 2.05M)
5. **🛺 Auto = high frequency, short distance** — Average 10.01 km but still INR 3.13M monthly value
6. **⭐ Ratings mask real issues** — Narrow 3.98–4.02 range suggests rating system needs redesign
7. **📉 Revenue is stable, not growing** — Flat daily trend signals need for active demand stimulation

---

## 💼 Business Impact Summary

| Area | Estimated Monthly Impact |
|------|--------------------------|
| Cancellation reduction (5% improvement) | +INR 1.0M revenue recovery |
| UPI incentivisation (10% cash→UPI shift) | -INR 200–400K cash-handling cost |
| AC quality enforcement | -600 cancellations/month |
| VIP customer retention | +INR 50–80K churn prevention |
| E-Bike fleet expansion signal | Long-term ESG + revenue diversification |
| **Total Estimated Impact** | **INR 1.5–2.5M/month** |

---

## 🔄 DAX Measures Used

```dax
-- Total Bookings
Total Bookings = COUNT(OLA[Booking_ID])

-- Success Rate
Success Rate = 
DIVIDE(
    COUNTROWS(FILTER(OLA, OLA[Booking_Status] = "Success")),
    [Total Bookings],
    0
) * 100

-- Cancellation Rate
Cancellation Rate = 
DIVIDE(
    COUNTROWS(FILTER(OLA, OLA[Booking_Status] IN {"Canceled by Driver", "Canceled by Customer"})),
    [Total Bookings],
    0
) * 100

-- Total Booking Value
Total Booking Value = SUM(OLA[Booking_Value])

-- Average Customer Rating
Avg Customer Rating = AVERAGE(OLA[Customer_Rating])
```

---

## 🏗 How to Open the Dashboard

1. **Install** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. **Clone / download** this repository
3. **Open** `OLA_RIDE_ANALYSIS.pbix` in Power BI Desktop
4. If prompted about data source, click **Transform Data** → update the file path to point to `Ola_Booking_40000.csv` on your machine
5. Click **Refresh** to reload the data
6. Navigate between pages using the left sidebar tabs

---

## 📋 Recommendations

### Immediate (0–30 Days)
- [ ] Penalise drivers who ask customers to cancel via log-matching detection
- [ ] Launch AC verification drive for all Prime vehicle category drivers
- [ ] Run UPI cashback promotion (INR 10 off/ride) to reduce cash dependency
- [ ] Initiate VIP outreach for top 500 customers by booking value

### Short-Term (30–90 Days)
- [ ] Redesign rating flow with specific dissatisfaction sub-categories
- [ ] Build supply-gap heatmap for "Driver Not Found" zones
- [ ] Improve address pin accuracy in booking UI
- [ ] Create driver health policy for coughing/overcrowding incidents

### Strategic (90–180 Days)
- [ ] Build predictive cancellation risk model using Driver ID + zone + time features
- [ ] Plan E-Bike fleet expansion for high-Auto-demand short-trip corridors
- [ ] Build real-time cancellation monitoring for operations control room
- [ ] Pilot Prime Sedan monthly subscription based on high-value customer data

---

## 📸 Dashboard Previews

| Page | Preview |
|------|---------|
| Overall | See `Screenshots/01_Overall_Dashboard.png` |
| Vehicle Type | See `Screenshots/02_Vehicle_Type_Dashboard.png` |
| Revenue | See `Screenshots/03_Revenue_Dashboard.png` |
| Cancellation | See `Screenshots/04_Cancellation_Dashboard.png` |
| Ratings | See `Screenshots/05_Ratings_Dashboard.png` |

---

## 🎓 Skills Demonstrated

- ✅ Power BI Dashboard Design (multi-page, branded)
- ✅ DAX Measure Development (KPIs, rates, time intelligence)
- ✅ Power Query Data Transformation (M Language)
- ✅ Data Modelling (star schema, date table)
- ✅ Business Insight Communication
- ✅ Root Cause Analysis (cancellation decomposition)
- ✅ Customer Segmentation (Top-N analysis)
- ✅ Prescriptive Analytics (actionable recommendations)

---

## 👤 Author

**Data Analytics Portfolio Project**  
Domain: Urban Mobility / Ride-Hailing Analytics  
Stack: Power BI · DAX · Power Query · Excel/CSV  

---

## 📄 License

This project is for educational and portfolio purposes. The dataset is a simulated/anonymised version of ride-hailing booking data. No real customer or driver data is included.

---

*For the complete written analysis, business impact assessment, and real-world problem-solving methodology, refer to the accompanying `OLA_Ride_Analysis_Case_Study.pdf`.*
