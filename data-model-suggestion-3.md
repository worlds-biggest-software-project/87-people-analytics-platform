# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: People Analytics Platform · Created: 2026-05-12

## Philosophy

This model uses a compact relational core for the universal employee attributes that every organization shares (name, hire date, department, salary), while storing jurisdiction-specific, organization-specific, and rapidly evolving attributes in JSONB columns. The JSONB columns are not unstructured blobs — they have documented schemas, GIN indexes, and validation constraints — but they avoid the rigidity of adding nullable columns for every country-specific field or running migrations for every new attribute an organization wants to track.

This approach is inspired by how platforms like ChartHop and BambooHR handle custom fields: a core relational model for the stable 80% of employee data, with a flexible extension mechanism for the variable 20%. PostgreSQL's JSONB support (containment operators, GIN indexes, jsonb_path_query) makes this practical without sacrificing query performance. The JSONB columns serve as the "custom fields" layer that every HRIS needs but that a pure normalized model handles awkwardly.

This architecture is best for rapid MVP development and for platforms that must support organizations across many jurisdictions where HR data requirements vary significantly (e.g., Brazil requires CPF numbers, Germany requires tax class, Singapore requires CPF contribution rates). Rather than modeling every possible field as a nullable column in a 200-column employee table, the JSONB approach keeps the core table clean and pushes jurisdiction-specific complexity into a structured but flexible container.

**Best for:** Rapid MVP development, multi-jurisdiction deployments where required employee fields vary by country, and organizations that need extensive custom fields without schema migrations.

**Trade-offs:**
- Pro: Fewer tables and simpler schema — faster to build, easier to understand
- Pro: Custom fields and jurisdiction-specific data without ALTER TABLE migrations
- Pro: GIN-indexed JSONB enables fast containment queries on flexible attributes
- Pro: New attribute types can be added via application configuration, not database migrations
- Pro: Natural fit for HR data where 70% of fields are universal but 30% vary by country/org
- Con: JSONB fields are less discoverable than named columns — developers must consult documentation
- Con: Foreign key constraints cannot reference values inside JSONB — referential integrity for custom fields is application-enforced
- Con: Complex aggregations on JSONB fields are slower than on indexed relational columns
- Con: BI tools (Metabase, Tableau) handle JSONB less naturally than flat relational tables — may need views
- Con: Type safety for JSONB values depends on application-layer validation, not database CHECK constraints

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 30414:2025 | Core metric fields (headcount, turnover type, training hours, salary) are relational columns for efficient aggregation. Metric calculation queries join relational columns directly. |
| HR Open Standards v4.5 | Core relational fields align with HR Open Standards Worker schema. Extended/custom fields stored in JSONB use HR Open Standards field names where applicable (e.g., `extensions.hr_open.worker_type`). |
| ISO 3166-1/2 | Country and region codes are relational columns (indexed, constrained). Jurisdiction-specific fields are in `jurisdiction_data` JSONB with per-country schemas. |
| GRI 401 / GRI 405 | Gender, ethnicity, age group, and turnover type are relational columns to ensure efficient disclosure metric computation. |
| ESRS S1 | Contract type, collective bargaining, and country are relational columns. ESRS-specific additional disclosures stored in `compliance_data` JSONB. |
| GDPR | Sensitive PII fields (ethnicity, disability, religion) stored in a separate `sensitive_attributes` JSONB column that can be independently encrypted and access-controlled. |
| IEEE 7003-2024 | Bias audit results stored in a dedicated relational table (not JSONB) because audit data must be consistently queryable across all organizations. |

---

## Core Employee Tables

