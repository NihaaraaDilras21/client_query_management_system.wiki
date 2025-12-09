# 📊 Database Schema

The **Client Query Management System** uses a MySQL database with **three main tables**:

1. `clients`
2. `services`
3. `queries`

These tables are linked using **foreign keys** to maintain data integrity.

---

## 🗂️ Table: `clients`

Stores basic client information.

| Column Name   | Type            | Description |
|---------------|-----------------|-------------|
| client_id     | INT (PK)        | Auto-increment unique ID |
| client_name   | VARCHAR(255)    | Name of the client |
| email         | VARCHAR(255)    | Client email address |
| phone         | VARCHAR(50)     | Phone number |

---

## 🛠️ Table: `services`

Stores all services provided by the organization.

| Column Name     | Type           | Description |
|-----------------|----------------|-------------|
| service_id      | INT (PK)       | Auto-increment unique ID |
| service_name    | VARCHAR(255)   | Name of the service |
| description     | TEXT           | Service description |

---

## ❗ Table: `queries`

Stores client support queries.

| Column Name  | Type            | Description |
|--------------|-----------------|-------------|
| query_id     | INT (PK)        | Auto-increment unique ID |
| client_id    | INT (FK)        | References `clients.client_id` |
| service_id   | INT (FK)        | References `services.service_id` |
| query_text   | TEXT            | Detailed description of the issue |
| status       | VARCHAR(50)     | Default: Pending |
| created_at   | TIMESTAMP       | Time the query was created |

---

## 🔗 Relationships

- **One client → many queries**
- **One service → many queries**

A query must be linked to:
- exactly **one client**, and  
- exactly **one service**.

---

## 🧱 Full SQL Schema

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
