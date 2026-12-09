# redirect.ly — Distributed URL Shortener

A scalable URL shortening platform built to demonstrate layered backend design, cache-aside caching, stateless authentication, containerised deployment, and observability.

Supports custom short URLs, anonymous and authenticated link creation, per-user link management, and fast Redis-backed redirection. Deployed on AWS EC2 behind Nginx, with Prometheus and Grafana for monitoring.

---

## Table of Contents

- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Design Decisions](#design-decisions)
- [Data Model](#data-model)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [How to Verify It's Working](#how-to-verify-its-working)
- [Key Design Problems Solved](#key-design-problems-solved)
- [Known Limitations and Future Work](#known-limitations-and-future-work)

---

## System Architecture

```
                         Browser
                            │
                            ▼
                    Nginx (reverse proxy)
                  ┌─────────┴──────────┐
                  ▼                    ▼
        React Frontend (Vite)    Express API (Node.js + TS)
                                       │
                 ┌─────────────────────┼─────────────────────┐
                 ▼                     ▼                     ▼
        Auth Middleware          Redis (cache)          Prometheus
        (JWT, HTTP-only          url:slug:<slug>        (scrapes /metrics)
         cookies)                      │                     │
                                       │ miss                ▼
                                       ▼                  Grafana
                                  PostgreSQL            (dashboards)
                                (via Prisma ORM)
                              users, urls (source of truth)
```

**Redirect path (hot path):**

```
GET /api/urls/:slug
      │
      ▼
Redis lookup ──hit──▶ 302 redirect to original URL
      │
     miss
      ▼
PostgreSQL lookup ──▶ write to Redis ──▶ 302 redirect to original URL
```

---

## Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS | Fast dev server and builds, typed components, utility-first styling. |
| Backend | Node.js, Express, TypeScript | Lightweight HTTP layer with end-to-end type safety shared with the frontend. |
| Primary DB | PostgreSQL + Prisma ORM | Relational source of truth. Unique constraints guarantee slug integrity; Prisma gives typed queries and migrations. |
| Cache | Redis | Sub-millisecond slug lookups. Removes read load from PostgreSQL on redirects. |
| Authentication | JWT, HTTP-only cookies | Stateless auth. Tokens are not readable from JavaScript, which reduces XSS token theft risk. |
| Validation | Zod | Runtime schema validation at the API boundary, with types inferred from schemas. |
| Reverse Proxy | Nginx | Single entry point. Routes traffic to frontend and backend. |
| Containerisation | Docker, Docker Compose | Single command startup for the full stack. |
| Monitoring | Prometheus, Grafana | Request counts, rates, and latency dashboards. |
| Deployment | AWS EC2 | Cloud-hosted deployment of the Docker Compose stack. |

---

## Project Structure

> Adjust folder names to match your repository if they differ.

```
url-shortner/
│
├── docker-compose.yml          # Full stack definition
├── .env.example                # Environment variable template
├── nginx/
│   └── nginx.conf              # Reverse proxy routing
├── monitoring/
│   ├── prometheus.yml          # Scrape config
│   └── grafana/                # Dashboards and datasources
│
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma       # User and Url models
│   │   └── migrations/
│   ├── src/
│   │   ├── routes/             # API endpoint definitions
│   │   ├── controllers/        # HTTP request / response handling
│   │   ├── services/           # Business logic
│   │   ├── repositories/       # Database access via Prisma
│   │   ├── middlewares/        # Auth and request processing
│   │   ├── validations/        # Zod schemas
│   │   ├── cache/              # Redis URL caching
│   │   └── index.ts
│   ├── Dockerfile
│   └── package.json
│
└── frontend/
    ├── src/
    ├── Dockerfile
    └── package.json
```

---

## Design Decisions

### 1. Layered Backend Architecture

Requests flow through **Routes → Controllers → Services → Repositories**, with middlewares and validators applied at the edges.

- **Routes** only map endpoints to controllers.
- **Controllers** translate HTTP into service calls and service results into responses.
- **Services** hold business logic (slug generation, ownership checks, cache coordination) and know nothing about HTTP.
- **Repositories** are the only layer that talks to Prisma.

This keeps each layer independently testable and means swapping the database layer or adding a new transport does not ripple through business logic.

### 2. Cache-Aside Pattern for Redirects

Redirects are the highest-traffic operation, and they are read-only lookups by slug, which makes them an ideal cache target. The application uses cache-aside:

1. Receive a slug.
2. Check Redis.
3. On a hit, redirect immediately.
4. On a miss, query PostgreSQL.
5. Populate Redis with the result.
6. Redirect.

Redis key format: `url:slug:<slug>` (for example `url:slug:qbvlgkpm`).

Cache-aside was chosen over write-through because the application owns the logic and a Redis failure degrades performance rather than correctness. PostgreSQL stays the source of truth.

### 3. PostgreSQL as Source of Truth, Redis as Optimisation

No data lives only in Redis. If the cache is flushed or restarted, the system keeps working and the cache warms up again from PostgreSQL on demand.

### 4. Unique Slug Constraint Enforced by the Database

Slug uniqueness is enforced with a unique constraint in PostgreSQL, not only in application code. Two concurrent requests that generate or request the same slug cannot both succeed, because the database rejects the second insert. The application handles that failure rather than relying on a check-then-insert race.

### 5. Nullable Owner: Anonymous and Authenticated Creation

`Url.userId` is nullable. Anyone can create a short URL without signing up, while registered users get ownership and a management dashboard. Authentication on `POST /api/urls` is therefore **optional**: if a valid cookie is present, the URL is attached to that user, otherwise it is anonymous.

### 6. JWT in HTTP-only Cookies

Tokens are stored in HTTP-only cookies rather than `localStorage`. JavaScript cannot read them, so an XSS bug cannot trivially exfiltrate the session. Separate access and refresh secrets are used (`JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`), so short-lived access tokens can be paired with longer-lived refresh tokens.

### 7. Zod Validation at the Boundary

Every incoming request body is validated by a Zod schema before it reaches a controller. Invalid input is rejected early with a clear error, and the validated types flow through to the service layer.

### 8. Ownership Checks Through Authenticated Context

Delete and list operations derive the user from the authenticated request context, never from a user ID supplied by the client. A user can only list or delete URLs where `url.userId` matches the authenticated user, which prevents one user from deleting another's links.

### 9. Nginx as the Single Entry Point

Nginx fronts both the frontend and backend, so the browser talks to one origin. This simplifies cookie handling and CORS, and gives a single place to add TLS, rate limiting, and compression later.

### 10. Observability from the Start

Prometheus scrapes application metrics and Grafana visualises them: HTTP request counts, request rates, response latency, and general application performance. This makes cache effectiveness and slow endpoints visible rather than guessed at.

---

## Data Model

### PostgreSQL (via Prisma)

```
User   registered accounts
Url    shortened URL records, optionally owned by a user
```

#### User

| Field | Description |
|---|---|
| `id` | Unique user identifier (Primary Key) |
| `email` | Unique email address |
| `password` | Securely hashed password |
| `createdAt` | Account creation timestamp |

#### Url

| Field | Description |
|---|---|
| `id` | Unique URL identifier (Primary Key) |
| `originalUrl` | Destination URL |
| `slug` | Unique short URL identifier |
| `userId` | Foreign Key referencing User (nullable) |

**Relationships**

- One user can create many URLs (one-to-many).
- A URL optionally belongs to a user. Anonymous URLs have `userId = null`.

**Indexes and Constraints**

- Unique constraint on `slug` to prevent collisions.
- Foreign key from `Url.userId` to `User.id`.
- Indexed fields support fast slug lookups and user-specific URL retrieval.

### Redis

```
url:slug:<slug>   →   originalUrl
```

Holds only data that can be rebuilt from PostgreSQL.

---

## API Reference

### URL Management

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/urls` | Create a shortened URL | Optional |
| GET | `/api/urls/mine` | Retrieve the authenticated user's URLs | Required |
| DELETE | `/api/urls/:id` | Delete a shortened URL (owner only) | Required |
| GET | `/api/urls/:slug` | Redirect to the original URL | No |

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate and set cookies |
| GET | `/api/auth/me` | Retrieve the authenticated user |
| POST | `/api/auth/logout` | Clear auth cookies |

### Example: Create a Short URL

```bash
curl -X POST http://localhost/api/urls \
  -H "Content-Type: application/json" \
  -d '{ "originalUrl": "https://example.com/some/very/long/path" }'
```

### Example: Follow a Short URL

```bash
curl -i http://localhost/api/urls/qbvlgkpm
```

---

## Getting Started

### Prerequisites

- Node.js 22+
- Docker
- Docker Compose
- Git

### Setup

**1. Clone the repository**

```bash
git clone <repository-url>
cd url-shortner
```

**2. Configure environment**

```bash
cp .env.example .env
```

Set the required variables:

```env
PORT=2000
BASE_URL=http://localhost

DATABASE_URL=postgresql://admin:admin_password@postgres:5432/url_shortener

REDIS_URL=redis://redis:6379

JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret

POSTGRES_USER=admin
POSTGRES_PASSWORD=admin_password
POSTGRES_DB=url_shortener
```

Use strong, unique values for the JWT secrets and database password anywhere outside local development. Configure any remaining variables required by your Docker Compose and monitoring setup.

**3. Start the stack**

```bash
docker compose up --build
```

**4. Run database migrations**

```bash
cd backend
npx prisma migrate dev
npx prisma generate
```

**5. Access the services**

| Service | URL |
|---|---|
| Frontend | http://localhost |
| Backend | http://localhost:2000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Use the ports in your Docker Compose file if they differ.

### Running Without Docker

```bash
# Terminal 1
cd backend
npm install
npm run dev

# Terminal 2
cd frontend
npm install
npm run dev
```

PostgreSQL and Redis must be running, and your environment variables must point to them.

### Stopping and Restarting

```bash
# Stop everything (data persists in Docker volumes)
docker compose down

# Restart
docker compose up -d

# Full reset (wipes all data)
docker compose down -v && docker compose up -d --build
```

---

## How to Verify It's Working

**Check all services are up**

```bash
docker compose ps
docker compose logs -f backend
```

**Create a short URL and follow it**

```bash
curl -X POST http://localhost/api/urls \
  -H "Content-Type: application/json" \
  -d '{ "originalUrl": "https://example.com" }'

# Use the slug from the response
curl -i http://localhost/api/urls/<slug>
```

You should receive a redirect response pointing at the original URL.

**Verify the cache is working**

```bash
docker compose exec redis redis-cli

# Inside redis-cli
KEYS url:slug:*
GET url:slug:<slug>
```

After the first redirect for a slug, its key should exist in Redis. Subsequent redirects for the same slug are served from the cache without touching PostgreSQL.

**Verify the database**

```bash
docker compose exec postgres psql -U admin -d url_shortener \
  -c 'SELECT slug, "originalUrl", "userId" FROM "Url" ORDER BY id DESC LIMIT 5;'
```

**Verify authentication**

```bash
# Register and log in, saving cookies
curl -c cookies.txt -X POST http://localhost/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{ "email": "test@example.com", "password": "StrongPass123" }'

# Authenticated request
curl -b cookies.txt http://localhost/api/urls/mine
```

**Check monitoring**

Open Prometheus at `http://localhost:9090` and confirm the backend target is `UP`, then open Grafana at `http://localhost:3000` to view request count, rate, and latency dashboards.

---

## Key Design Problems Solved

### The Redirect Latency Problem

Every redirect needs a slug-to-URL lookup, and doing that against PostgreSQL on every click would make the database the bottleneck.

**Solution:** Cache-aside with Redis. Hot slugs are served from memory, and PostgreSQL only sees cache misses.

### The Slug Collision Problem

Two requests can pick the same slug at the same time, and an application-level "check if it exists, then insert" is racy.

**Solution:** A unique constraint on `slug` in PostgreSQL makes the database the arbiter. A conflicting insert fails and the application handles it.

### The Anonymous vs Registered User Problem

Forcing signup before creating a link adds friction, but registered users still need to manage their links.

**Solution:** A nullable `userId` foreign key and optional authentication on creation. Anonymous creation works out of the box, and logged-in users get ownership automatically.

### The Authorisation Problem

A client-supplied user ID or URL ID cannot be trusted for ownership decisions.

**Solution:** Ownership is derived from the authenticated user in the request context, and delete operations verify `url.userId` against it before acting.

### The Token Storage Problem

Tokens in `localStorage` are exposed to any script running on the page.

**Solution:** JWTs live in HTTP-only cookies, so client-side JavaScript cannot read them.

---

## Known Limitations and Future Work

> Edit this list to reflect what your code actually does today. Being upfront about trade-offs reads well and shows engineering judgment.

- **Single EC2 instance:** the current deployment is one host running Docker Compose, so it is not highly available. Horizontal scaling would mean running multiple backend instances behind a load balancer, with shared Redis and managed PostgreSQL.
- **Cache invalidation:** deleting a URL should also evict its `url:slug:<slug>` key so deleted links stop redirecting. Setting a TTL on cached entries adds a safety net.
- **Rate limiting:** public, unauthenticated creation can be abused. Rate limiting at Nginx or in Express middleware would address this.
- **Click analytics:** redirect counts, referrers, and geography are not tracked yet. A queue (for example Kafka or BullMQ) would keep analytics writes off the redirect hot path.
- **URL expiry:** links do not expire. An optional `expiresAt` field with TTL-aligned cache entries would support this.
- **Slug generation at scale:** random slugs rely on collision retries. A counter-based approach with base62 encoding would remove retries at higher volumes.
- **Open-redirect and malicious-link protection:** destination URLs could be validated against an allow-list of schemes and checked against a safe-browsing service.
- **TLS:** HTTPS termination (for example Let's Encrypt with Nginx) should be enabled for production.

---

**Built to explore distributed systems, scalable backend architecture, caching strategies, and cloud-native application deployment.**