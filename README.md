# TradeAura

TradeAura is a full-stack stock-trading dashboard demo made up of two React applications, an Express/MongoDB backend, and an optional Python/Flask market-price service.

The public frontend provides the landing pages and signup/login flow. The dashboard provides the authenticated stock and portfolio interface. The Express API stores demo users, watchlists, and orders in MongoDB and retrieves market data through Yahoo Finance integrations.

> **Demo disclaimer:** TradeAura does not connect to a broker or execute real trades. Orders are stored as application records, and holdings and positions are calculated from those records.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Running the Applications](#running-the-applications)
- [API Overview](#api-overview)
- [Build and Test Commands](#build-and-test-commands)
- [Troubleshooting](#troubleshooting)
- [Security and Disclaimer](#security-and-disclaimer)
- [Project Information](#project-information)

## Features

### Public frontend

- Home, products, pricing, about, learn, support, and signup/login pages.
- Signup and login forms that call the Express authentication API.
- Redirect to the dashboard after login.

### Trading dashboard

- Cookie-authenticated session check.
- Summary, watchlist, orders, holdings, positions, funds, and apps views.
- Stock search and watchlist management.
- Buy and sell demo order windows.
- Quote display and stock-history charts.
- Market-index display.
- Holdings, MIS positions, and portfolio-history calculations.

### Backend

- HTTP-only JWT authentication cookie.
- Password hashing with bcrypt.
- MongoDB persistence for users, watchlists, and orders.
- Yahoo Finance quote, search, history, and index routes.

## Architecture

```text
Browser
  |
  +-- http://localhost:3000
  |     Public React frontend
  |     +-- Landing pages
  |     +-- Signup and login
  |
  +-- http://localhost:3001
        React trading dashboard
        +-- Axios requests to http://localhost:3002/api
              Express API
              +-- MongoDB
              +-- yahoo-finance2 market-data routes
              +-- Optional Flask market service (port 5001)
```

The public frontend and dashboard are separate React applications. They communicate with the backend through HTTP requests. Authentication is maintained through an HTTP-only `token` cookie configured by the backend.

## Technology Stack

| Area | Technology |
| --- | --- |
| Public frontend | React 19, React Router 7, Axios, Chart.js |
| Dashboard | React 18, React Router 6, Material UI, Axios, Chart.js |
| Backend | Node.js, Express 5, Mongoose, JWT, bcryptjs |
| Database | MongoDB |
| Node market data | `yahoo-finance2` |
| Optional Python service | Python, Flask, Flask-CORS, `yfinance` |

## Project Structure

The repository is organized into four application folders. The tree below shows the main directories and entry-point/configuration files; it is not an exhaustive listing of every component or asset.

```text
tradeaura-main/
|
+-- backend/
|   +-- controllers/
|   +-- middleware/
|   +-- model/
|   +-- routes/
|   +-- schemas/
|   +-- index.js
|   +-- package.json
|   +-- package-lock.json
|   +-- .env                 # Local only; do not commit
|
+-- dashboard/
|   +-- public/
|   +-- src/
|   |   +-- components/
|   |   +-- data/
|   |   +-- utils/
|   |   +-- index.css
|   |   +-- index.js
|   +-- dashboard_structure.txt
|   +-- package.json
|   +-- package-lock.json
|
+-- frontend/
|   +-- public/
|   |   +-- media/
|   |       +-- images/
|   +-- src/
|   |   +-- landing_page/
|   |   |   +-- about/
|   |   |   +-- contact/
|   |   |   +-- home/
|   |   |   +-- learn/
|   |   |   +-- pricing/
|   |   |   +-- products/
|   |   |   +-- signup/
|   |   |   +-- support/
|   |   +-- utils/
|   +-- package.json
|   +-- package-lock.json
|
+-- market_service/
|   +-- app.py
|   +-- package.json
|   +-- package-lock.json
|
+-- .gitattributes
+-- .gitignore
+-- structure.txt
+-- README.md
```

`backend/.env` is a local configuration file and is intentionally excluded from version control. Create it locally using the instructions below.

## Prerequisites

- Node.js 18 or newer.
- npm.
- MongoDB running locally or a MongoDB Atlas cluster.
- Python 3.10 or newer for the optional `market_service`.

## Installation

Run the following commands from the repository root in PowerShell. Install dependencies separately for each Node application:

```powershell
cd .\backend
npm ci

cd ..\frontend
npm ci

cd ..\dashboard
npm ci
```

`npm ci` uses the existing lockfile. Use `npm install` only when you intentionally need to update dependencies or when a lockfile is unavailable.

### Optional Flask service

Create and activate a Python virtual environment:

```powershell
cd ..\market_service
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install flask flask-cors yfinance
```

The `market_service` directory also contains npm metadata, but the Flask application is started with Python. The current directory does not include a `requirements.txt`; the command above installs the packages imported by `app.py`.

## Environment Configuration

Create a file named `backend/.env` with your own local values:

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017/tradeaura
JWT_SECRET=replace-with-a-long-random-secret
PORT=3002
```

- `MONGO_URL`: MongoDB connection string. Required.
- `JWT_SECRET`: Secret used to sign and verify JWT cookies. Required.
- `PORT`: Express port. Optional; defaults to `3002`.

For MongoDB Atlas, use your own Atlas connection string instead of the local example. Never commit real database credentials or JWT secrets. Keep `.env` files out of Git.

## Running the Applications

Run each service in a separate PowerShell terminal. Start MongoDB first and confirm that the connection configured in `backend/.env` is reachable.

| Service | Local URL | Port |
| --- | --- | ---: |
| Public React frontend | `http://localhost:3000` | 3000 |
| React trading dashboard | `http://localhost:3001` | 3001 |
| Express API | `http://localhost:3002` | 3002 |
| Optional Flask market service | `http://localhost:5001` | 5001 |

### 1. Start the backend

```powershell
cd .\backend
npm start
```

The backend starts with `nodemon index.js` and listens on port `3002` unless `PORT` is set in `backend/.env`.

### 2. Start the public frontend

Open another PowerShell terminal at the repository root:

```powershell
cd .\frontend
$env:PORT = "3000"
npm start
```

Open `http://localhost:3000`.

### 3. Start the dashboard

Open another PowerShell terminal at the repository root:

```powershell
cd .\dashboard
$env:PORT = "3001"
npm start
```

Open `http://localhost:3001`, or use the login flow from the public frontend.

If port `3001` is already in use, stop the process using it before starting the dashboard. Otherwise, Create React App may offer another port.

### 4. Start the optional Flask service

Open another PowerShell terminal at the repository root:

```powershell
cd .\market_service
.\.venv\Scripts\Activate.ps1
python app.py
```

The service listens on port `5001`. For example, open `http://localhost:5001/price/RELIANCE.NS` to request a price for that symbol.

## API Overview

The following endpoints are documented by the project.

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/signup` | Create a user. |
| `POST` | `/api/auth/login` | Log in and set the authentication cookie. |
| `GET` | `/api/auth/profile` | Get the authenticated profile. |
| `POST` | `/api/auth/logout` | Clear the authentication cookie. |

### Trading and portfolio

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/newOrder` | Place a demo order. |
| `GET` | `/api/orders` | Get the user's orders. |
| `GET` | `/api/holdings` | Calculate CNC holdings. |
| `GET` | `/api/positions` | Calculate MIS positions. |
| `GET` | `/api/portfolio-history` | Get portfolio history derived from orders. |
| `GET` | `/api/user-details` | Get the current user's name and email. |

### Market data

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/price/:symbol` | Get a quote. |
| `GET` | `/api/search-stocks?q=:query` | Search for stocks. |
| `GET` | `/api/history/:symbol?range=1mo&interval=1d` | Get historical prices. |
| `GET` | `/api/indices` | Get configured market indices. |

### Watchlist

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/watchlist` | Get the user's watchlist. |
| `POST` | `/api/watchlist` | Add a stock to the watchlist. |
| `DELETE` | `/api/watchlist/:symbol` | Remove a stock from the watchlist. |

The authentication middleware expects the HTTP-only `token` cookie. It protects the profile, user-details, trading, portfolio, holdings, positions, orders, and watchlist routes.

### Flask service

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/price/<symbol>` | Return the latest one-day Yahoo Finance closing price. |

## Build and Test Commands

Build the public frontend:

```powershell
cd .\frontend
npm run build
```

Build the dashboard:

```powershell
cd .\dashboard
npm run build
```

Run the Create React App test runner for either React application:

```powershell
cd .\frontend
npm test

# In a separate terminal, or after stopping the first test runner:
cd ..\dashboard
npm test
```

The backend package currently defines a `start` script but no separate test script.

## Troubleshooting

### MongoDB connection error

- Confirm that MongoDB is running.
- Confirm that `backend/.env` exists and contains a valid `MONGO_URL`.
- For MongoDB Atlas, check the IP access list and database credentials.
- Restart the backend after changing `.env`.

### JWT or authentication errors

- Confirm that `JWT_SECRET` is set in `backend/.env`.
- Log in again after clearing an old `token` cookie.
- Use `localhost` consistently rather than mixing `localhost` and `127.0.0.1` in browser URLs; cookie behavior can differ between hosts.

### Port already in use

Stop the process using the port or choose an available port. If you change a port, update the related backend CORS origins and frontend/dashboard Axios base URLs as needed; the current source configuration may use fixed localhost URLs.

### CORS or cookie login failures

- Public frontend: `http://localhost:3000`.
- Dashboard: `http://localhost:3001`.
- Backend: `http://localhost:3002`.
- Confirm that the backend CORS configuration allows the frontend and dashboard origins.
- Confirm that client requests include credentials and that cookie settings are compatible with local HTTP development.

### Yahoo Finance or Flask data failures

- Check network access and external provider availability.
- Confirm the symbol format; Indian symbols commonly use a Yahoo suffix such as `.NS` or `.BO`.
- Confirm that the Python virtual environment is active and that `flask`, `flask-cors`, and `yfinance` are installed.
- Restart `python app.py` after installing packages.

### React application does not start

Run the following inside the affected application folder (`frontend` or `dashboard`) to reinstall dependencies from its lockfile:

```powershell
Remove-Item -Recurse -Force .\node_modules
npm ci
npm start
```

Only remove `node_modules` inside the application whose dependencies you are repairing.

## Security and Disclaimer

- Use a unique, long `JWT_SECRET` for each environment.
- Never commit MongoDB credentials, JWT secrets, API keys, or `.env` files.
- The current cookie settings are intended for local HTTP development.
- Before production deployment, use HTTPS, restrict CORS origins, configure secure cookies, add appropriate input validation and rate limits, and protect credentials.
- Market data is retrieved through external Yahoo Finance integrations and may be delayed or unavailable.
- This is a demo application. It does not connect to a broker or execute real trades.

## Project Information

- Project maintainer: **Shreeta Mishra**.
- The backend package metadata specifies the **ISC** license. This statement applies to the backend package metadata; check the applicable license and permissions for the other project files and third-party assets separately.
