# Insurance RAP Demo

Agent and policyholder data with agent-based access control.

## Data Model

| Table | Description | Segmentation |
|-------|-------------|--------------|
| `agents` | Insurance agents | `agent_id` |
| `policies` | Insurance policies | `agent_id` |
| `claims` | Insurance claims | `agent_id` |
| `customers` | Policyholders | `agent_id` |

## Schema Definition

```sql
-- Agents table
CREATE OR REPLACE TABLE agents (
  agent_id STRING NOT NULL,
  agent_name STRING,
  region STRING,
  office_id STRING,
  license_number STRING,
  specialization STRING,    -- AUTO, HOME, LIFE, COMMERCIAL
  hire_date DATE,
  PRIMARY KEY (agent_id)
);

-- Customers table
CREATE OR REPLACE TABLE customers (
  customer_id STRING NOT NULL,
  agent_id STRING NOT NULL,
  first_name STRING,
  last_name STRING,
  ssn STRING,               -- Sensitive: mask with DDM
  dob DATE,
  email STRING,
  phone STRING,
  address STRING,
  credit_score INT,         -- Sensitive: mask with DDM
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (customer_id)
);

-- Policies table
CREATE OR REPLACE TABLE policies (
  policy_id STRING NOT NULL,
  customer_id STRING NOT NULL,
  agent_id STRING NOT NULL,
  policy_type STRING,       -- AUTO, HOME, LIFE, UMBRELLA, COMMERCIAL
  policy_number STRING,     -- Sensitive: mask with DDM
  premium_amount NUMBER(10,2),
  coverage_amount NUMBER(12,2),
  deductible NUMBER(10,2),
  effective_date DATE,
  expiration_date DATE,
  status STRING,            -- ACTIVE, EXPIRED, CANCELLED
  PRIMARY KEY (policy_id)
);

-- Claims table
CREATE OR REPLACE TABLE claims (
  claim_id STRING NOT NULL,
  policy_id STRING NOT NULL,
  agent_id STRING NOT NULL,
  claim_date DATE,
  incident_date DATE,
  claim_type STRING,
  description STRING,
  claim_amount NUMBER(12,2),
  paid_amount NUMBER(12,2),
  status STRING,            -- SUBMITTED, REVIEWING, APPROVED, DENIED, PAID
  adjuster_id STRING,
  PRIMARY KEY (claim_id)
);
```

## Entitlements Structure

```sql
-- Agent entitlements
CREATE OR REPLACE TABLE agent_entitlements (
  role_name STRING NOT NULL,
  agent_id STRING NOT NULL,
  PRIMARY KEY (role_name, agent_id)
);

-- Sample entitlements
INSERT INTO agent_entitlements VALUES
  ('INSURANCE_ADMIN', 'ALL'),
  -- Regional managers see multiple agents
  ('REGIONAL_MANAGER_EAST', 'AGENT_001'),
  ('REGIONAL_MANAGER_EAST', 'AGENT_002'),
  ('REGIONAL_MANAGER_EAST', 'AGENT_003'),
  ('REGIONAL_MANAGER_WEST', 'AGENT_004'),
  ('REGIONAL_MANAGER_WEST', 'AGENT_005'),
  -- Individual agents see their own data
  ('AGENT_ROLE_001', 'AGENT_001'),
  ('AGENT_ROLE_002', 'AGENT_002'),
  ('AGENT_ROLE_003', 'AGENT_003'),
  ('AGENT_ROLE_004', 'AGENT_004'),
  ('AGENT_ROLE_005', 'AGENT_005');
```

## Test Roles

```sql
-- Create roles
CREATE ROLE IF NOT EXISTS INSURANCE_ADMIN;
CREATE ROLE IF NOT EXISTS CLAIMS_ADJUSTER;
CREATE ROLE IF NOT EXISTS REGIONAL_MANAGER_EAST;
CREATE ROLE IF NOT EXISTS REGIONAL_MANAGER_WEST;
CREATE ROLE IF NOT EXISTS AGENT_ROLE_001;
CREATE ROLE IF NOT EXISTS AGENT_ROLE_002;
CREATE ROLE IF NOT EXISTS AGENT_ROLE_003;
CREATE ROLE IF NOT EXISTS AGENT_ROLE_004;
CREATE ROLE IF NOT EXISTS AGENT_ROLE_005;

-- Grant access
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE INSURANCE_ADMIN;
GRANT USAGE ON SCHEMA RAP_DEMO.INSURANCE TO ROLE INSURANCE_ADMIN;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.INSURANCE TO ROLE INSURANCE_ADMIN;
-- Repeat for other roles...
```

