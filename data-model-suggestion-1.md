# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: People Analytics Platform · Created: 2026-05-12

## Philosophy

This model follows classical relational normalization (3NF/BCNF) with a dedicated table for every domain concept. Every entity — employees, departments, positions, compensation records, attrition events, diversity attributes, engagement surveys — has its own table with strict foreign key constraints. Reference data (jurisdictions, job families, education levels) is stored in lookup tables aligned with ISO 30414 metric categories and HR Open Standards field naming conventions.

The design prioritizes data integrity and query consistency above all else. Cross-entity analytics queries (e.g., "attrition rate by department by diversity group by tenure band") are served by joining normalized tables rather than denormalizing into wide tables or JSONB blobs. This is the approach used by traditional data warehouse platforms like Visier's People Data Platform, where a semantic layer sits on top of a well-modeled relational foundation.

This architecture is best for organizations that value data correctness, have stable schema requirements, and need to produce auditable, standards-compliant human capital reports (ISO 30414, GRI 401/405, ESRS S1). It is the most natural fit for SQL-literate analytics teams and integrates seamlessly with BI tools (Metabase, Superset, Tableau, Power BI) that expect relational schemas.

**Best for:** Organizations with stable HR data structures that need ISO 30414 compliance, strong data integrity, and compatibility with standard BI tooling.

**Trade-offs:**
- Pro: Maximum data integrity via foreign key constraints and CHECK constraints
- Pro: Standards-aligned field names make ISO 30414 / GRI metric calculation straightforward
- Pro: Any SQL-based BI tool can connect without adapter logic
- Pro: Well-understood by most development teams; largest talent pool
- Con: Schema changes require migrations; adding a new employee attribute means ALTER TABLE
- Con: Many-to-many relationships produce junction tables that increase table count
- Con: Multi-jurisdiction variations (different required fields per country) are awkward to model without nullable columns or EAV patterns
- Con: Historical/temporal queries require explicit history tables or slowly changing dimension patterns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 30414:2025 | Metric categories map directly to table groups; the 11 core areas (compliance, costs, diversity, leadership, culture, health/safety, productivity, recruitment/turnover, skills, succession, workforce availability) each have dedicated tables. Metric calculation queries reference these tables by ISO area. |
| HR Open Standards v4.5 | Employee, Employment, and Compensation table field names align with HR Open Standards Worker schema (given_name, family_name, position_code, etc.) for interoperability with HRIS connectors. |
| ISO 3166-1/2 | Jurisdictions stored using ISO 3166 alpha-2 country codes and subdivision codes in a reference table. |
| GRI 401 / GRI 405 | Turnover and diversity tables store the granularity required for GRI disclosure: new hires and turnover by age group, gender, and region; diversity by governance body and employee category. |
| ESRS S1 | Workforce composition tables include contract type, country, collective bargaining coverage, and gender pay gap fields required by ESRS S1 Own Workforce disclosures. |
| IEEE 7003-2024 | Bias audit results table stores demographic disparity metrics for each ML model version, supporting algorithmic bias audit processes. |
| XBRL | Metric output tables include XBRL taxonomy element references for SEC human capital disclosure tagging. |

---

## Core Identity & Organization Tables