```sql
-- =============================================
-- ORGANIZATION
-- =============================================

CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    legal_name      TEXT,
    country_code    CHAR(2) NOT NULL,                  -- ISO 3166-1
    industry_code   TEXT,
    settings        JSONB NOT NULL DEFAULT '{}',        -- org-level configuration
    -- Example settings JSONB:
    -- {
    --   "fiscal_year_start": "04-01",
    --   "performance_rating_scale": 5,
    --   "tenure_bands": ["0_1yr", "1_3yr", "3_5yr", "5_10yr", "10plus"],
    --   "age_groups": ["under_30", "30_to_50", "over_50"],
    --   "enabled_modules": ["attrition", "dei", "engagement", "iso30414"],
    --   "custom_field_schemas": { ... }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================
-- EMPLOYEE — relational core + JSONB extensions
-- =============================================

CREATE TABLE employee (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    employee_number     TEXT NOT NULL,

    -- Universal relational fields (every org needs these)
    given_name          TEXT NOT NULL,
    family_name         TEXT NOT NULL,
    email               TEXT,
    hire_date           DATE NOT NULL,
    termination_date    DATE,
    employment_status   TEXT NOT NULL DEFAULT 'active',
    contract_type       TEXT NOT NULL DEFAULT 'permanent',
    is_full_time        BOOLEAN NOT NULL DEFAULT true,
    fte_percentage      NUMERIC(5,2) DEFAULT 100.00,
    country_code        CHAR(2) NOT NULL,              -- ISO 3166-1 work location
    region_code         TEXT,                           -- ISO 3166-2

    -- DEI fields — relational for efficient aggregation (GRI 405)
    gender_code         TEXT,                           -- ISO 5218
    date_of_birth       DATE,
    age_group           TEXT,                           -- derived or stored: under_30, 30_to_50, over_50

    -- Current assignment (denormalized for fast reads)
    department_id       UUID,
    position_id         UUID,
    manager_id          UUID REFERENCES employee(id),
    job_level           INTEGER,

    -- Current compensation (denormalized for analytics)
    base_salary         NUMERIC(12,2),
    currency_code       CHAR(3) DEFAULT 'USD',
    total_comp          NUMERIC(12,2),

    -- JSONB extension columns (the flexible part)

    -- Sensitive PII — separately encrypted, restricted access
    sensitive_attributes JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "ethnicity_code": "hispanic",
    --   "disability_status": "none",
    --   "veteran_status": false,
    --   "religion": null,
    --   "sexual_orientation": null
    -- }

    -- Jurisdiction-specific fields
    jurisdiction_data   JSONB DEFAULT '{}',
    -- Example (US):
    -- {
    --   "ssn_last4": "1234",
    --   "w4_filing_status": "single",
    --   "state_tax_withholding": "CA",
    --   "i9_verified": true,
    --   "eeo_category": "professional"
    -- }
    -- Example (DE):
    -- {
    --   "tax_class": 1,
    --   "church_tax": false,
    --   "social_insurance_number": "12345678A123",
    --   "works_council_member": false
    -- }
    -- Example (BR):
    -- {
    --   "cpf": "123.456.789-00",
    --   "ctps_number": "12345",
    --   "pis_pasep": "123.45678.90-1"
    -- }

    -- Organization-specific custom fields
    custom_fields       JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "badge_number": "A1234",
    --   "parking_spot": "B2-15",
    --   "security_clearance": "secret",
    --   "remote_work_policy": "hybrid_3_2",
    --   "cost_center": "CC-4500",
    --   "union_member": true
    -- }

    -- Collective bargaining (ESRS S1 — as a simple boolean + detail in jurisdiction_data)
    collective_bargaining BOOLEAN DEFAULT false,

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, employee_number)
);

-- Relational indexes
CREATE INDEX idx_emp_org ON employee(organization_id);
CREATE INDEX idx_emp_status ON employee(employment_status);
CREATE INDEX idx_emp_dept ON employee(department_id);
CREATE INDEX idx_emp_manager ON employee(manager_id);
CREATE INDEX idx_emp_country ON employee(country_code);
CREATE INDEX idx_emp_gender ON employee(gender_code);
CREATE INDEX idx_emp_hire ON employee(hire_date);
CREATE INDEX idx_emp_term ON employee(termination_date) WHERE termination_date IS NOT NULL;
CREATE INDEX idx_emp_level ON employee(job_level);

-- JSONB indexes for common queries
CREATE INDEX idx_emp_sensitive ON employee USING gin(sensitive_attributes);
CREATE INDEX idx_emp_jurisdiction ON employee USING gin(jurisdiction_data);
CREATE INDEX idx_emp_custom ON employee USING gin(custom_fields);

-- RLS for multi-tenancy
ALTER TABLE employee ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON employee
    USING (organization_id = current_setting('app.current_org_id')::UUID);
```

## Organizational Structure

