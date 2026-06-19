## Inventory & Order Management System

A full-stack application for managing products, customers, and orders with real-time inventory tracking.

![Tech Stack](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

---

## Features

- **Product Management** — Add, edit, delete, and view products with unique SKU tracking
- **Customer Management** — Maintain a customer directory with unique email validation
- **Order Processing** — Create orders with automatic stock validation and deduction
- **Inventory Tracking** — Real-time stock levels with low stock alerts
- **Dashboard** — Overview of products, customers, orders, and revenue
- **Responsive UI** — Works on desktop and mobile devices

---

## Tech Stack

| Layer          | Technology                       |
|----------------|----------------------------------|
| **Backend**    | FastAPI, SQLAlchemy, Pydantic    |
| **Frontend**   | React, Vite, Axios               |
| **Database**   | PostgreSQL                        |
| **Container**  | Docker, Docker Compose            |
| **Deployment** | Render (backend), Vercel (frontend) |

---

## Project Structure

```
├── backend/
│   ├── app/
│   │   ├── models/          # SQLAlchemy database models
│   │   │   ├── product.py
│   │   │   ├── customer.py
│   │   │   └── order.py
│   │   ├── schemas/         # Pydantic validation schemas
│   │   │   ├── product.py
│   │   │   ├── customer.py
│   │   │   └── order.py
│   │   ├── routes/          # API route handlers
│   │   │   ├── products.py
│   │   │   ├── customers.py
│   │   │   └── orders.py
│   │   ├── config.py        # Environment configuration
│   │   ├── database.py      # Database connection setup
│   │   └── main.py          # FastAPI app entry point
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/           # React page components
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ProductsPage.jsx
│   │   │   ├── CustomersPage.jsx
│   │   │   └── OrdersPage.jsx
│   │   ├── api.js           # Axios API client
│   │   ├── App.jsx          # Main app with navigation
│   │   └── index.css        # Global styles
│   ├── Dockerfile
│   ├── nginx.conf
│   └── .env.example
├── docker-compose.yml
└── README.md
```

---

## Quick Start with Docker

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed
- [Docker Compose](https://docs.docker.com/compose/install/) installed

### Run the Application

```bash
# Clone the repository
git clone <your-repo-url>
cd <project-folder>

# Start all services (PostgreSQL + Backend + Frontend)
docker-compose up --build
```

The application will be available at:

| Service     | URL                          |
|-------------|------------------------------|
| Frontend    | http://localhost:3000         |
| Backend API | http://localhost:8000         |
| Swagger Docs| http://localhost:8000/docs    |
| PostgreSQL  | localhost:5432               |

To stop the application:

```bash
docker-compose down
```

To stop and remove all data (including database):

```bash
docker-compose down -v
```

---

## Local Development Setup (Without Docker)

### Backend

```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate     # Linux/Mac
venv\Scripts\activate        # Windows

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env
# Edit .env to set your local PostgreSQL connection URL

# Run the backend server
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Run the development server
npm run dev
```

---

## API Endpoints

### Products

| Method   | Endpoint           | Description          |
|----------|--------------------|----------------------|
| `POST`   | `/products/`       | Create a product     |
| `GET`    | `/products/`       | List all products    |
| `GET`    | `/products/{id}`   | Get product by ID    |
| `PUT`    | `/products/{id}`   | Update a product     |
| `DELETE` | `/products/{id}`   | Delete a product     |

### Customers

| Method   | Endpoint            | Description           |
|----------|---------------------|-----------------------|
| `POST`   | `/customers/`       | Create a customer     |
| `GET`    | `/customers/`       | List all customers    |
| `GET`    | `/customers/{id}`   | Get customer by ID    |
| `PUT`    | `/customers/{id}`   | Update a customer     |
| `DELETE` | `/customers/{id}`   | Delete a customer     |

### Orders

| Method | Endpoint        | Description          |
|--------|-----------------|----------------------|
| `POST` | `/orders/`      | Create an order      |
| `GET`  | `/orders/`      | List all orders      |
| `GET`  | `/orders/{id}`  | Get order by ID      |

### Create Order Example

```json
POST /orders/
{
  "customer_id": 1,
  "items": [
    { "product_id": 1, "quantity": 2 },
    { "product_id": 3, "quantity": 1 }
  ]
}
```

---

## Environment Variables

### Backend (`backend/.env`)

| Variable       | Description              | Default                                               |
|----------------|--------------------------|-------------------------------------------------------|
| `DATABASE_URL` | PostgreSQL connection URL | `postgresql://postgres:postgres@db:5432/inventory_db` |

### Frontend (`frontend/.env`)

| Variable       | Description    | Default                  |
|----------------|----------------|--------------------------|
| `VITE_API_URL` | Backend API URL | `http://localhost:8000`  |

---

## Deployment

### Backend on Render

1. Create a new **Web Service** on [Render](https://render.com)
2. Connect your GitHub repository
3. Configure:
   - **Root Directory**: `backend`
   - **Runtime**: Docker
   - **Environment Variable**: `DATABASE_URL` → your PostgreSQL connection string
4. Render will automatically detect the Dockerfile and deploy

### Frontend on Vercel

1. Import your repository on [Vercel](https://vercel.com)
2. Configure:
   - **Root Directory**: `frontend`
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Environment Variable**: `VITE_API_URL` → your Render backend URL
3. Deploy

---

## Database Schema

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  customers   │     │   orders     │     │ order_items   │     │  products    │
├─────────────┤     ├─────────────┤     ├──────────────┤     ├─────────────┤
│ id (PK)     │◄────│ customer_id  │     │ order_id (FK)│────►│ id (PK)     │
│ name        │     │ id (PK)     │◄────│ product_id   │     │ name        │
│ email (UQ)  │     │ total_amount │     │ id (PK)      │     │ sku (UQ)    │
│ phone       │     │ created_at   │     │ quantity     │     │ price       │
│ created_at  │     └─────────────┘     │ unit_price   │     │ stock_qty   │
└─────────────┘                         └──────────────┘     │ created_at  │
                                                              └─────────────┘
```

---

## License

This project is open source and available under the [MIT License](LICENSE).
#   I n v e n t o r y _ M a n a g e m e n t 
 
 