```sql
-- =============================================
-- MULTI-TENANCY
-- =============================================

CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    legal_name      TEXT,
    industry_code   TEXT,                    -- NAICS or ISIC code
    country_code    CHAR(2) NOT NULL,        -- ISO 3166-1 alpha-2
    employee_count  INTEGER,
    fiscal_year_end CHAR(5),                 -- MM-DD format
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organization_country ON organization(country_code);

-- =============================================
-- EMPLOYEE & IDENTITY
-- =============================================

CREATE TABLE employee (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    employee_number     TEXT NOT NULL,                -- internal identifier
    given_name          TEXT NOT NULL,                -- HR Open Standards: givenName
    family_name         TEXT NOT NULL,                -- HR Open Standards: familyName
    preferred_name      TEXT,
    date_of_birth       DATE,
    gender_code         TEXT,                         -- ISO 5218: 0=not known, 1=male, 2=female, 9=not applicable
    ethnicity_code      TEXT,                         -- org-defined taxonomy
    nationality_code    CHAR(2),                      -- ISO 3166-1 alpha-2
    email               TEXT,
    phone               TEXT,
    hire_date           DATE NOT NULL,
    termination_date    DATE,
    termination_reason  TEXT,                         -- voluntary, involuntary, retirement, etc.
    employment_status   TEXT NOT NULL DEFAULT 'active', -- active, terminated, on_leave, retired
    contract_type       TEXT NOT NULL DEFAULT 'permanent', -- permanent, fixed_term, contractor, intern (ESRS S1)
    is_full_time        BOOLEAN NOT NULL DEFAULT true,
    fte_percentage      NUMERIC(5,2) DEFAULT 100.00,
    collective_bargaining BOOLEAN DEFAULT false,      -- ESRS S1 requirement
    country_code        CHAR(2) NOT NULL,             -- ISO 3166-1 work location country
    region_code         TEXT,                          -- ISO 3166-2 subdivision
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, employee_number)
);

CREATE INDEX idx_employee_org ON employee(organization_id);
CREATE INDEX idx_employee_status ON employee(employment_status);
CREATE INDEX idx_employee_hire_date ON employee(hire_date);
CREATE INDEX idx_employee_termination ON employee(termination_date) WHERE termination_date IS NOT NULL;
CREATE INDEX idx_employee_country ON employee(country_code);
CREATE INDEX idx_employee_gender ON employee(gender_code);

-- =============================================
-- DEPARTMENT & ORGANIZATIONAL STRUCTURE
-- =============================================

CREATE TABLE department (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    code            TEXT,
    parent_id       UUID REFERENCES department(id),   -- self-referencing hierarchy
    cost_center     TEXT,
    head_employee_id UUID REFERENCES employee(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_department_org ON department(organization_id);
CREATE INDEX idx_department_parent ON department(parent_id);

CREATE TABLE position (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    title           TEXT NOT NULL,
    job_family      TEXT,                             -- e.g., Engineering, Sales, HR
    job_level       INTEGER,                          -- 1-10 scale
    is_management   BOOLEAN NOT NULL DEFAULT false,
    is_leadership   BOOLEAN NOT NULL DEFAULT false,   -- ISO 30414: Leadership area
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_position_org ON position(organization_id);
CREATE INDEX idx_position_family ON position(job_family);

-- =============================================
-- EMPLOYEE ASSIGNMENTS (current and historical)
-- =============================================

CREATE TABLE employee_assignment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    department_id   UUID NOT NULL REFERENCES department(id),
    position_id     UUID NOT NULL REFERENCES position(id),
    manager_id      UUID REFERENCES employee(id),
    effective_date  DATE NOT NULL,
    end_date        DATE,                             -- NULL = current assignment
    is_primary      BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assignment_employee ON employee_assignment(employee_id);
CREATE INDEX idx_assignment_dept ON employee_assignment(department_id);
CREATE INDEX idx_assignment_manager ON employee_assignment(manager_id);
CREATE INDEX idx_assignment_effective ON employee_assignment(effective_date);
CREATE INDEX idx_assignment_current ON employee_assignment(employee_id, end_date) WHERE end_date IS NULL;
```

## Compensation & Benefits Tables

