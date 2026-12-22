# Campus Notice Board

A lightweight notice board HTTP API for campus clubs, built with Node.js.

## Prerequisites

- [Node.js](https://nodejs.org/) **18 or later**

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/kaviraja2006/repo-rescue-kaviraja2006.git
   cd repo-rescue-kaviraja2006
   ```

2. Create your local environment file from the example template:

   ```bash
   cp .env.example .env
   ```

   Update `.env` with your local values if needed (`PORT`, `ADMIN_API_KEY`, `DB_PASSWORD`).

## Running the App

Start the server using the `start` script defined in `package.json`:

```bash
npm start
```

By default, the server listens on `http://localhost:3000` (or the `PORT` configured in `.env`).

### Available Endpoints

- `GET /health` — Returns `{"status":"ok"}`
- `GET /notices` — Returns the list of campus club notices in JSON format

## Running Tests

Run the test suite using Node's built-in test runner via `package.json`:

```bash
npm test
```

## Project Structure

- `src/server.js` — HTTP server and route handlers
- `tests/notices.test.js` — Unit tests for notice data
- `docs/` — Product requirements (`PRD.md`) and problem statement (`PROBLEM_STATEMENT.md`)
- `.env.example` — Sample environment configuration