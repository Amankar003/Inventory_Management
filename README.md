# Inventory & Order Management System

A production-ready full-stack application for managing products, customers, and orders with real-time inventory tracking and automatic stock deduction.

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com)

**Live Demo:**
- Frontend: https://inventory-mgmt-frontend.vercel.app
- Backend API / Swagger Docs: https://inventory-mgmt-backend-1.onrender.com/docs

---

## Features

- **Product Management** — Create, update, delete, and list products with unique SKU enforcement
- **Customer Management** — Manage a customer directory with unique email validation
- **Order Processing** — Place orders with automatic stock availability checks and inventory deduction
- **Inventory Tracking** — Real-time stock levels with low-stock awareness
- **Dashboard** — Summary view of total products, customers, orders, and revenue
- **Responsive UI** — Mobile and desktop friendly interface built with React

---

## Tech Stack

| Layer       | Technology                          |
|-------------|--------------------------------------|
| Backend     | FastAPI, SQLAlchemy, Pydantic        |
| Frontend    | React, Vite, Axios                   |
| Database    | PostgreSQL                           |
| Container   | Docker, Docker Compose               |
| Deployment  | Render (backend), Vercel (frontend)  |

---

## Project Structure

```
├── backend/
│   ├── app/
│   │   ├── models/           # SQLAlchemy ORM models
│   │   │   ├── product.py
│   │   │   ├── customer.py
│   │   │   └── order.py
│   │   ├── schemas/          # Pydantic request/response schemas
│   │   │   ├── product.py
│   │   │   ├── customer.py
│   │   │   └── order.py
│   │   ├── routes/           # API route handlers
│   │   │   ├── products.py
│   │   │   ├── customers.py
│   │   │   └── orders.py
│   │   ├── config.py         # Environment variable configuration
│   │   ├── database.py       # Database session and connection setup
│   │   └── main.py           # FastAPI app entry point, CORS config
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ProductsPage.jsx
│   │   │   ├── CustomersPage.jsx
│   │   │   └── OrdersPage.jsx
│   │   ├── api.js            # Axios instance with base URL config
│   │   ├── App.jsx           # Root component with routing
│   │   └── index.css
│   ├── Dockerfile
│   ├── nginx.conf
│   └── .env.example
├── docker-compose.yml
└── README.md
```

---

## Database Schema

```
┌──────────────┐       ┌──────────────┐       ┌─────────────────┐       ┌──────────────┐
│  customers   │       │   orders     │       │   order_items   │       │   products   │
├──────────────┤       ├──────────────┤       ├─────────────────┤       ├──────────────┤
│ id (PK)      │◄──┐   │ id (PK)      │  ┌───►│ id (PK)         │  ┌───►│ id (PK)      │
│ name         │   └───│ customer_id  │  │    │ order_id (FK)   │  │    │ name         │
│ email (UQ)   │       │ total_amount │  │    │ product_id (FK) │──┘    │ sku (UQ)     │
│ phone        │       │ created_at   │──┘    │ quantity        │       │ price        │
│ created_at   │       └──────────────┘       │ unit_price      │       │ stock_qty    │
└──────────────┘                              └─────────────────┘       │ created_at   │
                                                                         └──────────────┘
```

---

## API Reference

### Products

| Method   | Endpoint           | Description          |
|----------|--------------------|----------------------|
| `POST`   | `/products`        | Create a product     |
| `GET`    | `/products`        | List all products    |
| `GET`    | `/products/{id}`   | Get product by ID    |
| `PUT`    | `/products/{id}`   | Update a product     |
| `DELETE` | `/products/{id}`   | Delete a product     |

### Customers

| Method   | Endpoint            | Description           |
|----------|---------------------|-----------------------|
| `POST`   | `/customers`        | Create a customer     |
| `GET`    | `/customers`        | List all customers    |
| `GET`    | `/customers/{id}`   | Get customer by ID    |
| `DELETE` | `/customers/{id}`   | Delete a customer     |

### Orders

| Method   | Endpoint         | Description        |
|----------|------------------|--------------------|
| `POST`   | `/orders`        | Create an order    |
| `GET`    | `/orders`        | List all orders    |
| `GET`    | `/orders/{id}`   | Get order by ID    |
| `DELETE` | `/orders/{id}`   | Delete an order    |

### Create Order — Example Request

```json
POST /orders
{
  "customer_id": 1,
  "items": [
    { "product_id": 1, "quantity": 2 },
    { "product_id": 3, "quantity": 1 }
  ]
}
```

The server validates stock availability for each item before confirming the order. If any item has insufficient stock, the entire order is rejected. On success, inventory is automatically deducted.

---

## Business Logic

- **SKU must be unique** — duplicate SKU on create or update returns `400`
- **Quantity cannot be negative** — validated at the schema level
- **Email must be unique per customer** — duplicate email returns `400`
- **Orders check stock before creation** — insufficient stock returns `400` with a descriptive message
- **Total amount is calculated server-side** — `sum(unit_price × quantity)` for each item; never trusted from the client

---

## Environment Variables

### Backend — `backend/.env`

```env
DATABASE_URL=postgresql://postgres:postgres@db:5432/inventory_db
```

| Variable       | Description                    |
|----------------|--------------------------------|
| `DATABASE_URL` | PostgreSQL connection string   |

### Frontend — `frontend/.env`

```env
VITE_API_URL=https://inventory-mgmt-backend-1.onrender.com
```

| Variable        | Description                                         |
|-----------------|-----------------------------------------------------|
| `VITE_API_URL`  | Full URL of the backend API (no trailing slash)     |

> For local development, set `VITE_API_URL=http://localhost:8000`

---

## Quick Start with Docker

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed
- [Docker Compose](https://docs.docker.com/compose/install/) installed

### Run the Full Stack Locally

```bash
# Clone the repository
git clone https://github.com/your-username/inventory-management.git
cd inventory-management

# Start PostgreSQL + Backend + Frontend together
docker-compose up --build
```

Once running, open:

| Service       | URL                        |
|---------------|----------------------------|
| Frontend      | http://localhost:3000       |
| Backend API   | http://localhost:8000       |
| Swagger Docs  | http://localhost:8000/docs  |
| PostgreSQL    | localhost:5432              |

```bash
# Stop all services
docker-compose down

# Stop and wipe all data (including the database volume)
docker-compose down -v
```

---

## Local Development (Without Docker)

### Backend

```bash
cd backend

python -m venv venv
source venv/bin/activate        # Linux / Mac
# venv\Scripts\activate         # Windows

pip install -r requirements.txt

cp .env.example .env
# Edit .env and set DATABASE_URL to your local PostgreSQL instance

uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend

npm install

cp .env.example .env
# Edit .env and set VITE_API_URL=http://localhost:8000

npm run dev
```

---

## Deployment

### Backend on Render

1. Create a new **Web Service** on [Render](https://render.com)
2. Connect your GitHub repository
3. Set the following:
   - **Root Directory:** `backend`
   - **Runtime:** Docker
   - **Environment Variable:** `DATABASE_URL` → your PostgreSQL connection string (use Render's managed PostgreSQL or an external provider)
4. Render detects the `Dockerfile` automatically and deploys on every push to `main`

### Frontend on Vercel

1. Import the repository on [Vercel](https://vercel.com)
2. Set the following:
   - **Root Directory:** `frontend`
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
   - **Environment Variable:** `VITE_API_URL` → your Render backend URL (e.g. `https://inventory-mgmt-backend-1.onrender.com`)
3. Deploy — Vercel rebuilds on every push to `main`

---

## License

This project is open source and available under the [MIT License](LICENSE).
