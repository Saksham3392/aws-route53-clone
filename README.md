# AWS Route 53 Clone

A full-stack AWS Route 53 Management Console clone built with **Next.js 15, TypeScript, FastAPI, and SQLite**.

**Live Demo:** https://aws-route53-clone-xi.vercel.app/

> This project simulates the AWS Route 53 interface and workflows. It does not make real AWS API calls or perform live DNS resolution.

## 1. Features

- **Authentication:** Mock IAM and Root login with PBKDF2 password hashing, SQLite sessions, secure HttpOnly cookies, and logout revocation.
- **Hosted Zones:** Create, view, search, filter, sort, edit, paginate, and delete Public/Private zones with simulated VPC associations and automatic NS records.
- **DNS Records:** Full CRUD for all 9 types: `A`, `AAAA`, `CNAME`, `TXT`, `MX`, `NS`, `PTR`, `SRV`, and `CAA`, with validation and duplicate/conflict checks.
- **Dashboard:** Resource statistics, domain availability lookup, and audit notifications.
- **Health Checks:** Simulated HTTP, HTTPS, and TCP monitoring.
- **Traffic Policies:** Versioned JSON routing policies.
- **Resolver & Profiles:** Simulated VPC listing and AWS-style placeholder pages.
- **Import/Export:** Export zones as JSON or BIND files; import BIND files with validation and preview.
- **Bulk Operations:** Update TTL or delete multiple DNS records.
- **UI:** Persistent Dark Mode, global search (`Alt+S`), and Escape-key modal handling.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS v4 |
| State & Validation | TanStack Query, Zod |
| Backend | Python 3.12+, FastAPI, SQLAlchemy 2.x, Pydantic v2 |
| Database | SQLite 3, WAL, Foreign Keys |
| Migrations | Alembic |
| Testing | Vitest, Testing Library, Pytest, HTTPX |
| Code Quality | Ruff, Mypy |

## 3. Architecture

```text
Browser (Next.js)
       |
       | /api/v1/* + HttpOnly Cookie
       ▼
Next.js Rewrite Proxy
       |
       ▼
FastAPI Backend
       |
       ├── API Endpoints
       ├── Authentication & Services
       ├── DNS Validation
       └── SQLAlchemy + Alembic
                 |
                 ▼
             SQLite DB
```

Architecture documentation:
- `docs/architecture.md`
- `docs/database-schema.md`
- `docs/api-documentation.md`
- `docs/requirements-traceability.md`
- `docs/implementation-plan.md`

## 4. Project Structure

```text
route53-clone/
├── frontend/
│   ├── src/app/
│   │   ├── login/
│   │   └── (console)/
│   │       ├── dashboard/
│   │       ├── hosted-zones/
│   │       ├── traffic-policies/
│   │       ├── health-checks/
│   │       ├── resolver/
│   │       └── profiles/
│   ├── src/components/
│   ├── src/features/
│   ├── src/hooks/
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── api/v1/endpoints/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│   ├── alembic/
│   ├── tests/
│   └── pyproject.toml
├── docs/
├── scripts/
├── AGENTS.md
├── .env.example
└── docker-compose.yml
```

## 5. Local Setup

**Requirements:** Python 3.12+ and Node.js 20+.

### Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
alembic upgrade head
python ..\scripts\seed.py
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- API Docs: `http://127.0.0.1:8000/docs`
- Health: `http://127.0.0.1:8000/api/v1/health`

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Open `http://127.0.0.1:3000`.

Alternatively, run both services using:

```powershell
.\scripts\dev.ps1
```

## 6. Environment Variables

Configure these in `.env`:

