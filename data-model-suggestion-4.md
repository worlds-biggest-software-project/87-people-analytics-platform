# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: People Analytics Platform · Created: 2026-05-12

## Philosophy

This model pairs a conventional PostgreSQL relational core for operational CRUD and metric calculation with a property graph layer for relationship-heavy analytics. The graph layer models the organizational network — reporting chains, mentoring relationships, cross-functional collaborations, skill connections, and influence networks — enabling queries that are prohibitively expensive or awkward in pure relational SQL: span-of-control at arbitrary depth, longest chain of command, organizational network analysis (ONA), influence mapping, and conflict-of-interest detection.

The architecture draws on Neo4j's documented patterns for enterprise HR applications, where graph databases demonstrate 10-100x performance improvements over SQL for hierarchical traversal queries on datasets with 10,000+ nodes. However, rather than replacing PostgreSQL entirely, this model uses PostgreSQL for transactional data and metric aggregation (where relational databases excel) and adds a graph layer specifically for relationship traversal. The graph can be implemented either as dedicated graph tables within PostgreSQL (using ltree, recursive CTEs, or adjacency list patterns) or as a synchronized Neo4j/Apache AGE instance for production-scale deployments.

This approach is best for organizations where organizational structure analysis, span-of-control optimization, succession planning, and cross-team collaboration patterns are primary use cases — particularly large enterprises (5,000+ employees) where hierarchical queries across 8-12 management levels would be slow in a normalized relational model.

**Best for:** Large enterprises focused on org design, succession planning, span-of-control analysis, organizational network analysis, and identifying hidden influence patterns in complex hierarchies.

**Trade-offs:**
- Pro: Hierarchical queries (span-of-control, chain of command, org flattening simulations) are orders of magnitude faster
- Pro: Organizational network analysis reveals informal influence structures invisible to relational queries
- Pro: Succession planning benefits from graph traversal: find candidates N hops away with matching skills
- Pro: Conflict-of-interest and dual-relationship detection are natural graph problems
- Pro: Graph visualization of org charts, mentoring networks, and collaboration patterns
- Con: Two storage systems (PostgreSQL + graph) increase operational complexity
- Con: Data synchronization between relational and graph layers requires careful engineering
- Con: Graph databases have smaller talent pools; fewer developers are fluent in Cypher or graph query languages
- Con: ISO 30414 metric calculation still requires relational aggregation — the graph layer does not replace relational tables
- Con: Higher infrastructure cost (two database systems to operate, back up, and monitor)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 30414:2025 | Metric calculation uses the relational tables exclusively. The graph layer supplements with span-of-control and leadership structure analysis that inform ISO 30414 Area 4 (Leadership) metrics. |
| HR Open Standards v4.5 | Relational employee table fields align with HR Open Standards Worker schema for HRIS interoperability. |
| ISO 3166-1/2 | Country and region codes stored as relational columns and as node properties in the graph. |
| GRI 401 / GRI 405 | Diversity and turnover metrics computed from relational tables. Graph layer adds network-based analysis (e.g., "do diverse employees have equal access to senior leadership in the org graph?"). |
| IEEE 7003-2024 | Bias audit table in relational store. Graph layer enables structural bias detection: "are women systematically further from decision-makers in the reporting hierarchy?" |
| ESRS S1 | Workforce composition metrics from relational tables. Graph layer provides the org structure context for ESRS S1's management structure disclosures. |

---

## Relational Core (PostgreSQL)

