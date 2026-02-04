# Semantic View Integration with RAP

Guide for integrating Row Access Policies with Snowflake Semantic Views and Cortex Analyst.

## Overview

Semantic views provide a natural language interface to data via Cortex Analyst. RAPs can work with semantic views, but the integration approach differs based on the RAP pattern used.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RAP + SEMANTIC VIEW INTEGRATION                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Session Variable RAP ──────→ Native support (session context preserved)    │
│                                                                             │
│  Role/User-based RAP ───────→ Requires Cortex Agent (role impersonation)    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Session Variable RAPs with Semantic Views

Session variable RAPs work natively with semantic views because the session context is preserved when Cortex Analyst executes queries.

### Architecture

```
┌─────────────────────────────────────────┐
│           User Application              │
│   (Sets session variable before query)  │
└─────────────────┬───────────────────────┘
                  │ ALTER SESSION SET current_tenant = 'X'
                  ▼
┌─────────────────────────────────────────┐
│           Cortex Analyst                │
│    (Natural Language Interface)         │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│           SEMANTIC VIEW                 │
│     (Owner's Rights for Access)         │
└─────────────────┬───────────────────────┘
                  │ Owner's Rights
                  ▼
┌─────────────────────────────────────────┐
│           BASE TABLE                    │
│  ┌─────────────────────────────────────┐│
│  │    ROW ACCESS POLICY (Session Var)  ││
│  │  GETVARIABLE('current_tenant')      ││
│  │  (Evaluates in CALLER's context)    ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

### Setup Steps

**Step 1: Create Base Table with RAP**

```sql
-- Create table
CREATE TABLE multi_tenant_data (
  id INT,
  tenant_id STRING,
  metric_name STRING,
  metric_value NUMBER,
  created_at TIMESTAMP
);

-- Create session variable RAP
CREATE OR REPLACE ROW ACCESS POLICY tenant_session_rap
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    GETVARIABLE('current_tenant') IS NOT NULL
    AND tenant_id = GETVARIABLE('current_tenant');

-- Apply RAP
ALTER TABLE multi_tenant_data ADD ROW ACCESS POLICY tenant_session_rap ON (tenant_id);
```

**Step 2: Create Semantic View**

```sql
CREATE OR REPLACE SEMANTIC VIEW tenant_metrics_view
  TABLES (
    multi_tenant_data
  )
  COMMENT = 'Multi-tenant metrics with session-based filtering'
AS $$
name: tenant_metrics
tables:
  - name: multi_tenant_data
    description: Tenant-specific metrics data
    columns:
      - name: id
        description: Unique identifier
      - name: tenant_id
        description: Tenant identifier (filtered by session variable)
      - name: metric_name
        description: Name of the metric
      - name: metric_value
        description: Numeric value of the metric
      - name: created_at
        description: When the metric was recorded
    
dimensions:
  - name: metric_name
    description: The metric being measured
    expr: metric_name
  - name: record_date
    description: Date of the record
    expr: DATE(created_at)

measures:
  - name: total_value
    description: Sum of metric values
    expr: SUM(metric_value)
  - name: avg_value
    description: Average metric value
    expr: AVG(metric_value)
  - name: record_count
    description: Number of records
    expr: COUNT(*)
$$;
```

**Step 3: Query via Cortex Analyst**

```sql
-- Set tenant context
ALTER SESSION SET current_tenant = 'TENANT_001';

-- Query using natural language
SELECT SNOWFLAKE.CORTEX.ANALYST(
  'tenant_metrics_view',
  'What is the total value by metric name?'
);

-- Results will only include TENANT_001 data
```

---

## Role/User-Based RAPs with Cortex Agent

For role-based and user-based RAPs, you need Cortex Agent to handle role impersonation.

**IMPORTANT - Agent Creation Syntax:**
```sql
-- Correct syntax (NOT "CREATE CORTEX AGENT")
CREATE OR REPLACE AGENT my_agent
  COMMENT = 'Agent description'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: MyAnalyst
      description: "Analyzes data"
