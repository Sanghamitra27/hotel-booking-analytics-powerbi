# 🏨 Hotel Booking Analytics

An interactive Power BI dashboard for analyzing hotel bookings, revenue, cancellations, customers and room demand. It provides KPIs, slicers, charts and detailed booking insights to support data-driven business decisions. Tools: Power BI, Power Query, DAX

---

## 📌 Project Overview

**Hotel Booking Analytics** is a Business Intelligence project developed using Microsoft Power BI.

The purpose of this project is to transform hotel reservation data into meaningful and interactive business insights.

The dashboard provides analysis of:

- 📦 Total Bookings
- 💰 Total Revenue
- ❌ Cancelled Bookings and Cancellation Rate
- 💵 Average Daily Rate (ADR)
- 🛏️ Average Stay
- ⏳ Average Lead Time
- 🔁 Repeat Guest %
- 🏨 City Hotel vs Resort Hotel
- 🛒 Market Segment Performance
- 👥 Customer Type and Guest Type
- 💳 Deposit Type
- 🚪 Room Type Demand
- 🌎 Country-wise Filtering
- 📈 Monthly Booking and Cancellation Trends

The project demonstrates the Business Intelligence workflow:

**Data → Data Cleaning → Data Modeling → DAX → Visualization → Dashboard → Business Insights**

---

## 🎯 Project Objectives

- Monitor total bookings and total revenue.
- Track cancellation volume and cancellation rate.
- Compare bookings and revenue across hotels.
- Understand booking contribution by market segment and customer type.
- Analyze cancellations by deposit type, customer type and lead time.
- Review ADR, average stay and room-type demand.
- Explore monthly and yearly trends.
- Provide interactive filters for focused analysis.

---

## 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|---|---|
| **Microsoft Power BI** | Dashboard development and visualization |
| **Power Query** | Data preparation |
| **DAX** | Measures and business calculations |
| **Data Modeling** | Fact and dimension structure |
| **Power BI Visuals** | KPI cards, charts, tables and slicers |

---

## 📂 Dataset Information

The project uses a **fact and dimension data model**.

| Table | Used For |
|---|---|
| `Fact Booking` | Booking measures, customer type, guest type, reservation status, country, lead-time category |
| `Dim Calendar` | Year, Month-Year and Month Name |
| `Dim Hotel` | Hotel comparison |
| `Dim Channel` | Market segment and deposit type |
| `Dim Rooms` | Reserved room type |

---

## 🗂️ Data Model

The project follows a **star-schema-style data model**.

```text
                  Dim Calendar
                       │
Dim Hotel ─────── Fact Booking ─────── Dim Channel
                       │
                   Dim Rooms
```

---

## 📊 Dashboards

### 1. Executive Hotel Performance
![Executive Hotel Performance](images/executive-hotel-performance.png)

### 2. Cancellation & Booking Analysis
![Cancellation and Booking Analysis](images/cancellation-booking-analysis.png)

### 3. Revenue, Room & Customer Analysis
![Revenue, Room and Customer Analysis](images/revenue-room-customer-analysis.png)

### 4. Hotel Booking and Revenue Analysis
![Hotel Booking and Revenue Analysis](images/hotel-booking-revenue-analysis.png)

---

## 📈 Key Metrics

| Metric | Value |
|---|---|
| Total Bookings | 119,390 |
| Total Revenue | 42.72M |
| Cancelled Bookings | 44,224 |
| Cancellation Rate | 37.04% |
| Average ADR | 101.83 |
| Average Stay | 3.43 |
| Average Lead Time | 104.01 |
| Repeat Guest % | 3.19% |

---

## 💡 Business Insights

- **City Hotel** earns more revenue than Resort Hotel, but also has a higher cancellation rate (about 42% vs 28%).
- **Online TA** is the largest market segment by both bookings and revenue.
- Bookings made **180+ days** ahead cancel far more often (about 57%).
- **Non Refund** bookings show a cancellation rate of about 99%, which is unusual and worth investigating.
- **Room type A** is by far the most reserved.
- **ADR peaks in August.**

---

## 👩‍💻 Author

**Sanghamitra Samantara**

GitHub: https://github.com/Sibanisanghamitra

*Project:* Hotel Booking Analytics  
*Technology:* Microsoft Power BI
