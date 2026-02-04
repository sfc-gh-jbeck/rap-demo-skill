# SaaS Multi-Tenant RAP Demo

Multi-tenant application data with tenant-based isolation.

## Data Model

| Table | Description | Segmentation |
|-------|-------------|--------------|
| `tenants` | Tenant information | `tenant_id` |
| `users` | Tenant users | `tenant_id` |
| `subscriptions` | Subscription data | `tenant_id` |
| `usage_metrics` | Feature usage | `tenant_id` |

## Schema Definition

```sql
-- Tenants table
CREATE OR REPLACE TABLE tenants (
  tenant_id STRING NOT NULL,
  tenant_name STRING,
  plan_type STRING,         -- FREE, STARTER, PROFESSIONAL, ENTERPRISE
  industry STRING,
  employee_count INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (tenant_id)
);

-- Users table
CREATE OR REPLACE TABLE users (
  user_id STRING NOT NULL,
  tenant_id STRING NOT NULL,
  email STRING,             -- Sensitive: mask with DDM
  first_name STRING,
  last_name STRING,
  role STRING,              -- ADMIN, MEMBER, VIEWER
  last_login TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (user_id)
);

-- Subscriptions table
CREATE OR REPLACE TABLE subscriptions (
  subscription_id STRING NOT NULL,
  tenant_id STRING NOT NULL,
  plan_type STRING,
  billing_cycle STRING,     -- MONTHLY, ANNUAL
  mrr NUMBER(10,2),         -- Monthly Recurring Revenue
  start_date DATE,
  end_date DATE,
  status STRING,            -- ACTIVE, CANCELLED, EXPIRED
  PRIMARY KEY (subscription_id)
);

-- Usage metrics table
CREATE OR REPLACE TABLE usage_metrics (
  metric_id STRING NOT NULL,
  tenant_id STRING NOT NULL,
  metric_date DATE,
  feature_name STRING,
  usage_count INT,
  api_calls INT,
  storage_gb NUMBER(10,2),
  PRIMARY KEY (metric_id)
);
```

## Entitlements Structure

For SaaS, session variables are typically preferred because tenant context is set at the application layer.

```sql
-- For role-based demos, create tenant entitlements
CREATE OR REPLACE TABLE tenant_entitlements (
  role_name STRING NOT NULL,
  tenant_id STRING NOT NULL,
  PRIMARY KEY (role_name, tenant_id)
);

-- Sample entitlements (for role-based demo)
INSERT INTO tenant_entitlements VALUES
  ('SAAS_ADMIN', 'ALL'),           -- Provider admin sees all
  ('TENANT_ACME', 'tenant_001'),
  ('TENANT_GLOBEX', 'tenant_002'),
  ('TENANT_INITECH', 'tenant_003'),
  ('TENANT_UMBRELLA', 'tenant_004'),
  ('TENANT_STARK', 'tenant_005');
```

## Test Roles

```sql
-- Create roles
CREATE ROLE IF NOT EXISTS SAAS_ADMIN;       -- Provider admin (sees all)
CREATE ROLE IF NOT EXISTS TENANT_ACME;
CREATE ROLE IF NOT EXISTS TENANT_GLOBEX;
CREATE ROLE IF NOT EXISTS TENANT_INITECH;
CREATE ROLE IF NOT EXISTS TENANT_UMBRELLA;
CREATE ROLE IF NOT EXISTS TENANT_STARK;

-- Grant access
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE SAAS_ADMIN;
GRANT USAGE ON SCHEMA RAP_DEMO.SAAS TO ROLE SAAS_ADMIN;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.SAAS TO ROLE SAAS_ADMIN;
-- Repeat for tenant roles...
```

## RAP Definitions

### Session Variable RAP (Recommended for SaaS)

```sql
CREATE OR REPLACE ROW ACCESS POLICY saas_tenant_session_rap
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    -- Fail-safe: deny if no tenant context set
    GETVARIABLE('current_tenant') IS NOT NULL
    AND tenant_id = GETVARIABLE('current_tenant');
```

### Role-Based RAP (Alternative)

**IMPORTANT - Demo vs Production:**
- For demos (all roles granted to same user): Use `CURRENT_ROLE() = 'ROLE_NAME'`
- `IS_ROLE_IN_SESSION()` returns TRUE for any role the user *has*, not just the active role

```sql
-- Use distinct argument name (tenant_id_arg) to avoid reference confusion
CREATE OR REPLACE ROW ACCESS POLICY saas_tenant_role_rap
  AS (tenant_id_arg STRING) RETURNS BOOLEAN ->
    -- For demos: check entitlements only (works with any role configuration)
    EXISTS (
      SELECT 1 FROM tenant_entitlements e
      WHERE e.role_name = CURRENT_ROLE()
        AND (e.tenant_id = tenant_id_arg 
             OR e.tenant_id = 'ALL')
    );
```

### Provider Override RAP (Cross-Account)

