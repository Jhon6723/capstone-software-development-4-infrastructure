# WasiQhatu Marketplace - Infrastructure

Docker Compose orchestration for the WasiQhatu Marketplace platform, integrating the frontend, backend API, and MongoDB database on an isolated bridge network.

## Architecture

| Service | Container | Source / Image | Port Mapping |
| --- | --- | --- | --- |
| backend | wasi-backend | `../service` (`../service/Dockerfile`) | 3000:3000 |
| frontend | wasi-frontend | `../client` (`../client/Dockerfile`) | 5173:3000 |
| mongodb | mongodb | mongo:6.0 | 27017:27017 |

All services communicate over the bridge network back-end, with persistent database storage mounted on the named volume mongo-data.

## Prerequisites

- Docker and Docker Compose
- Sibling repositories cloned alongside this directory:
  - `../service` (WasiQhatu backend API)
  - `../client` (WasiQhatu Svelte frontend, with `../client/.env` configured)

## Usage

```bash
docker compose up -d --build
```

Once running:

- Frontend: http://localhost:5173
- Backend API: http://localhost:3000
- MongoDB: localhost:27017 (database wasiqhatu)

To stop the stack:

```bash
docker compose down
```

## Related Repositories

- Backend API: capstone-software-development-4-service
- Frontend Client: capstone-software-development-4-client