```sql
-- =============================================
-- ORGANIZATION & EMPLOYEE — standard relational tables
-- Same core as normalized model, but streamlined
-- =============================================

CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    legal_name      TEXT,
    country_code    CHAR(2) NOT NULL,
    industry_code   TEXT,
    employee_count  INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE employee (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    employee_number     TEXT NOT NULL,
    given_name          TEXT NOT NULL,
    family_name         TEXT NOT NULL,
    email               TEXT,
    hire_date           DATE NOT NULL,
    termination_date    DATE,
    employment_status   TEXT NOT NULL DEFAULT 'active',
    contract_type       TEXT NOT NULL DEFAULT 'permanent',
    is_full_time        BOOLEAN NOT NULL DEFAULT true,
    country_code        CHAR(2) NOT NULL,
    region_code         TEXT,
    gender_code         TEXT,
    ethnicity_code      TEXT,
    date_of_birth       DATE,
    age_group           TEXT,
    collective_bargaining BOOLEAN DEFAULT false,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, employee_number)
);

CREATE INDEX idx_emp_org ON employee(organization_id);
CREATE INDEX idx_emp_status ON employee(employment_status);
CREATE INDEX idx_emp_country ON employee(country_code);
CREATE INDEX idx_emp_gender ON employee(gender_code);

-- RLS for multi-tenancy
ALTER TABLE employee ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON employee
    USING (organization_id = current_setting('app.current_org_id')::UUID);

CREATE TABLE department (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    code            TEXT,
    parent_id       UUID REFERENCES department(id),
    cost_center     TEXT,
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pos_org ON position(organization_id);
```

## Graph Layer (PostgreSQL-native implementation)

```sql
-- =============================================
-- GRAPH NODE TABLE
-- Every entity that participates in the org graph
-- =============================================

CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    node_type       TEXT NOT NULL,                      -- person, department, position, skill, team, project
    entity_id       UUID NOT NULL,                      -- FK to the relational table (employee.id, department.id, etc.)
    label           TEXT NOT NULL,                      -- display label: "Jane Smith", "Engineering", "Python"
    properties      JSONB NOT NULL DEFAULT '{}',        -- node-specific properties for graph queries
    -- Example properties for a person node:
    -- {
    --   "employee_number": "E1234",
    --   "job_level": 5,
    --   "tenure_years": 4.2,
    --   "performance_rating": 4.0,
    --   "flight_risk_tier": "moderate",
    --   "is_management": true,
    --   "country_code": "US",
    --   "gender_code": "2",
    --   "skills": ["python", "ml", "leadership"]
    -- }
    -- Example properties for a department node:
    -- {
    --   "headcount": 45,
    --   "cost_center": "CC-4500",
    --   "avg_tenure": 3.2
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, node_type, entity_id)
);

CREATE INDEX idx_gnode_org ON graph_node(organization_id);
CREATE INDEX idx_gnode_type ON graph_node(node_type);
CREATE INDEX idx_gnode_entity ON graph_node(entity_id);
CREATE INDEX idx_gnode_active ON graph_node(is_active);
CREATE INDEX idx_gnode_props ON graph_node USING gin(properties);

-- RLS
ALTER TABLE graph_node ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON graph_node
    USING (organization_id = current_setting('app.current_org_id')::UUID);

-- =============================================
-- GRAPH EDGE TABLE
-- All relationships between entities
-- =============================================

CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    source_node_id  UUID NOT NULL REFERENCES graph_node(id),
    target_node_id  UUID NOT NULL REFERENCES graph_node(id),
    edge_type       TEXT NOT NULL,                      -- reports_to, belongs_to, has_skill, mentors,
                                                       -- collaborates_with, succeeds, member_of
    properties      JSONB NOT NULL DEFAULT '{}',        -- edge-specific properties
    -- Example properties for reports_to:
    -- {
    --   "effective_date": "2025-03-01",
    --   "is_primary": true,
    --   "span_position": 3    -- this is the 3rd of 8 direct reports
    -- }
    -- Example properties for mentors:
    -- {
    --   "start_date": "2025-06-01",
    --   "formal": true,
    --   "program": "engineering_mentorship_2025"
    -- }
    -- Example properties for has_skill:
    -- {
    --   "proficiency": 4,
    --   "assessed_date": "2026-01-15",
    --   "source": "assessment"
    -- }
    -- Example properties for collaborates_with:
    -- {
    --   "project": "data-platform-migration",
    --   "strength": 0.85,     -- collaboration intensity score
    --   "last_interaction": "2026-05-01"
    -- }
    weight          NUMERIC(6,4) DEFAULT 1.0,          -- relationship strength/importance
    effective_date  DATE,
    end_date        DATE,                               -- NULL = active relationship
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gedge_org ON graph_edge(organization_id);
CREATE INDEX idx_gedge_source ON graph_edge(source_node_id);
CREATE INDEX idx_gedge_target ON graph_edge(target_node_id);
CREATE INDEX idx_gedge_type ON graph_edge(edge_type);
CREATE INDEX idx_gedge_active ON graph_edge(is_active) WHERE is_active = true;
CREATE INDEX idx_gedge_props ON graph_edge USING gin(properties);

-- Composite index for common traversal pattern
CREATE INDEX idx_gedge_traverse ON graph_edge(source_node_id, edge_type, is_active);

-- RLS
ALTER TABLE graph_edge ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON graph_edge
    USING (organization_id = current_setting('app.current_org_id')::UUID);
```