tool_resources:
  MyAnalyst:
    semantic_view: "DB.SCHEMA.SEMANTIC_VIEW"
$$;
```

**IMPORTANT - Invoking Agents:**
- Agents are invoked via **Snowsight UI** or **REST API**
- There is NO SQL function like `SNOWFLAKE.CORTEX.INVOKE_AGENT()`
- In Snowsight: AI & ML → Agents → Select agent → Chat

### Architecture

```
┌─────────────────────────────────────────┐
│           User Application              │
│   (Specifies user/role context)         │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│           CORTEX AGENT                  │
│   (Handles role impersonation)          │
│   (Sets execution context)              │
└─────────────────┬───────────────────────┘
                  │ USE ROLE <target_role>
                  ▼
┌─────────────────────────────────────────┐
│           Cortex Analyst Tool           │
│    (Natural Language Interface)         │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│           SEMANTIC VIEW                 │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│           BASE TABLE                    │
│  ┌─────────────────────────────────────┐│
│  │    ROW ACCESS POLICY (Role-based)   ││
│  │  CURRENT_ROLE() evaluated           ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

### Setup Steps

**Step 1: Create Base Table with Role-Based RAP**

```sql
-- Create entitlements table
CREATE TABLE region_entitlements (
  role_name STRING,
  region_id STRING
);

INSERT INTO region_entitlements VALUES
  ('SALES_EAST', 'EAST'),
  ('SALES_WEST', 'WEST'),
  ('SALES_ADMIN', 'EAST'),
  ('SALES_ADMIN', 'WEST');

-- Create RAP
CREATE OR REPLACE ROW ACCESS POLICY region_role_rap
  AS (region_id STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM region_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND region_id = region_role_rap.region_id
    );

-- Apply RAP
ALTER TABLE sales_data ADD ROW ACCESS POLICY region_role_rap ON (region_id);
```

**Step 2: Create Semantic View**

**IMPORTANT - Correct SQL Syntax (NOT YAML):**
```sql
-- Semantic views use SQL clauses, not YAML
-- The format is: table_alias.semantic_name AS sql_expression
CREATE OR REPLACE SEMANTIC VIEW sales_metrics_view
  TABLES (
    sales AS db.schema.sales_table
      PRIMARY KEY (sale_id)
      COMMENT = 'Sales data'
  )
  DIMENSIONS (
    sales.region AS sales.region_id COMMENT = 'Region',
    sales.product AS sales.product_name COMMENT = 'Product name'
  )
  METRICS (
    sales.total_sales AS SUM(sales.amount) COMMENT = 'Total sales',
    sales.transaction_count AS COUNT(*) COMMENT = 'Number of transactions'
  )
  COMMENT = 'Sales analytics semantic view';
```

**Common Syntax Mistakes:**
- WRONG: `sales.region_id AS region` (expression comes AFTER AS)
- RIGHT: `sales.region AS sales.region_id` (name comes BEFORE AS)
- WRONG: Using YAML `AS $$ yaml $$` format
- RIGHT: Using SQL clauses `TABLES()`, `DIMENSIONS()`, `METRICS()`

**Step 3: Create Cortex Agent**

```sql
-- Correct syntax (NOT "CREATE CORTEX AGENT")
CREATE OR REPLACE AGENT sales_agent
  COMMENT = 'Sales agent with role-based data access'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: SalesAnalyst
      description: "Analyzes sales data by region"
tool_resources:
  SalesAnalyst:
    semantic_view: "db.schema.sales_metrics_view"
$$;
```

**Step 4: Invoke Agent (Snowsight UI or REST API)**

**Note:** There is NO SQL function to invoke agents. Use one of these methods:

