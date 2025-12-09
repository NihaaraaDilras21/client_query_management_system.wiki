# 🏗️ System Architecture

The **Client Query Management System** follows a simple and clean architecture using:

- **Streamlit** → Frontend UI  
- **Python** → Backend logic  
- **MySQL** → Database storage  
- **Plotly** → Charts & visualizations  

---

## 📌 High-Level Architecture

User → Streamlit Interface → Python Backend → MySQL Database


The flow works like this:

1. **User interacts with the Streamlit UI**
   - Adds clients
   - Logs queries
   - Views analytics

2. **Streamlit sends the inputs to Python backend**
   - app.py handles UI and logic  
   - db.py handles database operations

3. **Python backend communicates with MySQL**
   - Executes SQL queries  
   - Inserts, updates, or fetches data

4. **Results return to Streamlit**
   - Displayed in tables  
   - Shown in charts (Plotly)

---

## 🗂️ Code Components

### **1. app.py**
- Main Streamlit application  
- Handles:
  - Page navigation
  - Client input
  - Query submission
  - Service management
  - Analytics dashboard

### **2. db.py**
- Handles all database operations  
- Functions include:
  - add_client()
  - add_service()
  - add_query()
  - resolve_query()
  - delete_query()
  - get_queries(), get_clients(), get_services()
  - analytics functions (counts, trends)

### **3. load_dataset.py**
- Loads the mentor-provided CSV into MySQL  
- Ensures no duplicate inserts  
- Reads, cleans, and inserts client, service, and query data

---

## 🗄️ Database Layer

The MySQL database contains 3 main tables:

- **clients**
- **services**
- **queries**

(See the next wiki page — *Database Schema*)

---

## 📊 Analytics Layer

The dashboard uses:

- **Plotly Pie Chart** → Query status distribution  
- **Plotly Bar Chart** → Queries per service  
- **Plotly Line Chart** → Daily query trends  
- **Streamlit Metrics** → KPIs (Total, Pending, Resolved, Closed)

---

## 🧩 Architecture Summary

| Layer | Technology | Purpose |
|------|------------|---------|
| Frontend | Streamlit | User interface, forms, dashboards |
| Backend | Python | App logic, validation |
| Database | MySQL | Data storage & retrieval |
| Visualization | Plotly | Interactive graphs |
| Utility | Pandas | CSV reading, data handling |

---

## 🚀 Benefits of This Architecture

- Simple and easy to extend  
- Clean separation of UI, logic, and storage  
- SQL-based structured dataset  
- Scalable for more modules  
- Ideal for production deployment later  