## Edge Type Catalog

```sql
-- Documents all relationship types in the graph
CREATE TABLE graph_edge_type (
    edge_type       TEXT PRIMARY KEY,
    source_node_type TEXT NOT NULL,
    target_node_type TEXT NOT NULL,
    description     TEXT NOT NULL,
    is_directed     BOOLEAN NOT NULL DEFAULT true,
    is_hierarchical BOOLEAN NOT NULL DEFAULT false,      -- true for tree-structure edges
    max_outgoing    INTEGER,                             -- e.g., reports_to: max 1 primary manager
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO graph_edge_type (edge_type, source_node_type, target_node_type, description, is_directed, is_hierarchical, max_outgoing) VALUES
('reports_to',          'person',     'person',     'Direct reporting relationship',           true,  true,  1),
('belongs_to',          'person',     'department', 'Employee department membership',           true,  true,  1),
('holds_position',      'person',     'position',   'Employee holds this position',             true,  false, 1),
('has_skill',           'person',     'skill',      'Employee possesses this skill',            true,  false, NULL),
('mentors',             'person',     'person',     'Mentoring relationship',                   true,  false, NULL),
('mentored_by',         'person',     'person',     'Reverse mentoring relationship',           true,  false, NULL),
('collaborates_with',   'person',     'person',     'Cross-functional collaboration',           false, false, NULL),
('succeeds',            'person',     'person',     'Succession candidate for this person',     true,  false, NULL),
('member_of',           'person',     'team',       'Team or project membership',               true,  false, NULL),
('dept_parent',         'department', 'department', 'Department hierarchy',                     true,  true,  1),
('dept_head',           'person',     'department', 'Person leads this department',              true,  false, 1),
('requires_skill',      'position',   'skill',      'Position requires this skill',             true,  false, NULL),
('influenced_by',       'person',     'person',     'ONA: influence relationship',              true,  false, NULL);
```

## Relational Tables for Analytics (unchanged from normalized model)