```sql
CREATE TABLE compensation_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    effective_date  DATE NOT NULL,
    end_date        DATE,
    base_salary     NUMERIC(12,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',   -- ISO 4217
    pay_frequency   TEXT NOT NULL DEFAULT 'annual',    -- annual, monthly, hourly
    bonus_target    NUMERIC(12,2),
    equity_value    NUMERIC(12,2),
    total_comp      NUMERIC(12,2) GENERATED ALWAYS AS (base_salary + COALESCE(bonus_target, 0) + COALESCE(equity_value, 0)) STORED,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comp_employee ON compensation_record(employee_id);
CREATE INDEX idx_comp_effective ON compensation_record(effective_date);
CREATE INDEX idx_comp_current ON compensation_record(employee_id, end_date) WHERE end_date IS NULL;

CREATE TABLE benefit_enrollment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    benefit_plan_id UUID NOT NULL,
    enrollment_date DATE NOT NULL,
    end_date        DATE,
    coverage_level  TEXT,                              -- employee, employee+spouse, family
    employer_cost   NUMERIC(10,2),
    employee_cost   NUMERIC(10,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_benefit_employee ON benefit_enrollment(employee_id);
```

## Recruitment & Turnover Tables (ISO 30414 Area 8)

```sql
CREATE TABLE recruitment_requisition (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    position_id         UUID REFERENCES position(id),
    department_id       UUID REFERENCES department(id),
    hiring_manager_id   UUID REFERENCES employee(id),
    status              TEXT NOT NULL DEFAULT 'open',  -- open, filled, cancelled
    opened_date         DATE NOT NULL,
    filled_date         DATE,
    cancelled_date      DATE,
    source_channel      TEXT,                          -- referral, job_board, agency, internal
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_requisition_org ON recruitment_requisition(organization_id);
CREATE INDEX idx_requisition_status ON recruitment_requisition(status);

CREATE TABLE candidate (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    requisition_id      UUID NOT NULL REFERENCES recruitment_requisition(id),
    given_name          TEXT NOT NULL,
    family_name         TEXT NOT NULL,
    gender_code         TEXT,
    ethnicity_code      TEXT,
    age_group           TEXT,                          -- GRI 401: under_30, 30_to_50, over_50
    source_channel      TEXT,
    application_date    DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'applied', -- applied, screening, interview, offer, hired, rejected
    hired_date          DATE,
    cost_of_hire        NUMERIC(10,2),                -- ISO 30414: Recruitment cost per hire
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_candidate_req ON candidate(requisition_id);
CREATE INDEX idx_candidate_status ON candidate(status);

-- Turnover event — one row per separation
CREATE TABLE turnover_event (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id         UUID NOT NULL REFERENCES employee(id),
    separation_date     DATE NOT NULL,
    turnover_type       TEXT NOT NULL,                 -- voluntary, involuntary, retirement, end_of_contract
    reason_category     TEXT,                          -- compensation, career_growth, manager, relocation, performance, rif
    reason_detail       TEXT,
    exit_interview_done BOOLEAN DEFAULT false,
    rehire_eligible     BOOLEAN,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnover_employee ON turnover_event(employee_id);
CREATE INDEX idx_turnover_date ON turnover_event(separation_date);
CREATE INDEX idx_turnover_type ON turnover_event(turnover_type);
```

## Performance & Skills Tables (ISO 30414 Areas 7, 9)

```sql
CREATE TABLE performance_review (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id         UUID NOT NULL REFERENCES employee(id),
    reviewer_id         UUID REFERENCES employee(id),
    review_period_start DATE NOT NULL,
    review_period_end   DATE NOT NULL,
    overall_rating      NUMERIC(3,1),                 -- e.g., 1.0 to 5.0
    goal_achievement    NUMERIC(5,2),                  -- percentage
    potential_rating    TEXT,                           -- high, medium, low (9-box)
    review_status       TEXT NOT NULL DEFAULT 'draft', -- draft, submitted, calibrated, final
    completed_date      DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_perf_employee ON performance_review(employee_id);
CREATE INDEX idx_perf_period ON performance_review(review_period_start, review_period_end);

CREATE TABLE skill (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    category        TEXT,                              -- technical, leadership, functional
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE employee_skill (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    skill_id        UUID NOT NULL REFERENCES skill(id),
    proficiency     INTEGER CHECK (proficiency BETWEEN 1 AND 5),
    assessed_date   DATE,
    source          TEXT DEFAULT 'self',               -- self, manager, assessment, inferred
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (employee_id, skill_id)
);

CREATE INDEX idx_emp_skill_employee ON employee_skill(employee_id);
CREATE INDEX idx_emp_skill_skill ON employee_skill(skill_id);

CREATE TABLE training_record (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id         UUID NOT NULL REFERENCES employee(id),
    training_name       TEXT NOT NULL,
    training_type       TEXT,                          -- course, certification, workshop, conference
    provider            TEXT,
    start_date          DATE,
    completion_date     DATE,
    hours               NUMERIC(6,1),                  -- ISO 30414: Training hours per employee
    cost                NUMERIC(10,2),                 -- ISO 30414: Training cost
    currency_code       CHAR(3) DEFAULT 'USD',
    passed              BOOLEAN,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_training_employee ON training_record(employee_id);
CREATE INDEX idx_training_completion ON training_record(completion_date);
```

