# RAP Pattern Reference

Comprehensive SQL patterns for Row Access Policies in Snowflake.

## IMPORTANT: Demo vs Production Patterns

**For demos where all roles are granted to the same user:**
- Use `CURRENT_ROLE() = 'ROLE_NAME'` to check the **active** role
- Do NOT use `IS_ROLE_IN_SESSION('ROLE_NAME')` - this returns TRUE for any role the user *has access to*, even if not active

**For production with dedicated users per role:**
- `IS_ROLE_IN_SESSION()` works correctly since users only have their assigned roles

## Pattern 1: Simple Role-Based

The most common pattern - maps Snowflake roles to data segments.

```sql
-- IMPORTANT: Use a distinct argument name (e.g., segment_id_arg) 
-- to avoid confusion when referencing in the policy body
CREATE OR REPLACE ROW ACCESS POLICY role_based_rap
  AS (segment_id_arg STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM entitlements e
      WHERE e.role_name = CURRENT_ROLE()
        AND e.segment_id = segment_id_arg
    );
```

**Best for:** Static role assignments, simple demos, small number of segments

**Entitlements table:**
```sql
CREATE TABLE entitlements (
  role_name STRING NOT NULL,
  segment_id STRING NOT NULL,
  PRIMARY KEY (role_name, segment_id)
);

-- Sample data
INSERT INTO entitlements VALUES
  ('SALES_EAST', 'REGION_EAST'),
  ('SALES_WEST', 'REGION_WEST'),
  ('SALES_CENTRAL', 'REGION_CENTRAL');
```

---

## Pattern 2: User-Based

Maps individual users directly to segments, without role intermediary.

```sql
CREATE OR REPLACE ROW ACCESS POLICY user_based_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM user_entitlements
      WHERE user_name = CURRENT_USER()
        AND segment_id = user_based_rap.segment_id
    );
```

**Best for:** Per-user entitlements, fine-grained access, user-specific assignments

**Entitlements table:**
```sql
CREATE TABLE user_entitlements (
  user_name STRING NOT NULL,
  segment_id STRING NOT NULL,
  PRIMARY KEY (user_name, segment_id)
);

-- Sample data
INSERT INTO user_entitlements VALUES
  ('JOHN_SMITH', 'TENANT_001'),
  ('JOHN_SMITH', 'TENANT_002'),  -- User can have multiple segments
  ('JANE_DOE', 'TENANT_003');
```

---

## Pattern 3: Memoizable Function (Performance Optimized)

Uses a memoizable function to cache allowed segments, improving query performance.

```sql
-- Create memoizable function
CREATE OR REPLACE FUNCTION allowed_segments()
  RETURNS ARRAY
  MEMOIZABLE
AS $$
  SELECT ARRAY_AGG(segment_id) 
  FROM entitlements 
  WHERE role_name = CURRENT_ROLE()
$$;

-- Create RAP using the function
CREATE OR REPLACE ROW ACCESS POLICY memoized_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    ARRAY_CONTAINS(segment_id::VARIANT, allowed_segments());
```

**Best for:** High cardinality (many segments), frequently queried tables, performance-critical workloads

**Performance benefit:** The function result is cached for the session, avoiding repeated subqueries.

---

## Pattern 4: Session Variable

Uses session variables for dynamic tenant context. Works natively with semantic views.

```sql
CREATE OR REPLACE ROW ACCESS POLICY session_var_rap
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    tenant_id = GETVARIABLE('current_tenant');
```

**Setting the session variable:**
```sql
-- Before querying, set the tenant context
ALTER SESSION SET current_tenant = 'TENANT_001';

-- Now queries will only return TENANT_001 data
SELECT * FROM multi_tenant_table;

-- Change context
ALTER SESSION SET current_tenant = 'TENANT_002';
```

**Best for:** Multi-tenant SaaS, dynamic context switching, semantic view integration

**Fail-safe version (deny if variable not set):**
```sql
CREATE OR REPLACE ROW ACCESS POLICY session_var_rap_safe
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    GETVARIABLE('current_tenant') IS NOT NULL
    AND tenant_id = GETVARIABLE('current_tenant');
```

---

## Pattern 5: Hierarchical Override

Multi-level access where higher roles see more data.

```sql
CREATE OR REPLACE ROW ACCESS POLICY hierarchical_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    -- Level 1: Executive sees all
    IS_ROLE_IN_SESSION('EXECUTIVE')
    OR
    -- Level 2: Regional manager sees multiple regions
    (IS_ROLE_IN_SESSION('REGIONAL_MANAGER') AND EXISTS (
      SELECT 1 FROM manager_regions
      WHERE manager_role = CURRENT_ROLE()
        AND region_id = hierarchical_rap.segment_id
    ))
    OR
    -- Level 3: Rep sees single region
    EXISTS (
      SELECT 1 FROM entitlements
      WHERE role_name = CURRENT_ROLE()
        AND segment_id = hierarchical_rap.segment_id
    );
```