**Method 1: Snowsight UI**
1. Navigate to AI & ML → Agents
2. Select the agent
3. Use the chat interface
4. Switch roles in Snowsight to demonstrate RAP filtering

**Method 2: REST API**
```bash
curl -X POST "$SNOWFLAKE_ACCOUNT_BASE_URL/api/v2/agents/sales_agent/conversations" \
  --header "Authorization: Bearer $PAT" \
  --header "Content-Type: application/json" \
  --data '{"message": "What are total sales by month?"}'
```

---

## Semantic Model YAML Templates

### Template for Session Variable RAP

```yaml
name: {industry}_metrics
description: |
  {Industry} analytics with tenant-based filtering.
  Requires session variable 'current_tenant' to be set.

tables:
  - name: {base_table}
    description: {Description of the table}
    base_table:
      database: RAP_DEMO
      schema: {INDUSTRY}
      table: {BASE_TABLE}
    
    columns:
      - name: tenant_id
        description: Tenant identifier (filtered by session variable)
        data_type: STRING
      # ... other columns

dimensions:
  - name: {dimension_name}
    description: {Description}
    expr: {column_name}

measures:
  - name: total_{metric}
    description: Total {metric}
    expr: SUM({column})
  - name: avg_{metric}
    description: Average {metric}
    expr: AVG({column})
  - name: record_count
    description: Number of records
    expr: COUNT(*)

filters:
  - name: date_range
    description: Filter by date range
    expr: "{date_column} BETWEEN ? AND ?"
```

### Template for Role-Based RAP with Agent

```yaml
name: {industry}_analytics
description: |
  {Industry} analytics with role-based access control.
  Data visibility depends on user's Snowflake role.

tables:
  - name: {base_table}
    description: {Description}
    base_table:
      database: RAP_DEMO
      schema: {INDUSTRY}
      table: {BASE_TABLE}
    
    columns:
      - name: {segment_column}
        description: Segmentation column (role-based filtering)
        data_type: STRING
      # ... other columns

# Agent configuration
agent:
  name: {industry}_agent
  description: Analytics agent with role-based data access
  system_prompt: |
    You are a {industry} analytics assistant.
    Your data access is determined by the user's role.
    Only answer questions about data the user can see.
```

---

## Streamlit Integration Examples

### With Session Variable (Direct Analyst)

```python
import streamlit as st
from snowflake.snowpark import Session

# Set session variable based on user context
session.sql(f"ALTER SESSION SET current_tenant = '{user_tenant}'").collect()

# Query using Cortex Analyst
response = session.sql(f"""
    SELECT SNOWFLAKE.CORTEX.ANALYST(
        'tenant_metrics_view',
        '{user_question}'
    )
""").collect()
```

### With Role-Based (Via Agent)

```python
import streamlit as st
from snowflake.snowpark import Session

# Switch to appropriate role
session.sql(f"USE ROLE {user_role}").collect()

# Query using Cortex Agent
response = session.sql(f"""
    SELECT SNOWFLAKE.CORTEX.AGENT(
        'sales_agent',
        '{user_question}'
    )
""").collect()
```

---

## Best Practices

1. **Session Variables**: Prefer session variable RAPs for multi-tenant SaaS where tenant context is set at application level.

2. **Role-Based with Agent**: Use for enterprise scenarios where users have Snowflake roles already defined.

3. **Fail-Safe Defaults**: Always include null checks in session variable RAPs to prevent accidental data exposure.

4. **Testing**: Test semantic views with different contexts to verify RAP filtering works correctly.

5. **Documentation**: Document which session variables or roles are required for the semantic view.

---

## Limitations

| Limitation | Workaround |
|------------|------------|
| Session clears between Agent tool calls (current) | Use session variable pattern, wait for Feb 2026 fix |
| Cortex Search doesn't respect RAPs | Use Cortex Analyst only for RAP-protected data |
| Complex hierarchical RAPs with Agent | Simplify to role-based or use session variables |
