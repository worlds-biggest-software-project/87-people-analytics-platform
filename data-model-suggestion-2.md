# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: People Analytics Platform · Created: 2026-05-12

## Philosophy

This model treats every change to employee data as an immutable event appended to an event store. The event store is the single source of truth; all queryable state (dashboards, metrics, reports) is derived by replaying or projecting events into materialised read models. This follows the Command Query Responsibility Segregation (CQRS) pattern: writes go to the event store, reads come from purpose-built projections.

The architecture is inspired by financial ledger systems and audit-critical platforms like the Chiron audit trail system described by Yields.io. In HR, every data change — a hire, a promotion, a salary adjustment, an engagement survey response — is a business event with regulatory significance. GDPR Article 22 requires documented evidence of human review for automated decisions. The EU AI Act (Annex III, Category 4) requires logging and human oversight for high-risk HR AI systems. Event sourcing naturally produces the complete, immutable audit trail these regulations demand without bolting on a separate audit log after the fact.

This approach is best for organizations where regulatory compliance and temporal querying are primary concerns. It enables "what was true on date X?" queries natively (bi-temporal analysis), supports full reconstruction of any employee's data history, and makes the AI model training pipeline transparent — every prediction input can be traced to its source events. The trade-off is increased complexity in the write path and the need to maintain materialised read models.

**Best for:** Organizations in regulated industries (EU/UK, publicly traded, financial services) that need full audit trails, temporal queries, and provable AI governance for GDPR/EU AI Act compliance.

**Trade-offs:**
- Pro: Complete, immutable audit trail from day one — no separate audit log needed
- Pro: Bi-temporal queries are native: reconstruct any state at any point in time
- Pro: Perfect for AI/ML training data lineage — every feature value traces to source events
- Pro: EU AI Act compliance: event log satisfies high-risk AI system logging requirements
- Pro: Event replay enables rebuilding read models without data loss
- Con: Higher write-path complexity; every change is an event append + projection update
- Con: Read models must be explicitly maintained; eventual consistency between event store and projections
- Con: Event schema evolution requires versioning strategy (upcasting)
- Con: Storage grows monotonically — events are never deleted (though they can be archived)
- Con: Steeper learning curve for development teams unfamiliar with event sourcing

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 30414:2025 | Metrics are calculated by replaying events over time ranges; the event store naturally supports period-over-period comparison without snapshot tables. |
| GDPR Article 22 | Every automated decision (flight risk score, performance prediction) is recorded as an event with a linked `human_review_event` — providing provable audit trail for data subject access requests. |
| EU AI Act (Annex III) | The event store satisfies the logging obligation for high-risk HR AI systems; every model input, output, and human override is an immutable event. |
| HR Open Standards v4.5 | Event payload schemas align with HR Open Standards Worker record fields for interoperability with HRIS connectors. |
| ISO 3166-1/2 | Jurisdiction fields in events use ISO 3166 codes. |
| GRI 401 / GRI 405 | Disclosure metrics are computed by projecting hire_events, termination_events, and diversity_change_events over the reporting period. |
| IEEE 7003-2024 | Bias audit events record demographic disparity metrics per model version, creating an immutable bias audit history. |
| NIST AI RMF 1.0 | Event-sourced AI decisions support the explainability and accountability characteristics by preserving the complete decision chain. |

---

## Event Store Core

