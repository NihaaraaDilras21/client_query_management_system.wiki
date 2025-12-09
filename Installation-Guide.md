# ⚙️ Installation Guide

Follow the steps below to install and set up the **Client Query Management System** on your machine.

---

## 📥 1. Install Python
Download and install Python from:

https://www.python.org/downloads/

Make sure to check ✔ **“Add Python to PATH”** during installation.

---

## 🗄️ 2. Install MySQL Server & MySQL Workbench
Download from:

https://dev.mysql.com/downloads/

During installation, choose:

- **Configuration Type:** Development Machine  
- **Authentication Method:** Use Strong Password Encryption  
- **Windows Service:** Enable, Run as Standard System Account  

Set your MySQL root password when asked.

---

## 📦 3. Create Project Folder

```bash
mkdir query_management_system
cd query_management_system
```

---

## 🌱 4. Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

### Windows:
```bash
venv\Scripts\activate
```

---

## 📚 5. Install Dependencies

Make sure `requirements.txt` exists, then run:

```bash
pip install -r requirements.txt
```

Required packages include:

```
streamlit
mysql-connector-python
pandas
plotly
```

---

## 🗃️ 6. Configure MySQL Database

Open **MySQL Workbench** and run the schema:

```sql
CREATE DATABASE client_query_system;
USE client_query_system;
```

Create tables:

```sql
CREATE TABLE clients (
    client_id INT AUTO_INCREMENT PRIMARY KEY,
    client_name VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(50)
);

CREATE TABLE services (
    service_id INT AUTO_INCREMENT PRIMARY KEY,
    service_name VARCHAR(255),
    description TEXT
);

CREATE TABLE queries (
    query_id INT AUTO_INCREMENT PRIMARY KEY,
    client_id INT,
    service_id INT,
    query_text TEXT,
    status VARCHAR(50) DEFAULT 'Pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (client_id) REFERENCES clients(client_id),
    FOREIGN KEY (service_id) REFERENCES services(service_id)
);
```

---

## 📤 7. (Optional) Load Dataset

If using the mentor’s CSV dataset:

```bash
python load_dataset.py
```

This will automatically insert:

- Clients  
- Services  
- Queries  

Into the database.

---

## ▶️ 8. Run the Application

Activate virtual environment:

```bash
venv\Scripts\activate
```

Start Streamlit:

```bash
streamlit run app.py
```

App will open at:

```
http://localhost:8501
```

---

## 🎉 You’re All Set!

Your Client Query Management System is now installed and ready to use.