```sql
-- These tables support ISO 30414 metric calculation
-- The graph layer does not replace them — it supplements them

CREATE TABLE employee_assignment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    department_id   UUID NOT NULL REFERENCES department(id),
    position_id     UUID NOT NULL REFERENCES position(id),
    manager_id      UUID REFERENCES employee(id),
    effective_date  DATE NOT NULL,
    end_date        DATE,
    is_primary      BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assign_emp ON employee_assignment(employee_id);
CREATE INDEX idx_assign_current ON employee_assignment(employee_id, end_date) WHERE end_date IS NULL;

CREATE TABLE compensation_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    effective_date  DATE NOT NULL,
    end_date        DATE,
    base_salary     NUMERIC(12,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    bonus_target    NUMERIC(12,2),
    total_comp      NUMERIC(12,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comp_emp ON compensation_record(employee_id);
CREATE INDEX idx_comp_current ON compensation_record(employee_id, end_date) WHERE end_date IS NULL;

CREATE TABLE turnover_event (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    separation_date DATE NOT NULL,
    turnover_type   TEXT NOT NULL,
    reason_category TEXT,
    reason_detail   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_turnover_emp ON turnover_event(employee_id);
CREATE INDEX idx_turnover_date ON turnover_event(separation_date);

CREATE TABLE performance_review (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    review_period_start DATE NOT NULL,
    review_period_end   DATE NOT NULL,
    overall_rating  NUMERIC(3,1),
    potential_rating TEXT,
    reviewer_id     UUID REFERENCES employee(id),
    completed_date  DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_perf_emp ON performance_review(employee_id);

CREATE TABLE training_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    training_name   TEXT NOT NULL,
    training_type   TEXT,
    completion_date DATE,
    hours           NUMERIC(6,1),
    cost            NUMERIC(10,2),
    currency_code   CHAR(3) DEFAULT 'USD',
    passed          BOOLEAN,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_train_emp ON training_record(employee_id);

CREATE TABLE engagement_survey (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    survey_date     DATE NOT NULL,
    response_rate   NUMERIC(5,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE engagement_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES engagement_survey(id),
    employee_id     UUID REFERENCES employee(id),
    department_id   UUID REFERENCES department(id),
    overall_score   NUMERIC(3,1),
    enps_score      INTEGER,
    submitted_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resp_survey ON engagement_response(survey_id);

CREATE TABLE absence_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    absence_type    TEXT NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    days            NUMERIC(5,1) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_absence_emp ON absence_record(employee_id);

CREATE TABLE safety_incident (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    employee_id     UUID REFERENCES employee(id),
    incident_date   DATE NOT NULL,
    incident_type   TEXT NOT NULL,
    severity        TEXT,
    lost_days       INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE flight_risk_score (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    model_version   TEXT NOT NULL,
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    risk_score      NUMERIC(5,4) NOT NULL,
    risk_tier       TEXT NOT NULL,
    top_factors     TEXT[],
    human_reviewed  BOOLEAN DEFAULT false,
    reviewed_by     UUID REFERENCES employee(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flight_emp ON flight_risk_score(employee_id);
CREATE INDEX idx_flight_tier ON flight_risk_score(risk_tier);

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
    flagged             BOOLEAN GENERATED ALWAYS AS (adverse_impact_ratio < 0.80) STORED,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE metric_definition (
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

CREATE TABLE metric_value (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    metric_id       UUID NOT NULL REFERENCES metric_definition(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    department_id   UUID REFERENCES department(id),
    value           NUMERIC(14,4) NOT NULL,
    currency_code   CHAR(3),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mv_org ON metric_value(organization_id);
CREATE INDEX idx_mv_period ON metric_value(period_start, period_end);

-- Data integration & audit
CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,
    last_sync_at    TIMESTAMPTZ,
    sync_status     TEXT DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    user_id         UUID,
    action          TEXT NOT NULL,
    resource_type   TEXT NOT NULL,
    resource_id     UUID,
    details         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

## Graph Synchronization

```sql
-- =============================================
-- SYNC LOG — tracks relational-to-graph sync state
-- =============================================

CREATE TABLE graph_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    sync_type       TEXT NOT NULL,                      -- full, incremental
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    nodes_created   INTEGER DEFAULT 0,
    nodes_updated   INTEGER DEFAULT 0,
    edges_created   INTEGER DEFAULT 0,
    edges_updated   INTEGER DEFAULT 0,
    status          TEXT NOT NULL DEFAULT 'running',    -- running, completed, error
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Trigger-based sync: when employee or assignment changes, update graph
-- (In practice, this would be application-level or CDC-based)