```sql
-- =============================================
-- EVENT STORE — Single source of truth
-- =============================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                     -- aggregate root ID (e.g., employee ID)
    stream_type     TEXT NOT NULL,                      -- employee, department, requisition, survey, model
    event_type      TEXT NOT NULL,                      -- e.g., employee_hired, salary_changed, risk_scored
    event_version   INTEGER NOT NULL,                   -- monotonically increasing per stream
    organization_id UUID NOT NULL,                      -- tenant identifier
    occurred_at     TIMESTAMPTZ NOT NULL,               -- when the event happened in the real world
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(), -- when the event was recorded in the system
    causation_id    UUID,                               -- event that caused this event
    correlation_id  UUID,                               -- groups related events in a saga
    actor_id        UUID,                               -- user or system that triggered the event
    actor_type      TEXT DEFAULT 'user',                -- user, system, hris_sync, ml_model
    payload         JSONB NOT NULL,                     -- event-specific data
    metadata        JSONB DEFAULT '{}',                 -- additional context (IP, user agent, etc.)
    schema_version  INTEGER NOT NULL DEFAULT 1,         -- payload schema version for upcasting
    UNIQUE (stream_id, event_version)                   -- optimistic concurrency control
);

-- Partition by month for storage management
-- CREATE TABLE event_store_2026_05 PARTITION OF event_store
--     FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE INDEX idx_event_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_org ON event_store(organization_id);
CREATE INDEX idx_event_type ON event_store(event_type);
CREATE INDEX idx_event_occurred ON event_store(occurred_at);
CREATE INDEX idx_event_recorded ON event_store(recorded_at);
CREATE INDEX idx_event_correlation ON event_store(correlation_id);
CREATE INDEX idx_event_payload ON event_store USING gin(payload);

-- Immutability enforcement: no updates or deletes
CREATE RULE no_update_event_store AS ON UPDATE TO event_store DO INSTEAD NOTHING;
CREATE RULE no_delete_event_store AS ON DELETE TO event_store DO INSTEAD NOTHING;

-- =============================================
-- EVENT TYPE REGISTRY — documents all event types
-- =============================================

CREATE TABLE event_type_registry (
    event_type      TEXT PRIMARY KEY,
    stream_type     TEXT NOT NULL,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,                     -- JSON Schema for the payload
    schema_version  INTEGER NOT NULL DEFAULT 1,
    iso_area        TEXT,                               -- ISO 30414 area if applicable
    gdpr_relevant   BOOLEAN DEFAULT false,              -- flags events requiring DSAR consideration
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Event Type Catalog

```sql
-- Example event type registrations
INSERT INTO event_type_registry (event_type, stream_type, description, payload_schema, iso_area, gdpr_relevant) VALUES
-- Employee lifecycle events
('employee_hired', 'employee', 'New employee onboarded', '{"type":"object","properties":{"employee_number":{"type":"string"},"given_name":{"type":"string"},"family_name":{"type":"string"},"hire_date":{"type":"string","format":"date"},"department_id":{"type":"string","format":"uuid"},"position_id":{"type":"string","format":"uuid"},"country_code":{"type":"string"},"contract_type":{"type":"string"},"gender_code":{"type":"string"},"ethnicity_code":{"type":"string"}}}', 'recruitment_turnover', true),

('employee_terminated', 'employee', 'Employee separated from organization', '{"type":"object","properties":{"termination_date":{"type":"string","format":"date"},"turnover_type":{"type":"string","enum":["voluntary","involuntary","retirement","end_of_contract"]},"reason_category":{"type":"string"},"exit_interview_done":{"type":"boolean"},"rehire_eligible":{"type":"boolean"}}}', 'recruitment_turnover', true),

('employee_promoted', 'employee', 'Employee promoted to new position/level', '{"type":"object","properties":{"new_position_id":{"type":"string","format":"uuid"},"new_job_level":{"type":"integer"},"old_position_id":{"type":"string","format":"uuid"},"old_job_level":{"type":"integer"},"effective_date":{"type":"string","format":"date"}}}', 'leadership', true),

('employee_transferred', 'employee', 'Employee moved to different department', '{"type":"object","properties":{"new_department_id":{"type":"string","format":"uuid"},"old_department_id":{"type":"string","format":"uuid"},"new_manager_id":{"type":"string","format":"uuid"},"effective_date":{"type":"string","format":"date"}}}', 'workforce_availability', true),

('salary_changed', 'employee', 'Employee compensation adjusted', '{"type":"object","properties":{"new_base_salary":{"type":"number"},"old_base_salary":{"type":"number"},"currency_code":{"type":"string"},"change_reason":{"type":"string","enum":["promotion","merit","market_adjustment","annual_review","equity"]},"effective_date":{"type":"string","format":"date"}}}', 'costs', true),

('manager_changed', 'employee', 'Employee reporting line changed', '{"type":"object","properties":{"new_manager_id":{"type":"string","format":"uuid"},"old_manager_id":{"type":"string","format":"uuid"},"effective_date":{"type":"string","format":"date"}}}', 'leadership', false),

-- Performance events
('performance_review_submitted', 'employee', 'Performance review completed', '{"type":"object","properties":{"review_period_start":{"type":"string","format":"date"},"review_period_end":{"type":"string","format":"date"},"overall_rating":{"type":"number"},"potential_rating":{"type":"string"},"reviewer_id":{"type":"string","format":"uuid"}}}', 'productivity', true),

