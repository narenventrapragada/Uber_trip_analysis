
# 🚖 Uber Trip Analysis Dashboard – Power BI  

## 📌 Project Overview  
This project focuses on analyzing **Uber trip data** using **Power BI** to uncover insights related to bookings, revenue, customer behavior, and trip patterns. The dashboard provides a **comprehensive overview**, **time-based analysis**, and **detailed transaction-level insights**, helping stakeholders make data-driven decisions.  

---

## 🎯 Objectives  
- To analyze Uber trip bookings across different payment methods, vehicle types, and locations.  
- To measure **key business metrics** such as total bookings, revenue, average booking value, and trip distance.  
- To study **daily and hourly booking trends** and identify peak demand times.  
- To evaluate **customer preferences** regarding payment methods, trip timings, and vehicle categories.  

---

## 📊 Key Insights  
### 1. **Overview Analysis**  
- **Total Bookings:** 103.7K  
- **Total Booking Amount:** $1.6M  
- **Average Booking Value:** $15  
- **Average Trip Distance:** 3 miles  
- **Average Trip Time:** 16 minutes  
- **Total Trip Distance:** 349K miles  

**Breakdowns:**  
- **Payment Types:** Majority via Google Pay (67%), followed by Cash (32%).  
- **Trip Types:** Night trips (65%) were higher than day trips (35%).  
- **Vehicle Preference:** UberX had the highest bookings (38K+), followed by Uber Comfort and Uber Black.  
- **Top Locations:** Most frequent pickup – *Penn Station/Madison Sq West*, Most frequent drop-off – *Upper East Side North*.  

---

### 2. **Time Analysis**  
- **Hourly Trends:** Bookings peak between **9 AM – 6 PM**, with demand dropping at night.  
- **Day-wise Trends:** Highest bookings on **Sundays (19.2K)** and Saturdays (18.7K), showing weekend demand spikes.  
- **Heatmap:** Clear demand patterns across weekdays and weekends with busiest hours in late mornings and afternoons.  

---

### 3. **Detailed Analysis**  
- Detailed transactional view with fields:  
  - **Trip ID, Pickup Date, Vehicle, Payment Type, Passenger Count, Trip Distance, Booking Amount, Location**  
- Enables granular drill-down for operational and financial insights.  

---

## 🛠️ Tools & Technologies  
- **Data Source:** Uber trip dataset (cleaned & transformed)  
- **ETL Process:** Data loaded into Bronze (raw) layer, cleaned & transformed into Silver layer.  
- **Visualization:** Microsoft Power BI  
- **Data Modeling:** Relationships between trips, vehicles, payment methods, and locations.  

---

## 📈 Dashboard Features  
✔️ KPI Cards (Total Bookings, Revenue, Avg Trip Distance/Time)  
✔️ Donut Charts (Payment Type, Trip Type)  
✔️ Line Charts (Daily Bookings, Pickup Time Trends)  
✔️ Heatmap (Bookings by Hour & Day)  
✔️ Bar Charts (Bookings by Location & Vehicle Preference)  
✔️ Detailed Data Table with Filters  

---

## 🚀 How to Use  
1. Open the **Power BI file (.pbix)** or view the published report (if available).  
2. Navigate through the **3 dashboard pages**:  
   - **Overview Analysis** – Summary of key metrics.  
   - **Time Analysis** – Hourly and daily booking trends.  
   - **Details** – Transaction-level view.  
3. Apply filters (Date, City) to customize the analysis.  

---

## 📂 Project Structure  
```
Uber-Trip-Analysis/
│-- Data/             # Raw and cleaned datasets
│-- Reports/          # Power BI dashboards
│-- Screenshots/      # Dashboard screenshots
│-- README.md         # Project documentation
```

---

## 📌 Key Learnings  
- Improved understanding of **ETL pipelines** (Bronze → Silver → Visualization).  
- Learned **data modeling** in Power BI for complex relationships.  
- Built **interactive dashboards** for business insights.  
- Gained experience in **analyzing time-series booking data**.  

---

## 🔮 Future Improvements  
- Incorporate **real-time data streaming** for live monitoring.  
- Add **forecasting models** for trip demand prediction.  
- Include **customer satisfaction/feedback data** for service quality analysis.  
- Extend analysis to **multiple cities** for comparative study.  

---

## 📷 Dashboard Preview  
### **Overview Analysis**  
![Overview Dashboard]([./Screenshots/Screenshot1.png](https://github.com/narenventrapragada/Uber_trip_analysis/blob/main/Screenshot%202025-09-09%20111149.png))  

### **Time Analysis**  
![Time Analysis]([./Screenshots/Screenshot2.png](https://github.com/narenventrapragada/Uber_trip_analysis/blob/main/Screenshot%202025-09-09%20111230.png))  

### **Details View**  
![Details]([./Screenshots/Screenshot3.png](https://github.com/narenventrapragada/Uber_trip_analysis/blob/main/Screenshot%202025-09-09%20111414.png))  

---

## 👨‍💻 Author  
**Naren Ventrapragada**  
- 📧 ventrapragadanaren@gmail.com  