-- Example sync logic (pseudocode):
-- ON INSERT employee:
--   INSERT INTO graph_node (node_type='person', entity_id=NEW.id, label=NEW.given_name || ' ' || NEW.family_name,
--     properties=jsonb_build_object('job_level', NEW.job_level, ...))

-- ON INSERT/UPDATE employee_assignment:
--   UPDATE graph_edge SET is_active=false WHERE source_node_id=employee_node AND edge_type='reports_to' AND is_active=true
--   INSERT INTO graph_edge (source_node_id=employee_node, target_node_id=manager_node, edge_type='reports_to', ...)
```

## Example Graph Queries (PostgreSQL recursive CTEs)

```sql
-- =============================================
-- SPAN OF CONTROL: How many people report to each manager?
-- Direct reports + full subtree
-- =============================================

WITH RECURSIVE management_tree AS (
    -- Base: find all managers (people with at least one reports_to edge pointing to them)
    SELECT
        gn.id AS manager_node_id,
        gn.entity_id AS manager_id,
        gn.label AS manager_name,
        gn.properties->>'job_level' AS job_level,
        0 AS depth
    FROM graph_node gn
    WHERE gn.organization_id = :org_id
      AND gn.node_type = 'person'
      AND gn.is_active = true
      AND EXISTS (
          SELECT 1 FROM graph_edge ge
          WHERE ge.target_node_id = gn.id
            AND ge.edge_type = 'reports_to'
            AND ge.is_active = true
      )

    UNION ALL

    -- Recursive: walk down the reporting chain
    SELECT
        mt.manager_node_id,
        mt.manager_id,
        mt.manager_name,
        mt.job_level,
        mt.depth + 1
    FROM management_tree mt
    JOIN graph_edge ge ON ge.target_node_id = mt.manager_node_id
        AND ge.edge_type = 'reports_to'
        AND ge.is_active = true
    JOIN graph_node gn ON gn.id = ge.source_node_id
        AND gn.is_active = true
    WHERE mt.depth < 15  -- safety limit
)
SELECT
    manager_name,
    job_level,
    COUNT(*) FILTER (WHERE depth = 1) AS direct_reports,
    COUNT(*) AS total_subtree,
    MAX(depth) AS max_depth
FROM management_tree
WHERE depth > 0
GROUP BY manager_node_id, manager_id, manager_name, job_level
ORDER BY total_subtree DESC;

-- =============================================
-- LONGEST CHAIN OF COMMAND
-- =============================================

WITH RECURSIVE chain AS (
    -- Start from leaf employees (no one reports to them)
    SELECT
        gn.id AS node_id,
        gn.label AS employee_name,
        ARRAY[gn.label] AS chain_path,
        1 AS chain_length
    FROM graph_node gn
    WHERE gn.organization_id = :org_id
      AND gn.node_type = 'person'
      AND gn.is_active = true
      AND NOT EXISTS (
          SELECT 1 FROM graph_edge ge
          WHERE ge.target_node_id = gn.id
            AND ge.edge_type = 'reports_to'
            AND ge.is_active = true
      )

    UNION ALL

    SELECT
        ge.target_node_id,
        mgr.label,
        c.chain_path || mgr.label,
        c.chain_length + 1
    FROM chain c
    JOIN graph_edge ge ON ge.source_node_id = c.node_id
        AND ge.edge_type = 'reports_to'
        AND ge.is_active = true
    JOIN graph_node mgr ON mgr.id = ge.target_node_id
        AND mgr.is_active = true
    WHERE c.chain_length < 20  -- safety limit
)
SELECT chain_path, chain_length
FROM chain
ORDER BY chain_length DESC
LIMIT 10;

-- =============================================
-- SUCCESSION PLANNING: Find candidates within 2 hops
-- with matching skills for a target position
-- =============================================