## Diversity, Equity & Inclusion Tables (ISO 30414 Area 3)

```sql
CREATE TABLE diversity_snapshot (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    snapshot_date       DATE NOT NULL,
    department_id       UUID REFERENCES department(id),
    job_level           INTEGER,
    gender_code         TEXT,
    ethnicity_code      TEXT,
    age_group           TEXT,                          -- GRI 405: under_30, 30_to_50, over_50
    headcount           INTEGER NOT NULL,
    avg_base_salary     NUMERIC(12,2),
    median_base_salary  NUMERIC(12,2),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, snapshot_date, department_id, job_level, gender_code, ethnicity_code, age_group)
);

CREATE INDEX idx_diversity_org_date ON diversity_snapshot(organization_id, snapshot_date);

CREATE TABLE pay_equity_analysis (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    analysis_date       DATE NOT NULL,
    comparison_group    TEXT NOT NULL,                  -- gender, ethnicity
    reference_group     TEXT NOT NULL,                  -- e.g., "male", "white"
    target_group        TEXT NOT NULL,                  -- e.g., "female", "hispanic"
    job_family          TEXT,
    job_level           INTEGER,
    raw_gap_pct         NUMERIC(6,3),                  -- unadjusted pay gap percentage
    adjusted_gap_pct    NUMERIC(6,3),                  -- controlled for role, level, tenure
    p_value             NUMERIC(8,6),                  -- statistical significance
    sample_size         INTEGER,
    is_significant      BOOLEAN GENERATED ALWAYS AS (p_value < 0.05) STORED,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payeq_org_date ON pay_equity_analysis(organization_id, analysis_date);
```

## Engagement & Culture Tables (ISO 30414 Area 5)

```sql
CREATE TABLE engagement_survey (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    survey_date     DATE NOT NULL,
    response_rate   NUMERIC(5,2),                     -- percentage
    status          TEXT NOT NULL DEFAULT 'draft',     -- draft, active, closed, analyzed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE engagement_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES engagement_survey(id),
    employee_id     UUID REFERENCES employee(id),      -- nullable for anonymous surveys
    department_id   UUID REFERENCES department(id),
    submitted_at    TIMESTAMPTZ,
    overall_score   NUMERIC(3,1),                      -- 1-5 or 1-10
    enps_score      INTEGER,                           -- Employee Net Promoter Score: -100 to 100
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_engagement_resp_survey ON engagement_response(survey_id);
CREATE INDEX idx_engagement_resp_dept ON engagement_response(department_id);

CREATE TABLE engagement_question_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    response_id     UUID NOT NULL REFERENCES engagement_response(id),
    question_code   TEXT NOT NULL,                      -- standardized question identifier
    question_text   TEXT NOT NULL,
    score           NUMERIC(3,1),
    text_response   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_eq_resp ON engagement_question_response(response_id);
```

## Health & Safety Tables (ISO 30414 Area 6)