-- Training events
('training_completed', 'employee', 'Employee completed training', '{"type":"object","properties":{"training_name":{"type":"string"},"training_type":{"type":"string"},"hours":{"type":"number"},"cost":{"type":"number"},"currency_code":{"type":"string"},"passed":{"type":"boolean"}}}', 'skills_development', false),

-- Engagement events
('engagement_survey_responded', 'employee', 'Employee submitted engagement survey', '{"type":"object","properties":{"survey_id":{"type":"string","format":"uuid"},"overall_score":{"type":"number"},"enps_score":{"type":"integer"},"question_scores":{"type":"object"}}}', 'organizational_culture', true),

-- Safety events
('safety_incident_reported', 'employee', 'Workplace safety incident recorded', '{"type":"object","properties":{"incident_type":{"type":"string"},"severity":{"type":"string"},"lost_days":{"type":"integer"},"description":{"type":"string"}}}', 'health_safety', false),

-- Absence events
('absence_recorded', 'employee', 'Employee absence tracked', '{"type":"object","properties":{"absence_type":{"type":"string"},"start_date":{"type":"string","format":"date"},"end_date":{"type":"string","format":"date"},"days":{"type":"number"}}}', 'workforce_availability', false),

-- AI/ML events
('flight_risk_scored', 'employee', 'ML model generated flight risk score', '{"type":"object","properties":{"model_version":{"type":"string"},"risk_score":{"type":"number"},"risk_tier":{"type":"string"},"top_factors":{"type":"array","items":{"type":"string"}},"input_features":{"type":"object"}}}', 'recruitment_turnover', true),

('flight_risk_reviewed', 'employee', 'Human reviewed flight risk prediction', '{"type":"object","properties":{"prediction_event_id":{"type":"string","format":"uuid"},"reviewer_id":{"type":"string","format":"uuid"},"decision":{"type":"string","enum":["accept","override","escalate"]},"notes":{"type":"string"}}}', 'recruitment_turnover', true),

('bias_audit_completed', 'model', 'Algorithmic bias audit performed', '{"type":"object","properties":{"model_name":{"type":"string"},"model_version":{"type":"string"},"demographic_group":{"type":"string"},"group_value":{"type":"string"},"selection_rate":{"type":"number"},"adverse_impact_ratio":{"type":"number"},"flagged":{"type":"boolean"}}}', NULL, false);
```

## Materialised Read Models (Projections)

```sql
-- =============================================
-- PROJECTION: Current Employee State
-- Rebuilt by replaying employee stream events
-- =============================================

CREATE TABLE proj_employee_current (
    employee_id         UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    employee_number     TEXT NOT NULL,
    given_name          TEXT NOT NULL,
    family_name         TEXT NOT NULL,
    hire_date           DATE NOT NULL,
    termination_date    DATE,
    employment_status   TEXT NOT NULL,
    contract_type       TEXT NOT NULL,
    gender_code         TEXT,
    ethnicity_code      TEXT,
    country_code        CHAR(2),
    department_id       UUID,
    department_name     TEXT,
    position_id         UUID,
    position_title      TEXT,
    job_level           INTEGER,
    manager_id          UUID,
    base_salary         NUMERIC(12,2),
    currency_code       CHAR(3),
    total_comp          NUMERIC(12,2),
    latest_performance_rating NUMERIC(3,1),
    latest_engagement_score   NUMERIC(3,1),
    latest_flight_risk_score  NUMERIC(5,4),
    latest_flight_risk_tier   TEXT,
    tenure_days         INTEGER GENERATED ALWAYS AS (
                            COALESCE(termination_date, CURRENT_DATE) - hire_date
                        ) STORED,
    last_event_id       UUID NOT NULL,                  -- last event that updated this projection
    last_event_version  INTEGER NOT NULL,                -- for idempotent projection updates
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, employee_number)
);

CREATE INDEX idx_proj_emp_org ON proj_employee_current(organization_id);
CREATE INDEX idx_proj_emp_status ON proj_employee_current(employment_status);
CREATE INDEX idx_proj_emp_dept ON proj_employee_current(department_id);
CREATE INDEX idx_proj_emp_manager ON proj_employee_current(manager_id);
CREATE INDEX idx_proj_emp_risk ON proj_employee_current(latest_flight_risk_tier);

-- RLS for multi-tenancy
ALTER TABLE proj_employee_current ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON proj_employee_current
    USING (organization_id = current_setting('app.current_org_id')::UUID);