```sql
CREATE TABLE department (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    code            TEXT,
    parent_id       UUID REFERENCES department(id),
    cost_center     TEXT,
    head_employee_id UUID REFERENCES employee(id),
    metadata        JSONB DEFAULT '{}',
    -- Example metadata:
    -- {
    --   "budget_code": "FIN-2026",
    --   "location": "San Francisco",
    --   "floor": 3,
    --   "headcount_target": 45
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dept_org ON department(organization_id);
CREATE INDEX idx_dept_parent ON department(parent_id);

CREATE TABLE position (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    title           TEXT NOT NULL,
    job_family      TEXT,
    job_level       INTEGER,
    is_management   BOOLEAN DEFAULT false,
    is_leadership   BOOLEAN DEFAULT false,
    metadata        JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "salary_band_min": 80000,
    --   "salary_band_max": 120000,
    --   "required_skills": ["python", "sql", "machine_learning"],
    --   "flsa_status": "exempt"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pos_org ON position(organization_id);
CREATE INDEX idx_pos_family ON position(job_family);
```

## History & Change Tracking

```sql
-- =============================================
-- EMPLOYEE CHANGE LOG — tracks changes to relational + JSONB fields
-- Lightweight alternative to full event sourcing
-- =============================================

CREATE TABLE employee_change_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    change_type     TEXT NOT NULL,                      -- hire, termination, promotion, transfer,
                                                       -- salary_change, field_update
    changed_fields  JSONB NOT NULL,                     -- {"field": {"old": ..., "new": ...}}
    -- Example:
    -- {
    --   "base_salary": {"old": 95000, "new": 105000},
    --   "job_level": {"old": 4, "new": 5},
    --   "position_id": {"old": "uuid-a", "new": "uuid-b"}
    -- }
    effective_date  DATE NOT NULL,
    changed_by      UUID,                               -- user who made the change
    source          TEXT DEFAULT 'manual',               -- manual, hris_sync, bulk_import
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_changelog_emp ON employee_change_log(employee_id);
CREATE INDEX idx_changelog_date ON employee_change_log(effective_date);
CREATE INDEX idx_changelog_type ON employee_change_log(change_type);
CREATE INDEX idx_changelog_fields ON employee_change_log USING gin(changed_fields);
```

## Turnover & Recruitment

```sql
CREATE TABLE turnover_event (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id         UUID NOT NULL REFERENCES employee(id),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    separation_date     DATE NOT NULL,
    turnover_type       TEXT NOT NULL,                  -- voluntary, involuntary, retirement, end_of_contract
    reason_category     TEXT,
    reason_detail       TEXT,
    exit_data           JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "exit_interview_done": true,
    --   "rehire_eligible": true,
    --   "exit_survey_scores": {
    --     "management": 3,
    --     "compensation": 2,
    --     "growth": 1,
    --     "culture": 4
    --   },
    --   "last_day_worked": "2026-04-28",
    --   "severance_weeks": 8
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnover_org ON turnover_event(organization_id);
CREATE INDEX idx_turnover_date ON turnover_event(separation_date);
CREATE INDEX idx_turnover_type ON turnover_event(turnover_type);

CREATE TABLE recruitment_pipeline (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    position_id         UUID REFERENCES position(id),
    department_id       UUID REFERENCES department(id),
    hiring_manager_id   UUID REFERENCES employee(id),
    status              TEXT NOT NULL DEFAULT 'open',
    opened_date         DATE NOT NULL,
    filled_date         DATE,
    source_channel      TEXT,
    pipeline_data       JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "total_applicants": 145,
    --   "screened": 42,
    --   "interviewed": 12,
    --   "offered": 2,
    --   "accepted": 1,
    --   "cost_of_hire": 4500.00,
    --   "time_to_fill_days": 38,
    --   "diversity_slate": true,
    --   "candidate_demographics": {
    --     "gender_distribution": {"male": 85, "female": 52, "other": 8},
    --     "source_breakdown": {"referral": 25, "linkedin": 60, "indeed": 40, "agency": 20}
    --   }
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recruit_org ON recruitment_pipeline(organization_id);
CREATE INDEX idx_recruit_status ON recruitment_pipeline(status);
```

## Performance, Skills & Training