```sql
CREATE OR REPLACE ROW ACCESS POLICY saas_provider_rap
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    -- Provider account sees all (for support)
    CURRENT_ACCOUNT() = 'PROVIDER_ACCOUNT_LOCATOR'
    OR
    -- Tenant accounts see only their data
    EXISTS (
      SELECT 1 FROM tenant_account_mapping
      WHERE account_locator = CURRENT_ACCOUNT()
        AND tenant_id = saas_provider_rap.tenant_id
    );
```

## DDM Policies

```sql
-- Mask Email
CREATE OR REPLACE MASKING POLICY saas_mask_email 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('SAAS_ADMIN') THEN val
      ELSE LEFT(val, 1) || '***@' || SPLIT_PART(val, '@', 2)
    END;

-- Mask MRR (revenue) for non-admins
CREATE OR REPLACE MASKING POLICY saas_mask_mrr 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('SAAS_ADMIN') THEN val
      ELSE NULL  -- Tenants shouldn't see their MRR in this context
    END;

-- Apply masking
ALTER TABLE users MODIFY COLUMN email SET MASKING POLICY saas_mask_email;
ALTER TABLE subscriptions MODIFY COLUMN mrr SET MASKING POLICY saas_mask_mrr;
```

## Sample Data Generation

### Small Scale (~1,000 rows)

```sql
-- Generate tenants
INSERT INTO tenants
SELECT 
  'tenant_' || LPAD(SEQ4()::STRING, 3, '0') AS tenant_id,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'Acme Corp'
    WHEN 1 THEN 'Globex Industries'
    WHEN 2 THEN 'Initech'
    WHEN 3 THEN 'Umbrella Corp'
    ELSE 'Stark Industries'
  END || ' ' || SEQ4() AS tenant_name,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'FREE'
    WHEN 1 THEN 'STARTER'
    WHEN 2 THEN 'PROFESSIONAL'
    ELSE 'ENTERPRISE'
  END AS plan_type,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'Technology'
    WHEN 1 THEN 'Healthcare'
    WHEN 2 THEN 'Finance'
    WHEN 3 THEN 'Retail'
    ELSE 'Manufacturing'
  END AS industry,
  UNIFORM(10, 10000, RANDOM()) AS employee_count,
  DATEADD('DAY', -UNIFORM(30, 730, RANDOM()), CURRENT_TIMESTAMP()) AS created_at
FROM TABLE(GENERATOR(ROWCOUNT => 100));

-- Generate users (10 per tenant)
INSERT INTO users
SELECT 
  'user_' || LPAD(SEQ4()::STRING, 6, '0') AS user_id,
  'tenant_' || LPAD(MOD(SEQ4(), 100)::STRING, 3, '0') AS tenant_id,
  'user' || SEQ4() || '@company' || MOD(SEQ4(), 100) || '.com' AS email,
  'FirstName_' || SEQ4() AS first_name,
  'LastName_' || SEQ4() AS last_name,
  CASE MOD(SEQ4(), 10)
    WHEN 0 THEN 'ADMIN'
    WHEN 1 THEN 'ADMIN'
    ELSE 'MEMBER'
  END AS role,
  DATEADD('HOUR', -UNIFORM(0, 720, RANDOM()), CURRENT_TIMESTAMP()) AS last_login,
  DATEADD('DAY', -UNIFORM(30, 365, RANDOM()), CURRENT_TIMESTAMP()) AS created_at
FROM TABLE(GENERATOR(ROWCOUNT => 1000));

-- Generate subscriptions
INSERT INTO subscriptions
SELECT 
  'sub_' || LPAD(SEQ4()::STRING, 6, '0') AS subscription_id,
  'tenant_' || LPAD(SEQ4()::STRING, 3, '0') AS tenant_id,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'FREE'
    WHEN 1 THEN 'STARTER'
    WHEN 2 THEN 'PROFESSIONAL'
    ELSE 'ENTERPRISE'
  END AS plan_type,
  CASE MOD(SEQ4(), 2) WHEN 0 THEN 'MONTHLY' ELSE 'ANNUAL' END AS billing_cycle,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 0
    WHEN 1 THEN 49
    WHEN 2 THEN 199
    ELSE 999
  END AS mrr,
  DATEADD('DAY', -UNIFORM(30, 365, RANDOM()), CURRENT_DATE()) AS start_date,
  DATEADD('DAY', UNIFORM(30, 365, RANDOM()), CURRENT_DATE()) AS end_date,
  CASE MOD(SEQ4(), 10) WHEN 0 THEN 'CANCELLED' ELSE 'ACTIVE' END AS status
FROM TABLE(GENERATOR(ROWCOUNT => 100));

-- Generate usage metrics (30 days per tenant)
INSERT INTO usage_metrics
SELECT 
  'metric_' || LPAD(SEQ4()::STRING, 8, '0') AS metric_id,
  'tenant_' || LPAD(MOD(SEQ4(), 100)::STRING, 3, '0') AS tenant_id,
  DATEADD('DAY', -MOD(SEQ4(), 30), CURRENT_DATE()) AS metric_date,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'Dashboard'
    WHEN 1 THEN 'Reports'
    WHEN 2 THEN 'API'
    WHEN 3 THEN 'Integrations'
    ELSE 'Analytics'
  END AS feature_name,
  UNIFORM(0, 1000, RANDOM()) AS usage_count,
  UNIFORM(0, 50000, RANDOM()) AS api_calls,
  ROUND(UNIFORM(0, 100, RANDOM()), 2) AS storage_gb
FROM TABLE(GENERATOR(ROWCOUNT => 3000));
```

