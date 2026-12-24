# TradeAura

TradeAura is a full-stack stock trading dashboard demo made from two React applications, an Express/MongoDB backend, and an optional Python/Flask market-price service.

The public frontend provides the landing pages and signup/login flow. The dashboard provides the authenticated stock and portfolio interface. The Express API stores demo users, watchlists, and orders in MongoDB and retrieves market data from Yahoo Finance integrations.

> TradeAura does not connect to a broker or execute real trades. Orders are stored as application records and holdings and positions are calculated from those records.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Folder Structure](#folder-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Running the Applications](#running-the-applications)
- [API Overview](#api-overview)
- [Build and Test Commands](#build-and-test-commands)
- [Troubleshooting](#troubleshooting)
- [Security and Disclaimer](#security-and-disclaimer)
- [Author and License](#author-and-license)

## Features

### Public frontend

- Home, products, pricing, about, learn, support, and signup/login pages
- Signup and login forms that call the Express authentication API
- A post-login redirect to the dashboard

### Trading dashboard

- Cookie-authenticated session check
- Summary, watchlist, orders, holdings, positions, funds, and apps views
- Stock search and watchlist management
- Buy and sell demo order windows
- Live quote display and stock history charts
- Market index display
- Holdings, MIS positions, and portfolio-history calculations

### Backend

- HTTP-only JWT authentication cookie
- Password hashing with bcrypt
- MongoDB persistence for users, watchlists, and orders
- Yahoo Finance quote, search, history, and indices routes

## Architecture

```text
Browser
  |
  +--> http://localhost:3000
  |      Public React frontend
  |      â””â”€â”€ signup/login
  |
  +--> http://localhost:3001
         Trading dashboard
         â””â”€â”€ Axios --> http://localhost:3002/api
                          Express API
                          â”œâ”€â”€ MongoDB
                          â”œâ”€â”€ yahoo-finance2 market routes
                          â””â”€â”€ optional Flask data client --> port 5001
```

The dashboard and public frontend use separate ports and communicate with the backend through Axios. Authentication is maintained by an HTTP-only `token` cookie configured by the backend.

## Technology Stack

| Area | Technology |
| --- | --- |
| Public frontend | React 19, React Router 7, Axios, Chart.js |
| Dashboard | React 18, React Router 6, Material UI, Axios, Chart.js |
| Backend | Node.js, Express 5, Mongoose, JWT, bcryptjs |
| Database | MongoDB |
| Node market data | `yahoo-finance2` |
| Optional Python service | Python, Flask, Flask-CORS, `yfinance` |

## Folder Structure

```text
tradeaura-main/
â”œâ”€â”€ frontend/
â”‚   â”œâ”€â”€ public/
â”‚   â””â”€â”€ src/
â”‚       â”œâ”€â”€ landing_page/
â”‚       â”‚   â”œâ”€â”€ about/
â”‚       â”‚   â”œâ”€â”€ contact/
â”‚       â”‚   â”œâ”€â”€ home/
â”‚       â”‚   â”œâ”€â”€ learn/
â”‚       â”‚   â”œâ”€â”€ pricing/
â”‚       â”‚   â”œâ”€â”€ products/
â”‚       â”‚   â”œâ”€â”€ signup/
â”‚       â”‚   â””â”€â”€ support/
â”‚       â””â”€â”€ utils/
â”œâ”€â”€ dashboard/
â”‚   â”œâ”€â”€ public/
â”‚   â””â”€â”€ src/
â”‚       â”œâ”€â”€ components/
â”‚       â”œâ”€â”€ data/
â”‚       â””â”€â”€ utils/
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ controllers/
â”‚   â”œâ”€â”€ middleware/
â”‚   â”œâ”€â”€ model/
â”‚   â”œâ”€â”€ routes/
â”‚   â”œâ”€â”€ schemas/
â”‚   â”œâ”€â”€ index.js
â”‚   â””â”€â”€ package.json
â”œâ”€â”€ market_service/
â”‚   â”œâ”€â”€ app.py
â”‚   â””â”€â”€ package.json
â”œâ”€â”€ .gitignore
â”œâ”€â”€ structure.txt
â””â”€â”€ README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB locally or a MongoDB Atlas cluster
- Python 3.10 or newer for `market_service`

## Installation

From the repository root, install dependencies for all Node applications:

```powershell
cd .\backend
npm ci

cd ..\frontend
npm ci

cd ..\dashboard
npm ci
```

`npm ci` requires the existing lockfiles. Use `npm install` instead if dependencies need to be updated.

Create and activate a virtual environment for the optional Flask service:

```powershell
cd ..\market_service
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install flask flask-cors yfinance
```

The `market_service` directory has a `package.json`, but it is not required to run `app.py`. The Flask application uses Python packages and currently does not include a `requirements.txt`; the pip command above installs its imports.

## Environment Configuration

Create `backend/.env`:

```dotenv
MONGO_URL=<your-mongodb-connection-string>
JWT_SECRET=<your-long-random-secret>
PORT=3002
```

The variables are:

- `MONGO_URL`: MongoDB connection string. Required.
- `JWT_SECRET`: Secret used to sign and verify one-day JWT cookies. Required.
- `PORT`: Express port. Optional; defaults to `3002`.

Local MongoDB example:

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017/tradeaura
```

Do not commit real credentials. The repository ignores `.env` files, but any previously committed database credentials or JWT secrets should be rotated.

## Running the Applications

The services use fixed local ports, so run each in a separate PowerShell terminal.

| Service | URL | Default port |
| --- | --- | --- |
| Public React frontend | `http://localhost:3000` | 3000 |
| Trading dashboard | `http://localhost:3001` | 3001 |
| Express API | `http://localhost:3002` | 3002 |
| Flask market service | `http://localhost:5001` | 5001 |

Start MongoDB or confirm that `MONGO_URL` is reachable before starting the backend.

### Start the backend

```powershell
cd <repository-root>\backend
npm start
```

`npm start` runs `nodemon index.js`. The backend listens on `3002` unless `PORT` is set.

### Start the public frontend

```powershell
cd <repository-root>\frontend
set PORT=3000
npm start
```

Open `http://localhost:3000`.

### Start the dashboard

```powershell
cd <repository-root>\dashboard
set PORT=3001
npm start
```

Open `http://localhost:3001` or use the login flow from the public frontend.

### Start the optional Flask service

```powershell
cd <repository-root>\market_service
.\.venv\Scripts\Activate.ps1
python app.py
```

Open `http://localhost:5001/price/<symbol>`, for example `http://localhost:5001/price/RELIANCE.NS`.

## API Overview

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/signup` | Create a user |
| `POST` | `/api/auth/login` | Log in and set the auth cookie |
| `GET` | `/api/auth/profile` | Get the authenticated profile |
| `POST` | `/api/auth/logout` | Clear the auth cookie |

### Trading and portfolio

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/newOrder` | Place a demo order |
| `GET` | `/api/orders` | Get the user's orders |
| `GET` | `/api/holdings` | Calculate CNC holdings |
| `GET` | `/api/positions` | Calculate MIS positions |
| `GET` | `/api/portfolio-history` | Get portfolio history derived from orders |
| `GET` | `/api/user-details` | Get the current user's name and email |

### Market data

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/price/:symbol` | Get a live quote |
| `GET` | `/api/search-stocks?q=:query` | Search for stocks |
| `GET` | `/api/history/:symbol?range=1mo&interval=1d` | Get historical prices |
| `GET` | `/api/indices` | Get configured market indices |

### Watchlist

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/watchlist` | Get the user's watchlist |
| `POST` | `/api/watchlist` | Add a stock |
| `DELETE` | `/api/watchlist/:symbol` | Remove a stock |

The auth middleware expects the HTTP-only `token` cookie. It protects profile, user-details, trading, portfolio, holdings, positions, orders, and watchlist routes.

### Flask service

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/price/<symbol>` | Return the latest one-day Yahoo Finance closing price |

## Build and Test Commands

Build either React application:

```powershell
cd <repository-root>\frontend
npm run build

cd <repository-root>\dashboard
npm run build
```

Run the Create React App test runner:

```powershell
cd <repository-root>\frontend
npm test

cd <repository-root>\dashboard
npm test
```

The backend has no separate test script. The Express backend script is:

```json
"start": "nodemon index.js"
```

## Troubleshooting

### `MONGO_URL` or database connection error

- Confirm `backend/.env` exists and contains `MONGO_URL`.
- Check that the local MongoDB service is running.
- For MongoDB Atlas, confirm the IP allowlist and database credentials.
- Restart the backend after changing `.env`.

### `JWT_SECRET` errors or authentication redirects

- Set `JWT_SECRET` in `backend/.env`.
- Log in again after clearing the old `token` cookie.
- Keep frontend and dashboard cookie requests on `localhost` rather than mixed hostnames.

### Port already in use

Stop the process using the port or assign a different port. If React or Express ports change, update the backend CORS origins and Axios `baseURL` values because the source currently targets fixed localhost URLs.

### CORS or cookie login failures

- Frontend: `http://localhost:3000`
- Dashboard: `http://localhost:3001`
- Backend: `http://localhost:3002`

The backend CORS configuration allows the frontend and dashboard origins. Credentials must be enabled by the client and cookie configuration must remain compatible with localhost.

### Yahoo Finance or Flask data failures

- Check network access and provider availability.
- Confirm the symbol format; Indian symbols commonly use a Yahoo suffix such as `.NS` or `.BO`.
- Verify the Python virtual environment and install `flask`, `flask-cors`, and `yfinance`.
- Restart `python app.py` after installing packages.

### React scripts fail to start

Remove stale installs and restore dependencies from lockfiles:

```powershell
Remove-Item -Recurse -Force node_modules
npm ci
npm start
```

Run this inside the specific frontend or dashboard directory.

## Security and Disclaimer

- Use a unique, long `JWT_SECRET`.
- Never commit MongoDB credentials or secrets.
- The current cookie settings are intended for local HTTP development.
- Before production deployment, serve over HTTPS, restrict CORS origins, set secure cookies, add input validation and rate limits, and protect credentials.
- Market data comes from external Yahoo Finance integrations and may be delayed or unavailable.

## Project Information

- Project maintainer: Shreeta Mishra
- Backend package license: ISC