```sql
CREATE TABLE performance_review (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id         UUID NOT NULL REFERENCES employee(id),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    review_period_start DATE NOT NULL,
    review_period_end   DATE NOT NULL,
    overall_rating      NUMERIC(3,1),
    potential_rating    TEXT,
    review_status       TEXT NOT NULL DEFAULT 'draft',
    reviewer_id         UUID REFERENCES employee(id),
    completed_date      DATE,
    review_data         JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "goal_achievement": 87.5,
    --   "competency_scores": {
    --     "technical": 4.2,
    --     "leadership": 3.5,
    --     "communication": 4.0,
    --     "innovation": 3.8
    --   },
    --   "strengths": ["deep technical knowledge", "mentoring"],
    --   "development_areas": ["delegation", "strategic thinking"],
    --   "calibration_notes": "Adjusted from 4.5 to 4.2 during calibration",
    --   "nine_box": {"performance": "high", "potential": "high"}
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_perf_emp ON performance_review(employee_id);
CREATE INDEX idx_perf_org ON performance_review(organization_id);
CREATE INDEX idx_perf_period ON performance_review(review_period_start);

CREATE TABLE employee_skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    skills_data     JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"name": "Python", "category": "technical", "proficiency": 5, "assessed_date": "2026-01-15", "source": "assessment"},
    --   {"name": "SQL", "category": "technical", "proficiency": 4, "assessed_date": "2026-01-15", "source": "self"},
    --   {"name": "Project Management", "category": "functional", "proficiency": 3, "assessed_date": "2025-09-01", "source": "manager"},
    --   {"name": "Leadership", "category": "leadership", "proficiency": 2, "assessed_date": "2025-09-01", "source": "assessment"}
    -- ]
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (employee_id)
);

CREATE INDEX idx_skills_emp ON employee_skills(employee_id);
CREATE INDEX idx_skills_data ON employee_skills USING gin(skills_data);

CREATE TABLE training_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    organization_id UUID NOT NULL REFERENCES organization(id),
    training_name   TEXT NOT NULL,
    training_type   TEXT,
    completion_date DATE,
    hours           NUMERIC(6,1),                      -- ISO 30414
    cost            NUMERIC(10,2),
    currency_code   CHAR(3) DEFAULT 'USD',
    passed          BOOLEAN,
    training_data   JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "provider": "Coursera",
    --   "certification_name": "AWS Solutions Architect",
    --   "expiry_date": "2028-01-15",
    --   "cpe_credits": 40,
    --   "mandatory": true,
    --   "compliance_category": "data_privacy"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_training_emp ON training_record(employee_id);
CREATE INDEX idx_training_org ON training_record(organization_id);
CREATE INDEX idx_training_date ON training_record(completion_date);
```

## Engagement Surveys

```sql
CREATE TABLE engagement_survey (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    survey_date     DATE NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft',
    survey_config   JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "questions": [
    --     {"code": "Q1", "text": "I would recommend this company as a great place to work", "type": "likert_5"},
    --     {"code": "Q2", "text": "My manager sets clear expectations", "type": "likert_5"},
    --     {"code": "Q3", "text": "I see a path for my career growth here", "type": "likert_5"},
    --     {"code": "ENPS", "text": "How likely are you to recommend working here?", "type": "nps_0_10"},
    --     {"code": "OPEN", "text": "What one thing would you change?", "type": "open_text"}
    --   ],
    --   "anonymous": true,
    --   "response_rate": 78.5
    -- }
    results_summary JSONB DEFAULT '{}',
    -- Example (populated after survey closes):
    -- {
    --   "response_count": 425,
    --   "response_rate": 78.5,
    --   "overall_score": 3.8,
    --   "enps": 32,
    --   "scores_by_question": {"Q1": 4.1, "Q2": 3.5, "Q3": 3.2},
    --   "scores_by_department": {"Engineering": 4.0, "Sales": 3.5, "HR": 4.2}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_survey_org ON engagement_survey(organization_id);

CREATE TABLE engagement_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES engagement_survey(id),
    employee_id     UUID REFERENCES employee(id),      -- nullable for anonymous
    department_id   UUID REFERENCES department(id),
    submitted_at    TIMESTAMPTZ,
    overall_score   NUMERIC(3,1),
    enps_score      INTEGER,
    responses       JSONB NOT NULL,
    -- Example:
    -- {
    --   "Q1": 4, "Q2": 3, "Q3": 2,
    --   "ENPS": 7,
    --   "OPEN": "More transparency about company direction"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resp_survey ON engagement_response(survey_id);
CREATE INDEX idx_resp_dept ON engagement_response(department_id);
```