## Sample Questions

### Natural Language (for Semantic View)

1. "How many active users do we have?"
2. "What is the total MRR by plan type?"
3. "Which features are used the most?"
4. "Show me user growth over time"
5. "What is the average API usage by tenant?"

### SQL Queries

```sql
-- Active users by tenant
SELECT tenant_id, COUNT(*) AS user_count
FROM users
GROUP BY tenant_id
ORDER BY user_count DESC;

-- MRR by plan type
SELECT plan_type, 
       COUNT(*) AS subscription_count,
       SUM(mrr) AS total_mrr
FROM subscriptions
WHERE status = 'ACTIVE'
GROUP BY plan_type;

-- Feature usage
SELECT feature_name,
       SUM(usage_count) AS total_usage,
       AVG(usage_count) AS avg_usage
FROM usage_metrics
GROUP BY feature_name
ORDER BY total_usage DESC;

-- Recent signups
SELECT tenant_id, tenant_name, plan_type, created_at
FROM tenants
ORDER BY created_at DESC
LIMIT 10;

-- API usage by tenant
SELECT tenant_id,
       SUM(api_calls) AS total_api_calls,
       AVG(api_calls) AS avg_daily_calls
FROM usage_metrics
WHERE metric_date > DATEADD('DAY', -7, CURRENT_DATE())
GROUP BY tenant_id
ORDER BY total_api_calls DESC;
```

## Semantic View SQL

**IMPORTANT:** Semantic views use SQL syntax, NOT YAML. The format is:
- `table_alias.semantic_name AS sql_expression`

```sql
CREATE OR REPLACE SEMANTIC VIEW RAP_DEMO.SAAS.SAAS_ANALYTICS_VIEW
  TABLES (
    tenants AS RAP_DEMO.SAAS.TENANTS
      PRIMARY KEY (tenant_id)
      COMMENT = 'Tenant organizations',
    users AS RAP_DEMO.SAAS.USERS
      PRIMARY KEY (user_id)
      COMMENT = 'Tenant users',
    subscriptions AS RAP_DEMO.SAAS.SUBSCRIPTIONS
      PRIMARY KEY (subscription_id)
      COMMENT = 'Subscriptions',
    usage AS RAP_DEMO.SAAS.USAGE_METRICS
      PRIMARY KEY (metric_id)
      COMMENT = 'Usage metrics'
  )
  RELATIONSHIPS (
    users(tenant_id) REFERENCES tenants(tenant_id),
    subscriptions(tenant_id) REFERENCES tenants(tenant_id),
    usage(tenant_id) REFERENCES tenants(tenant_id)
  )
  DIMENSIONS (
    tenants.tenant AS tenants.tenant_id COMMENT = 'Tenant (RAP filtered)',
    tenants.plan AS tenants.plan_type COMMENT = 'Plan type',
    tenants.industry AS tenants.industry COMMENT = 'Industry vertical',
    users.role AS users.role COMMENT = 'User role',
    usage.feature AS usage.feature_name COMMENT = 'Feature name'
  )
  METRICS (
    users.user_count AS COUNT(DISTINCT users.user_id) COMMENT = 'Number of users',
    tenants.tenant_count AS COUNT(DISTINCT tenants.tenant_id) COMMENT = 'Number of tenants',
    subscriptions.total_mrr AS SUM(subscriptions.mrr) COMMENT = 'Total MRR',
    usage.total_usage AS SUM(usage.usage_count) COMMENT = 'Total feature usage',
    usage.total_api_calls AS SUM(usage.api_calls) COMMENT = 'Total API calls'
  )
  COMMENT = 'SaaS analytics with tenant-based RAP filtering';
```

## Cortex Agent SQL

```sql
CREATE OR REPLACE AGENT RAP_DEMO.SAAS.SAAS_AGENT
  COMMENT = 'SaaS analytics agent'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: SaaSAnalyst
      description: "Analyzes tenants, users, subscriptions, and usage data"
tool_resources:
  SaaSAnalyst:
    semantic_view: "RAP_DEMO.SAAS.SAAS_ANALYTICS_VIEW"
$$;

-- Invoke via Snowsight UI (AI & ML → Agents) or REST API
```

## Session Variable Usage Example

```sql
-- Application sets tenant context before queries
ALTER SESSION SET current_tenant = 'tenant_001';

-- All subsequent queries automatically filtered to tenant_001
SELECT * FROM users;           -- Only tenant_001 users
SELECT * FROM subscriptions;   -- Only tenant_001 subscriptions
SELECT * FROM usage_metrics;   -- Only tenant_001 metrics

-- Switch tenant context
ALTER SESSION SET current_tenant = 'tenant_002';

-- Now queries return tenant_002 data
SELECT * FROM users;
```
