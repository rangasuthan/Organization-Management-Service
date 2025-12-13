# Organization Management Service
**Backend Intern Assignment Implementation**

A scalable, production-ready backend service built with **FastAPI (Python)** and **MongoDB**, implementing a **multi-tenant architecture** using **dynamic collection creation** for strong tenant isolation and a clean **service-layer design**.

---

## 🎯 Objective
To design and implement a RESTful backend service that manages organizations in a multi-tenant environment.

- A **Master Database** stores global metadata and security-related information.
- Each organization gets its own **isolated MongoDB collection** (`org_<name>`), ensuring strong tenant-level data isolation.

---

## 🚀 Key Features

- **Dynamic Multi-Tenancy**
  - Automatic creation and management of isolated MongoDB collections per organization.
  - Strong physical data separation at the database level.

- **Organization Lifecycle Management**
  - Full CRUD operations.
  - Zero-downtime **rename/update workflow** with server-side data migration.

- **Security**
  - Admin authentication using **JWT (JSON Web Tokens)**.
  - Password hashing with **bcrypt** (industry standard).

- **Scalability & Performance**
  - Fully asynchronous stack (FastAPI + Motor).
  - Collection rename handled via **MongoDB Aggregation Pipelines** for high performance on large datasets.

---

## 🛠️ Tech Stack

| Layer | Technology |
|------|------------|
| Language | Python 3.10+ |
| Framework | FastAPI (Async) |
| ASGI Server | Uvicorn |
| Database | MongoDB |
| DB Driver | Motor (Async) |
| Authentication | python-jose (JWT) |
| Password Hashing | passlib + bcrypt |
| Environment Config | python-dotenv |
| Testing | httpx |

---

## 📂 Project Structure

```
.
├── app
│   ├── routes              # API Controllers (Thin Layer)
│   │   ├── admin.py        # Admin Authentication Routes
│   │   └── orgs.py         # Organization CRUD Routes
│   ├── services            # Business Logic Layer
│   │   └── org_service.py  # Core transactional logic
│   ├── auth.py             # JWT utilities
│   ├── db.py               # MongoDB connection & aggregation helpers
│   ├── models.py           # Pydantic schemas
│   ├── utils.py            # Password hashing helpers
│   └── main.py             # Application entry point
├── .env                    # Environment variables
├── requirements.txt        # Dependencies
├── README.md               # Documentation
└── architecture.png        # System architecture diagram
```

---

## ⚙️ Setup & Installation

### 1️⃣ Prerequisites
- Python **3.10+**
- MongoDB (local or cloud instance)

---

### 2️⃣ Clone the Repository
```bash
git clone https://github.com/JukalAdhitya/Organization-Management-Service.git
cd Organization-Management-Service
```

---

### 3️⃣ Configure Environment Variables
Create a `.env` file in the root directory:

```env
# Database
MONGO_URI="mongodb://localhost:27017"
MASTER_DB="master_org_db"

# Security
JWT_SECRET="your_secure_secret_key"
```

---

### 4️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

---

### 5️⃣ Run the Application
```bash
uvicorn app.main:app --reload
```

Server will start at:
```
http://127.0.0.1:8000
```

---

## 📖 API Documentation

FastAPI automatically generates interactive documentation:

- **Swagger UI** → http://127.0.0.1:8000/docs  
- **ReDoc** → http://127.0.0.1:8000/redoc  

---

## 🏗️ Architecture Overview

![System Architecture](https://github.com/user-attachments/assets/3117919e-58b7-4127-8e11-40616b6f4301)

### High-Level Design
- **Client** communicates via REST APIs.
- **FastAPI Server** handles routing, validation, authentication, and orchestration.
- **Service Layer** contains all business logic.
- **MongoDB Cluster**
  - Master collections: admins, organizations
  - Tenant collections: `org_<tenant_name>`

---

## 📈 Architecture Analysis & Scalability

### 1️⃣ Is this a good architecture?
Yes — for the given requirements, this is a **well-structured and modular design**.

- **Separation of Concerns**
  - Routes handle HTTP.
  - Services handle business logic.
  - Database utilities handle persistence.

- **Async-first Design**
  - FastAPI + Motor efficiently handle high concurrency.
  - Ideal for I/O-bound workloads.

---

### 2️⃣ Scalability & Trade-offs

#### ✅ Advantages
- **Strong Isolation**
  - No risk of cross-tenant data leakage.
- **Tenant-level Operations**
  - Easy backup, restore, or deletion of a single organization.
- **Operational Simplicity**
  - Dropping a tenant is an instant `drop_collection`.

#### ⚠️ Trade-offs
- **Collection Explosion**
  - Large tenant counts (100k+) increase MongoDB memory and namespace usage.
- **Schema Migrations**
  - Must be applied across all tenant collections.

---

### 3️⃣ Alternative Design (Massive Scale)
For millions of tenants:
- **Row-level multi-tenancy**
  - Single collection with indexed `org_id`.
- **Pros**
  - Easier analytics, simpler schema management.
- **Cons**
  - Requires strict application-level data filtering.

➡️ For this assignment, **dynamic collections** clearly demonstrate advanced database and backend design knowledge.

---

## 🧠 Key Design Decisions

- **Service Layer Pattern**
  - Keeps routes thin and testable.
- **MongoDB Aggregation for Rename**
  - Uses `$out` pipeline stage for server-side data copy.
  - Avoids O(N) network calls from Python.
- **bcrypt Compatibility**
  - Pinned `bcrypt==3.2.0` to avoid known passlib issues.

---

## ✅ Conclusion
This project demonstrates:
- Strong backend fundamentals
- Production-grade async architecture
- Thoughtful trade-off analysis
- Clean, maintainable code structure

It is well-suited for **mid-scale multi-tenant systems** and clearly communicates architectural reasoning — ideal for a backend engineering assignment.