```sql
CREATE TABLE safety_incident (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    employee_id         UUID REFERENCES employee(id),
    incident_date       DATE NOT NULL,
    incident_type       TEXT NOT NULL,                  -- injury, near_miss, illness, fatality
    severity            TEXT,                           -- minor, major, critical, fatal
    lost_days           INTEGER DEFAULT 0,              -- ISO 30414: Lost time injury
    department_id       UUID REFERENCES department(id),
    location            TEXT,
    description         TEXT,
    root_cause          TEXT,
    corrective_action   TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_safety_org_date ON safety_incident(organization_id, incident_date);

CREATE TABLE absence_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    absence_type    TEXT NOT NULL,                      -- sick, vacation, personal, parental, bereavement
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    days            NUMERIC(5,1) NOT NULL,             -- ISO 30414: Absenteeism
    approved        BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_absence_employee ON absence_record(employee_id);
CREATE INDEX idx_absence_dates ON absence_record(start_date, end_date);
CREATE INDEX idx_absence_type ON absence_record(absence_type);
```

## Succession Planning Tables (ISO 30414 Area 10)

```sql
CREATE TABLE succession_plan (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    position_id         UUID NOT NULL REFERENCES position(id),
    incumbent_id        UUID REFERENCES employee(id),
    plan_status         TEXT NOT NULL DEFAULT 'active', -- active, filled, cancelled
    risk_level          TEXT,                           -- low, medium, high, critical
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE succession_candidate (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    plan_id             UUID NOT NULL REFERENCES succession_plan(id),
    employee_id         UUID NOT NULL REFERENCES employee(id),
    readiness           TEXT NOT NULL,                  -- ready_now, ready_1yr, ready_2yr, developing
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_succ_plan_org ON succession_plan(organization_id);
CREATE INDEX idx_succ_cand_plan ON succession_candidate(plan_id);
CREATE INDEX idx_succ_cand_emp ON succession_candidate(employee_id);
```

## Predictive Analytics Tables

```sql
CREATE TABLE flight_risk_score (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    model_version   TEXT NOT NULL,
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    risk_score      NUMERIC(5,4) NOT NULL,             -- 0.0000 to 1.0000 probability
    risk_tier       TEXT GENERATED ALWAYS AS (
                        CASE
                            WHEN risk_score >= 0.75 THEN 'critical'
                            WHEN risk_score >= 0.50 THEN 'high'
                            WHEN risk_score >= 0.25 THEN 'moderate'
                            ELSE 'low'
                        END
                    ) STORED,
    top_factors     TEXT[],                             -- ordered list of SHAP-based top contributing factors
    human_reviewed  BOOLEAN DEFAULT false,              -- GDPR Article 22 compliance
    reviewed_by     UUID REFERENCES employee(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flight_risk_employee ON flight_risk_score(employee_id);
CREATE INDEX idx_flight_risk_scored ON flight_risk_score(scored_at);
CREATE INDEX idx_flight_risk_tier ON flight_risk_score(risk_tier);

CREATE TABLE model_bias_audit (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    model_name          TEXT NOT NULL,
    model_version       TEXT NOT NULL,
    audit_date          DATE NOT NULL,
    demographic_group   TEXT NOT NULL,                  -- gender, ethnicity, age_group
    group_value         TEXT NOT NULL,                  -- e.g., "female", "hispanic"
    selection_rate      NUMERIC(6,4),                   -- IEEE 7003: selection/prediction rate
    adverse_impact_ratio NUMERIC(6,4),                  -- 4/5ths rule ratio
    equalized_odds_diff NUMERIC(6,4),
    flagged             BOOLEAN GENERATED ALWAYS AS (adverse_impact_ratio < 0.80) STORED,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bias_audit_org ON model_bias_audit(organization_id, audit_date);
```

## ISO 30414 Metric Calculation & Reporting Tables