**Supporting tables:**
```sql
-- Manager-to-region mapping
CREATE TABLE manager_regions (
  manager_role STRING NOT NULL,
  region_id STRING NOT NULL,
  PRIMARY KEY (manager_role, region_id)
);

INSERT INTO manager_regions VALUES
  ('MANAGER_NORTHEAST', 'REGION_NY'),
  ('MANAGER_NORTHEAST', 'REGION_NJ'),
  ('MANAGER_NORTHEAST', 'REGION_CT'),
  ('MANAGER_WEST', 'REGION_CA'),
  ('MANAGER_WEST', 'REGION_WA');
```

---

## Pattern 6: Multi-Tenant Provider Override

For data sharing scenarios where provider account needs full access.

```sql
CREATE OR REPLACE ROW ACCESS POLICY provider_rap
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    -- Provider account sees all (for support/admin)
    CURRENT_ACCOUNT() = 'PROVIDER_ACCOUNT_LOCATOR'
    OR
    -- Consumer accounts see their tenant data only
    EXISTS (
      SELECT 1 FROM tenant_account_mapping
      WHERE account_locator = CURRENT_ACCOUNT()
        AND tenant_id = provider_rap.tenant_id
    );
```

**Best for:** Snowflake Data Sharing, marketplace apps, cross-account scenarios

---

## Pattern 7: Combined Role + User

Allows both role-based and user-based access in the same policy.

```sql
CREATE OR REPLACE ROW ACCESS POLICY combined_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    -- Check role entitlements
    EXISTS (
      SELECT 1 FROM role_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND segment_id = combined_rap.segment_id
    )
    OR
    -- Check user entitlements (override)
    EXISTS (
      SELECT 1 FROM user_entitlements
      WHERE user_name = CURRENT_USER()
        AND segment_id = combined_rap.segment_id
    );
```

---

## Pattern 8: Time-Based Access

Access based on time windows (e.g., contractors with limited access periods).

```sql
CREATE OR REPLACE ROW ACCESS POLICY time_based_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM entitlements
      WHERE role_name = CURRENT_ROLE()
        AND segment_id = time_based_rap.segment_id
        AND CURRENT_TIMESTAMP() BETWEEN valid_from AND valid_to
    );
```

**Entitlements table with time bounds:**
```sql
CREATE TABLE entitlements (
  role_name STRING NOT NULL,
  segment_id STRING NOT NULL,
  valid_from TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  valid_to TIMESTAMP NOT NULL DEFAULT '9999-12-31',
  PRIMARY KEY (role_name, segment_id, valid_from)
);
```

---

## Attaching RAP to Tables

```sql
-- Add RAP to a table
ALTER TABLE my_table ADD ROW ACCESS POLICY my_rap ON (segment_column);

-- Remove RAP from a table
ALTER TABLE my_table DROP ROW ACCESS POLICY my_rap;

-- Replace RAP on a table
ALTER TABLE my_table DROP ALL ROW ACCESS POLICIES;
ALTER TABLE my_table ADD ROW ACCESS POLICY new_rap ON (segment_column);
```

---

## Viewing RAP Configuration

```sql
-- List all RAPs in schema
SHOW ROW ACCESS POLICIES IN SCHEMA my_schema;

-- Describe a specific RAP
DESCRIBE ROW ACCESS POLICY my_rap;

-- Find tables with RAPs attached
SELECT * FROM TABLE(INFORMATION_SCHEMA.POLICY_REFERENCES(
  POLICY_NAME => 'my_rap'
));

-- Check current user/role context
SELECT CURRENT_USER(), CURRENT_ROLE(), CURRENT_ACCOUNT();
```

---

## Testing RAP

```sql
-- Test what a policy would return for specific rows
SELECT 
  segment_id,
  EXISTS (
    SELECT 1 FROM entitlements 
    WHERE role_name = CURRENT_ROLE() 
      AND segment_id = t.segment_id
  ) AS would_be_visible
FROM my_table t
LIMIT 10;

-- Compare row counts across roles
USE ROLE ADMIN_ROLE;
SELECT 'ADMIN' AS role, COUNT(*) FROM my_table;

USE ROLE SEGMENT_1_ROLE;
SELECT 'SEGMENT_1' AS role, COUNT(*) FROM my_table;
```

---

## Context Functions Reference

| Function | Returns | Example |
|----------|---------|---------|
| `CURRENT_ROLE()` | Active role name | `'SALES_EAST'` |
| `CURRENT_USER()` | Authenticated username | `'JOHN_SMITH'` |
| `CURRENT_ACCOUNT()` | Account locator | `'ABC12345'` |
| `IS_ROLE_IN_SESSION(role)` | Boolean if role is active | `TRUE/FALSE` |
| `GETVARIABLE(name)` | Session variable value | `'TENANT_001'` |
| `CURRENT_DATABASE()` | Current database | `'SALES_DB'` |
| `CURRENT_SCHEMA()` | Current schema | `'PUBLIC'` |