## Predictive Analytics & Compliance

```sql
CREATE TABLE flight_risk_score (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    organization_id UUID NOT NULL REFERENCES organization(id),
    model_version   TEXT NOT NULL,
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    risk_score      NUMERIC(5,4) NOT NULL,
    risk_tier       TEXT NOT NULL,
    prediction_data JSONB NOT NULL,
    -- Example:
    -- {
    --   "top_factors": [
    --     {"feature": "years_since_last_promotion", "value": 3.5, "shap_value": 0.18},
    --     {"feature": "manager_tenure", "value": 0.5, "shap_value": 0.15},
    --     {"feature": "salary_vs_band_midpoint", "value": 0.82, "shap_value": 0.12},
    --     {"feature": "engagement_score_trend", "value": -0.5, "shap_value": 0.09}
    --   ],
    --   "input_features": {
    --     "tenure_years": 4.2,
    --     "salary_percentile": 35,
    --     "last_promotion_months": 42,
    --     "manager_changes_2yr": 3,
    --     "training_hours_12mo": 8,
    --     "engagement_score": 3.1,
    --     "performance_rating": 3.8,
    --     "commute_distance_km": 45
    --   },
    --   "model_confidence": 0.87
    -- }
    human_reviewed  BOOLEAN DEFAULT false,
    reviewed_by     UUID REFERENCES employee(id),
    reviewed_at     TIMESTAMPTZ,
    review_decision TEXT,                               -- accept, override, escalate
    review_notes    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flight_emp ON flight_risk_score(employee_id);
CREATE INDEX idx_flight_org ON flight_risk_score(organization_id);
CREATE INDEX idx_flight_tier ON flight_risk_score(risk_tier);
CREATE INDEX idx_flight_scored ON flight_risk_score(scored_at);
CREATE INDEX idx_flight_data ON flight_risk_score USING gin(prediction_data);

CREATE TABLE model_bias_audit (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    model_name          TEXT NOT NULL,
    model_version       TEXT NOT NULL,
    audit_date          DATE NOT NULL,
    demographic_group   TEXT NOT NULL,
    group_value         TEXT NOT NULL,
    selection_rate      NUMERIC(6,4),
    adverse_impact_ratio NUMERIC(6,4),
    equalized_odds_diff NUMERIC(6,4),
    flagged             BOOLEAN GENERATED ALWAYS AS (adverse_impact_ratio < 0.80) STORED,
    audit_details       JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "sample_size": 1250,
    --   "reference_group_rate": 0.15,
    --   "target_group_rate": 0.11,
    --   "confidence_interval": [0.68, 0.82],
    --   "mitigation_applied": false,
    --   "auditor": "automated"
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bias_org ON model_bias_audit(organization_id);
```

## Metrics, Reporting & Absence

