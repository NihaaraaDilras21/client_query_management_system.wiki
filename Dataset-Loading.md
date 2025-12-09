# 📤 Dataset Loading

This project includes a synthetic dataset provided by the mentor.  
It contains **clients, services, and queries** used for testing and analytics.

The dataset file included in the project:

```
synthetic_client_queries.csv
```

To automate dataset import, the project includes a script:

```
load_dataset.py
```

---

## 📌 What the Script Does

When you run the dataset loader:

✔ Reads the CSV file  
✔ Inserts **unique clients** into the `clients` table  
✔ Inserts **unique services** into the `services` table  
✔ Inserts **queries** into the `queries` table  
✔ Ensures **no duplicates** are inserted  
✔ Automatically fills timestamps  

---

## ▶️ How to Run the Loader

Activate your virtual environment:

```
venv\Scripts\activate
```

Then run:

```
python load_dataset.py
```

---

## 📍 CSV Format (Expected Columns)

Your CSV must contain these columns:

```
client_name
email
phone
service_name
description
query_text
status
created_at
```

If the dataset has additional or missing columns, update `load_dataset.py` accordingly.

---

## 📝 Notes

- Run the loader **only once**, unless you intentionally want to reload the dataset.
- If the CSV is large, loading may take 10–20 seconds.
- If MySQL connection fails, check your credentials in `db.py`.

---

## ✔ Example Output After Running

You will see messages like:

```
✔ Inserted 120 clients
✔ Inserted 15 services
✔ Inserted 5200 queries
🎉 Dataset loading completed!
```

Your database is now populated with sample data for analytics and dashboard testing.