WITH target_skills AS (
    -- Skills required by the target position
    SELECT ge.source_node_id AS skill_node_id
    FROM graph_edge ge
    JOIN graph_node gn ON gn.id = ge.source_node_id
    WHERE ge.target_node_id = :target_position_node_id
      AND ge.edge_type = 'requires_skill'
      AND ge.is_active = true
),
candidates AS (
    -- People within 2 hops in the reporting chain from the incumbent
    WITH RECURSIVE nearby AS (
        SELECT gn.id AS node_id, 0 AS distance
        FROM graph_node gn
        WHERE gn.entity_id = :incumbent_employee_id
          AND gn.node_type = 'person'

        UNION ALL

        SELECT
            CASE
                WHEN ge.source_node_id = n.node_id THEN ge.target_node_id
                ELSE ge.source_node_id
            END,
            n.distance + 1
        FROM nearby n
        JOIN graph_edge ge ON (ge.source_node_id = n.node_id OR ge.target_node_id = n.node_id)
            AND ge.edge_type = 'reports_to'
            AND ge.is_active = true
        WHERE n.distance < 2
    )
    SELECT DISTINCT node_id, distance FROM nearby WHERE distance > 0
)
SELECT
    gn.label AS candidate_name,
    gn.properties->>'job_level' AS job_level,
    gn.properties->>'performance_rating' AS performance_rating,
    c.distance AS hops_from_incumbent,
    COUNT(ts.skill_node_id) AS matching_skills,
    (SELECT COUNT(*) FROM target_skills) AS required_skills
FROM candidates c
JOIN graph_node gn ON gn.id = c.node_id
LEFT JOIN graph_edge ge_skill ON ge_skill.source_node_id = c.node_id
    AND ge_skill.edge_type = 'has_skill'
    AND ge_skill.is_active = true
LEFT JOIN target_skills ts ON ts.skill_node_id = ge_skill.target_node_id
WHERE gn.is_active = true
GROUP BY gn.id, gn.label, gn.properties, c.distance
ORDER BY matching_skills DESC, c.distance ASC;

-- =============================================
-- STRUCTURAL BIAS DETECTION
-- Average distance from women vs. men to C-suite in the org graph
-- =============================================

WITH RECURSIVE distance_to_top AS (
    -- Start from C-suite (job_level >= 9)
    SELECT
        gn.id AS node_id,
        0 AS distance
    FROM graph_node gn
    WHERE gn.organization_id = :org_id
      AND gn.node_type = 'person'
      AND (gn.properties->>'job_level')::int >= 9
      AND gn.is_active = true

    UNION ALL

    SELECT
        ge.source_node_id,
        dt.distance + 1
    FROM distance_to_top dt
    JOIN graph_edge ge ON ge.target_node_id = dt.node_id
        AND ge.edge_type = 'reports_to'
        AND ge.is_active = true
    WHERE dt.distance < 15
)
SELECT
    gn.properties->>'gender_code' AS gender,
    AVG(dt.distance) AS avg_distance_to_csuite,
    MIN(dt.distance) AS min_distance,
    MAX(dt.distance) AS max_distance,
    COUNT(*) AS employee_count
FROM distance_to_top dt
JOIN graph_node gn ON gn.id = dt.node_id
WHERE gn.is_active = true
  AND dt.distance > 0
GROUP BY gn.properties->>'gender_code';

-- =============================================
-- ORGANIZATIONAL NETWORK ANALYSIS: Collaboration clusters
-- =============================================

SELECT
    gn1.label AS person_a,
    gn2.label AS person_b,
    ge.weight AS collaboration_strength,
    ge.properties->>'project' AS project,
    d1.name AS dept_a,
    d2.name AS dept_b,
    CASE WHEN d1.id != d2.id THEN true ELSE false END AS cross_functional
