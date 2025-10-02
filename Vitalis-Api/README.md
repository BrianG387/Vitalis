# Vitalis API

This directory contains the **backend services** powering Vitalis.  
The API manages authentication, subscription plans, analytics, and data sync with wearable integrations.

## Tech Stack
- Node.js with Express (or FastAPI if Python)
- PostgreSQL (primary database)
- Redis (optional: caching)
- JWT for authentication

## Structure
- `src/` → Routes, controllers, services
- `tests/` → Unit and integration tests

## Development
```bash
# install dependencies
npm install

# run API locally
npm run dev