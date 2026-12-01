# RestoConnect

Full-stack restaurant management platform featuring ordering, table reservations, menu management, and staff administration dashboards, built with React, Express, MongoDB, and Redis.

**Live Demo:** [restoconnect.vercel.app](https://restoconnect.vercel.app)

## Architecture & Stack

- **Frontend (`Frontend/`)**: React 19, Vite, Redux Toolkit, React Router, Recharts & Chart.js, Stripe Elements, Vitest + React Testing Library
- **Backend (`Backend/`)**: Node.js, Express, MongoDB (Mongoose), Redis caching & sessions (`connect-redis`), GraphQL (`express-graphql`), Swagger/OpenAPI docs (`swagger-ui-express`), JWT + CSRF + bcrypt auth, Stripe payments, Jest + Supertest
- **Infrastructure**: Docker & Docker Compose (`docker-compose.yml`), GitHub Actions CI (`.github/workflows`), Vercel (frontend) & Render (`render.yaml`)

## Quick Start

### Docker Compose (Frontend + Backend + MongoDB + Redis)
```bash
cp docker-compose.env.example .env
docker compose up --build
```
The frontend runs at `http://localhost:8080`.

### Local Development
```bash
# Backend
cd Backend && cp env.example .env && npm install && npm run dev

# Frontend
cd Frontend && cp env.example .env && npm install && npm run dev
```

### Tests
```bash
npm run test:backend
npm run test:frontend
```

See [DEPLOYMENT.md](DEPLOYMENT.md) and [TESTING.md](TESTING.md) for full details.