```sql
CREATE TABLE metric_definition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,               -- e.g., "ISO30414_RT_01" for turnover rate
    name            TEXT NOT NULL,
    iso_area        TEXT NOT NULL,                      -- ISO 30414 area: compliance, costs, diversity, etc.
    formula         TEXT NOT NULL,                      -- human-readable formula
    unit            TEXT NOT NULL,                      -- percentage, ratio, currency, count, days
    xbrl_element    TEXT,                               -- XBRL taxonomy element for SEC filing
    gri_reference   TEXT,                               -- GRI 401 or 405 disclosure reference
    esrs_reference  TEXT,                               -- ESRS S1 datapoint reference
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE metric_value (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    metric_id           UUID NOT NULL REFERENCES metric_definition(id),
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    department_id       UUID REFERENCES department(id), -- NULL = org-wide
    value               NUMERIC(14,4) NOT NULL,
    currency_code       CHAR(3),                        -- for monetary metrics
    benchmark_value     NUMERIC(14,4),                  -- peer benchmark if available
    calculated_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    data_lineage        TEXT,                            -- description of source data used
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_metric_value_org ON metric_value(organization_id);
CREATE INDEX idx_metric_value_metric ON metric_value(metric_id);
CREATE INDEX idx_metric_value_period ON metric_value(period_start, period_end);

CREATE TABLE disclosure_report (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    report_type         TEXT NOT NULL,                   -- iso_30414, gri_401, gri_405, esrs_s1, sec_10k
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'draft',   -- draft, review, approved, published
    generated_at        TIMESTAMPTZ,
    approved_by         UUID REFERENCES employee(id),
    approved_at         TIMESTAMPTZ,
    report_content      TEXT,                            -- generated narrative
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_disclosure_org ON disclosure_report(organization_id);
CREATE INDEX idx_disclosure_type ON disclosure_report(report_type);
```

## Data Integration & Audit Tables

```sql
CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,                      -- workday, bamboohr, adp, sap_sf, orangehrm, csv, api
    connection_config TEXT,                              -- encrypted connection details
    last_sync_at    TIMESTAMPTZ,
    sync_status     TEXT DEFAULT 'pending',             -- pending, syncing, success, error
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    user_id         UUID,
    action          TEXT NOT NULL,                      -- view, export, query, model_run, report_generate
    resource_type   TEXT NOT NULL,                      -- employee, report, metric, model
    resource_id     UUID,
    details         TEXT,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
CREATE INDEX idx_audit_user ON audit_log(user_id);

-- Row-Level Security for multi-tenancy
ALTER TABLE employee ENABLE ROW LEVEL SECURITY;
ALTER TABLE employee_assignment ENABLE ROW LEVEL SECURITY;
ALTER TABLE compensation_record ENABLE ROW LEVEL SECURITY;
ALTER TABLE flight_risk_score ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_employee ON employee
    USING (organization_id = current_setting('app.current_org_id')::UUID);
CREATE POLICY tenant_isolation_assignment ON employee_assignment
    USING (employee_id IN (SELECT id FROM employee WHERE organization_id = current_setting('app.current_org_id')::UUID));
CREATE POLICY tenant_isolation_comp ON compensation_record
    USING (employee_id IN (SELECT id FROM employee WHERE organization_id = current_setting('app.current_org_id')::UUID));
CREATE POLICY tenant_isolation_flight ON flight_risk_score
    USING (employee_id IN (SELECT id FROM employee WHERE organization_id = current_setting('app.current_org_id')::UUID));
```

## Example Queries

