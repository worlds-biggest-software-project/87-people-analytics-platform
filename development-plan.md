# People Analytics Platform — Development Plan

> Project: People Analytics Platform (Candidate #87)
> Created: 2026-05-25
> Status: Planning

---

## Table of Contents

1. [Technology Decisions](#technology-decisions)
2. [Project Structure](#project-structure)
3. [Phase Dependency Graph](#phase-dependency-graph)
4. [Phase 1 — Foundation: Data Model, Auth & Multi-Tenancy](#phase-1--foundation-data-model-auth--multi-tenancy)
5. [Phase 2 — HRIS Data Ingestion Pipeline](#phase-2--hris-data-ingestion-pipeline)
6. [Phase 3 — Core HR Metrics Engine & Dashboards](#phase-3--core-hr-metrics-engine--dashboards)
7. [Phase 4 — DEI Analytics & Pay Equity](#phase-4--dei-analytics--pay-equity)
8. [Phase 5 — Attrition Prediction & Flight Risk Scoring](#phase-5--attrition-prediction--flight-risk-scoring)
9. [Phase 6 — Natural Language Query Interface](#phase-6--natural-language-query-interface)
10. [Phase 7 — ISO 30414 & Compliance Reporting](#phase-7--iso-30414--compliance-reporting)
11. [Phase 8 — Engagement Surveys & Cross-Signal Correlation](#phase-8--engagement-surveys--cross-signal-correlation)
12. [Phase 9 — Org Structure Analysis & Span-of-Control](#phase-9--org-structure-analysis--span-of-control)
13. [Phase 10 — Data Science Access Layer & API](#phase-10--data-science-access-layer--api)
14. [Phase 11 — ESG Disclosures & XBRL Export](#phase-11--esg-disclosures--xbrl-export)
15. [Phase 12 — Hardening, Benchmarking & GA Readiness](#phase-12--hardening-benchmarking--ga-readiness)
16. [Definition of Done](#definition-of-done)

---

## Technology Decisions

### Database: PostgreSQL 16+

**Rationale:** The data model research produced four candidates — normalized relational, event-sourced CQRS, hybrid relational+JSONB, and graph-relational. The selected approach is **Hybrid Relational + JSONB (Data Model Suggestion 3)** for the MVP, with elements from the normalized model (Suggestion 1) for standards-aligned metric tables.

- **Why Hybrid over Pure Normalized:** HR data varies significantly across jurisdictions (Brazil requires CPF, Germany requires tax class, Singapore requires CPF contribution rates). A pure normalized model with 30+ tables requires migrations for every new field. The hybrid model keeps 20 tables with JSONB extension columns for jurisdiction-specific and custom fields, reducing time-to-MVP by approximately 30%.
- **Why not Event Sourced (Suggestion 2):** Event sourcing provides superior audit trails but adds write-path complexity and requires projection infrastructure. For MVP, the hybrid model's `employee_change_log` table provides 90% of the audit capability at 10% of the complexity. Event sourcing can be introduced post-GA if the regulatory audit trail proves insufficient.
- **Why not Graph-Relational (Suggestion 4):** Graph queries for span-of-control and ONA are valuable but secondary to core analytics. PostgreSQL recursive CTEs handle hierarchical queries adequately for organizations under 50,000 employees. Graph layer is deferred to Phase 9 as PostgreSQL-native tables.
- **Why PostgreSQL specifically:** Row-Level Security for multi-tenancy, native JSONB with GIN indexes, recursive CTEs for org hierarchy, `GENERATED ALWAYS AS` for computed columns (risk tiers, pay equity significance), partitioning for audit logs, and the largest available talent pool.

### Backend: Python 3.12+ with FastAPI

**Rationale:**
- FastAPI provides async REST API with automatic OpenAPI 3.1 spec generation — a requirement from the standards research.
- Python is the dominant language for ML/data science — the attrition prediction and NL query features require scikit-learn, SHAP, and LLM integration.
- SQLAlchemy 2.0 for ORM with async support and JSONB column mapping.
- Alembic for schema migrations.
- Pydantic v2 for request/response validation and JSONB schema enforcement.
- Celery + Redis for async task execution (HRIS sync, model training, metric calculation).

### Frontend: Next.js 15 (React 19) with TypeScript

**Rationale:**
- Server-side rendering for dashboard performance with large datasets.
- React ecosystem has the most mature charting libraries for HR analytics dashboards (Recharts, Nivo, Tremor).
- TypeScript for type safety across the frontend codebase.
- Tailwind CSS + shadcn/ui for consistent, accessible component library.
- TanStack Table for data-heavy tabular views (employee lists, metric tables).

### ML/AI: scikit-learn + SHAP + LLM API (Claude/OpenAI)

**Rationale:**
- scikit-learn for attrition prediction models (gradient boosted trees) — well-understood, auditable, and deployable without GPU infrastructure.
- SHAP (SHapley Additive exPlanations) for model explainability — required for GDPR Article 22 compliance and IEEE 7003-2024 bias auditing.
- LLM API (Claude API preferred, with OpenAI fallback) for natural language query interpretation and narrative report generation. Self-hosted LLM option deferred to post-GA.
- Fairlearn for algorithmic bias detection and mitigation, implementing IEEE 7003-2024 adverse impact ratio calculations.

### Authentication: OIDC + OAuth 2.0 (RFC 9700)

**Rationale:**
- OpenID Connect for SSO with enterprise identity providers (Okta, Azure AD, Google Workspace) — a requirement for enterprise HR platforms.
- OAuth 2.0 with PKCE for all API authentication, following RFC 9700 (January 2025) security best practices.
- JWT (RFC 7519) for API bearer tokens.
- Role-based access control with five built-in roles: admin, chro, hrbp, analyst, viewer.

### Deployment: Docker Compose (self-hosted) + Kubernetes Helm chart

**Rationale:**
- Self-hosted deployment is a core differentiator (full data sovereignty). Docker Compose provides the simplest self-hosted path.
- Kubernetes Helm chart for organizations with existing k8s infrastructure.
- No managed SaaS offering in initial release — avoids GDPR data transfer obligations.

### Licence: Apache 2.0

**Rationale:**
- Permissive licence allows organizations to self-host without copyleft obligations on their HRIS configurations or custom analytics models.
- Apache 2.0 preferred over MIT for patent grant clause — relevant given the ML model components.
- Avoids GPL contamination risk identified in the research (OrangeHRM is GPL-2.0).

---

## Project Structure

```
people-analytics-platform/
├── docker-compose.yml
├── docker-compose.dev.yml
├── Makefile
├── README.md
├── CONTRIBUTING.md
├── LICENSE                          # Apache 2.0
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                   # lint, test, type-check
│   │   ├── release.yml              # semantic release + Docker image publish
│   │   └── security.yml             # dependency audit, SAST
│   └── ISSUE_TEMPLATE/
├── docs/
│   ├── architecture.md
│   ├── api-reference.md             # generated from OpenAPI spec
│   ├── deployment-guide.md
│   ├── hris-connectors.md
│   └── iso30414-metrics.md
├── backend/
│   ├── pyproject.toml               # Python project config (uv/poetry)
│   ├── alembic/
│   │   ├── alembic.ini
│   │   └── versions/               # migration scripts
│   ├── app/
│   │   ├── main.py                  # FastAPI application entry
│   │   ├── config.py                # settings from env vars
│   │   ├── database.py              # SQLAlchemy engine + session
│   │   ├── models/                  # SQLAlchemy ORM models
│   │   │   ├── organization.py
│   │   │   ├── employee.py
│   │   │   ├── department.py
│   │   │   ├── position.py
│   │   │   ├── compensation.py
│   │   │   ├── turnover.py
│   │   │   ├── performance.py
│   │   │   ├── engagement.py
│   │   │   ├── flight_risk.py
│   │   │   ├── metric.py
│   │   │   └── audit.py
│   │   ├── schemas/                 # Pydantic request/response schemas
│   │   ├── api/                     # FastAPI route handlers
│   │   │   ├── v1/
│   │   │   │   ├── employees.py
│   │   │   │   ├── departments.py
│   │   │   │   ├── metrics.py
│   │   │   │   ├── dashboards.py
│   │   │   │   ├── predictions.py
│   │   │   │   ├── reports.py
│   │   │   │   ├── connectors.py
│   │   │   │   └── nlq.py           # natural language query endpoint
│   │   │   └── auth.py
│   │   ├── services/                # business logic layer
│   │   │   ├── metric_engine.py
│   │   │   ├── prediction_service.py
│   │   │   ├── nlq_service.py
│   │   │   ├── report_generator.py
│   │   │   ├── bias_auditor.py
│   │   │   └── sync_service.py
│   │   ├── connectors/              # HRIS data connectors
│   │   │   ├── base.py              # abstract connector interface
│   │   │   ├── bamboohr.py
│   │   │   ├── workday.py
│   │   │   ├── adp.py
│   │   │   ├── sap_sf.py
│   │   │   ├── orangehrm.py
│   │   │   ├── merge_dev.py         # Merge.dev unified API connector
│   │   │   ├── csv_import.py
│   │   │   └── generic_rest.py
│   │   ├── ml/                      # machine learning pipeline
│   │   │   ├── feature_engineering.py
│   │   │   ├── attrition_model.py
│   │   │   ├── model_trainer.py
│   │   │   ├── bias_audit.py
│   │   │   └── synthetic_data.py    # synthetic training data generator
│   │   ├── auth/                    # OIDC + RBAC
│   │   │   ├── oidc.py
│   │   │   ├── jwt.py
│   │   │   └── rbac.py
│   │   └── tasks/                   # Celery async tasks
│   │       ├── hris_sync.py
│   │       ├── metric_calculation.py
│   │       ├── model_training.py
│   │       └── report_generation.py
│   └── tests/
│       ├── conftest.py
│       ├── factories/               # test data factories
│       ├── unit/
│       ├── integration/
│       └── e2e/
├── frontend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── next.config.ts
│   ├── src/
│   │   ├── app/                     # Next.js App Router
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx             # landing / login
│   │   │   ├── (auth)/
│   │   │   │   └── login/
│   │   │   ├── (dashboard)/
│   │   │   │   ├── layout.tsx       # dashboard shell with nav
│   │   │   │   ├── overview/        # executive overview
│   │   │   │   ├── headcount/
│   │   │   │   ├── attrition/
│   │   │   │   ├── dei/
│   │   │   │   ├── compensation/
│   │   │   │   ├── flight-risk/
│   │   │   │   ├── engagement/
│   │   │   │   ├── reports/
│   │   │   │   ├── ask/             # NL query interface
│   │   │   │   └── settings/
│   │   │   └── api/                 # Next.js API routes (BFF)
│   │   ├── components/
│   │   │   ├── ui/                  # shadcn/ui primitives
│   │   │   ├── charts/              # reusable chart components
│   │   │   ├── dashboards/          # dashboard page components
│   │   │   └── data-tables/
│   │   ├── lib/
│   │   │   ├── api-client.ts        # typed API client
│   │   │   ├── auth.ts
│   │   │   └── utils.ts
│   │   └── types/
│   │       └── api.ts               # generated from OpenAPI spec
│   └── tests/
│       ├── unit/
│       └── e2e/                     # Playwright
├── infra/
│   ├── helm/
│   │   └── people-analytics/
│   │       ├── Chart.yaml
│   │       ├── values.yaml
│   │       └── templates/
│   └── scripts/
│       ├── init-db.sh
│       ├── seed-metrics.sql         # ISO 30414 metric definitions
│       └── seed-synthetic.py        # generate synthetic test data
└── seed/
    ├── iso30414_metrics.json        # 69 metric definitions
    ├── gri_disclosures.json
    └── synthetic_org_500.json       # 500-employee synthetic org for demos
```

---

## Phase Dependency Graph

```
Phase 1 (Foundation)
  |
  ├──> Phase 2 (HRIS Ingestion)
  |      |
  |      ├──> Phase 3 (Metrics Engine)
  |      |      |
  |      |      ├──> Phase 4 (DEI & Pay Equity)
  |      |      |      |
  |      |      |      └──> Phase 7 (ISO 30414 Reporting)
  |      |      |             |
  |      |      |             └──> Phase 11 (ESG & XBRL)
  |      |      |
  |      |      ├──> Phase 5 (Attrition Prediction) ──> Phase 6 (NL Query)
  |      |      |
  |      |      └──> Phase 8 (Engagement & Cross-Signal)
  |      |
  |      └──> Phase 9 (Org Structure / Graph)
  |
  └──> Phase 10 (Data Science API) [can start after Phase 3]
  
Phase 12 (Hardening & GA) depends on all phases 1-11
```

**Critical path:** Phase 1 -> 2 -> 3 -> 5 -> 6 (foundation through NL query = MVP differentiator)

**Parallelizable after Phase 3:**
- Phase 4 (DEI) and Phase 5 (Attrition) can run in parallel
- Phase 8 (Engagement) can run in parallel with Phase 7
- Phase 10 (Data Science API) can start after Phase 3
- Phase 9 (Org Structure) can start after Phase 2

---

## Phase 1 — Foundation: Data Model, Auth & Multi-Tenancy

**Goal:** Establish the database schema, authentication system, multi-tenant isolation, and project scaffolding. At the end of this phase, a developer can start the application, authenticate via OIDC, and see an empty dashboard shell with tenant isolation enforced.

**Duration estimate:** 4-5 weeks

### Task 1.1 — Project Scaffolding & CI Pipeline

**What:** Initialize the monorepo with backend (FastAPI), frontend (Next.js), Docker Compose for local development, and GitHub Actions CI pipeline.

**Design:**

```python
# backend/app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.config import settings
from app.api.v1 import router as v1_router
from app.database import engine

app = FastAPI(
    title="People Analytics Platform",
    version="0.1.0",
    docs_url="/api/docs",
    openapi_url="/api/openapi.json",
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(v1_router, prefix="/api/v1")

@app.get("/health")
async def health():
    return {"status": "ok", "version": "0.1.0"}
```

```yaml
# docker-compose.dev.yml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: people_analytics
      POSTGRES_USER: pa_dev
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    volumes:
      - ./backend:/app
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
    environment:
      DATABASE_URL: postgresql+asyncpg://pa_dev:dev_password@db:5432/people_analytics
      REDIS_URL: redis://redis:6379/0

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    volumes:
      - ./frontend:/app
      - /app/node_modules
    ports:
      - "3000:3000"
    depends_on:
      - backend

volumes:
  pgdata:
```

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: test_pa
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync --frozen
        working-directory: backend
      - run: uv run ruff check .
        working-directory: backend
      - run: uv run mypy app/
        working-directory: backend
      - run: uv run pytest --cov=app tests/
        working-directory: backend
        env:
          DATABASE_URL: postgresql+asyncpg://test:test@localhost:5432/test_pa
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci
        working-directory: frontend
      - run: npm run lint
        working-directory: frontend
      - run: npm run type-check
        working-directory: frontend
      - run: npm test
        working-directory: frontend
```

**Testing:**
- `docker compose -f docker-compose.dev.yml up` starts all services without errors
- `GET /health` returns `{"status": "ok"}` with HTTP 200
- CI pipeline passes on a clean commit: ruff lint, mypy type-check, pytest, eslint, tsc
- Frontend renders at `http://localhost:3000` without errors

---

### Task 1.2 — Database Schema (Hybrid Relational + JSONB)

**What:** Implement the core database schema using Alembic migrations, based on Data Model Suggestion 3 (Hybrid Relational + JSONB). Create the 20 core tables with RLS policies, indexes, and seed data for ISO 30414 metric definitions.

**Design:**

```python
# backend/app/models/employee.py
from sqlalchemy import (
    Column, String, Date, Boolean, Numeric, ForeignKey,
    Index, text, UniqueConstraint
)
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.orm import relationship
from app.database import Base
import uuid

class Employee(Base):
    __tablename__ = "employee"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    organization_id = Column(UUID(as_uuid=True), ForeignKey("organization.id"), nullable=False)
    employee_number = Column(String, nullable=False)

    # Universal relational fields
    given_name = Column(String, nullable=False)
    family_name = Column(String, nullable=False)
    email = Column(String)
    hire_date = Column(Date, nullable=False)
    termination_date = Column(Date)
    employment_status = Column(String, nullable=False, default="active")
    contract_type = Column(String, nullable=False, default="permanent")
    is_full_time = Column(Boolean, nullable=False, default=True)
    fte_percentage = Column(Numeric(5, 2), default=100.00)
    country_code = Column(String(2), nullable=False)
    region_code = Column(String)

    # DEI fields — relational for aggregation
    gender_code = Column(String)
    date_of_birth = Column(Date)
    age_group = Column(String)

    # Current assignment (denormalized)
    department_id = Column(UUID(as_uuid=True), ForeignKey("department.id"))
    position_id = Column(UUID(as_uuid=True), ForeignKey("position.id"))
    manager_id = Column(UUID(as_uuid=True), ForeignKey("employee.id"))
    job_level = Column(Integer)

    # Current compensation (denormalized)
    base_salary = Column(Numeric(12, 2))
    currency_code = Column(String(3), default="USD")
    total_comp = Column(Numeric(12, 2))

    # JSONB extension columns
    sensitive_attributes = Column(JSONB, default={})
    jurisdiction_data = Column(JSONB, default={})
    custom_fields = Column(JSONB, default={})

    collective_bargaining = Column(Boolean, default=False)

    __table_args__ = (
        UniqueConstraint("organization_id", "employee_number"),
        Index("idx_emp_org", "organization_id"),
        Index("idx_emp_status", "employment_status"),
        Index("idx_emp_dept", "department_id"),
        Index("idx_emp_country", "country_code"),
        Index("idx_emp_gender", "gender_code"),
        Index("idx_emp_hire", "hire_date"),
    )
```

```sql
-- seed/iso30414_metrics.sql (excerpt — 69 metrics total)
INSERT INTO metric_definition (code, name, iso_area, formula, unit, gri_reference, esrs_reference) VALUES
('ISO30414_C01', 'Total workforce costs', 'costs', 'SUM(total_comp) for all active employees in period', 'currency', NULL, 'ESRS S1-64'),
('ISO30414_D01', 'Workforce diversity by age group', 'diversity', 'COUNT(employees) GROUP BY age_group / total_headcount * 100', 'percentage', 'GRI 405-1', 'ESRS S1-9'),
('ISO30414_D02', 'Workforce diversity by gender', 'diversity', 'COUNT(employees) GROUP BY gender_code / total_headcount * 100', 'percentage', 'GRI 405-1', 'ESRS S1-9'),
('ISO30414_RT01', 'Turnover rate', 'recruitment_turnover', 'COUNT(terminations) / AVG(headcount) * 100 in period', 'percentage', 'GRI 401-1', 'ESRS S1-72'),
('ISO30414_RT02', 'Voluntary turnover rate', 'recruitment_turnover', 'COUNT(voluntary_terminations) / AVG(headcount) * 100', 'percentage', 'GRI 401-1', 'ESRS S1-72'),
('ISO30414_RT03', 'Time to fill', 'recruitment_turnover', 'AVG(filled_date - opened_date) for filled requisitions', 'days', NULL, NULL),
('ISO30414_RT04', 'Cost per hire', 'recruitment_turnover', 'SUM(recruitment_costs) / COUNT(hires) in period', 'currency', NULL, NULL),
('ISO30414_P01', 'Revenue per employee', 'productivity', 'total_revenue / AVG(headcount)', 'currency', NULL, 'ESRS S1-66'),
('ISO30414_SD01', 'Training hours per employee', 'skills_development', 'SUM(training_hours) / AVG(headcount)', 'hours', 'GRI 404-1', 'ESRS S1-68'),
('ISO30414_HS01', 'Lost time injury frequency rate', 'health_safety', '(lost_time_injuries * 1000000) / total_hours_worked', 'ratio', 'GRI 403-9', 'ESRS S1-88');
```

**Testing:**
- `alembic upgrade head` creates all 20 tables without errors on a clean database
- `alembic downgrade base` drops all tables cleanly (reversible migrations)
- RLS policy test: set `app.current_org_id` to Org A, query employee table, verify only Org A employees are returned even if Org B data exists
- JSONB GIN index test: `EXPLAIN ANALYZE` on `WHERE jurisdiction_data @> '{"tax_class": 1}'` shows index scan, not sequential scan
- ISO 30414 metric definitions seeded: `SELECT COUNT(*) FROM metric_definition` returns 69
- Unique constraint test: inserting duplicate `(organization_id, employee_number)` raises `IntegrityError`

---

### Task 1.3 — Authentication & Authorization (OIDC + RBAC)

**What:** Implement OpenID Connect authentication supporting Okta, Azure AD, and Google Workspace as identity providers. Implement role-based access control with five roles (admin, chro, hrbp, analyst, viewer) and tenant-scoped permissions.

**Design:**

```python
# backend/app/auth/oidc.py
from authlib.integrations.starlette_client import OAuth
from app.config import settings

oauth = OAuth()
oauth.register(
    name="oidc",
    client_id=settings.oidc_client_id,
    client_secret=settings.oidc_client_secret,
    server_metadata_url=settings.oidc_discovery_url,
    client_kwargs={"scope": "openid email profile"},
)

# backend/app/auth/rbac.py
from enum import Enum
from functools import wraps
from fastapi import Depends, HTTPException, status
from app.auth.jwt import get_current_user

class Role(str, Enum):
    ADMIN = "admin"
    CHRO = "chro"
    HRBP = "hrbp"
    ANALYST = "analyst"
    VIEWER = "viewer"

ROLE_HIERARCHY = {
    Role.ADMIN: {Role.ADMIN, Role.CHRO, Role.HRBP, Role.ANALYST, Role.VIEWER},
    Role.CHRO: {Role.CHRO, Role.HRBP, Role.ANALYST, Role.VIEWER},
    Role.HRBP: {Role.HRBP, Role.VIEWER},
    Role.ANALYST: {Role.ANALYST, Role.VIEWER},
    Role.VIEWER: {Role.VIEWER},
}

def require_role(minimum_role: Role):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, current_user=Depends(get_current_user), **kwargs):
            if current_user.role not in ROLE_HIERARCHY.get(minimum_role, set()):
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail=f"Role '{minimum_role.value}' or higher required",
                )
            return await func(*args, current_user=current_user, **kwargs)
        return wrapper
    return decorator
```

```python
# backend/app/auth/jwt.py
from datetime import datetime, timedelta, timezone
import jwt
from app.config import settings

def create_access_token(user_id: str, org_id: str, role: str) -> str:
    payload = {
        "sub": user_id,
        "org_id": org_id,
        "role": role,
        "exp": datetime.now(timezone.utc) + timedelta(hours=settings.jwt_expiry_hours),
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.jwt_secret, algorithm="HS256")

async def get_current_user(token: str = Depends(oauth2_scheme)) -> UserContext:
    """Decode JWT bearer token and set PostgreSQL session variable for RLS."""
    payload = jwt.decode(token, settings.jwt_secret, algorithms=["HS256"])
    # Set RLS context for the database session
    await db.execute(text(f"SET app.current_org_id = '{payload['org_id']}'"))
    return UserContext(
        user_id=payload["sub"],
        organization_id=payload["org_id"],
        role=Role(payload["role"]),
    )
```

**Testing:**
- OIDC flow: mock identity provider issues ID token; backend exchanges code for token and creates JWT session
- JWT validation: expired token returns 401; malformed token returns 401; valid token returns user context
- RBAC enforcement: `VIEWER` role accessing a `CHRO`-required endpoint returns 403
- RBAC hierarchy: `ADMIN` role can access all `CHRO`, `HRBP`, `ANALYST`, `VIEWER` endpoints
- RLS integration: after JWT decode, `app.current_org_id` is set on the database session; queries return only the authenticated tenant's data
- SSO provider matrix: test OIDC flow with mock Okta, Azure AD, and Google Workspace discovery documents

---

### Task 1.4 — Frontend Dashboard Shell & Navigation

**What:** Create the Next.js application shell with authenticated routing, sidebar navigation, and empty dashboard pages for each analytics module.

**Design:**

```tsx
// frontend/src/app/(dashboard)/layout.tsx
import { Sidebar } from "@/components/sidebar";
import { requireAuth } from "@/lib/auth";

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const user = await requireAuth();
  return (
    <div className="flex h-screen">
      <Sidebar user={user} />
      <main className="flex-1 overflow-auto p-6 bg-gray-50">
        {children}
      </main>
    </div>
  );
}

// frontend/src/components/sidebar.tsx
const navItems = [
  { label: "Overview", href: "/overview", icon: LayoutDashboard },
  { label: "Headcount", href: "/headcount", icon: Users },
  { label: "Attrition", href: "/attrition", icon: TrendingDown },
  { label: "DEI", href: "/dei", icon: Heart },
  { label: "Compensation", href: "/compensation", icon: DollarSign },
  { label: "Flight Risk", href: "/flight-risk", icon: AlertTriangle, minRole: "analyst" },
  { label: "Engagement", href: "/engagement", icon: MessageSquare },
  { label: "Reports", href: "/reports", icon: FileText },
  { label: "Ask", href: "/ask", icon: MessageCircle },
  { label: "Settings", href: "/settings", icon: Settings, minRole: "admin" },
];
```

**Testing:**
- Unauthenticated user visiting `/overview` is redirected to `/login`
- Authenticated user sees sidebar with navigation items appropriate to their role
- `VIEWER` role does not see "Flight Risk" or "Settings" nav items
- All dashboard pages render without errors (empty state with "No data yet" messaging)
- Responsive layout: sidebar collapses on screens < 768px
- Keyboard navigation: Tab through all nav items, Enter activates link

---

### Task 1.5 — Audit Logging Foundation

**What:** Implement the audit_log table and middleware that records every API action with user, resource, and timestamp. Required for CSRD third-party assurance and GDPR compliance.

**Design:**

```python
# backend/app/services/audit_service.py
from app.models.audit import AuditLog
from app.database import AsyncSession

class AuditService:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def log(
        self,
        organization_id: str,
        user_id: str | None,
        action: str,       # view, export, query, model_run, report_generate
        resource_type: str, # employee, report, metric, model
        resource_id: str | None = None,
        details: dict | None = None,
        ip_address: str | None = None,
    ):
        entry = AuditLog(
            organization_id=organization_id,
            user_id=user_id,
            action=action,
            resource_type=resource_type,
            resource_id=resource_id,
            details=details or {},
            ip_address=ip_address,
        )
        self.session.add(entry)
        await self.session.flush()

# FastAPI middleware to auto-audit all non-GET requests
@app.middleware("http")
async def audit_middleware(request: Request, call_next):
    response = await call_next(request)
    if request.method != "GET" and hasattr(request.state, "user"):
        await audit_service.log(
            organization_id=request.state.user.organization_id,
            user_id=request.state.user.user_id,
            action=f"{request.method} {request.url.path}",
            resource_type=extract_resource_type(request.url.path),
            ip_address=request.client.host,
        )
    return response
```

**Testing:**
- POST to any endpoint creates an audit_log entry with correct user_id, org_id, action, and IP
- GET requests do not create audit entries (read-heavy analytics should not flood the log)
- Audit log entries are queryable by date range, user, and resource type
- Audit log table is partitioned by month (verify partition creation for current month)
- Audit log respects RLS: Org A admin cannot query Org B audit entries

---

## Phase 2 — HRIS Data Ingestion Pipeline

**Goal:** Build the connector framework and implement at least two HRIS connectors (BambooHR and CSV import) so that organizations can load employee data into the platform. At the end of this phase, an organization can connect their HRIS and see employee data populated in the database.

**Duration estimate:** 4-5 weeks

### Task 2.1 — Connector Framework & Abstract Interface

**What:** Define the abstract connector interface that all HRIS connectors implement. Each connector must handle authentication (OAuth 2.0), field mapping (HRIS fields to internal schema), incremental sync (detect changes since last sync), and error handling.

**Design:**

```python
# backend/app/connectors/base.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime
from typing import AsyncIterator

@dataclass
class SyncResult:
    created: int
    updated: int
    errors: list[dict]
    started_at: datetime
    completed_at: datetime

@dataclass
class EmployeeRecord:
    """Normalized employee record from any HRIS source."""
    employee_number: str
    given_name: str
    family_name: str
    email: str | None
    hire_date: str  # ISO 8601 date
    termination_date: str | None
    employment_status: str
    contract_type: str
    department_name: str | None
    position_title: str | None
    manager_employee_number: str | None
    country_code: str
    gender_code: str | None
    base_salary: float | None
    currency_code: str | None
    custom_fields: dict  # anything the connector doesn't map to standard fields

class BaseConnector(ABC):
    """Abstract HRIS connector interface."""

    @abstractmethod
    async def authenticate(self, config: dict) -> bool:
        """Validate credentials and establish connection."""

    @abstractmethod
    async def test_connection(self) -> bool:
        """Verify the connection is alive and permissions are sufficient."""

    @abstractmethod
    async def fetch_employees(
        self, since: datetime | None = None
    ) -> AsyncIterator[EmployeeRecord]:
        """Yield employee records, optionally only those modified since `since`."""

    @abstractmethod
    async def fetch_departments(self) -> AsyncIterator[dict]:
        """Yield department records."""

    @abstractmethod
    def get_field_mapping(self) -> dict[str, str]:
        """Return default field mapping from source fields to internal schema."""
```

```python
# backend/app/services/sync_service.py
class SyncService:
    async def run_sync(
        self, org_id: str, data_source_id: str
    ) -> SyncResult:
        source = await self.get_data_source(data_source_id)
        connector = ConnectorFactory.create(source.source_type)
        await connector.authenticate(source.connection_config)

        result = SyncResult(created=0, updated=0, errors=[], ...)
        async for record in connector.fetch_employees(since=source.last_sync_at):
            try:
                employee = self.map_to_employee(record, source.field_mapping)
                existing = await self.find_employee(org_id, record.employee_number)
                if existing:
                    await self.update_employee(existing, employee)
                    await self.log_changes(existing, employee)  # employee_change_log
                    result.updated += 1
                else:
                    await self.create_employee(org_id, employee)
                    result.created += 1
            except Exception as e:
                result.errors.append({"employee_number": record.employee_number, "error": str(e)})

        source.last_sync_at = datetime.now(timezone.utc)
        source.sync_status = "success" if not result.errors else "partial"
        return result
```

**Testing:**
- `ConnectorFactory.create("bamboohr")` returns a `BambooHRConnector` instance
- `ConnectorFactory.create("unknown")` raises `ValueError`
- `SyncService.run_sync` with a mock connector that yields 100 employees creates 100 employee records
- Re-running sync with 5 changed records updates 5 and creates 0
- Sync with a record that fails validation adds an error to `result.errors` but continues processing remaining records
- `employee_change_log` entries are created for every field change during sync
- `data_source.last_sync_at` is updated after successful sync
- `data_source.sync_status` is "success" for clean sync, "partial" for sync with errors

---

### Task 2.2 — BambooHR Connector

**What:** Implement the BambooHR connector using OAuth 2.0 (required for new integrations since April 2025) and the BambooHR REST API. Support full and incremental sync, field mapping, and custom field extraction.

**Design:**

```python
# backend/app/connectors/bamboohr.py
import httpx
from app.connectors.base import BaseConnector, EmployeeRecord

class BambooHRConnector(BaseConnector):
    BASE_URL = "https://api.bamboohr.com/api/gateway.php"

    def __init__(self):
        self.client: httpx.AsyncClient | None = None
        self.subdomain: str = ""

    async def authenticate(self, config: dict) -> bool:
        self.subdomain = config["subdomain"]
        self.client = httpx.AsyncClient(
            base_url=f"{self.BASE_URL}/{self.subdomain}/v1",
            headers={
                "Authorization": f"Bearer {config['access_token']}",
                "Accept": "application/json",
            },
        )
        return await self.test_connection()

    async def test_connection(self) -> bool:
        response = await self.client.get("/employees/directory")
        return response.status_code == 200

    async def fetch_employees(
        self, since: datetime | None = None
    ) -> AsyncIterator[EmployeeRecord]:
        fields = "id,firstName,lastName,workEmail,hireDate,terminationDate,status,"
        fields += "employmentHistoryStatus,department,jobTitle,supervisor,country,"
        fields += "gender,payRate,payPer,paidPer"

        if since:
            # Use BambooHR's "changed since" endpoint
            response = await self.client.get(
                "/employees/changed",
                params={"since": since.isoformat(), "type": "updated"},
            )
        else:
            response = await self.client.get(
                "/reports/custom",
                params={"format": "JSON"},
                json={"fields": fields.split(",")},
            )

        data = response.json()
        for emp in data.get("employees", []):
            yield EmployeeRecord(
                employee_number=str(emp["id"]),
                given_name=emp.get("firstName", ""),
                family_name=emp.get("lastName", ""),
                email=emp.get("workEmail"),
                hire_date=emp.get("hireDate"),
                termination_date=emp.get("terminationDate"),
                employment_status=self._map_status(emp.get("status")),
                contract_type=self._map_contract_type(emp.get("employmentHistoryStatus")),
                department_name=emp.get("department"),
                position_title=emp.get("jobTitle"),
                manager_employee_number=emp.get("supervisorEId"),
                country_code=self._map_country(emp.get("country")),
                gender_code=self._map_gender(emp.get("gender")),
                base_salary=self._parse_salary(emp.get("payRate")),
                currency_code="USD",  # BambooHR default; override from pay config
                custom_fields={
                    k: v for k, v in emp.items()
                    if k not in self._standard_fields
                },
            )
```

**Testing:**
- Integration test with BambooHR API sandbox: authenticate, fetch directory, parse 10+ employees
- Mock test: connector correctly maps BambooHR field names to `EmployeeRecord` fields (firstName -> given_name, lastName -> family_name)
- Gender mapping: "Male" -> "1", "Female" -> "2", "Prefer not to say" -> "9" (ISO 5218)
- Country mapping: "United States" -> "US", "United Kingdom" -> "GB" (ISO 3166-1)
- Incremental sync: `since` parameter correctly filters to only changed records
- Error handling: expired OAuth token returns clear error message with re-auth instructions
- Custom fields: BambooHR custom fields not in the standard mapping are captured in `custom_fields` dict
- Rate limiting: connector respects BambooHR's rate limits (max 100 requests per 15 minutes)

---

### Task 2.3 — CSV Import Connector

**What:** Implement a CSV/XLSX bulk import connector with column mapping UI, data validation, and preview before import. This is the zero-integration path for organizations that export from any HRIS.

**Design:**

```python
# backend/app/connectors/csv_import.py
import csv
import io
from app.connectors.base import BaseConnector, EmployeeRecord

class CSVImportConnector(BaseConnector):
    REQUIRED_COLUMNS = {"employee_number", "given_name", "family_name", "hire_date", "country_code"}

    async def parse_and_validate(
        self, file_content: bytes, column_mapping: dict[str, str]
    ) -> tuple[list[EmployeeRecord], list[dict]]:
        """Parse CSV, apply column mapping, validate, return records and errors."""
        records = []
        errors = []
        reader = csv.DictReader(io.StringIO(file_content.decode("utf-8")))

        for row_num, row in enumerate(reader, start=2):  # 2 because row 1 is header
            mapped = {internal: row.get(csv_col, "") for internal, csv_col in column_mapping.items()}
            validation_errors = self._validate_row(mapped, row_num)
            if validation_errors:
                errors.extend(validation_errors)
                continue
            records.append(self._to_employee_record(mapped))

        return records, errors

    async def preview(
        self, file_content: bytes, column_mapping: dict[str, str], max_rows: int = 10
    ) -> dict:
        """Return preview of mapped data before committing import."""
        records, errors = await self.parse_and_validate(file_content, column_mapping)
        return {
            "total_rows": len(records) + len(errors),
            "valid_rows": len(records),
            "error_count": len(errors),
            "preview": [r.__dict__ for r in records[:max_rows]],
            "errors": errors[:20],
            "detected_columns": list(csv.DictReader(io.StringIO(file_content.decode())).fieldnames or []),
        }
```

```tsx
// frontend/src/app/(dashboard)/settings/import/page.tsx — column mapping UI
// Step 1: Upload CSV
// Step 2: Map detected columns to internal fields (drag-drop or dropdown)
// Step 3: Preview mapped data (show 10 rows + validation errors)
// Step 4: Confirm import
```

**Testing:**
- Upload valid CSV with 500 rows: all 500 imported, 0 errors
- Upload CSV with 5 missing required fields (hire_date): 5 errors reported, 495 imported
- Upload CSV with duplicate employee_numbers: updates existing records, creates new ones
- Column mapping: user maps "First Name" -> "given_name", preview reflects correct mapping
- XLSX support: upload .xlsx file, parser extracts data correctly
- Encoding: CSV with UTF-8 BOM, Latin-1, and UTF-16 encodings all parse correctly
- Large file: 50,000-row CSV imports within 60 seconds with progress reporting
- Preview endpoint returns first 10 rows without committing any data

---

### Task 2.4 — Data Source Management UI

**What:** Build the settings page where admins configure HRIS connections, trigger syncs, view sync history, and manage field mappings.

**Design:**

```tsx
// frontend/src/app/(dashboard)/settings/connectors/page.tsx
// - List configured data sources with status (last sync, sync status)
// - "Add Connector" button -> modal with connector type selection
// - BambooHR: OAuth flow (redirect to BambooHR, callback with auth code)
// - CSV: file upload with column mapping
// - Each connector shows: sync history, field mapping editor, "Sync Now" button
// - Sync progress: real-time status via polling or SSE
```

**Testing:**
- Admin can add a new BambooHR connector by entering subdomain and completing OAuth flow
- Admin can trigger manual sync; UI shows progress (syncing... created 45, updated 12)
- Sync history shows last 10 syncs with created/updated/error counts
- Non-admin users cannot access connector settings (403)
- Field mapping editor: admin can remap source fields to target fields and save
- Delete connector: removes data source record and clears cached credentials

---

## Phase 3 — Core HR Metrics Engine & Dashboards

**Goal:** Implement the metric calculation engine that computes the 69 ISO 30414 metrics and build the core dashboards (headcount, attrition/turnover, overview). At the end of this phase, HR leaders can view headcount trends, turnover rates, and a KPI overview dashboard populated from their ingested HRIS data.

**Duration estimate:** 5-6 weeks

### Task 3.1 — Metric Calculation Engine

**What:** Build the service that calculates metrics from raw employee data and stores results in the `metric_value` table. Implement the first 15 most-used metrics: headcount, FTE count, voluntary turnover rate, involuntary turnover rate, total turnover rate, time-to-fill, cost-per-hire, absenteeism rate, new hire rate, average tenure, span-of-control, training hours per employee, training cost, revenue per employee (if data available), and gender diversity ratio.

**Design:**

```python
# backend/app/services/metric_engine.py
from dataclasses import dataclass
from datetime import date
from sqlalchemy import text
from app.database import AsyncSession

@dataclass
class MetricResult:
    metric_code: str
    value: float
    unit: str
    period_start: date
    period_end: date
    department_id: str | None
    data_lineage: str

class MetricEngine:
    """Calculates ISO 30414 metrics from raw employee data."""

    def __init__(self, session: AsyncSession, org_id: str):
        self.session = session
        self.org_id = org_id

    async def calculate_voluntary_turnover_rate(
        self, period_start: date, period_end: date, department_id: str | None = None
    ) -> MetricResult:
        """ISO30414_RT02: voluntary separations / avg headcount * 100"""
        dept_filter = "AND ea.department_id = :dept_id" if department_id else ""

        query = text(f"""
            WITH separations AS (
                SELECT COUNT(*) AS cnt
                FROM turnover_event te
                JOIN employee e ON te.employee_id = e.id
                LEFT JOIN employee_change_log ecl ON ecl.employee_id = e.id
                WHERE e.organization_id = :org_id
                  AND te.separation_date BETWEEN :start AND :end
                  AND te.turnover_type = 'voluntary'
                  {dept_filter}
            ),
            avg_headcount AS (
                SELECT COUNT(DISTINCT e.id) AS cnt
                FROM employee e
                WHERE e.organization_id = :org_id
                  AND e.hire_date <= :end
                  AND (e.termination_date IS NULL OR e.termination_date >= :start)
                  {dept_filter}
            )
            SELECT
                s.cnt AS voluntary_separations,
                ah.cnt AS avg_headcount,
                CASE WHEN ah.cnt > 0
                     THEN ROUND(s.cnt::NUMERIC / ah.cnt * 100, 2)
                     ELSE 0
                END AS rate
            FROM separations s, avg_headcount ah
        """)

        params = {"org_id": self.org_id, "start": period_start, "end": period_end}
        if department_id:
            params["dept_id"] = department_id

        result = await self.session.execute(query, params)
        row = result.first()
        return MetricResult(
            metric_code="ISO30414_RT02",
            value=float(row.rate),
            unit="percentage",
            period_start=period_start,
            period_end=period_end,
            department_id=department_id,
            data_lineage=f"voluntary_separations={row.voluntary_separations}, avg_headcount={row.avg_headcount}",
        )

    async def calculate_all(
        self, period_start: date, period_end: date
    ) -> list[MetricResult]:
        """Calculate all implemented metrics for the period."""
        results = []
        metric_calculators = [
            self.calculate_headcount,
            self.calculate_fte_count,
            self.calculate_voluntary_turnover_rate,
            self.calculate_involuntary_turnover_rate,
            self.calculate_total_turnover_rate,
            self.calculate_time_to_fill,
            self.calculate_cost_per_hire,
            self.calculate_absenteeism_rate,
            self.calculate_new_hire_rate,
            self.calculate_average_tenure,
            self.calculate_span_of_control,
            self.calculate_training_hours_per_employee,
            self.calculate_training_cost,
            self.calculate_gender_diversity_ratio,
        ]
        for calc in metric_calculators:
            try:
                result = await calc(period_start, period_end)
                results.append(result)
            except Exception as e:
                logger.warning(f"Metric calculation failed: {calc.__name__}: {e}")
        return results
```

**Testing:**
- Seed 500 synthetic employees with known turnover: 25 voluntary separations out of 500 = 5.00% voluntary turnover rate
- Verify metric calculation matches hand-calculated value to 2 decimal places
- Department-level breakdown: Engineering dept with 100 employees and 8 voluntary separations = 8.00%
- Edge cases: org with 0 employees returns 0 for all rate metrics (no division by zero)
- Period boundary: employee terminated on exactly `period_end` date is counted as a separation
- All 15 metrics calculate without error for a 500-employee synthetic org
- Metric values are stored in `metric_value` table with correct `period_start`, `period_end`, and `data_lineage`
- Recalculating for the same period overwrites existing metric values (upsert, not duplicate)

---

### Task 3.2 — Scheduled Metric Calculation (Celery Tasks)

**What:** Implement Celery tasks that automatically recalculate metrics on a configurable schedule (default: nightly). Include a manual "recalculate now" endpoint for on-demand refresh.

**Design:**

```python
# backend/app/tasks/metric_calculation.py
from celery import shared_task
from app.services.metric_engine import MetricEngine
from app.database import get_async_session

@shared_task(name="calculate_org_metrics")
def calculate_org_metrics(org_id: str):
    """Calculate all metrics for an organization for the current and previous period."""
    async def _run():
        async with get_async_session() as session:
            engine = MetricEngine(session, org_id)
            today = date.today()

            # Current quarter
            q_start = date(today.year, ((today.month - 1) // 3) * 3 + 1, 1)
            await engine.calculate_all(q_start, today)

            # Trailing 12 months
            t12_start = date(today.year - 1, today.month, today.day)
            await engine.calculate_all(t12_start, today)

            await session.commit()

    asyncio.run(_run())

# Celery beat schedule
CELERY_BEAT_SCHEDULE = {
    "nightly-metric-calculation": {
        "task": "calculate_org_metrics",
        "schedule": crontab(hour=2, minute=0),  # 2 AM daily
    },
}
```

**Testing:**
- Celery task `calculate_org_metrics` runs without error for a test org
- Metrics are recalculated for both current quarter and trailing 12 months
- Manual trigger via `POST /api/v1/metrics/recalculate` triggers immediate calculation
- Task is idempotent: running twice produces the same metric values
- Task failure (e.g., database connection lost) is logged and does not crash the worker
- Celery beat triggers the task at 2 AM (verify with test clock)

---

### Task 3.3 — Overview Dashboard

**What:** Build the executive overview dashboard that displays top-level KPIs with trend indicators, providing a single-screen summary for the CHRO.

**Design:**

```tsx
// frontend/src/app/(dashboard)/overview/page.tsx
// Layout: 2x4 grid of KPI cards at top, 2 charts below
//
// KPI Cards:
// - Total Headcount (with +/- change from last period)
// - Voluntary Turnover Rate % (with trend arrow)
// - Time to Fill (days, with trend)
// - New Hire Rate % (with trend)
// - Absenteeism Rate % (with trend)
// - Average Tenure (years, with trend)
// - Training Hours per Employee (with trend)
// - Gender Diversity Ratio (with trend)
//
// Charts:
// - Headcount trend line (12 months, with hires/terminations stacked below)
// - Turnover rate by department (horizontal bar chart)

// frontend/src/components/charts/kpi-card.tsx
interface KPICardProps {
  label: string;
  value: string | number;
  unit: string;
  trend: number;        // positive = up, negative = down
  trendDirection: "up-good" | "down-good"; // turnover going up is bad
  periodLabel: string;  // "vs. last quarter"
}
```

```python
# backend/app/api/v1/dashboards.py
@router.get("/overview")
async def get_overview_dashboard(
    current_user: UserContext = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    """Return overview dashboard data: KPIs + chart data."""
    engine = MetricEngine(session, current_user.organization_id)
    today = date.today()
    current_period = (date(today.year, ((today.month-1)//3)*3+1, 1), today)
    prev_period = (...) # previous quarter

    current_metrics = await engine.get_stored_metrics(*current_period)
    previous_metrics = await engine.get_stored_metrics(*prev_period)

    return {
        "kpis": [
            build_kpi("Total Headcount", current_metrics, previous_metrics, "ISO30414_HC01"),
            build_kpi("Voluntary Turnover", current_metrics, previous_metrics, "ISO30414_RT02"),
            # ... 6 more
        ],
        "headcount_trend": await get_headcount_trend(session, org_id, months=12),
        "turnover_by_department": await get_turnover_by_dept(session, org_id),
    }
```

**Testing:**
- Dashboard loads within 2 seconds for a 5,000-employee organization
- All 8 KPI cards display correct values matching the `metric_value` table
- Trend arrows: turnover going up shows red arrow; headcount going up shows green arrow
- Empty state: new organization with no data shows "Import data to see analytics" message
- Chart rendering: headcount trend displays 12 data points (one per month)
- Turnover by department chart: departments sorted by turnover rate descending
- Dashboard API returns 200 for all roles (viewer through admin)
- Responsive: KPI grid reflows from 4 columns to 2 columns on tablet, 1 on mobile

---

### Task 3.4 — Headcount Dashboard

**What:** Build a detailed headcount dashboard with filters by department, location, contract type, and time period. Include headcount breakdown visualizations and drill-down capability.

**Design:**

```tsx
// frontend/src/app/(dashboard)/headcount/page.tsx
// Filters bar: Department, Country, Contract Type, Date Range
// Metrics row: Total HC, FTE, New Hires, Terminations, Net Change
// Charts:
//   - Headcount over time (line, filterable by dimension)
//   - Headcount by department (treemap or horizontal bar)
//   - Headcount by country (choropleth map or bar chart)
//   - Headcount by contract type (pie/donut)
//   - Hiring vs. termination funnel by month (dual bar)
// Table: Employee list with sortable columns, pagination
```

**Testing:**
- Filtering by department: chart and table update to show only selected department
- Filtering by country: choropleth highlights selected country
- Date range filter: headcount values reflect point-in-time headcount (employees active on that date)
- Drill-down: clicking a department bar navigates to department detail view
- Export: "Download CSV" button exports the current filtered dataset
- Performance: dashboard loads within 3 seconds for 10,000 employees with department filter
- Empty department: departments with 0 employees still appear in the list (not silently hidden)

---

### Task 3.5 — Attrition/Turnover Dashboard

**What:** Build the attrition and turnover analytics dashboard with voluntary/involuntary split, reason analysis, and cohort views.

**Design:**

```tsx
// frontend/src/app/(dashboard)/attrition/page.tsx
// Filters: Department, Time Period, Turnover Type
// Metrics row: Total Turnover Rate, Voluntary Rate, Involuntary Rate, Avg Tenure at Exit
// Charts:
//   - Turnover rate trend (12-month line, voluntary vs. involuntary stacked)
//   - Turnover by reason category (horizontal bar: compensation, career_growth, manager, etc.)
//   - Turnover by tenure band (0-1yr, 1-3yr, 3-5yr, 5-10yr, 10+)
//   - Turnover by department (heatmap: department x month, color = turnover rate)
//   - New hire retention curve (Kaplan-Meier style: % remaining by month since hire)
// Table: Recent separations with date, type, reason, tenure, department
```

**Testing:**
- Voluntary/involuntary split: percentages sum to total turnover rate
- Reason analysis: bar chart shows correct counts by reason_category from `turnover_event`
- Tenure band: employees who left at 2.5 years appear in "1-3yr" band
- Heatmap: months with no turnover show neutral color, high-turnover months show red
- Retention curve: 100% at month 0, declining over time; curve shape matches synthetic data
- Filter interaction: selecting "Engineering" department updates all charts simultaneously
- CSV export of turnover data includes all columns with proper date formatting

---

## Phase 4 — DEI Analytics & Pay Equity

**Goal:** Build diversity, equity, and inclusion dashboards with representation tracking across the employee lifecycle and statistical pay equity analysis. At the end of this phase, organizations can monitor diversity representation and identify statistically significant pay gaps.

**Duration estimate:** 4-5 weeks

### Task 4.1 — DEI Representation Dashboard

**What:** Build the diversity representation dashboard tracking gender, ethnicity, and age group across hiring, promotion, compensation tiers, and attrition. Aligned with GRI 405-1 disclosure requirements.

**Design:**

```tsx
// frontend/src/app/(dashboard)/dei/page.tsx
// Tabs: Representation | Pay Equity | Lifecycle | Trends
//
// Representation tab:
// - Diversity overview cards: % women, % underrepresented minorities, median age
// - Representation by job level (stacked bar: IC levels 1-6, management, leadership)
// - Representation by department (grouped bar: each dept shows gender/ethnicity distribution)
// - Representation vs. industry benchmark (if benchmark data available)
//
// Lifecycle tab:
// - Hiring diversity: % of new hires by gender/ethnicity vs. overall org composition
// - Promotion equity: promotion rates by gender/ethnicity (are rates proportional?)
// - Attrition disparity: voluntary turnover rate by gender/ethnicity
//   (flag if any group's rate is >1.5x the org average)
```

```python
# backend/app/api/v1/dashboards.py
@router.get("/dei/representation")
async def get_dei_representation(
    dimension: str = Query("gender_code", enum=["gender_code", "ethnicity_code", "age_group"]),
    current_user: UserContext = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    query = text("""
        SELECT
            e.{dimension} AS group_value,
            p.job_level,
            COUNT(*) AS headcount,
            ROUND(COUNT(*)::NUMERIC / SUM(COUNT(*)) OVER (PARTITION BY p.job_level) * 100, 1) AS pct
        FROM employee e
        LEFT JOIN position p ON e.position_id = p.id
        WHERE e.organization_id = :org_id
          AND e.employment_status = 'active'
        GROUP BY e.{dimension}, p.job_level
        ORDER BY p.job_level, group_value
    """.format(dimension=dimension))

    result = await session.execute(query, {"org_id": current_user.organization_id})
    return [dict(row._mapping) for row in result]
```

**Testing:**
- Representation percentages sum to 100% within each job level
- Gender filter: selecting "gender_code" shows male/female/other distribution
- Ethnicity filter: selecting "ethnicity_code" shows ethnicity distribution
- Missing data: employees with NULL gender_code appear as "Not specified" in charts
- GRI 405-1 alignment: representation data includes all required dimensions (gender, age group, minority group membership)
- Lifecycle tab: hiring diversity vs. org composition shows whether hiring is improving diversity
- Attrition disparity: flag appears when any demographic group's turnover exceeds 1.5x average
- Data sensitivity: DEI dashboard requires minimum `analyst` role (not `viewer`)

---

### Task 4.2 — Pay Equity Analysis Engine

**What:** Implement statistical pay equity analysis that identifies compensation gaps after controlling for role, level, tenure, and location. Produce the `pay_equity_analysis` results with p-values and confidence intervals.

**Design:**

```python
# backend/app/services/pay_equity_service.py
import numpy as np
from scipy import stats
from sklearn.linear_model import LinearRegression

class PayEquityService:
    async def run_analysis(
        self, org_id: str, comparison_group: str = "gender"
    ) -> list[PayEquityResult]:
        """
        Run pay equity regression analysis:
        1. Fetch all active employees with salary, job_level, tenure, country
        2. Fit regression: salary ~ job_level + tenure + country + job_family
        3. Compute residuals by demographic group
        4. Test statistical significance of residual differences
        """
        employees = await self.fetch_employee_compensation(org_id)
        df = pd.DataFrame(employees)

        # Control variables
        X = pd.get_dummies(df[["job_level", "tenure_years", "country_code", "job_family"]])
        y = df["base_salary"]

        model = LinearRegression().fit(X, y)
        df["predicted_salary"] = model.predict(X)
        df["residual"] = df["base_salary"] - df["predicted_salary"]

        results = []
        reference_group = df[df[comparison_group] == self.get_reference(comparison_group)]

        for group_value in df[comparison_group].unique():
            if group_value == self.get_reference(comparison_group):
                continue
            target_group = df[df[comparison_group] == group_value]

            t_stat, p_value = stats.ttest_ind(
                reference_group["residual"],
                target_group["residual"],
                equal_var=False,  # Welch's t-test
            )

            raw_gap = (
                target_group["base_salary"].median() / reference_group["base_salary"].median() - 1
            ) * 100

            adjusted_gap = (
                target_group["residual"].mean() / reference_group["base_salary"].mean()
            ) * 100

            results.append(PayEquityResult(
                comparison_group=comparison_group,
                reference_group=self.get_reference(comparison_group),
                target_group=group_value,
                raw_gap_pct=round(raw_gap, 3),
                adjusted_gap_pct=round(adjusted_gap, 3),
                p_value=round(p_value, 6),
                sample_size=len(target_group),
                is_significant=p_value < 0.05,
            ))

        return results
```

**Testing:**
- Synthetic data with known 5% gender pay gap (after controls): analysis detects gap within 1% of true value
- Synthetic data with no pay gap: adjusted_gap_pct is within +/-1% of zero, p_value > 0.05
- Small sample size warning: groups with fewer than 30 members produce a warning flag
- Controlling for job level: raw gap of 15% reduces to adjusted gap of 3% when role/level differ
- Multiple comparison groups: analysis runs for both gender and ethnicity in a single invocation
- Results stored in `pay_equity_analysis` table with correct p_values
- Edge case: single-person group returns NULL p_value (not enough data for t-test)

---

### Task 4.3 — Pay Equity Dashboard

**What:** Build the pay equity visualization showing raw vs. adjusted gaps, statistical significance, and drill-down by job family and level.

**Design:**

```tsx
// frontend/src/app/(dashboard)/dei/pay-equity/page.tsx
// Summary: headline adjusted gap with significance indicator
// Charts:
//   - Gap comparison: raw gap vs. adjusted gap (grouped bar by demographic)
//   - Gap by job family (small multiples: one chart per job family)
//   - Gap by job level (line chart showing gap at each level)
//   - Trend: adjusted gap over last 4 quarters (is it closing?)
// Table: detailed results with p_value, sample_size, significance flag
// Callout: statistically significant gaps highlighted in red
```

**Testing:**
- Significant gaps (p < 0.05) are highlighted in red with "Statistically Significant" badge
- Non-significant gaps shown in neutral color
- Raw vs. adjusted gap chart: adjusted gap is always smaller than or equal to raw gap
- Drill-down by job family: clicking "Engineering" shows pay equity within Engineering only
- Trend chart: shows 4 quarterly data points if 4 quarters of data exist
- CHRO role can view; VIEWER role can view; only ADMIN can export raw compensation data

---

## Phase 5 — Attrition Prediction & Flight Risk Scoring

**Goal:** Build the ML pipeline for attrition prediction using gradient boosted trees, with SHAP explainability and IEEE 7003-2024 bias auditing. At the end of this phase, organizations can see flight risk scores for each employee with explainable factors.

**Duration estimate:** 5-6 weeks

### Task 5.1 — Feature Engineering Pipeline

**What:** Build the feature engineering pipeline that extracts predictive features from employee data for the attrition model. Features are computed from the hybrid relational model.

**Design:**

```python
# backend/app/ml/feature_engineering.py
class FeatureEngineer:
    """Extract features for attrition prediction from employee data."""

    FEATURE_DEFINITIONS = [
        # Tenure & lifecycle
        ("tenure_years", "Years since hire_date"),
        ("years_since_last_promotion", "Years since last position change"),
        ("manager_changes_2yr", "Count of manager changes in last 2 years"),
        ("is_first_year", "Boolean: tenure < 1 year"),

        # Compensation
        ("salary_percentile_in_role", "Salary percentile within same job_family + job_level"),
        ("salary_vs_band_midpoint", "Ratio of salary to median for role"),
        ("time_since_last_raise", "Months since last salary_changed event"),
        ("raise_pct_last", "Percentage of last salary increase"),

        # Performance
        ("latest_performance_rating", "Most recent overall_rating"),
        ("performance_trend", "Slope of last 3 performance ratings"),
        ("performance_vs_peers", "Rating relative to department average"),

        # Engagement
        ("latest_engagement_score", "Most recent engagement survey overall_score"),
        ("engagement_trend", "Change in engagement score vs. previous survey"),
        ("enps_score", "Employee Net Promoter Score"),

        # Organization
        ("span_of_control", "Manager's number of direct reports"),
        ("team_size", "Size of employee's immediate team"),
        ("dept_turnover_rate", "Department's trailing 12-month turnover rate"),
        ("manager_tenure_years", "Manager's tenure in management role"),

        # Training & development
        ("training_hours_12mo", "Training hours in last 12 months"),
        ("has_development_plan", "Boolean: active succession or development plan"),

        # Work arrangement
        ("commute_distance_km", "If available from custom fields"),
        ("is_remote", "If available from custom fields"),
    ]

    async def extract_features(self, org_id: str) -> pd.DataFrame:
        """Extract feature matrix for all active employees."""
        employees = await self.fetch_active_employees(org_id)
        features = pd.DataFrame()

        for emp in employees:
            row = {
                "employee_id": emp.id,
                "tenure_years": (date.today() - emp.hire_date).days / 365.25,
                "years_since_last_promotion": await self.get_years_since_promotion(emp.id),
                "salary_percentile_in_role": await self.get_salary_percentile(emp),
                "latest_performance_rating": await self.get_latest_performance(emp.id),
                "latest_engagement_score": await self.get_latest_engagement(emp.id),
                "dept_turnover_rate": await self.get_dept_turnover(emp.department_id),
                # ... remaining features
            }
            features = pd.concat([features, pd.DataFrame([row])], ignore_index=True)

        return features
```

**Testing:**
- Feature extraction for 500-employee org completes within 30 seconds
- All features have documented ranges and no infinite/NaN values (NaN replaced with median)
- `tenure_years` for employee hired 730 days ago returns approximately 2.0
- `salary_percentile_in_role` returns value between 0 and 100
- `manager_changes_2yr` correctly counts distinct manager_id values in change log
- Features DataFrame shape: (n_employees, 22) with employee_id as index
- Missing data handling: employees without performance reviews have `latest_performance_rating` = NULL, imputed to department median

---

### Task 5.2 — Attrition Prediction Model

**What:** Train a gradient boosted trees model (XGBoost or LightGBM) on historical turnover data to predict voluntary attrition probability. Include SHAP-based explainability for each prediction.

**Design:**

```python
# backend/app/ml/attrition_model.py
import xgboost as xgb
import shap
from sklearn.model_selection import TimeSeriesSplit
from sklearn.metrics import roc_auc_score, precision_recall_curve

class AttritionModel:
    def __init__(self):
        self.model: xgb.XGBClassifier | None = None
        self.explainer: shap.TreeExplainer | None = None
        self.version: str = ""
        self.feature_names: list[str] = []

    async def train(self, features: pd.DataFrame, labels: pd.Series) -> dict:
        """Train attrition model with time-series cross-validation."""
        self.model = xgb.XGBClassifier(
            n_estimators=200,
            max_depth=5,
            learning_rate=0.1,
            subsample=0.8,
            colsample_bytree=0.8,
            scale_pos_weight=len(labels[labels==0]) / max(len(labels[labels==1]), 1),
            random_state=42,
            eval_metric="aucpr",
        )

        # Time-series aware cross-validation
        tscv = TimeSeriesSplit(n_splits=5)
        scores = []
        for train_idx, val_idx in tscv.split(features):
            X_train, X_val = features.iloc[train_idx], features.iloc[val_idx]
            y_train, y_val = labels.iloc[train_idx], labels.iloc[val_idx]
            self.model.fit(X_train, y_train)
            y_pred_proba = self.model.predict_proba(X_val)[:, 1]
            scores.append(roc_auc_score(y_val, y_pred_proba))

        # Final fit on all data
        self.model.fit(features, labels)
        self.explainer = shap.TreeExplainer(self.model)
        self.version = f"v{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        self.feature_names = list(features.columns)

        return {
            "version": self.version,
            "cv_auc_scores": scores,
            "mean_auc": np.mean(scores),
            "feature_importance": dict(zip(self.feature_names, self.model.feature_importances_)),
        }

    async def predict(self, features: pd.DataFrame) -> list[FlightRiskPrediction]:
        """Generate flight risk scores with SHAP explanations."""
        probabilities = self.model.predict_proba(features)[:, 1]
        shap_values = self.explainer.shap_values(features)

        predictions = []
        for i, (prob, shap_vals) in enumerate(zip(probabilities, shap_values)):
            # Top 5 contributing factors
            feature_contributions = sorted(
                zip(self.feature_names, shap_vals),
                key=lambda x: abs(x[1]),
                reverse=True,
            )[:5]

            predictions.append(FlightRiskPrediction(
                employee_id=features.index[i],
                risk_score=round(float(prob), 4),
                risk_tier=self._score_to_tier(prob),
                top_factors=[
                    {"feature": name, "shap_value": round(float(val), 4)}
                    for name, val in feature_contributions
                ],
                model_version=self.version,
            ))

        return predictions
```

**Testing:**
- Model trains on synthetic data with 500 employees (50 terminated) in under 60 seconds
- Cross-validation AUC > 0.70 on synthetic data with known attrition patterns
- SHAP explanations: every prediction has exactly 5 top_factors with non-zero SHAP values
- Risk tier assignment: score 0.80 -> "critical", 0.55 -> "high", 0.30 -> "moderate", 0.10 -> "low"
- Model serialization: trained model saved to disk, reloaded, produces identical predictions
- Cold start: organization with < 50 terminated employees receives warning "insufficient training data"
- Feature importance: `tenure_years` and `salary_percentile_in_role` appear in top 5 features for synthetic data

---

### Task 5.3 — Bias Audit Pipeline (IEEE 7003-2024)

**What:** Implement automated bias auditing for the attrition prediction model using Fairlearn. Check for adverse impact across gender, ethnicity, and age group. Store audit results in `model_bias_audit`.

**Design:**

```python
# backend/app/ml/bias_audit.py
from fairlearn.metrics import MetricFrame, selection_rate, demographic_parity_difference
import pandas as pd

class BiasAuditor:
    """Audit ML model predictions for demographic bias per IEEE 7003-2024."""

    PROTECTED_ATTRIBUTES = ["gender_code", "ethnicity_code", "age_group"]
    ADVERSE_IMPACT_THRESHOLD = 0.80  # 4/5ths rule

    async def audit_model(
        self, predictions: pd.DataFrame, employee_demographics: pd.DataFrame
    ) -> list[BiasAuditResult]:
        """
        Check each protected attribute for adverse impact.
        predictions: DataFrame with employee_id, risk_score, risk_tier
        employee_demographics: DataFrame with employee_id, gender_code, ethnicity_code, age_group
        """
        df = predictions.merge(employee_demographics, on="employee_id")
        df["flagged_high_risk"] = df["risk_tier"].isin(["high", "critical"])
        results = []

        for attr in self.PROTECTED_ATTRIBUTES:
            groups = df.groupby(attr)
            selection_rates = groups["flagged_high_risk"].mean()
            max_rate = selection_rates.max()

            for group_value, group_rate in selection_rates.items():
                air = group_rate / max_rate if max_rate > 0 else 1.0
                results.append(BiasAuditResult(
                    demographic_group=attr,
                    group_value=str(group_value),
                    selection_rate=round(float(group_rate), 4),
                    adverse_impact_ratio=round(float(air), 4),
                    flagged=air < self.ADVERSE_IMPACT_THRESHOLD,
                ))

        return results
```

**Testing:**
- Synthetic data with no bias: adverse impact ratios all >= 0.80, no flags
- Synthetic data with injected gender bias (women flagged 2x more): adverse impact ratio < 0.80, flag = true
- All three protected attributes audited in a single run
- Audit results stored in `model_bias_audit` with correct model_version
- When flagged = true, system logs a WARNING and prevents model deployment without admin override
- Audit runs automatically after every model training
- Historical audit results preserved (each training produces a new set of audit records)

---

### Task 5.4 — Flight Risk Dashboard

**What:** Build the flight risk dashboard showing scored employees with risk tiers, SHAP explanations, and human review workflow (GDPR Article 22 compliance).

**Design:**

```tsx
// frontend/src/app/(dashboard)/flight-risk/page.tsx
// Summary cards: Critical (red), High (orange), Moderate (yellow), Low (green) counts
// Table: employees sorted by risk_score descending
//   Columns: Name, Department, Risk Score, Risk Tier, Top Factors, Human Reviewed, Actions
//   "Top Factors" column shows mini bar chart of SHAP values
// Detail panel (click employee):
//   - Full SHAP waterfall chart (all features contributing to score)
//   - Employee profile summary (tenure, salary percentile, recent performance)
//   - Human review form: Accept / Override / Escalate with notes (required for GDPR Art. 22)
//   - History: previous risk scores and trend
// Bias audit summary card: show latest audit results, flag any adverse impact
```

```python
# backend/app/api/v1/predictions.py
@router.post("/flight-risk/{employee_id}/review")
async def review_flight_risk(
    employee_id: str,
    review: FlightRiskReview,
    current_user: UserContext = Depends(require_role(Role.HRBP)),
    session: AsyncSession = Depends(get_session),
):
    """Record human review of a flight risk prediction (GDPR Article 22)."""
    score = await get_latest_score(session, employee_id)
    score.human_reviewed = True
    score.reviewed_by = current_user.user_id
    score.reviewed_at = datetime.now(timezone.utc)
    score.review_decision = review.decision  # accept, override, escalate
    score.review_notes = review.notes
    await session.commit()
    await audit_service.log(
        organization_id=current_user.organization_id,
        user_id=current_user.user_id,
        action="flight_risk_reviewed",
        resource_type="flight_risk_score",
        resource_id=score.id,
        details={"decision": review.decision},
    )
    return {"status": "reviewed"}
```

**Testing:**
- Dashboard loads with employees sorted by risk_score descending
- Risk tier cards show correct counts (e.g., 5 critical, 12 high, 45 moderate, 438 low)
- SHAP waterfall chart renders correctly for each employee
- Human review: HRBP can submit Accept/Override/Escalate with notes
- After review, `human_reviewed` = true and reviewed_by is populated
- Audit log entry created for every review action
- Viewer role cannot access flight risk dashboard (403)
- Bias audit card: shows green checkmark if no adverse impact, red warning if flagged
- Risk score trend: mini sparkline showing last 4 scores for each employee

---

## Phase 6 — Natural Language Query Interface

**Goal:** Build the AI-powered natural language query interface where HR leaders ask questions in plain English and receive narrative answers with data citations. This is the key AI-native differentiator vs. incumbents.

**Duration estimate:** 4-5 weeks

### Task 6.1 — NL Query Engine (Text-to-SQL + Narrative)

**What:** Build the NL query service that converts natural language questions to SQL queries, executes them, and generates narrative explanations with data citations.

**Design:**

```python
# backend/app/services/nlq_service.py
from anthropic import AsyncAnthropic

class NLQueryService:
    """Natural language query interface for HR data."""

    SYSTEM_PROMPT = """You are a people analytics assistant for an HR platform.
    You translate natural language questions about workforce data into SQL queries.

    Database schema (key tables):
    - employee: id, given_name, family_name, hire_date, termination_date, employment_status,
      department_id, position_id, base_salary, gender_code, country_code, job_level
    - department: id, name, parent_id
    - turnover_event: employee_id, separation_date, turnover_type, reason_category
    - performance_review: employee_id, overall_rating, review_period_start, review_period_end
    - engagement_response: employee_id, survey_id, overall_score, enps_score
    - metric_value: metric_code, period_start, period_end, value, department_id

    Rules:
    1. Always filter by organization_id = :org_id (multi-tenant)
    2. Never expose individual employee PII in results — aggregate to minimum 5 employees per group
    3. Return the SQL query AND a natural language explanation of the results
    4. Cite specific numbers from the query results in your explanation
    5. If the question is ambiguous, ask for clarification
    """

    def __init__(self, client: AsyncAnthropic, session: AsyncSession):
        self.client = client
        self.session = session

    async def query(self, question: str, org_id: str) -> NLQueryResult:
        # Step 1: Generate SQL from natural language
        sql_response = await self.client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=1024,
            system=self.SYSTEM_PROMPT,
            messages=[{"role": "user", "content": f"Question: {question}\nGenerate a PostgreSQL query."}],
        )
        sql_query = self.extract_sql(sql_response.content[0].text)

        # Step 2: Validate and sanitize SQL (prevent injection, enforce read-only)
        validated_sql = self.validate_sql(sql_query, org_id)

        # Step 3: Execute query
        result = await self.session.execute(text(validated_sql), {"org_id": org_id})
        rows = [dict(r._mapping) for r in result]

        # Step 4: Generate narrative explanation
        narrative_response = await self.client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=1024,
            system="Generate a clear, concise narrative explanation of these HR analytics results. Cite specific numbers.",
            messages=[{
                "role": "user",
                "content": f"Question: {question}\nQuery results: {json.dumps(rows[:50])}\nExplain these results.",
            }],
        )

        return NLQueryResult(
            question=question,
            sql_query=validated_sql,
            data=rows,
            narrative=narrative_response.content[0].text,
            citations=self.extract_citations(rows, narrative_response.content[0].text),
        )

    def validate_sql(self, sql: str, org_id: str) -> str:
        """Ensure SQL is read-only and includes org_id filter."""
        sql_upper = sql.strip().upper()
        if not sql_upper.startswith("SELECT"):
            raise ValueError("Only SELECT queries are allowed")
        forbidden = ["INSERT", "UPDATE", "DELETE", "DROP", "ALTER", "CREATE", "TRUNCATE"]
        for keyword in forbidden:
            if keyword in sql_upper:
                raise ValueError(f"Forbidden SQL keyword: {keyword}")
        return sql
```

**Testing:**
- "What is our current headcount?" -> generates valid SQL, returns correct number
- "Why did attrition spike in Sales last quarter?" -> generates query joining turnover_event + department, narrative explains top reasons
- "Show me the gender pay gap in Engineering" -> generates pay comparison query, narrative cites specific gap percentage
- SQL injection attempt: "DROP TABLE employee; --" is rejected by validate_sql
- INSERT/UPDATE/DELETE queries are rejected
- Ambiguous question "how are we doing?" -> assistant asks for clarification
- PII protection: query returning fewer than 5 employees per group is flagged and aggregated
- Response time: end-to-end (LLM + SQL execution + narrative) completes within 10 seconds
- Citations: narrative includes specific numbers that match the query results

---

### Task 6.2 — NL Query Frontend (Chat Interface)

**What:** Build the chat-style interface for natural language queries with conversation history, data visualization of results, and saved queries.

**Design:**

```tsx
// frontend/src/app/(dashboard)/ask/page.tsx
// Chat interface:
// - Text input with "Ask a question about your workforce" placeholder
// - Message history showing question -> answer pairs
// - Each answer shows:
//   1. Narrative explanation (styled as prose)
//   2. Data table (collapsible, showing raw query results)
//   3. Auto-generated chart (if result has numeric + categorical columns)
//   4. SQL query (collapsible, for transparency)
//   5. Citations highlighted in narrative (hover to see source data)
// - Suggested questions: "Try asking..." with 5 starter questions
// - Save query: bookmark button to save question + result for later reference

const STARTER_QUESTIONS = [
  "What is our voluntary turnover rate this year compared to last year?",
  "Which departments have the highest attrition?",
  "What is the average tenure of employees who left last quarter?",
  "Show me the gender diversity breakdown by job level",
  "What are the top reasons employees are leaving?",
];
```

**Testing:**
- User types question, presses Enter, sees loading state, then receives narrative + data
- Conversation history persists within the session (user can scroll up to see previous questions)
- Data table is collapsible (collapsed by default, expandable for detail)
- Auto-chart: numeric result with department dimension renders a bar chart
- SQL transparency: SQL query is shown in a collapsible code block
- Suggested questions: clicking a suggestion populates the input and auto-submits
- Error handling: if LLM fails, user sees "I couldn't answer that question. Try rephrasing."
- Accessibility: chat interface is keyboard-navigable; screen reader announces new messages

---

## Phase 7 — ISO 30414 & Compliance Reporting

**Goal:** Implement automated ISO 30414:2025 human capital report generation covering all 69 metrics across 11 core areas. Generate structured reports suitable for board presentation and regulatory submission.

**Duration estimate:** 4-5 weeks

### Task 7.1 — Complete ISO 30414 Metric Library

**What:** Extend the metric engine from Phase 3's initial 15 metrics to cover all 69 ISO 30414:2025 metrics across the 11 core areas: compliance and ethics, costs, diversity, leadership, organizational culture, health and safety, productivity, recruitment and turnover, skills and capabilities, succession planning, and workforce availability.

**Design:**

```python
# backend/app/services/metric_engine.py — extended with all 69 metrics
# Organized by ISO 30414 area:

# Area 1: Compliance and Ethics
# - Number and type of grievances filed
# - Number of concluded disciplinary actions
# - Percentage of employees who have completed ethics training

# Area 2: Costs
# - Total workforce cost
# - External workforce cost
# - Total cost of recruitment per hire
# - Ratio of HR FTE to total FTE

# Area 3: Diversity
# - Workforce diversity by age, gender, disability, ethnicity
# - Leadership team diversity
# - Gender pay gap (raw and adjusted)

# Area 4: Leadership
# - Leadership trust metric
# - Span of control
# - Leadership development programme participation rate

# Area 5: Organizational Culture
# - Engagement/satisfaction score
# - Employee retention rate
# - eNPS (Employee Net Promoter Score)

# Area 6: Health, Safety and Well-being
# - Lost time injury frequency rate
# - Number of occupational accidents
# - Absence rate
# - Number of work-related fatalities

# Area 7: Productivity
# - Revenue per employee
# - Profit per employee
# - Human capital ROI

# Area 8: Recruitment, Mobility and Turnover
# - Time to fill
# - Cost per hire
# - Quality of hire (90-day retention, performance)
# - Turnover rate (voluntary, involuntary)
# - Internal mobility rate

# Area 9: Skills and Capabilities
# - Training participation rate
# - Average training hours per employee
# - Training cost per employee
# - Workforce competency rate

# Area 10: Succession Planning
# - Succession effectiveness rate
# - Successor coverage rate
# - Average time to fill leadership positions

# Area 11: Workforce Availability
# - FTE count
# - Contingent workforce as percentage of total
# - Absenteeism rate
```

**Testing:**
- All 69 metric definitions seeded in `metric_definition` table
- Each metric calculation produces a non-null numeric result for a synthetic 500-employee org
- Metric formulas match ISO 30414:2025 specification (verified against published formulas)
- Metrics that require data not yet ingested (e.g., revenue for productivity metrics) gracefully return NULL with a "missing data source" flag
- Cross-area consistency: total headcount used in denominator is consistent across all metric calculations
- Each metric's `data_lineage` field describes the source data and formula used

---

### Task 7.2 — Report Generator (ISO 30414 & Board Reports)

**What:** Build the report generation service that compiles calculated metrics into a formatted ISO 30414 human capital report. Output formats: PDF (board-ready), HTML (interactive), and structured JSON (for downstream systems).

**Design:**

```python
# backend/app/services/report_generator.py
from jinja2 import Environment, FileSystemLoader
import pdfkit

class ReportGenerator:
    """Generate ISO 30414 and board-ready human capital reports."""

    async def generate_iso30414_report(
        self, org_id: str, period_start: date, period_end: date
    ) -> DisclosureReport:
        # 1. Fetch all 69 metric values for the period
        metrics = await self.metric_engine.get_stored_metrics(
            org_id, period_start, period_end
        )

        # 2. Group by ISO area
        areas = self.group_by_iso_area(metrics)

        # 3. Generate narrative summaries using LLM
        narratives = {}
        for area_name, area_metrics in areas.items():
            narrative = await self.generate_area_narrative(area_name, area_metrics)
            narratives[area_name] = narrative

        # 4. Render report template
        template = self.jinja_env.get_template("iso30414_report.html")
        html_content = template.render(
            organization=await self.get_org(org_id),
            period_start=period_start,
            period_end=period_end,
            areas=areas,
            narratives=narratives,
            generated_at=datetime.now(timezone.utc),
        )

        # 5. Generate PDF from HTML
        pdf_bytes = pdfkit.from_string(html_content, False, options={"page-size": "A4"})

        # 6. Store report
        report = DisclosureReport(
            organization_id=org_id,
            report_type="iso_30414",
            period_start=period_start,
            period_end=period_end,
            status="draft",
            report_content=html_content,
        )
        self.session.add(report)
        await self.session.commit()

        return report
```

**Testing:**
- ISO 30414 report generates without error for a synthetic org with all data populated
- Report contains all 11 ISO areas with at least one metric per area
- PDF output: valid PDF file that opens in standard PDF viewers
- HTML output: renders correctly in Chrome, Firefox, Safari
- JSON output: structured data parseable by downstream systems
- Report stores as "draft" status in `disclosure_report` table
- Approval workflow: admin can change status from "draft" -> "review" -> "approved" -> "published"
- Missing data: areas with missing metrics show "Data not available" instead of blank
- Period selection: user can generate report for any fiscal quarter or year

---

### Task 7.3 — Reports Management UI

**What:** Build the reports page where users can generate, view, approve, and export ISO 30414 and custom board reports.

**Design:**

```tsx
// frontend/src/app/(dashboard)/reports/page.tsx
// Report templates: ISO 30414, Board Summary, DEI Report, Custom
// For each template:
//   - Select period (quarter/year)
//   - Generate button -> async task
//   - View generated report (HTML preview)
//   - Download as PDF
//   - Approval workflow: Draft -> Review -> Approved -> Published
// Report history: list of previously generated reports with status
```

**Testing:**
- User selects "ISO 30414" template, picks Q1 2026, clicks Generate -> report created within 30 seconds
- Report preview renders full HTML report inline
- PDF download produces correctly formatted document
- Approval workflow: CHRO can move report from Draft to Approved
- Report history shows all generated reports sorted by date
- Concurrent report generation: two users generating reports simultaneously does not cause conflicts

---

## Phase 8 — Engagement Surveys & Cross-Signal Correlation

**Goal:** Build engagement survey ingestion and cross-signal correlation analysis that identifies non-obvious relationships between engagement, performance, compensation, and attrition. This is the "AI identifies what a consulting engagement would find" feature.

**Duration estimate:** 4-5 weeks

### Task 8.1 — Engagement Survey Data Ingestion

**What:** Build engagement survey data ingestion supporting manual upload (CSV/API) and survey platform connectors. Store responses in the engagement tables with anonymous survey support.

**Design:**

```python
# backend/app/api/v1/engagement.py
@router.post("/surveys")
async def create_survey(
    survey: EngagementSurveyCreate,
    current_user: UserContext = Depends(require_role(Role.ANALYST)),
):
    """Create a new engagement survey definition."""

@router.post("/surveys/{survey_id}/responses/import")
async def import_survey_responses(
    survey_id: str,
    file: UploadFile,
    anonymous: bool = Query(default=False),
    current_user: UserContext = Depends(require_role(Role.ANALYST)),
):
    """Import survey responses from CSV. If anonymous=True, employee_id is not stored."""
```

**Testing:**
- Import 500 survey responses from CSV: all stored correctly
- Anonymous mode: employee_id is NULL for all responses
- Non-anonymous mode: employee_id is populated and validated against employee table
- Survey summary statistics computed correctly: response_rate, overall_score, enps
- Department-level aggregation: minimum 5 responses per department before showing results (privacy)
- Duplicate response detection: same employee submitting twice for same survey raises error

---

### Task 8.2 — Cross-Signal Correlation Engine

**What:** Build an automated correlation analysis engine that identifies statistically significant relationships between workforce signals (engagement, performance, compensation, tenure, manager tenure, team size, span-of-control) and outcomes (attrition, performance decline).

**Design:**

```python
# backend/app/services/correlation_engine.py
from scipy.stats import spearmanr, pearsonr, chi2_contingency

class CorrelationEngine:
    """Identify non-obvious cross-signal correlations in workforce data."""

    SIGNAL_PAIRS = [
        ("span_of_control", "dept_turnover_rate"),
        ("manager_tenure_years", "team_attrition_rate"),
        ("engagement_score", "voluntary_turnover"),
        ("salary_percentile", "voluntary_turnover"),
        ("training_hours", "performance_rating"),
        ("team_size", "engagement_score"),
        ("commute_distance", "attrition_risk"),
        ("years_since_promotion", "flight_risk_score"),
    ]

    async def discover_correlations(self, org_id: str) -> list[CorrelationResult]:
        """Compute pairwise correlations and flag significant findings."""
        data = await self.build_correlation_dataset(org_id)
        results = []

        for signal_a, signal_b in self.SIGNAL_PAIRS:
            if signal_a not in data.columns or signal_b not in data.columns:
                continue
            valid = data[[signal_a, signal_b]].dropna()
            if len(valid) < 30:
                continue

            corr, p_value = spearmanr(valid[signal_a], valid[signal_b])
            if p_value < 0.05 and abs(corr) > 0.15:
                results.append(CorrelationResult(
                    signal_a=signal_a,
                    signal_b=signal_b,
                    correlation=round(corr, 3),
                    p_value=round(p_value, 6),
                    sample_size=len(valid),
                    insight=self.generate_insight(signal_a, signal_b, corr),
                ))

        # Sort by absolute correlation strength
        results.sort(key=lambda r: abs(r.correlation), reverse=True)
        return results
```

**Testing:**
- Synthetic data with injected correlation (span_of_control > 10 => 40% higher attrition): engine detects it with p < 0.05
- Synthetic data with no correlations: engine returns empty results list
- Minimum sample size: pairs with < 30 data points are skipped
- Weak correlations (|r| < 0.15) are filtered out even if significant
- Results sorted by absolute correlation strength
- Insight generation: each result includes a human-readable explanation
- Performance: correlation analysis for 5,000 employees completes within 60 seconds

---

### Task 8.3 — Engagement & Correlation Dashboards

**What:** Build the engagement survey dashboard and the correlation insights page.

**Design:**

```tsx
// frontend/src/app/(dashboard)/engagement/page.tsx
// Survey overview: list of surveys with response rates and overall scores
// Selected survey detail:
//   - Response rate gauge
//   - Score distribution (histogram)
//   - Scores by department (heatmap)
//   - eNPS distribution (detractor / passive / promoter bar)
//   - Question-level scores (horizontal bar chart)
//   - Trend: score comparison across last 3 surveys

// frontend/src/app/(dashboard)/insights/page.tsx  (or tab within overview)
// Cross-Signal Correlation Insights:
//   - Card per significant correlation:
//     "Span of control > 10 is associated with 40% higher voluntary turnover (r=0.45, p<0.01)"
//   - Scatter plot for selected correlation (click card to see data)
//   - Actionable recommendations generated by LLM
```

**Testing:**
- Engagement dashboard shows correct scores by department with color-coded heatmap
- eNPS calculation: (% promoters - % detractors) shown as score from -100 to +100
- Correlation insights page: each card shows readable explanation of finding
- Scatter plot renders when correlation card is clicked
- No correlations found: page shows "No significant correlations detected" message
- Minimum 30 data points required: small departments are excluded with explanation

---

## Phase 9 — Org Structure Analysis & Span-of-Control

**Goal:** Add PostgreSQL-native graph tables for org structure analysis. Build span-of-control dashboards, org chart visualization, and structural analysis tools.

**Duration estimate:** 3-4 weeks

### Task 9.1 — Graph Layer Tables & Sync

**What:** Add the `graph_node`, `graph_edge`, and `graph_edge_type` tables from Data Model Suggestion 4. Build synchronization logic that keeps the graph layer consistent with the relational employee data.

**Design:**

```python
# backend/app/services/graph_sync_service.py
class GraphSyncService:
    """Synchronize relational employee data to the PostgreSQL graph layer."""

    async def full_sync(self, org_id: str) -> SyncResult:
        """Rebuild entire graph for an organization."""
        # 1. Create person nodes from active employees
        # 2. Create department nodes
        # 3. Create position nodes
        # 4. Create reports_to edges from manager_id
        # 5. Create belongs_to edges from department_id
        # 6. Create holds_position edges from position_id

    async def incremental_sync(self, org_id: str, since: datetime) -> SyncResult:
        """Update graph from employee_change_log entries since last sync."""
```

**Testing:**
- Full sync for 500-employee org creates 500 person nodes, N department nodes, M position nodes
- Reports_to edges correctly reflect manager_id relationships
- Incremental sync: changing an employee's manager creates new active edge and deactivates old one
- Graph node properties include job_level, performance_rating, flight_risk_tier
- Graph edge active/inactive flags correctly reflect current vs. historical relationships
- RLS on graph tables: Org A cannot see Org B's graph data

---

### Task 9.2 — Span-of-Control & Org Chart

**What:** Build span-of-control analysis using recursive CTEs on the graph tables , and an interactive org chart visualization.

**Design:**

```tsx
// frontend/src/app/(dashboard)/org-structure/page.tsx
// Org chart: interactive tree visualization (react-d3-tree or custom SVG)
//   - Each node shows: name, title, direct reports count, flight risk indicator
//   - Color-coded by: risk tier, department, performance rating (selectable)
//   - Expand/collapse subtrees
//   - Click node for employee detail panel
// Span-of-control analysis:
//   - Table: manager, direct reports, total subtree, max depth, avg span
//   - Highlight managers with span > 10 (flag per research findings)
//   - Distribution chart: histogram of span-of-control values
```

**Testing:**
- Org chart renders correctly for 500-employee org with max depth of 8
- Span-of-control: manager with 12 direct reports shows "12" with orange flag
- Subtree count: CEO's total subtree = total headcount - 1
- Longest chain of command calculated correctly (matches manual count)
- Org chart is interactive: click to expand/collapse, hover for tooltip
- Performance: org chart renders within 3 seconds for 5,000 employees
- Color coding: selecting "flight risk" colors nodes by risk tier

---

## Phase 10 — Data Science Access Layer & API

**Goal:** Provide Python/R data science access to the analytics warehouse and a documented public REST API for programmatic access. At the end of this phase, data scientists can connect Jupyter notebooks directly to the platform data.

**Duration estimate:** 3-4 weeks

### Task 10.1 — Public REST API with OpenAPI 3.1 Spec

**What:** Formalize and document the public REST API with auto-generated OpenAPI 3.1 specification, versioned endpoints, rate limiting, and API key authentication for programmatic access.

**Design:**

```python
# backend/app/api/v1/__init__.py
from fastapi import APIRouter

router = APIRouter(tags=["v1"])

# All existing endpoints are already under /api/v1/
# This task: add rate limiting, API key auth, and ensure OpenAPI spec is complete

# Rate limiting via slowapi
from slowapi import Limiter
from slowapi.util import get_remote_address
limiter = Limiter(key_func=get_remote_address)

@router.get("/employees", response_model=list[EmployeeResponse])
@limiter.limit("100/minute")
async def list_employees(
    department_id: str | None = None,
    status: str = Query("active", enum=["active", "terminated", "all"]),
    page: int = Query(1, ge=1),
    page_size: int = Query(50, ge=1, le=200),
    current_user: UserContext = Depends(get_current_user),
):
    """List employees with pagination and filtering."""

# API key authentication (alternative to JWT for programmatic access)
@router.post("/api-keys")
async def create_api_key(
    name: str,
    scopes: list[str],
    current_user: UserContext = Depends(require_role(Role.ADMIN)),
):
    """Create an API key for programmatic access."""
```

**Testing:**
- OpenAPI spec available at `/api/openapi.json`: validates against OpenAPI 3.1 standard
- API documentation at `/api/docs`: all endpoints visible with request/response schemas
- Rate limiting: 101st request within 1 minute returns 429
- API key authentication: valid API key grants access; invalid key returns 401
- API key scopes: key with "read:employees" scope can GET employees but not POST
- Pagination: page_size=50 returns exactly 50 results when more exist
- All endpoints return consistent error format: `{"detail": "...", "status_code": N}`

---

### Task 10.2 — Data Science Access (SQL + Python SDK)

**What:** Provide a read-only SQL endpoint and a lightweight Python SDK for data scientists to query the analytics warehouse from Jupyter notebooks.

**Design:**

```python
# SDK: people-analytics-sdk (published to PyPI)
# people_analytics/client.py
import httpx
import pandas as pd

class PeopleAnalyticsClient:
    def __init__(self, base_url: str, api_key: str):
        self.client = httpx.Client(
            base_url=base_url,
            headers={"Authorization": f"Bearer {api_key}"},
        )

    def query(self, sql: str) -> pd.DataFrame:
        """Execute read-only SQL query and return results as DataFrame."""
        response = self.client.post("/api/v1/query", json={"sql": sql})
        response.raise_for_status()
        return pd.DataFrame(response.json()["data"])

    def get_employees(self, **filters) -> pd.DataFrame:
        """Fetch employees as DataFrame."""
        response = self.client.get("/api/v1/employees", params=filters)
        return pd.DataFrame(response.json())

    def get_metrics(self, period_start: str, period_end: str) -> pd.DataFrame:
        """Fetch calculated metrics for a period."""
        response = self.client.get("/api/v1/metrics", params={
            "period_start": period_start,
            "period_end": period_end,
        })
        return pd.DataFrame(response.json())
```

```python
# Example Jupyter notebook usage:
from people_analytics import PeopleAnalyticsClient

client = PeopleAnalyticsClient("http://localhost:8000", api_key="pa_key_xxx")

# Fetch employees as DataFrame
df = client.get_employees(status="active")

# Run custom SQL
turnover = client.query("""
    SELECT d.name AS department, COUNT(*) AS separations
    FROM turnover_event te
    JOIN employee e ON te.employee_id = e.id
    JOIN department d ON e.department_id = d.id
    WHERE te.separation_date >= '2025-01-01'
    GROUP BY d.name
    ORDER BY separations DESC
""")
```

**Testing:**
- Python SDK: `client.get_employees()` returns DataFrame with correct columns
- SQL endpoint: read-only queries execute and return results; write queries are rejected
- SDK query results match direct database query results
- API key required: SDK without API key returns 401
- Large result set: query returning 50,000 rows streams efficiently without OOM
- SQL injection: `client.query("DROP TABLE employee")` returns error, not execution

---

## Phase 11 — ESG Disclosures & XBRL Export

**Goal:** Automate GRI 401/405 workforce disclosures and SEC human capital disclosure drafting with XBRL-compatible export. At the end of this phase, organizations can generate ESG disclosure drafts with supporting data.

**Duration estimate:** 3-4 weeks

### Task 11.1 — GRI 401 & GRI 405 Disclosure Generator

**What:** Generate structured GRI 401 (Employment) and GRI 405 (Diversity and Equal Opportunity) disclosure drafts with supporting data tables.

**Design:**

```python
# backend/app/services/esg_report_generator.py
class ESGReportGenerator:
    async def generate_gri401(self, org_id: str, period: tuple[date, date]) -> GRIDisclosure:
        """
        GRI 401-1: New employee hires and employee turnover
        - Total and rate of new hires by age group, gender, and region
        - Total and rate of turnover by age group, gender, and region
        """

    async def generate_gri405(self, org_id: str, period: tuple[date, date]) -> GRIDisclosure:
        """
        GRI 405-1: Diversity of governance bodies and employees
        - % of individuals by gender, age group in governance bodies
        - % of employees by gender, age group, minority status
        GRI 405-2: Ratio of basic salary and remuneration
        - Ratio of basic salary women to men by employee category and location
        """
```

**Testing:**
- GRI 401-1 output includes new hire counts by age group (under_30, 30_to_50, over_50) and gender
- GRI 405-1 output includes diversity percentages matching database aggregation
- GRI 405-2 output includes salary ratios matching pay equity analysis results
- Output format: structured JSON + narrative text suitable for sustainability report
- Missing data: if ethnicity data is unavailable, report notes "Data not collected for this dimension"

---

### Task 11.2 — XBRL Export for SEC Human Capital Disclosure

**What:** Export ISO 30414-aligned metrics in XBRL-compatible format for SEC Form 10-K human capital disclosure tagging.

**Design:**

```python
# backend/app/services/xbrl_exporter.py
class XBRLExporter:
    async def export_human_capital_disclosure(
        self, org_id: str, period: tuple[date, date]
    ) -> str:
        """Generate Inline XBRL (iXBRL) fragment for human capital disclosure."""
        metrics = await self.get_metrics_with_xbrl_tags(org_id, period)
        # Map each metric to its XBRL taxonomy element
        # Generate iXBRL HTML with ix:nonFraction and ix:nonNumeric tags
```

**Testing:**
- XBRL output validates against 2026 SEC XBRL taxonomy
- Each metric with an `xbrl_element` reference produces a valid iXBRL tag
- iXBRL fragment can be embedded in an HTML document and parsed by XBRL processors
- Metrics without XBRL elements are included as narrative text, not tagged

---

## Phase 12 — Hardening, Benchmarking & GA Readiness

**Goal:** Production-harden the platform with security review, performance optimization, comprehensive documentation, and deployment packaging. This phase prepares the platform for general availability.

**Duration estimate:** 4-5 weeks

### Task 12.1 — Security Hardening (OWASP API Top 10)

**What:** Audit and harden the platform against the OWASP API Security Top 10 (2023 edition). Address all identified vulnerabilities.

**Design:**

```
OWASP API Security Top 10 Checklist:
1. API1:2023 Broken Object Level Authorization
   - Verify RLS policies on all tables
   - Test cross-tenant data access attempts
2. API2:2023 Broken Authentication
   - JWT expiry enforcement, refresh token rotation
   - Brute force protection on login
3. API3:2023 Broken Object Property Level Authorization
   - Verify sensitive_attributes JSONB not exposed to VIEWER role
4. API4:2023 Unrestricted Resource Consumption
   - Rate limiting on all endpoints
   - Query timeout (30s max)
   - File upload size limits (50MB)
5. API5:2023 Broken Function Level Authorization
   - RBAC enforcement on every endpoint
6-10. Remaining items...
```

**Testing:**
- Penetration test: cross-tenant access attempt returns 0 records (not 403, to avoid information leakage)
- Expired JWT: returns 401
- Rate limit exceeded: returns 429 with Retry-After header
- SQL query timeout: query exceeding 30 seconds is killed
- File upload > 50MB: rejected with 413
- RBAC: every endpoint tested with each role; unauthorized actions return 403
- TLS: all connections require TLS 1.2+; plain HTTP redirects to HTTPS
- Secrets: no credentials in logs, no PII in error messages

---

### Task 12.2 — Performance Optimization

**What:** Optimize query performance for dashboards with 10,000+ employees. Add database-level materialized views, connection pooling, and frontend caching.

**Design:**

```python
# Materialized views for dashboard performance
# backend/app/services/materialized_views.py
MATERIALIZED_VIEWS = [
    """
    CREATE MATERIALIZED VIEW mv_headcount_by_dept AS
    SELECT organization_id, department_id, d.name as dept_name,
           COUNT(*) as headcount,
           COUNT(*) FILTER (WHERE gender_code = '2') as female_count,
           AVG(base_salary) as avg_salary,
           AVG(CURRENT_DATE - hire_date) as avg_tenure_days
    FROM employee e
    JOIN department d ON e.department_id = d.id
    WHERE employment_status = 'active'
    GROUP BY organization_id, department_id, d.name
    """,
    # ... additional MVs for turnover, DEI, compensation
]

# Refresh schedule: after each HRIS sync and nightly
```

**Testing:**
- Overview dashboard loads within 2 seconds for 10,000 employees (currently, then optimize if slower)
- Overview dashboard loads within 3 seconds for 50,000 employees
- Materialized views refresh within 60 seconds
- Connection pool: 50 concurrent API requests do not exhaust database connections
- Frontend: dashboard data cached for 5 minutes; stale-while-revalidate pattern
- Database: all dashboard queries use index scans (verified via EXPLAIN ANALYZE)

---

### Task 12.3 — Deployment Packaging & Documentation

**What:** Package the application for self-hosted deployment with Docker Compose and Kubernetes Helm chart. Write deployment guide, admin guide, and API reference.

**Design:**

```yaml
# docker-compose.yml (production)
services:
  backend:
    image: ghcr.io/people-analytics-platform/backend:latest
    environment:
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
      OIDC_DISCOVERY_URL: ${OIDC_DISCOVERY_URL}
      OIDC_CLIENT_ID: ${OIDC_CLIENT_ID}
      OIDC_CLIENT_SECRET: ${OIDC_CLIENT_SECRET}
      JWT_SECRET: ${JWT_SECRET}
    ports:
      - "8000:8000"

  worker:
    image: ghcr.io/people-analytics-platform/backend:latest
    command: celery -A app.tasks worker -l info
    environment:
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}

  beat:
    image: ghcr.io/people-analytics-platform/backend:latest
    command: celery -A app.tasks beat -l info

  frontend:
    image: ghcr.io/people-analytics-platform/frontend:latest
    ports:
      - "3000:3000"

  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
```

**Testing:**
- `docker compose up` on a fresh machine: application is accessible within 5 minutes
- Health check: all services report healthy
- Environment variables: missing required vars produce clear error messages at startup
- Helm chart: `helm install` on a Kubernetes cluster deploys all components
- Upgrade path: `docker compose pull && docker compose up -d` upgrades without data loss
- Backup/restore: PostgreSQL backup script produces restorable dump; restore verified
- Documentation: deployment guide tested by someone who did not write it (fresh-eyes test)

---

### Task 12.4 — Synthetic Demo Data & Onboarding

**What:** Generate a realistic synthetic organization (500 employees, 18 months of history) for demos and onboarding. Build a guided onboarding flow for new organizations.

**Design:**

```python
# infra/scripts/seed_synthetic.py
"""Generate realistic synthetic HR data for demo and testing."""
# - 500 employees across 8 departments
# - 18 months of history: hires, terminations, promotions, salary changes
# - Realistic attrition patterns: Sales has higher turnover, Engineering has lower
# - DEI distribution matching US workforce demographics
# - Engagement survey data for 3 quarterly surveys
# - Performance review data for 2 annual cycles
# - Known correlations injected: span_of_control > 10 => higher attrition
```

**Testing:**
- Synthetic data generation runs without error
- Generated org has realistic turnover rates (10-20% annual voluntary)
- Department-level variation: Sales turnover > Engineering turnover
- DEI data: gender and ethnicity distributions are realistic
- All dashboards render correctly with synthetic data
- Onboarding flow: new user follows guided steps to import data, verify metrics, explore dashboards
- Demo mode: application can be started with `--demo` flag pre-loaded with synthetic data

---

## Definition of Done

A phase is considered complete when all of the following are satisfied:

### Code Quality
- All tasks in the phase are implemented and merged to main
- Test coverage >= 80% for backend services, >= 70% for API routes
- No critical or high-severity lint warnings (ruff, eslint)
- Type checking passes (mypy for Python, tsc for TypeScript)
- No known security vulnerabilities in dependencies (npm audit, pip audit)

### Testing
- All unit tests pass
- All integration tests pass against a test database
- API endpoint tests pass for all roles (admin, chro, hrbp, analyst, viewer)
- Frontend component tests pass
- Manual smoke test: complete user workflow (login -> view dashboard -> export data) succeeds

### Performance
- Dashboard pages load within 3 seconds for the synthetic 500-employee org
- API endpoints respond within 500ms for single-entity requests
- Metric calculation completes within 5 minutes for 10,000 employees
- No N+1 query patterns (verified via query logging)

### Documentation
- API endpoints documented in OpenAPI spec with request/response examples
- New configuration options documented in deployment guide
- Database schema changes documented in migration notes
- User-facing features documented with screenshots in admin guide

### Compliance
- GDPR Article 22: any prediction output that could inform employment action has a human review step
- IEEE 7003-2024: attrition models have bias audit results before deployment
- Audit log: all data-modifying actions are logged with user, timestamp, and details
- RLS: multi-tenant isolation verified by automated cross-tenant access tests

### Deployment
- Docker image builds successfully
- `docker compose up` starts all services
- Alembic migrations run forward and backward without errors
- Health check endpoints return 200 for all services
