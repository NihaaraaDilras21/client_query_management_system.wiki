# 📊 Analytics & Dashboards

The **Client Query Management System** includes a rich analytics dashboard powered by **Plotly**.  
These insights help teams understand performance, workload, and trends over time.

---

## 📌 Overview of Analytics Features

The dashboard provides:

- **KPI Summary Cards**
- **Pie Chart — Query Status Distribution**
- **Bar Chart — Queries per Service**
- **Line Chart — Daily Query Trend**

All charts update dynamically based on database content.

---

## 📈 1. KPI Summary

The top of the dashboard displays key metrics:

| Metric | Meaning |
|--------|---------|
| **Total Queries** | Total number of queries logged |
| **Pending** | Queries not yet resolved |
| **Resolved** | Queries marked as resolved |
| **Closed** | Queries manually closed/removed |

These KPIs help managers quickly understand:

- Current workload  
- Team efficiency  
- Overall system usage  

---

## 🥧 2. Pie Chart — Query Status Distribution

This chart shows how all queries are divided across statuses:

- Pending
- Resolved
- Closed

Useful for:

- Checking performance bottlenecks  
- Understanding backlog vs. completed tasks  

---

## 📊 3. Bar Chart — Queries per Service

Displays the number of queries submitted for each service.

Helps identify:

- Which service receives the most tickets  
- Which service needs more staffing  
- Customer interest patterns  

---

## 📉 4. Line Chart — Daily Query Trend

Shows how many queries are created on each day.

You can understand:

- Workload spikes  
- Patterns in user behavior  
- Week/day trends  

---

## 📌 Behind the Scenes: Functions Used

The dashboard uses these functions from `db.py`:

- `get_query_counts()`  
- `get_queries_per_service()`  
- `get_daily_query_trend()`

Each function returns structured data used to construct the charts.

---

## ⭐ Importance of Analytics

Analytics helps teams:

- Make data-driven decisions  
- Improve service delivery  
- Track performance over time  
- Allocate staff efficiently  

---

## ✅ Summary

The Analytics Dashboard transforms raw data into valuable insights.  
It is simple, clean, and highly extensible — you can add more charts anytime.