## RAP Definitions

**IMPORTANT - Demo vs Production:**
- For demos (all roles granted to same user): Use `CURRENT_ROLE() = 'ROLE_NAME'`
- `IS_ROLE_IN_SESSION()` returns TRUE for any role the user *has*, not just the active role

### Role-Based RAP

```sql
-- Use distinct argument name (agent_id_arg) to avoid reference confusion
CREATE OR REPLACE ROW ACCESS POLICY insurance_agent_rap
  AS (agent_id_arg STRING) RETURNS BOOLEAN ->
    -- For demos: check entitlements only (works with any role configuration)
    EXISTS (
      SELECT 1 FROM agent_entitlements e
      WHERE e.role_name = CURRENT_ROLE()
        AND (e.agent_id = agent_id_arg 
             OR e.agent_id = 'ALL')
    );
```

### Session Variable RAP

```sql
CREATE OR REPLACE ROW ACCESS POLICY insurance_session_rap
  AS (agent_id STRING) RETURNS BOOLEAN ->
    GETVARIABLE('current_agent') IS NOT NULL
    AND agent_id = GETVARIABLE('current_agent');
```

### Hierarchical RAP

```sql
CREATE OR REPLACE ROW ACCESS POLICY insurance_hierarchical_rap
  AS (agent_id STRING) RETURNS BOOLEAN ->
    -- Admin level
    IS_ROLE_IN_SESSION('INSURANCE_ADMIN')
    OR
    -- Claims adjusters (see all claims)
    IS_ROLE_IN_SESSION('CLAIMS_ADJUSTER')
    OR
    -- Regional manager (multiple agents)
    (CURRENT_ROLE() LIKE 'REGIONAL_MANAGER%' AND EXISTS (
      SELECT 1 FROM agent_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND agent_id = insurance_hierarchical_rap.agent_id
    ))
    OR
    -- Individual agent (own data only)
    (CURRENT_ROLE() LIKE 'AGENT_ROLE%' AND EXISTS (
      SELECT 1 FROM agent_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND agent_id = insurance_hierarchical_rap.agent_id
    ));
```

## DDM Policies

```sql
-- Mask SSN
CREATE OR REPLACE MASKING POLICY insurance_mask_ssn 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('INSURANCE_ADMIN') THEN val
      ELSE 'XXX-XX-' || RIGHT(val, 4)
    END;

-- Mask Policy Number
CREATE OR REPLACE MASKING POLICY insurance_mask_policy_num 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('INSURANCE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('CLAIMS_ADJUSTER') THEN val
      ELSE 'POL-****-' || RIGHT(val, 4)
    END;

-- Mask Credit Score
CREATE OR REPLACE MASKING POLICY insurance_mask_credit 
  AS (val INT) RETURNS INT ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('INSURANCE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('UNDERWRITER') THEN val
      ELSE NULL
    END;

-- Mask Claim Amount (for non-adjusters)
CREATE OR REPLACE MASKING POLICY insurance_mask_claim_amt 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('INSURANCE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('CLAIMS_ADJUSTER') THEN val
      ELSE ROUND(val, -3)  -- Round to nearest thousand
    END;

-- Apply masking
ALTER TABLE customers MODIFY COLUMN ssn SET MASKING POLICY insurance_mask_ssn;
ALTER TABLE customers MODIFY COLUMN credit_score SET MASKING POLICY insurance_mask_credit;
ALTER TABLE policies MODIFY COLUMN policy_number SET MASKING POLICY insurance_mask_policy_num;
ALTER TABLE claims MODIFY COLUMN claim_amount SET MASKING POLICY insurance_mask_claim_amt;
```

## Sample Data Generation

### Small Scale (~1,000 rows)

