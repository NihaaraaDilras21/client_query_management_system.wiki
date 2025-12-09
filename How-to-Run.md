# ▶️ How to Run the Application

Follow these steps to launch the Client Query Management System on your local machine.

---

## ✅ 1. Activate the Virtual Environment

Navigate to your project folder:

```bash
cd query_management_system
```

Activate the virtual environment (Windows):

```bash
venv\Scripts\activate
```

If successful, your terminal will show:

```
(venv)
```

---

## ✅ 2. Run the Streamlit Application

Start the app using:

```bash
streamlit run app.py
```

---

## ✅ 3. Open the Browser

Once Streamlit starts, it will show a message like:

```
Local URL: http://localhost:8501
```

Open that link in your browser.

You will now see:

- Sidebar navigation  
- Add Client page  
- Add Query page  
- View Queries  
- Manage Services  
- Resolve/Delete Queries  
- Analytics Dashboard  

---

## 🎉 Application is Now Running!

Make sure MySQL is running in the background.  
If the app fails to load, verify your database credentials in **db.py**:

```python
host="localhost"
user="root"
password="YOUR_PASSWORD"
database="client_query_system"
```

---

## 🔄 Stop the Application

To stop Streamlit, press:

```
CTRL + C
```

Your app will shut down safely.