```sql
CREATE TABLE absence_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    organization_id UUID NOT NULL REFERENCES organization(id),
    absence_type    TEXT NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    days            NUMERIC(5,1) NOT NULL,
    approved        BOOLEAN DEFAULT false,
    absence_data    JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "partial_day": false,
    --   "reason_detail": "flu",
    --   "doctor_note": true,
    --   "carry_over_from_previous_year": false
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_absence_emp ON absence_record(employee_id);
CREATE INDEX idx_absence_org ON absence_record(organization_id);
CREATE INDEX idx_absence_dates ON absence_record(start_date, end_date);

CREATE TABLE safety_incident (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    employee_id     UUID REFERENCES employee(id),
    incident_date   DATE NOT NULL,
    incident_type   TEXT NOT NULL,
    severity        TEXT,
    lost_days       INTEGER DEFAULT 0,
    incident_data   JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "location": "Warehouse B",
    --   "description": "Slip and fall near loading dock",
    --   "witnesses": ["uuid-1", "uuid-2"],
    --   "root_cause": "wet floor, missing signage",
    --   "corrective_actions": ["Install drainage", "Add warning signs"],
    --   "osha_recordable": true
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_safety_org ON safety_incident(organization_id);

CREATE TABLE metric_value (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    metric_code     TEXT NOT NULL,                      -- ISO 30414 or custom metric code
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    department_id   UUID REFERENCES department(id),
    value           NUMERIC(14,4) NOT NULL,
    unit            TEXT NOT NULL,
    metric_metadata JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "iso_area": "recruitment_turnover",
    --   "formula_used": "voluntary_separations / avg_headcount * 100",
    --   "data_sources": ["employee", "turnover_event"],
    --   "record_count": 1250,
    --   "benchmark_value": 12.5,
    --   "benchmark_source": "industry_average_2025",
    --   "xbrl_element": "us-gaap:HumanCapitalTurnoverRate",
    --   "gri_reference": "GRI 401-1"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_metric_org ON metric_value(organization_id);
CREATE INDEX idx_metric_code ON metric_value(metric_code);
CREATE INDEX idx_metric_period ON metric_value(period_start, period_end);

-- =============================================
-- CUSTOM FIELD SCHEMA REGISTRY
-- Defines what JSONB fields each org expects
-- =============================================

CREATE TABLE custom_field_schema (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    field_location  TEXT NOT NULL,                      -- jurisdiction_data, custom_fields, sensitive_attributes
    field_name      TEXT NOT NULL,
    field_type      TEXT NOT NULL,                      -- string, number, boolean, date, enum
    required        BOOLEAN DEFAULT false,
    enum_values     TEXT[],                              -- valid values for enum type
    description     TEXT,
    country_code    CHAR(2),                            -- NULL = all countries
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, field_location, field_name)
);

CREATE INDEX idx_cfs_org ON custom_field_schema(organization_id);

-- Data integration
CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,
    connection_config JSONB DEFAULT '{}',               -- encrypted connection details
    field_mapping   JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "employee_number": "$.worker.employeeId",
    --   "given_name": "$.worker.name.given",
    --   "family_name": "$.worker.name.family",
    --   "custom_fields.badge_number": "$.worker.customFields.badge",
    --   "jurisdiction_data.tax_class": "$.worker.taxInfo.class"
    -- }
    last_sync_at    TIMESTAMPTZ,
    sync_status     TEXT DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    user_id         UUID,
    action          TEXT NOT NULL,
    resource_type   TEXT NOT NULL,
    resource_id     UUID,
    details         JSONB DEFAULT '{}',
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

## Example Queries

```sql
-- Query jurisdiction-specific fields
-- "Find all German employees who are works council members"
SELECT e.given_name, e.family_name, e.department_id
FROM employee e
WHERE e.organization_id = :org_id
  AND e.country_code = 'DE'
  AND e.jurisdiction_data @> '{"works_council_member": true}';

-- Query custom fields
-- "Find all employees with security clearance 'secret' or higher"
SELECT e.given_name, e.family_name,
       e.custom_fields->>'security_clearance' AS clearance
FROM employee e
WHERE e.organization_id = :org_id
  AND e.custom_fields->>'security_clearance' IN ('secret', 'top_secret');

-- GRI 405: Diversity by governance body using relational columns (fast)
SELECT
    p.job_level,
    e.gender_code,
    e.age_group,
    COUNT(*) AS headcount,
    ROUND(AVG(e.base_salary), 2) AS avg_salary
FROM employee e
JOIN position p ON e.position_id = p.id
WHERE e.organization_id = :org_id
  AND e.employment_status = 'active'
GROUP BY p.job_level, e.gender_code, e.age_group;

-- Query skills via JSONB containment
-- "Find employees with Python proficiency >= 4"
SELECT e.given_name, e.family_name, skill_entry
FROM employee e
JOIN employee_skills es ON e.id = es.employee_id,
     jsonb_array_elements(es.skills_data) AS skill_entry
WHERE e.organization_id = :org_id
  AND skill_entry->>'name' = 'Python'
  AND (skill_entry->>'proficiency')::int >= 4;

-- Reconstruct employee state from change log
-- "What was this employee's salary history?"
SELECT
    cl.effective_date,
    cl.changed_fields->'base_salary'->>'old' AS old_salary,
    cl.changed_fields->'base_salary'->>'new' AS new_salary,
    cl.change_type
