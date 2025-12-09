# 🧯 Troubleshooting

This page lists common issues you may face while running the **Client Query Management System** and how to fix them.

---

## ❌ Streamlit cannot connect to MySQL
**Error:**
mysql.connector.errors.InterfaceError: 2003: Can't connect to MySQL server

**Fix:**
- Ensure MySQL Server is running  
- Check credentials inside `db.py`:

host="localhost"
user="root"
password="nikkuy2k"
database="client_query_system"

- Restart MySQL Workbench or Windows Service if needed

---

## ❌ ModuleNotFoundError (Python dependency missing)

**Examples:**

ModuleNotFoundError: No module named 'mysql'
ModuleNotFoundError: No module named 'plotly'


**Fix:**
Install all dependencies again:

pip install -r requirements.txt


Make sure your virtual environment is activated:

venv\Scripts\activate


---

## ❌ Streamlit not found

Error:

streamlit: command not found


Fix:

pip install streamlit

---

## ❌ CSV does not load into MySQL

### Error 1:

FileNotFoundError: synthetic_client_queries.csv not found


**Fix:**  
Ensure the CSV is in the same folder as the project and correctly named.

---

### Error 2:

Unknown column 'None' in 'field list'


**Fix:**  
Make sure CSV columns match exactly:

client_name, service_name, query_text, status, created_at


Run dataset loader again:

python load_dataset.py

---

## ❌ MySQL Authentication Problems

### Error:

Authentication plugin 'caching_sha2_password' is not supported


**Fix:**  
Change authentication method to **Legacy** OR install latest MySQL Connector:

pip install mysql-connector-python --upgrade


---

## ❌ Query page shows empty dropdowns

### Reason:
You must add **clients** and **services** first.

Fix:
1. Go to **Add Client** → Add at least one client  
2. Go to **Manage Services** → Add at least one service  

Then try **Add Query** again.

---

## ❌ Dashboard Charts Not Showing

### Possible fixes:
- Ensure there is at least **one query** in the database  
- Ensure Plotly is installed:

pip install plotly


---

## ❌ Streamlit auto refreshes but changes do not appear

Fix:
- Clear cache:

streamlit cache clear

- Restart Streamlit:

streamlit run app.py

---

## ❌ PermissionError when loading dataset (Windows)

Example:

PermissionError: [Errno 13]


Fix:
- Ensure CSV file is not open in Excel  
- Run terminal **as Administrator**

---

## ❌ Git or VS Code issues when pushing to GitHub

If Git is not recognized:

git : command not found


Fix:
- Restart system after installing Git  
- Check Git installation:

git --version


## ✔ When in doubt
You may always restart these components:
- MySQL Server  
- VS Code  
- Streamlit app  
- Virtual environment  

This resolves 80% of issues.