| Variable | Default |
|---|---|
| `DATABASE_URL` | `sqlite:///./data/route53.db` |
| `SESSION_SECRET_KEY` | `dev-secret-change-in-production` |
| `SESSION_COOKIE_NAME` | `r53_session` |
| `SESSION_COOKIE_SECURE` | `false` |
| `SESSION_TTL_HOURS` | `168` |
| `CORS_ORIGINS` | `http://localhost:3000,http://127.0.0.1:3000` |
| `SEED_DEMO_DATA` | `true` |
| `DEMO_ACCOUNT_ID` | `123456789012` |
| `DEMO_ACCOUNT_ALIAS` | `acme-prod-dns` |
| `DEMO_IAM_PASSWORD` | `Route53DemoUser!` |
| `DEMO_ROOT_PASSWORD` | `Route53DemoRoot!` |
| `NEXT_PUBLIC_API_BASE` | `/api/v1` |
| `BACKEND_INTERNAL_URL` | `http://127.0.0.1:8000` |

See `.env.example` for the complete configuration.

## 7. Database Schema

SQLite uses Foreign Keys, WAL mode, and a 5000ms busy timeout.

Main tables:

- `aws_accounts` – Mock AWS account information.
- `iam_users` – IAM and Root users.
- `user_sessions` – Persistent authentication sessions.
- `mock_vpcs` – Simulated VPC associations.
- `hosted_zones` – Hosted Zone information.
- `dns_records` – DNS record sets.
- `dns_record_values` – Record values.
- `audit_logs` – Authentication and resource activity.

## 8. API Overview

All endpoints use `/api/v1`.

| Resource | Main Operations |
|---|---|
| Health | `GET /health` |
| Authentication | `GET /auth/mock-context`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` |
| Hosted Zones | `GET`, `POST`, `PATCH`, `DELETE /hosted-zones` |
| Zone Export | `GET /hosted-zones/{zone_id}/export` |
| BIND Import | `POST /hosted-zones/{zone_id}/import-bind` |
| DNS Records | CRUD under `/hosted-zones/{zone_id}/records` |
| Bulk DNS | `POST /records/bulk-ttl`, `POST /records/bulk-delete` |
| Audit Logs | `GET /audit-logs` |
| Health Checks | CRUD `/health-checks` |
| Traffic Policies | CRUD `/traffic-policies` |

Protected endpoints require authentication. Hosted Zone and DNS operations include validation, pagination, and access controls.

## 9. Authentication & Demo Login

Authentication uses PBKDF2-HMAC-SHA256 password verification and SHA-256 hashed session tokens stored in SQLite.

- Sessions use `HttpOnly`, `SameSite=Lax` cookies.
- Tokens are never stored in `localStorage`.
- Middleware protects console routes.
- Expired sessions trigger login redirects.

**Demo Credentials**

| User | Username / Email | Password |
|---|---|---|
| IAM | `dns-admin` | `Route53DemoUser!` |
| Root | `root@acme-cloud.io` | `Route53DemoRoot!` |

The login page also provides one-click demo credential filling.

## 10. Testing

**Backend**

```powershell
.\.venv\Scripts\pytest.exe -v
.\.venv\Scripts\ruff.exe check .
.\.venv\Scripts\ruff.exe format --check .
.\.venv\Scripts\mypy.exe app
```

**Frontend**

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

## 11. Deployment

**Important:** SQLite requires persistent storage. Serverless or ephemeral filesystems can erase database contents after restarts or redeployment.

Use a persistent volume mounted at `/app/data`:

```env
DATABASE_URL=sqlite:////app/data/route53.db
SESSION_SECRET_KEY=<secure-random-secret>
SESSION_COOKIE_SECURE=true
```

### Option A: Docker Compose

```bash
SESSION_SECRET_KEY="<secure-random-secret>" docker compose up --build -d
```

The Docker setup uses persistent SQLite storage and connects Next.js to FastAPI.

### Option B: Cloud Hosting

- **Backend:** Deploy FastAPI on Render, Railway, or Fly.io with a persistent disk.
- **Frontend:** Deploy Next.js on Vercel or Docker.
- Configure `BACKEND_INTERNAL_URL`, `NEXT_PUBLIC_API_BASE`, CORS, and session environment variables.

For standalone Next.js deployments, use:

```bash
node .next/standalone/server.js
```

---

**Project Scope:** A persistent, full-stack AWS Route 53 console simulation with authentication, Hosted Zone management, DNS record operations, validation, and deployment support. No real AWS infrastructure is modified.
