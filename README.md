# Retail Sales Analysis

Simple analytics + forecasting + ML demo project (Node.js backend, PostgreSQL, Python ML, static frontend).

## Repository layout
- backend/ — Express API and controllers
  - [backend/config/db.js](backend/config/db.js) (Postgres pool exported as [`pool`](backend/config/db.js))
  - [backend/controllers/mlController.js](backend/controllers/mlController.js) (ML endpoints; see [`generateFallbackClusters`](backend/controllers/mlController.js) for DB fallback logic)
  - [backend/package.json](backend/package.json)
  - [backend/server.js](backend/server.js)
- frontend/ — Static HTML/CSS/JS for dashboards
  - [frontend/home.html](frontend/home.html)
  - [frontend/sales.html](frontend/sales.html)
  - [frontend/Forecast.html](frontend/Forecast.html)
  - [frontend/main.js](frontend/main.js)
- ml/ — Python ML code and utilities
  - [ml/main.py](ml/main.py)
  - [ml/utils/db_connection.py](ml/utils/db_connection.py) (Postgres engine helper: [`get_db_engine`](ml/utils/db_connection.py))
  - [ml/requirements.txt](ml/requirements.txt)
- database/ — DB scripts / dumps (if any)
- .gitignore — ignored files ([.gitignore](.gitignore))

## Prerequisites
- Node.js (>=16)
- npm
- Python 3.8+
- PostgreSQL instance reachable from both backend and ml code
- .env file with DB credentials (see below)

## Environment variables
Create a `.env` file at project root (it's ignored by git). Required variables:
- DB_HOST
- DB_PORT
- DB_USER
- DB_PASSWORD
- DB_NAME

Both backend and ML code read these variables:
- backend uses [backend/config/db.js](backend/config/db.js)
- ml uses [`get_db_engine`](ml/utils/db_connection.py) in [ml/utils/db_connection.py](ml/utils/db_connection.py)

## Backend: install & run
1. cd backend
2. npm install
3. Start server:
   - node server.js
   - or use nodemon if installed for auto-reload

The backend DB connection is created in [backend/config/db.js](backend/config/db.js).

## ML service: install & run
1. cd ml
2. python -m venv .venv
3. source .venv/bin/activate (or .venv\Scripts\activate on Windows)
4. pip install -r requirements.txt
5. Run ML scripts (see [ml/main.py](ml/main.py))

The ML code connects to Postgres with [`get_db_engine`](ml/utils/db_connection.py).

## Frontend: run
The frontend is static HTML/JS. To run locally:
- Open files in a browser (e.g., open [frontend/home.html](frontend/home.html)), or
- Serve the directory using a simple HTTP server:
  - Python: python -m http.server 8080 (from project root) then visit http://localhost:8080/frontend/home.html

Frontend pages call backend APIs (see [frontend/Forecast.html](frontend/Forecast.html), [frontend/home.html](frontend/home.html), [frontend/sales.html](frontend/sales.html)).

## Notes & troubleshooting
- DB connection failures:
  - Backend pool: see [backend/config/db.js](backend/config/db.js)
  - ML engine: see [`get_db_engine`](ml/utils/db_connection.py)
- ML controller has fallback logic to generate clusters from DB when the ML service fails: see [`generateFallbackClusters`](backend/controllers/mlController.js).
- Ensure the same DB credentials are used for both backend and ML service.
- If frontend shows "Failed to load ..." errors, check browser console and backend logs.

## Development tips
- Use the backend logs to trace API requests (server.js + controllers).
- Use the ML stdout to verify DB connection messages from [`get_db_engine`](ml/utils/db_connection.py).

## License
Project files currently have no license specified.

-- End