```sql
-- ISO 30414: Voluntary turnover rate for the last 12 months
SELECT
    d.name AS department,
    COUNT(te.id) FILTER (WHERE te.turnover_type = 'voluntary') AS voluntary_separations,
    COUNT(DISTINCT e.id) AS avg_headcount,
    ROUND(
        COUNT(te.id) FILTER (WHERE te.turnover_type = 'voluntary')::NUMERIC /
        NULLIF(COUNT(DISTINCT e.id), 0) * 100, 2
    ) AS voluntary_turnover_rate_pct
FROM employee e
JOIN employee_assignment ea ON e.id = ea.employee_id AND ea.end_date IS NULL
JOIN department d ON ea.department_id = d.id
LEFT JOIN turnover_event te ON e.id = te.employee_id
    AND te.separation_date >= CURRENT_DATE - INTERVAL '12 months'
WHERE e.organization_id = :org_id
GROUP BY d.name
ORDER BY voluntary_turnover_rate_pct DESC;

-- GRI 405: Diversity of governance bodies and employees
SELECT
    p.job_level,
    e.gender_code,
    e.age_group,
    COUNT(*) AS headcount,
    ROUND(COUNT(*)::NUMERIC / SUM(COUNT(*)) OVER (PARTITION BY p.job_level) * 100, 1) AS pct
FROM employee e
JOIN employee_assignment ea ON e.id = ea.employee_id AND ea.end_date IS NULL
JOIN position p ON ea.position_id = p.id
WHERE e.organization_id = :org_id
  AND e.employment_status = 'active'
GROUP BY p.job_level, e.gender_code, e.age_group
ORDER BY p.job_level, e.gender_code;

-- Department hierarchy using recursive CTE
WITH RECURSIVE dept_tree AS (
    SELECT id, name, parent_id, 0 AS depth, ARRAY[name] AS path
    FROM department
    WHERE parent_id IS NULL AND organization_id = :org_id
    UNION ALL
    SELECT d.id, d.name, d.parent_id, dt.depth + 1, dt.path || d.name
    FROM department d
    JOIN dept_tree dt ON d.parent_id = dt.id
)
SELECT * FROM dept_tree ORDER BY path;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Identity | 2 | organization, employee |
| Org Structure | 3 | department, position, employee_assignment |
| Compensation & Benefits | 2 | compensation_record, benefit_enrollment |
| Recruitment & Turnover | 3 | recruitment_requisition, candidate, turnover_event |
| Performance & Skills | 4 | performance_review, skill, employee_skill, training_record |
| DEI | 2 | diversity_snapshot, pay_equity_analysis |
| Engagement & Culture | 3 | engagement_survey, engagement_response, engagement_question_response |
| Health & Safety | 2 | safety_incident, absence_record |
| Succession Planning | 2 | succession_plan, succession_candidate |
| Predictive Analytics | 2 | flight_risk_score, model_bias_audit |
| Metrics & Reporting | 3 | metric_definition, metric_value, disclosure_report |
| Data Integration & Audit | 2 | data_source, audit_log |
| **Total** | **30** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation across microservices and avoids sequential ID enumeration attacks on sensitive employee data.

2. **Employee assignment table with effective/end dates (Type 2 SCD)** — tracks department, position, and manager changes over time without mutating the employee record. Enables point-in-time headcount queries ("what was the org chart on January 1st?").

3. **Separate turnover_event table rather than just a status flag** — captures rich separation metadata (reason category, exit interview data, rehire eligibility) needed for ISO 30414 turnover analysis and attrition prediction feature engineering.

4. **Diversity snapshot as a pre-aggregated table** — avoids querying sensitive PII (gender, ethnicity) at the individual level for dashboard rendering; instead, nightly ETL populates aggregated counts that can be served without row-level PII access.

5. **Flight risk scores with human_reviewed flag** — explicit GDPR Article 22 compliance: every prediction that could inform an employment action has a documented human review step.

6. **Model bias audit table aligned with IEEE 7003-2024** — stores adverse impact ratios and equalized odds differences per demographic group per model version, with automatic flagging when the 4/5ths rule threshold is breached.

7. **Metric definitions with XBRL/GRI/ESRS references** — each pre-built metric links to its standards reference, enabling automated disclosure report generation that maps directly to regulatory taxonomy elements.

8. **Row-Level Security for multi-tenancy** — PostgreSQL RLS policies use `current_setting('app.current_org_id')` to enforce tenant isolation at the database level, preventing cross-organization data leakage even if application-layer authorization is bypassed.

9. **Normalized reference data** — skills, positions, and departments are separate tables with foreign keys rather than free-text fields, ensuring consistent aggregation in analytics queries.

10. **Compensation as a history table** — compensation_record uses effective_date/end_date ranges rather than a single current value, enabling pay equity trend analysis and "what was this person's salary on date X?" temporal queries.