```sql
-- Generate agents
INSERT INTO agents
SELECT 
  'AGENT_' || LPAD(SEQ4()::STRING, 3, '0') AS agent_id,
  'Agent ' || SEQ4() AS agent_name,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'NORTHEAST'
    WHEN 1 THEN 'SOUTHEAST'
    WHEN 2 THEN 'MIDWEST'
    ELSE 'WEST'
  END AS region,
  'OFFICE_' || LPAD(MOD(SEQ4(), 10)::STRING, 2, '0') AS office_id,
  'LIC-' || LPAD(UNIFORM(100000, 999999, RANDOM())::STRING, 6, '0') AS license_number,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'AUTO'
    WHEN 1 THEN 'HOME'
    WHEN 2 THEN 'LIFE'
    ELSE 'COMMERCIAL'
  END AS specialization,
  DATEADD('DAY', -UNIFORM(365, 3650, RANDOM()), CURRENT_DATE()) AS hire_date
FROM TABLE(GENERATOR(ROWCOUNT => 20));

-- Generate customers
INSERT INTO customers
SELECT 
  'CUST_' || LPAD(SEQ4()::STRING, 6, '0') AS customer_id,
  'AGENT_' || LPAD(MOD(SEQ4(), 20)::STRING, 3, '0') AS agent_id,
  'FirstName_' || SEQ4() AS first_name,
  'LastName_' || SEQ4() AS last_name,
  LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(10, 99, RANDOM())::STRING, 2, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS ssn,
  DATEADD('DAY', -UNIFORM(6570, 29200, RANDOM()), CURRENT_DATE()) AS dob,
  'customer' || SEQ4() || '@email.com' AS email,
  '555-' || LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS phone,
  SEQ4() || ' Insurance Lane, City, ST 12345' AS address,
  UNIFORM(550, 850, RANDOM()) AS credit_score,
  DATEADD('DAY', -UNIFORM(30, 1825, RANDOM()), CURRENT_TIMESTAMP()) AS created_at
FROM TABLE(GENERATOR(ROWCOUNT => 1000));

-- Generate policies
INSERT INTO policies
SELECT 
  'POL_' || LPAD(SEQ4()::STRING, 8, '0') AS policy_id,
  'CUST_' || LPAD(MOD(SEQ4(), 1000)::STRING, 6, '0') AS customer_id,
  'AGENT_' || LPAD(MOD(SEQ4(), 20)::STRING, 3, '0') AS agent_id,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'AUTO'
    WHEN 1 THEN 'HOME'
    WHEN 2 THEN 'LIFE'
    WHEN 3 THEN 'UMBRELLA'
    ELSE 'COMMERCIAL'
  END AS policy_type,
  'POL-' || LPAD(UNIFORM(10000000, 99999999, RANDOM())::STRING, 8, '0') AS policy_number,
  ROUND(UNIFORM(500, 5000, RANDOM()), 2) AS premium_amount,
  ROUND(UNIFORM(50000, 1000000, RANDOM()), 2) AS coverage_amount,
  ROUND(UNIFORM(250, 2500, RANDOM()), 2) AS deductible,
  DATEADD('DAY', -UNIFORM(0, 365, RANDOM()), CURRENT_DATE()) AS effective_date,
  DATEADD('DAY', UNIFORM(30, 365, RANDOM()), CURRENT_DATE()) AS expiration_date,
  CASE MOD(SEQ4(), 10)
    WHEN 0 THEN 'EXPIRED'
    WHEN 1 THEN 'CANCELLED'
    ELSE 'ACTIVE'
  END AS status
FROM TABLE(GENERATOR(ROWCOUNT => 2500));

-- Generate claims
INSERT INTO claims
SELECT 
  'CLM_' || LPAD(SEQ4()::STRING, 8, '0') AS claim_id,
  'POL_' || LPAD(MOD(SEQ4(), 2500)::STRING, 8, '0') AS policy_id,
  'AGENT_' || LPAD(MOD(SEQ4(), 20)::STRING, 3, '0') AS agent_id,
  DATEADD('DAY', -UNIFORM(0, 365, RANDOM()), CURRENT_DATE()) AS claim_date,
  DATEADD('DAY', -UNIFORM(1, 30, RANDOM()), CURRENT_DATE()) AS incident_date,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'COLLISION'
    WHEN 1 THEN 'PROPERTY_DAMAGE'
    WHEN 2 THEN 'LIABILITY'
    WHEN 3 THEN 'THEFT'
    ELSE 'NATURAL_DISASTER'
  END AS claim_type,
  'Claim description for incident ' || SEQ4() AS description,
  ROUND(UNIFORM(1000, 50000, RANDOM()), 2) AS claim_amount,
  ROUND(UNIFORM(500, 40000, RANDOM()), 2) AS paid_amount,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'SUBMITTED'
    WHEN 1 THEN 'REVIEWING'
    WHEN 2 THEN 'APPROVED'
    WHEN 3 THEN 'PAID'
    ELSE 'DENIED'
  END AS status,
  'ADJ_' || LPAD(UNIFORM(1, 10, RANDOM())::STRING, 2, '0') AS adjuster_id
FROM TABLE(GENERATOR(ROWCOUNT => 500));
```