FROM graph_edge ge
JOIN graph_node gn1 ON gn1.id = ge.source_node_id
JOIN graph_node gn2 ON gn2.id = ge.target_node_id
JOIN graph_edge ge_dept1 ON ge_dept1.source_node_id = gn1.id AND ge_dept1.edge_type = 'belongs_to' AND ge_dept1.is_active = true
JOIN graph_node dn1 ON dn1.id = ge_dept1.target_node_id
JOIN department d1 ON d1.id = dn1.entity_id
JOIN graph_edge ge_dept2 ON ge_dept2.source_node_id = gn2.id AND ge_dept2.edge_type = 'belongs_to' AND ge_dept2.is_active = true
JOIN graph_node dn2 ON dn2.id = ge_dept2.target_node_id
JOIN department d2 ON d2.id = dn2.entity_id
WHERE ge.edge_type = 'collaborates_with'
  AND ge.is_active = true
  AND ge.organization_id = :org_id
ORDER BY ge.weight DESC
LIMIT 50;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Identity | 2 | organization, employee |
| Org Structure | 2 | department, position |
| Graph Layer | 4 | graph_node, graph_edge, graph_edge_type, graph_sync_log |
| Assignments & Compensation | 2 | employee_assignment, compensation_record |
| Turnover | 1 | turnover_event |
| Performance & Training | 2 | performance_review, training_record |
| Engagement | 2 | engagement_survey, engagement_response |
| Safety & Absence | 2 | safety_incident, absence_record |
| Predictive Analytics | 2 | flight_risk_score, model_bias_audit |
| Metrics & Reporting | 2 | metric_definition, metric_value |
| Integration & Audit | 2 | data_source, audit_log |
| **Total** | **23** | Plus graph node/edge data |

---

## Key Design Decisions

1. **PostgreSQL-native graph rather than separate Neo4j** — the graph_node/graph_edge tables implement a property graph pattern within PostgreSQL. This avoids operating a second database system while still enabling graph traversal via recursive CTEs. For organizations exceeding 50,000 employees where recursive CTE performance degrades, the same schema can be synchronized to Neo4j or Apache AGE (a PostgreSQL extension that adds native Cypher support).

2. **Graph supplements, does not replace, relational tables** — ISO 30414 metrics, GRI disclosures, and standard HR analytics queries use the relational tables directly. The graph layer adds org structure analysis, succession planning, and ONA capabilities that relational SQL handles poorly.

3. **Entity-linked graph nodes** — each graph_node has an entity_id that points back to the relational table. This enables joining graph results with relational data (e.g., "find all employees in my management subtree and join their compensation records").

4. **Typed, directed edges with properties** — edges carry semantic meaning (reports_to, mentors, has_skill) and directional flow. Edge properties store relationship-specific metadata (effective_date, proficiency level, collaboration strength) that enriches graph traversal results.

5. **Active/inactive flags for temporal graph** — rather than deleting edges when relationships change (e.g., manager reassignment), edges are marked inactive with an end_date. This preserves the historical graph for point-in-time analysis ("who reported to whom last quarter?").

6. **Edge type catalog** — the graph_edge_type table documents all valid relationship types, their source/target node constraints, and whether they form hierarchies. This serves as schema documentation and enables validation.

7. **Structural bias detection via graph distance** — the graph layer enables a unique analytics capability: measuring the average distance from underrepresented groups to senior leadership in the org graph. This surfaces structural inequities (e.g., women are on average 1.5 levels further from C-suite than men) that standard headcount diversity metrics miss.

8. **Collaboration edges from external signals** — the `collaborates_with` edge type can be populated from collaboration tool data (Slack channel co-membership, shared document edits, meeting co-attendance) to build an informal influence network alongside the formal org chart. This enables organizational network analysis (ONA) without relying solely on the reporting hierarchy.

9. **Graph sync log for operational visibility** — the graph_sync_log table tracks when the graph was last synchronized from relational data, how many nodes/edges were created or updated, and any errors. This provides confidence that the graph reflects current reality.

10. **Safety limits on recursive queries** — all recursive CTEs include depth limits (WHERE depth < 15) to prevent infinite loops in case of cyclical data errors and to bound query execution time on very deep hierarchies.