-- =============================================
-- PROJECTION: Headcount Time Series
-- Incrementally updated on hire/termination events
-- =============================================

CREATE TABLE proj_headcount_timeseries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    snapshot_date   DATE NOT NULL,
    department_id   UUID,
    country_code    CHAR(2),
    contract_type   TEXT,
    gender_code     TEXT,
    ethnicity_code  TEXT,
    age_group       TEXT,                              -- under_30, 30_to_50, over_50
    headcount       INTEGER NOT NULL,
    fte_count       NUMERIC(8,2) NOT NULL,
    avg_tenure_days INTEGER,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, snapshot_date, department_id, country_code, contract_type, gender_code, ethnicity_code, age_group)
);

CREATE INDEX idx_proj_hc_org_date ON proj_headcount_timeseries(organization_id, snapshot_date);

-- =============================================
-- PROJECTION: Turnover Analytics
-- Materialised from employee_terminated events
-- =============================================

CREATE TABLE proj_turnover_analytics (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    department_id       UUID,
    turnover_type       TEXT NOT NULL,
    reason_category     TEXT,
    gender_code         TEXT,
    ethnicity_code      TEXT,
    age_group           TEXT,
    tenure_band         TEXT,                          -- 0_1yr, 1_3yr, 3_5yr, 5_10yr, 10plus
    separation_count    INTEGER NOT NULL,
    avg_headcount       INTEGER,
    turnover_rate_pct   NUMERIC(6,2),
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_turnover_org ON proj_turnover_analytics(organization_id, period_start);

-- =============================================
-- PROJECTION: Compensation Distribution
-- Materialised from salary_changed events
-- =============================================

CREATE TABLE proj_compensation_distribution (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    snapshot_date       DATE NOT NULL,
    department_id       UUID,
    job_level           INTEGER,
    gender_code         TEXT,
    ethnicity_code      TEXT,
    employee_count      INTEGER NOT NULL,
    min_salary          NUMERIC(12,2),
    max_salary          NUMERIC(12,2),
    avg_salary          NUMERIC(12,2),
    median_salary       NUMERIC(12,2),
    p25_salary          NUMERIC(12,2),
    p75_salary          NUMERIC(12,2),
    pay_gap_pct         NUMERIC(6,3),                  -- compared to reference group
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_comp_org ON proj_compensation_distribution(organization_id, snapshot_date);

-- =============================================
-- PROJECTION: ISO 30414 Metrics
-- Computed by processing events within reporting periods
-- =============================================

CREATE TABLE proj_iso30414_metrics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    metric_code     TEXT NOT NULL,                      -- ISO metric identifier
    metric_name     TEXT NOT NULL,
    iso_area        TEXT NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    department_id   UUID,                               -- NULL = org-wide
    value           NUMERIC(14,4) NOT NULL,
    unit            TEXT NOT NULL,
    source_events   INTEGER NOT NULL,                   -- count of events used in calculation
    first_event_at  TIMESTAMPTZ,                        -- earliest event in calculation window
    last_event_at   TIMESTAMPTZ,                        -- latest event in calculation window
    xbrl_element    TEXT,
    gri_reference   TEXT,
    esrs_reference  TEXT,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, metric_code, period_start, period_end, department_id)
);

CREATE INDEX idx_proj_iso_org ON proj_iso30414_metrics(organization_id, period_start);
CREATE INDEX idx_proj_iso_area ON proj_iso30414_metrics(iso_area);

-- =============================================
-- PROJECTION: Flight Risk Dashboard
-- Materialised from flight_risk_scored + flight_risk_reviewed events
-- =============================================