## Sample Questions

### Natural Language (for Semantic View)

1. "What is the total premium by policy type?"
2. "Show me claims by status"
3. "How many policies does each agent have?"
4. "What is the average claim amount?"
5. "Show me policies expiring this month"

### SQL Queries

```sql
-- Total premium by policy type
SELECT policy_type,
       COUNT(*) AS policy_count,
       SUM(premium_amount) AS total_premium,
       AVG(coverage_amount) AS avg_coverage
FROM policies
WHERE status = 'ACTIVE'
GROUP BY policy_type
ORDER BY total_premium DESC;

-- Claims by status
SELECT status,
       COUNT(*) AS claim_count,
       SUM(claim_amount) AS total_claimed,
       SUM(paid_amount) AS total_paid
FROM claims
GROUP BY status;

-- Policies per agent
SELECT agent_id,
       COUNT(*) AS policy_count,
       SUM(premium_amount) AS total_premium
FROM policies
GROUP BY agent_id
ORDER BY total_premium DESC;

-- Average claim by type
SELECT claim_type,
       COUNT(*) AS claim_count,
       AVG(claim_amount) AS avg_claim,
       AVG(paid_amount) AS avg_paid
FROM claims
GROUP BY claim_type;

-- Expiring policies
SELECT policy_id, policy_type, expiration_date, customer_id
FROM policies
WHERE status = 'ACTIVE'
  AND expiration_date BETWEEN CURRENT_DATE() AND DATEADD('DAY', 30, CURRENT_DATE())
ORDER BY expiration_date;
```

## Semantic View SQL

**IMPORTANT:** Semantic views use SQL syntax, NOT YAML. The format is:
- `table_alias.semantic_name AS sql_expression`

```sql
CREATE OR REPLACE SEMANTIC VIEW RAP_DEMO.INSURANCE.INSURANCE_ANALYTICS_VIEW
  TABLES (
    agents AS RAP_DEMO.INSURANCE.AGENTS
      PRIMARY KEY (agent_id)
      COMMENT = 'Insurance agents',
    policies AS RAP_DEMO.INSURANCE.POLICIES
      PRIMARY KEY (policy_id)
      COMMENT = 'Insurance policies',
    claims AS RAP_DEMO.INSURANCE.CLAIMS
      PRIMARY KEY (claim_id)
      COMMENT = 'Insurance claims'
  )
  RELATIONSHIPS (
    policies(agent_id) REFERENCES agents(agent_id),
    claims(agent_id) REFERENCES agents(agent_id)
  )
  DIMENSIONS (
    policies.agent AS policies.agent_id COMMENT = 'Agent (RAP filtered)',
    policies.type AS policies.policy_type COMMENT = 'Policy type',
    policies.status AS policies.status COMMENT = 'Policy status',
    claims.type AS claims.claim_type COMMENT = 'Claim type',
    claims.status AS claims.status COMMENT = 'Claim status',
    agents.region AS agents.region COMMENT = 'Agent region'
  )
  METRICS (
    policies.total_premium AS SUM(policies.premium_amount) COMMENT = 'Total premium',
    policies.policy_count AS COUNT(DISTINCT policies.policy_id) COMMENT = 'Number of policies',
    claims.total_claims AS SUM(claims.claim_amount) COMMENT = 'Total claimed',
    claims.total_paid AS SUM(claims.paid_amount) COMMENT = 'Total paid',
    claims.claim_count AS COUNT(*) COMMENT = 'Number of claims'
  )
  COMMENT = 'Insurance analytics with agent-based RAP filtering';
```

## Cortex Agent SQL

```sql
CREATE OR REPLACE AGENT RAP_DEMO.INSURANCE.INSURANCE_AGENT
  COMMENT = 'Insurance analytics agent'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: InsuranceAnalyst
      description: "Analyzes policies, claims, and agent data"
tool_resources:
  InsuranceAnalyst:
    semantic_view: "RAP_DEMO.INSURANCE.INSURANCE_ANALYTICS_VIEW"
$$;

-- Invoke via Snowsight UI (AI & ML → Agents) or REST API
```
