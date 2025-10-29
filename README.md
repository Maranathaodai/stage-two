# hng-stage-2-backend Country Currency & Exchange API

GitHub repo for HNG Stage 2 backend track

![Python](https://img.shields.io/badge/Python-3.12-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115.2-green.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-orange.svg)
![Leapcell](https://img.shields.io/badge/Deployed-Leapcell-blueviolet.svg)

## Country Currency & Exchange API

A production-grade RESTful API built with **FastAPI** that:

- Fetches country data from `https://restcountries.com`
- Fetches exchange rates from `https://open.er-api.com`
- Computes `estimated_gdp = population × random(1000–2000) ÷ exchange_rate`
- Caches everything in **MySQL**
- Supports **CRUD**, **filters**, **sorting**, **image generation**, and **robust error handling**

Fully persistent — data survives restarts  
Case-insensitive name matching  
Exact 400/404/503 JSON formats

---

## Features

| Feature | Endpoint | Description |
|---------|----------|-------------|
| **Refresh Cache** | `POST /countries/refresh` | Fetch + store all countries + rates |
| **List Countries** | `GET /countries` | Filter by `region`, `currency`, sort by `gdp_desc` |
| **Get One Country** | `GET /countries/{name}` | Case-insensitive |
| **Delete Country** | `DELETE /countries/{name}` | Case-insensitive |
| **Status** | `GET /status` | Total + last refresh timestamp |
| **Summary Image** | `GET /countries/image` | PNG with top 5 GDP + total |
| **Interactive Docs** | `/docs`, `/redoc` | Swagger + ReDoc |
| **CORS** | `*` | Enabled for cross-origin access |
| **Error Handling** | 400, 404, 503 | Exact JSON format |

---

## Project Structure

```
country-exchange-api/
├── main.py              # FastAPI app, routes, background tasks
├── database.py          # Async SQLAlchemy + MySQL setup
├── models/
│   └── country.py       # SQLAlchemy Country model
├── schemas/
│   └── country.py       # Pydantic models (input/output)
├── crud/
│   └── country.py       # Upsert logic + GDP calculation
├── services/
│   ├── fetch.py         # External API calls
│   └── image.py         # Matplotlib + PIL image generation
├── utils/
│   └── errors.py        # 404 JSON helper
├── cache/
│   └── summary.png      # Generated image
├── .env                 # DB + API config
├── requirements.txt     # Dependencies
└── README.md            # This file
```

---

## Prerequisites

- Python 3.12
- MySQL 8.0+
- Git
- Virtual Environment (`venv`)
- Leapcell account (for deployment)

---

## Setup Instructions

### 1. Fork and Clone the Repository

```bash
git clone https://github.com/your-username/country-exchange-api.git
cd country-exchange-api
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

* **Windows**: `venv\Scripts\activate`  
* **Mac/Linux**: `source venv/bin/activate`

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Create `.env` File

```env
# Database Configuration (use DATABASE_URL for production)
DATABASE_URL=mysql+aiomysql://root:your_password@127.0.0.1:3306/countries_db

# API Configuration
ALLOWED_ORIGINS=*
COUNTRIES_API=https://restcountries.com/v2/all?fields=name,capital,region,population,flag,currencies
EXCHANGE_API=https://open.er-api.com/v6/latest/USD

# Server Configuration (optional, defaults to 8000)
PORT=8000
```

> **Important**: Replace `your_password` with your MySQL root password. The `DATABASE_URL` format is: `mysql+aiomysql://user:password@host:port/database`

### 5. Start MySQL

```bash
# Using Docker (recommended)
docker run -d --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=your_password \
  -e MYSQL_DATABASE=countries_db \
  -p 3306:3306 \
  mysql:8.0
```

---

## Running Locally

```bash
uvicorn main:app --reload --port 8000
```

* **URL**: http://127.0.0.1:8000  
* **Swagger UI**: http://127.0.0.1:8000/docs  
* **ReDoc**: http://127.0.0.1:8000/redoc

> **First run**: Call `POST /countries/refresh` to populate the database

---

## API Usage

### 1. Refresh Data

```bash
curl -X POST http://127.0.0.1:8000/countries/refresh
```

### 2. Get All Countries

```bash
curl http://127.0.0.1:8000/countries
```

### 3. Filter + Sort

```bash
curl "http://127.0.0.1:8000/countries?region=Africa&sort=gdp_desc"
```

### 4. Get One Country

```bash
curl http://127.0.0.1:8000/countries/nigeria
```

### 5. Delete Country

```bash
curl -X DELETE http://127.0.0.1:8000/countries/Nigeria
```

### 6. Status

```bash
curl http://127.0.0.1:8000/status
```

### 7. Download Image

```bash
curl http://127.0.0.1:8000/countries/image --output summary.png
```

---

## Deployment on Leapcell.io

### Prerequisites

* Push to GitHub
* Leapcell.io account ([sign up here](https://leapcell.io))

### Steps

#### 1. Push to GitHub

```bash
git add .
git commit -m "Deploy to Leapcell"
git push origin main
```

#### 2. Create Account and Connect Repository

* Go to [leapcell.io](https://leapcell.io) and sign up
* Create a new service/project
* Connect your GitHub repository

#### 3. Configure Runtime Settings

In the Leapcell dashboard, configure your service:

**Runtime**: Python 3.12

**Build Command**:
```bash
pip install -r requirements.txt
```

**Start Command**:
```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

**Port**: `$PORT` (Leapcell automatically provides this)

#### 4. Set Up MySQL Database

* In Leapcell, add a MySQL database service
* Note down the database connection details

#### 5. Set Environment Variables

In the Leapcell dashboard, set the following environment variables:

| Key | Value | Description |
|-----|-------|-------------|
| `DATABASE_URL` | `mysql+aiomysql://user:password@host:port/database` | MySQL connection string (from your database service) |
| `ALLOWED_ORIGINS` | `*` | CORS origins |
| `COUNTRIES_API` | `https://restcountries.com/v2/all?fields=name,capital,region,population,flag,currencies` | External API URL |
| `EXCHANGE_API` | `https://open.er-api.com/v6/latest/USD` | Exchange rate API URL |
| `PORT` | (auto-set by Leapcell) | Server port |

> **Note**: Construct `DATABASE_URL` using the format: `mysql+aiomysql://[user]:[password]@[host]:[port]/[database]` with credentials from your MySQL service.

#### 6. Deploy

* Click "Deploy" in the Leapcell dashboard
* Monitor the deployment logs
* Your API will be live at: `https://your-app.leapcell.dev`

#### 7. Initialize Database

After deployment, call the refresh endpoint to populate the database:

```bash
curl -X POST https://your-app.leapcell.dev/countries/refresh
```

---

## Production Considerations

* **MySQL** → Persistent storage
* **Async SQLAlchemy** → High performance
* **Background Tasks** → Non-blocking image generation
* **Case-Insensitive Matching** → Robust name lookup
* **Exact JSON Errors** → Consistent responses
* **Image Generation** → Matplotlib + PIL
* **No `--reload` in production**

---

## Troubleshooting

| Issue | Fix |
|------|-----|
| 503 on refresh | Check external APIs or network |
| 404 for country | Use lowercase or check spelling |
| Image not loading | Wait 3s after refresh (background task) |
| DB connection error | Verify `.env` and MySQL running |
| 500 on GET | Ensure `CountryResponse` allows `population=0` |

---

## Contributing

1. Fork the repo
2. Create branch: `git checkout -b feature/xyz`
3. Commit: `git commit -m "Add feature"`
4. Push & open PR
```
```