CREATE TABLE proj_flight_risk_dashboard (
    employee_id         UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    employee_name       TEXT NOT NULL,
    department_name     TEXT,
    manager_name        TEXT,
    hire_date           DATE,
    tenure_days         INTEGER,
    current_risk_score  NUMERIC(5,4),
    current_risk_tier   TEXT,
    risk_trend          TEXT,                           -- increasing, stable, decreasing
    top_factors         TEXT[],
    model_version       TEXT,
    scored_at           TIMESTAMPTZ,
    human_reviewed      BOOLEAN DEFAULT false,
    reviewed_by_name    TEXT,
    reviewed_at         TIMESTAMPTZ,
    review_decision     TEXT,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_flight_org ON proj_flight_risk_dashboard(organization_id);
CREATE INDEX idx_proj_flight_tier ON proj_flight_risk_dashboard(current_risk_tier);
```

## Snapshot & Projection Infrastructure

```sql
-- =============================================
-- SNAPSHOT STORE — periodic snapshots for faster replay
-- =============================================

CREATE TABLE event_snapshot (
    stream_id       UUID NOT NULL,
    stream_type     TEXT NOT NULL,
    snapshot_version INTEGER NOT NULL,                   -- event_version at time of snapshot
    state           JSONB NOT NULL,                      -- full aggregate state at this version
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);

CREATE INDEX idx_snapshot_stream ON event_snapshot(stream_id, snapshot_version DESC);

-- =============================================
-- PROJECTION CHECKPOINT — tracks projection rebuild progress
-- =============================================

CREATE TABLE projection_checkpoint (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    events_processed BIGINT NOT NULL DEFAULT 0,
    status          TEXT NOT NULL DEFAULT 'running',    -- running, paused, error, rebuilding
    error_message   TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================
-- DEAD LETTER QUEUE — events that failed projection
-- =============================================

CREATE TABLE projection_dead_letter (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    projection_name TEXT NOT NULL,
    event_id        UUID NOT NULL REFERENCES event_store(event_id),
    error_message   TEXT NOT NULL,
    retry_count     INTEGER DEFAULT 0,
    max_retries     INTEGER DEFAULT 3,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Reference Data Tables

```sql
-- Reference tables are NOT event-sourced — they are stable lookup data

CREATE TABLE ref_organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    country_code    CHAR(2) NOT NULL,
    industry_code   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_department (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES ref_organization(id),
    name            TEXT NOT NULL,
    code            TEXT,
    parent_id       UUID REFERENCES ref_department(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_position (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES ref_organization(id),
    title           TEXT NOT NULL,
    job_family      TEXT,
    job_level       INTEGER,
    is_management   BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_metric_definition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    iso_area        TEXT NOT NULL,
    formula         TEXT NOT NULL,
    unit            TEXT NOT NULL,
    xbrl_element    TEXT,
    gri_reference   TEXT,
    esrs_reference  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Example: Event Replay and Temporal Queries

```sql
-- Reconstruct employee state at a specific point in time
-- "What was Jane's department, salary, and manager on 2025-06-15?"
SELECT
    e.event_type,
    e.occurred_at,
    e.payload
FROM event_store e
WHERE e.stream_id = :employee_id
  AND e.occurred_at <= '2025-06-15'::TIMESTAMPTZ
ORDER BY e.event_version ASC;

-- Application code replays these events to build the state object:
-- 1. Start with employee_hired event (initial state)
-- 2. Apply employee_transferred, salary_changed, manager_changed events in order
-- 3. Final state = employee's truth as of 2025-06-15

-- Calculate ISO 30414 turnover rate from events (no pre-aggregated table needed)
SELECT
    date_trunc('quarter', e.occurred_at) AS quarter,
    e.payload->>'turnover_type' AS turnover_type,
    COUNT(*) AS separations
FROM event_store e
WHERE e.organization_id = :org_id
  AND e.event_type = 'employee_terminated'
  AND e.occurred_at >= '2025-01-01'
  AND e.occurred_at < '2026-01-01'
GROUP BY quarter, e.payload->>'turnover_type'
ORDER BY quarter;

-- AI model decision audit trail
-- "Show me every flight risk score and human review for employee X"
SELECT
    e.event_type,
    e.occurred_at,
    e.actor_type,
    e.payload->>'risk_score' AS risk_score,
    e.payload->>'risk_tier' AS risk_tier,
    e.payload->>'decision' AS review_decision,
    e.payload->>'reviewer_id' AS reviewer,
    e.payload->>'notes' AS review_notes
FROM event_store e
WHERE e.stream_id = :employee_id
  AND e.event_type IN ('flight_risk_scored', 'flight_risk_reviewed')
ORDER BY e.event_version;

-- Data Subject Access Request (DSAR): all events for an employee
SELECT
    e.event_type,
    e.occurred_at,
    e.actor_type,
    e.payload
FROM event_store e
WHERE e.stream_id = :employee_id
  AND e.gdpr_relevant = true  -- join with event_type_registry
ORDER BY e.event_version;

-- Correlation analysis: events in a causal chain
SELECT
    e.event_type,
    e.occurred_at,
    e.payload
FROM event_store e
WHERE e.correlation_id = :correlation_id
ORDER BY e.event_version;
```

## Event Projection Pipeline (Pseudocode)

```sql
-- The projection pipeline runs as a background process:
-- 1. Poll event_store for new events since last checkpoint
-- 2. For each event, update the relevant projections
-- 3. Update the checkpoint

-- Example: Projecting employee_hired into proj_employee_current
-- This would be application code, not SQL, but the logic is:

-- ON employee_hired:
--   INSERT INTO proj_employee_current (
--       employee_id, organization_id, employee_number,
--       given_name, family_name, hire_date, employment_status, ...
--   ) VALUES (
--       event.stream_id, event.organization_id,
--       event.payload.employee_number,
--       event.payload.given_name, event.payload.family_name,
--       event.payload.hire_date, 'active', ...
--   );

-- ON salary_changed:
--   UPDATE proj_employee_current SET
--       base_salary = event.payload.new_base_salary,
--       currency_code = event.payload.currency_code,
--       last_event_id = event.event_id,
--       last_event_version = event.event_version,
--       projected_at = now()
--   WHERE employee_id = event.stream_id;

-- ON employee_terminated:
--   UPDATE proj_employee_current SET
--       employment_status = 'terminated',
--       termination_date = event.payload.termination_date,
--       ...
--   WHERE employee_id = event.stream_id;
--   INSERT INTO proj_turnover_analytics (...);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store Core | 2 | event_store, event_type_registry |
| Snapshot Infrastructure | 3 | event_snapshot, projection_checkpoint, projection_dead_letter |
| Reference Data | 4 | ref_organization, ref_department, ref_position, ref_metric_definition |
| Projection: Employee State | 1 | proj_employee_current |
| Projection: Time Series | 1 | proj_headcount_timeseries |
| Projection: Turnover | 1 | proj_turnover_analytics |
| Projection: Compensation | 1 | proj_compensation_distribution |
| Projection: ISO 30414 | 1 | proj_iso30414_metrics |
| Projection: Flight Risk | 1 | proj_flight_risk_dashboard |
| **Total** | **15** | Plus additional projections as needed |

---

## Key Design Decisions

1. **Single event_store table as source of truth** — all domain events go into one append-only table with a JSONB payload. This simplifies the write path (one INSERT) and makes cross-stream correlation queries possible. The event_type and stream_type columns enable efficient filtering. Rules prevent UPDATE and DELETE.

2. **JSONB payloads with registered schemas** — event payloads are JSONB for flexibility, but every event_type has a registered JSON Schema in event_type_registry. This enables runtime validation without requiring table migrations when new event types are added.

3. **Bi-temporal timestamps (occurred_at vs. recorded_at)** — `occurred_at` is when the event happened in reality (e.g., hire date), `recorded_at` is when it entered the system. This distinction is critical for backdated corrections and "what did we know when?" queries.

4. **Causation and correlation IDs** — enable tracing causal chains (e.g., a salary_changed event caused by a performance_review_submitted event) and grouping related events in a saga (e.g., a promotion saga: title change + salary change + department transfer).

5. **Projections are disposable and rebuildable** — every `proj_*` table can be dropped and rebuilt by replaying events from the event_store. The projection_checkpoint table tracks progress. This means projections can be optimized, redesigned, or added without losing data.

6. **Snapshots for performance** — rather than replaying all events from the beginning, periodic snapshots capture aggregate state at a version number. Replay starts from the latest snapshot + subsequent events only.

7. **GDPR-relevant event flagging** — the event_type_registry marks which event types contain personal data. This makes Data Subject Access Requests (DSARs) efficient: query for all events where the stream_id matches the data subject and gdpr_relevant is true.

8. **AI decision chain as events** — flight risk scores are recorded as `flight_risk_scored` events, and human reviews as `flight_risk_reviewed` events linked via causation_id. This creates an immutable, auditable chain from model input to human decision, satisfying EU AI Act logging requirements.

9. **Reference tables are NOT event-sourced** — departments, positions, and metric definitions are stable reference data that changes infrequently. Event-sourcing these would add unnecessary complexity. They use conventional CRUD tables.

10. **Dead letter queue for projection failures** — when an event cannot be projected (schema mismatch, missing reference data), it goes to the dead letter queue rather than blocking the projection pipeline. This enables graceful degradation and manual remediation.
