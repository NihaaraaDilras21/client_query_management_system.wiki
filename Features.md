# Features

The **Client Query Management System** provides a complete workflow for handling client records, services, and support queries.  
Below is the full list of system capabilities.

---

## 👨‍💼 Client Management

- Add new clients  
- Store client name, email, and phone  
- View a complete list of registered clients  
- Prevent duplicates via database indexing  
- Simple UI for easy data entry  

---

## 🛠️ Service Management

- Add new services offered by the organization  
- Store service name + description  
- View all services  
- Delete services when no longer needed  

---

## ❗ Query Management

Each query is linked to:
- A **client**
- A **service**
- A **query description**
- A **status** (default = *Pending*)

### Supported Actions:
- Add a new query  
- View all queries in a sortable table  
- Resolve a query (status → Resolved)  
- Delete a query  
- Automatically record query timestamps  

---

## 📊 Analytics Dashboard

Powered by **Plotly** visualizations inside Streamlit.

### 1. KPI Metrics
- Total queries  
- Pending queries  
- Resolved queries  
- Closed queries  

### 2. Pie Chart
Shows the **distribution of query statuses** (Pending / Resolved / Closed).

### 3. Bar Chart
Displays **query volume per service**, helping identify:
- Most demanded services  
- Workload patterns  

### 4. Line Chart
Shows **daily query trend**, enabling analysis of:
- Peak traffic days  
- Query fluctuations over time  

---

## 🔎 Additional Features

- MySQL-backed persistent storage  
- Streamlit UI (lightweight & fast)  
- Modular code structure (easy to maintain)  
- Dataset autoloading for testing/demo purposes  

---

## 🚀 Upcoming Enhancements (Optional)

- User authentication  
- Role-based dashboards  
- Email notifications  
- Advanced filtering/search  
- Export reports as PDF  