FROM employee_change_log cl
WHERE cl.employee_id = :employee_id
  AND cl.changed_fields ? 'base_salary'
ORDER BY cl.effective_date;

-- BI view: flatten employee JSONB for Tableau/Metabase compatibility
CREATE VIEW v_employee_flat AS
SELECT
    e.id, e.organization_id, e.employee_number,
    e.given_name, e.family_name, e.hire_date, e.termination_date,
    e.employment_status, e.contract_type, e.country_code,
    e.gender_code, e.age_group, e.job_level,
    e.base_salary, e.currency_code,
    d.name AS department_name,
    p.title AS position_title,
    p.job_family,
    e.sensitive_attributes->>'ethnicity_code' AS ethnicity_code,
    e.custom_fields->>'cost_center' AS cost_center,
    e.custom_fields->>'remote_work_policy' AS remote_work_policy
FROM employee e
LEFT JOIN department d ON e.department_id = d.id
LEFT JOIN position p ON e.position_id = p.id;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization | 1 | organization (with settings JSONB) |
| Employee & Identity | 1 | employee (relational core + 3 JSONB extension columns) |
| Org Structure | 2 | department, position (both with metadata JSONB) |
| Change Tracking | 1 | employee_change_log |
| Turnover & Recruitment | 2 | turnover_event, recruitment_pipeline |
| Performance & Skills | 3 | performance_review, employee_skills, training_record |
| Engagement | 2 | engagement_survey, engagement_response |
| Safety & Absence | 2 | safety_incident, absence_record |
| Predictive Analytics | 2 | flight_risk_score, model_bias_audit |
| Metrics & Reporting | 1 | metric_value |
| Configuration | 1 | custom_field_schema |
| Integration & Audit | 2 | data_source, audit_log |
| **Total** | **20** | Significantly fewer than normalized model |

---

## Key Design Decisions

1. **Three separate JSONB columns on employee rather than one** — `sensitive_attributes`, `jurisdiction_data`, and `custom_fields` serve different purposes and have different access control requirements. Sensitive PII can be encrypted at the column level or excluded from general queries. Jurisdiction data varies by country. Custom fields vary by organization. Separating them enables granular access policies.

2. **Core analytics fields remain relational** — gender_code, age_group, hire_date, termination_date, base_salary, country_code, contract_type, and job_level are all relational columns with standard indexes. These are the fields used in 90% of ISO 30414 and GRI metric calculations; keeping them relational ensures aggregation performance.

3. **Denormalized current assignment on employee** — department_id, position_id, manager_id, and job_level are stored directly on the employee table (with the change log tracking history). This avoids a JOIN for every dashboard query. The change log provides the temporal dimension when needed.

4. **Change log instead of full event sourcing** — the employee_change_log table captures field-level diffs (old/new values) with effective dates. This provides 90% of the audit trail benefit at 10% of the complexity of full event sourcing. It enables salary history reconstruction and temporal queries without event replay infrastructure.

5. **Custom field schema registry** — the custom_field_schema table documents what JSONB fields each organization expects, their types, and validation rules. Application code validates JSONB values against registered schemas before writing. This brings type safety to JSONB without database-level CHECK constraints.

6. **JSONB-stored survey questions and responses** — engagement surveys have variable question sets per organization. Storing questions in survey_config JSONB and individual responses in responses JSONB avoids the EAV pattern (separate row per question per response) that would be required in a normalized model.

7. **Pipeline data as JSONB on recruitment** — recruitment funnel stages, applicant counts, and source breakdowns vary significantly by organization. A JSONB column captures the full pipeline snapshot without modeling every possible funnel stage as a relational table.

8. **BI-friendly view for flattening** — the v_employee_flat view extracts key JSONB fields into flat columns, making the data accessible to BI tools that expect relational tables. Organizations can customize this view to expose their specific custom fields.

9. **Field mapping on data_source** — HRIS connector field mappings are stored as JSONB, enabling per-organization configuration of how source system fields map to the employee table's relational and JSONB columns without code changes.

10. **20 tables vs. 30 in the normalized model** — the JSONB approach consolidates detail tables (engagement question responses, candidate stages, competency scores) into JSONB columns on their parent tables, reducing the table count by a third while preserving queryability via GIN indexes.
