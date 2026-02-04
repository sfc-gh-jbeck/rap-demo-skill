---
name: rap-demo
description: |
  **[REQUIRED]** For setting up Row Access Policy (RAP) demos with realistic multi-tenant data.
  Use when: demonstrating data isolation, setting up multi-tenant security, creating RAP demos,
  building entitlement tables, testing semantic views with data segmentation.
  Triggers: 
  - Security: row access policy, RAP, data isolation, multi-tenant, tenant isolation, data segmentation
  - Patterns: entitlement, mapping table, role-based access, user-based access, memoizable function
  - Context: CURRENT_ROLE, CURRENT_USER, session variable, GETVARIABLE
  - Cortex: semantic view RAP, multi-tenant semantic view
  - Industries: healthcare data, patient data, franchise data, regional data, SaaS multi-tenant
---

# Row Access Policy Demo Skill

Entry point for setting up Row Access Policy demonstrations with industry-specific dummy data, semantic view integration, and Streamlit visualization.

## Reference Files

This skill uses reference documentation for detailed guidance:

| Reference | Location | Use For |
|-----------|----------|---------|
| RAP Patterns | `reference/rap-patterns.md` | SQL templates for all RAP types |
| DDM Patterns | `reference/ddm-patterns.md` | Column masking policies |
| Semantic Views | `reference/semantic-view-integration.md` | Cortex Analyst integration |
| Performance | `reference/performance-tips.md` | Memoization, clustering |

**Load reference context** when user needs specific details:
- For RAP SQL patterns → Read `reference/rap-patterns.md`
- For masking policies → Read `reference/ddm-patterns.md`
- For semantic view setup → Read `reference/semantic-view-integration.md`

## When to Use

- User wants to demonstrate row-level security
- User mentions multi-tenant data isolation
- User needs to create RAP with realistic industry data
- User wants to visualize RAP differences in Streamlit
- User mentions semantic views with data segmentation

## Workflow

```
Start
  ↓
Step 1: Select Industry
  ↓
  ├─→ Healthcare (HIPAA) ────────────→ Load industries/healthcare.md
  ├─→ Financial Services ────────────→ Load industries/finance.md  
  ├─→ SaaS Multi-Tenant ─────────────→ Load industries/saas.md
  ├─→ Retail/Franchise ──────────────→ Load industries/retail-franchise.md
  ├─→ Insurance ─────────────────────→ Load industries/insurance.md
  └─→ Custom industry ───────────────→ Gather requirements manually
  ↓
Step 2: Determine RAP Pattern
  ↓
  ├─→ Role-based (CURRENT_ROLE) ─────→ Static, role-to-segment mapping
  ├─→ User-based (CURRENT_USER) ─────→ Per-user mapping table
  ├─→ Session variable (GETVARIABLE) ─→ Dynamic tenant context
  └─→ Hierarchical ──────────────────→ Executive override pattern
  ↓
Step 3: Configure Data Scale
  ↓
  ├─→ Small (demo) ──────────────────→ ~1,000 rows, 3-5 roles
  ├─→ Medium (POC) ──────────────────→ ~100,000 rows, 10-20 roles
  └─→ Large (realistic) ─────────────→ ~1M+ rows, 100+ roles
  ↓
Step 4: Create Infrastructure
  ↓
  • Database/schema
  • Base data table with segmentation column
  • Entitlements/mapping table
  • Test roles with grants
  ↓
Step 5: Apply RAP
  ↓
  • Create row access policy
  • Attach to base table
  • Verify with test queries per role
  ↓
Step 6: Optional DDM
  ↓
  • Identify PII columns
  • Create masking policies
  • Apply to columns
  ↓
Step 7: Semantic View Integration (Conditional)
  ↓
  ├─→ If Session Variable RAP ───────→ Recommend semantic view (native support)
  │                                    └─→ Generate semantic model YAML
  │
  └─→ If Role/User RAP ──────────────→ Ask: "Configure Cortex Agent?"
                                       ├─→ Yes → Create semantic view + agent config
                                       └─→ No → Skip to Streamlit
  ↓
Step 8: Streamlit App (Optional)
  ↓
  • Two-panel layout (admin vs restricted)
  • Query interface (NL if semantic view, SQL if direct)
  • Sample questions for industry
  • Side-by-side result comparison
  ↓
Step 9: Generate Demo Script
  ↓
  • Comparison queries per role
  • Presentation-ready output
```

---

## Step 1: Select Industry

**Ask** user using `ask_user_question`:

```
What industry is this RAP demo for?
Options:
1. Healthcare (HIPAA patient data, provider access)
2. Financial Services (regional branches, relationship managers)
3. SaaS Multi-Tenant (tenant isolation, customer data)
4. Retail/Franchise (franchise locations, store managers)
5. Insurance (agents, policyholders, claims)
```

**If "Healthcare":** Load `industries/healthcare.md` and proceed with healthcare data model.

**If "Financial Services":** Load `industries/finance.md` and proceed with finance data model.

**If "SaaS Multi-Tenant":** Load `industries/saas.md` and proceed with SaaS data model.

**If "Retail/Franchise":** Load `industries/retail-franchise.md` and proceed with retail data model.

**If "Insurance":** Load `industries/insurance.md` and proceed with insurance data model.

**If user selects "Something else":** Gather custom requirements:
```
Please describe your industry and data model:
- What is the main entity? (e.g., customers, orders, patients)
- What column segments the data? (e.g., region_id, tenant_id)
- How many segments do you have?
```

---

## Step 2: Determine RAP Pattern

**Ask** user:

```
How should access be determined?
Options:
1. Role-based - Users assigned to roles that map to data segments (uses CURRENT_ROLE)
2. User-based - Individual users mapped directly to segments (uses CURRENT_USER)
3. Session variable - Dynamic context set at runtime (uses GETVARIABLE)
4. Hierarchical - Multi-level access (executives see all, managers see regions, reps see accounts)
```

**Pattern Selection Reference:**

| Pattern | Context Function | Best For | Semantic View Support |
|---------|------------------|----------|----------------------|
| Role-based | `CURRENT_ROLE()` | Static assignments, simple demos | Via Cortex Agent |
| User-based | `CURRENT_USER()` | Per-user entitlements | Via Cortex Agent |
| Session variable | `GETVARIABLE()` | Dynamic multi-tenant, SaaS | Native support |
| Hierarchical | `IS_ROLE_IN_SESSION()` | Complex org structures | Via Cortex Agent |

**If "Session variable":**
- Note: This pattern works natively with semantic views
- Session variable must be set before queries (e.g., `ALTER SESSION SET current_tenant = 'TENANT_001'`)
- Will recommend semantic view integration in Step 7

**If Role-based, User-based, or Hierarchical:**
- Note: These patterns require Cortex Agent configuration to work with semantic views
- Will ask about Agent configuration in Step 7

---

## Step 3: Configure Data Scale

**Ask** user:

```
How much data should we generate?
Options:
1. Small (demo) - ~1,000 rows, 3-5 test roles, quick setup
2. Medium (POC) - ~100,000 rows, 10-20 roles, realistic patterns
3. Large (production-like) - ~1M+ rows, 100+ roles, performance testing
```

**Scale Configuration:**

| Scale | Rows | Segments | Roles | Setup Time |
|-------|------|----------|-------|------------|
| Small | ~1,000 | 3-5 | 3-5 | <1 min |
| Medium | ~100,000 | 10-20 | 10-20 | ~5 min |
| Large | ~1M+ | 100+ | 50+ | ~15 min |

---

## Step 4: Create Infrastructure

Based on selected industry and scale, generate SQL for:

### 4.1 Database/Schema Setup

```sql
-- Create dedicated database/schema for demo
CREATE DATABASE IF NOT EXISTS RAP_DEMO;
CREATE SCHEMA IF NOT EXISTS RAP_DEMO.{INDUSTRY};
USE SCHEMA RAP_DEMO.{INDUSTRY};
```

### 4.2 Entitlements Table

**For Role-based:**
```sql
CREATE OR REPLACE TABLE entitlements (
  role_name STRING NOT NULL,
  segment_id STRING NOT NULL,
  access_level STRING DEFAULT 'full',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (role_name, segment_id)
);
```

**For User-based:**
```sql
CREATE OR REPLACE TABLE user_entitlements (
  user_name STRING NOT NULL,
  segment_id STRING NOT NULL,
  access_level STRING DEFAULT 'full',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (user_name, segment_id)
);
```

**For Session variable:**
```sql
-- No entitlements table needed; session variable controls access
-- Document the expected session variable name
COMMENT ON SCHEMA RAP_DEMO.{INDUSTRY} IS 'Session variable: current_{segment_name}';
```

### 4.3 Test Roles with Grants

```sql
-- Create admin role (sees all data)
CREATE ROLE IF NOT EXISTS {INDUSTRY}_ADMIN;
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE {INDUSTRY}_ADMIN;
GRANT USAGE ON SCHEMA RAP_DEMO.{INDUSTRY} TO ROLE {INDUSTRY}_ADMIN;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.{INDUSTRY} TO ROLE {INDUSTRY}_ADMIN;

-- Create segment-specific roles
CREATE ROLE IF NOT EXISTS {INDUSTRY}_SEGMENT_1;
CREATE ROLE IF NOT EXISTS {INDUSTRY}_SEGMENT_2;
CREATE ROLE IF NOT EXISTS {INDUSTRY}_SEGMENT_3;
-- ... generate based on scale

-- Grant to current user for testing
GRANT ROLE {INDUSTRY}_ADMIN TO USER {current_user};
GRANT ROLE {INDUSTRY}_SEGMENT_1 TO USER {current_user};
GRANT ROLE {INDUSTRY}_SEGMENT_2 TO USER {current_user};
```

### 4.4 Generate Industry Data

**Load** the selected industry file (e.g., `industries/healthcare.md`) and execute the data generation SQL.

---

## Step 5: Apply RAP

**Load** `reference/rap-patterns.md` for the selected pattern.

### 5.1 Create Row Access Policy

**For Role-based:**
```sql
CREATE OR REPLACE ROW ACCESS POLICY {industry}_segment_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    -- Admin role sees all
    IS_ROLE_IN_SESSION('{INDUSTRY}_ADMIN')
    OR
    -- Segment roles see their data
    EXISTS (
      SELECT 1 FROM entitlements
      WHERE role_name = CURRENT_ROLE()
        AND segment_id = {industry}_segment_rap.segment_id
    );
```

**For User-based:**
```sql
CREATE OR REPLACE ROW ACCESS POLICY {industry}_user_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    -- Admin user sees all
    CURRENT_USER() IN (SELECT user_name FROM user_entitlements WHERE access_level = 'admin')
    OR
    -- Users see their entitled segments
    EXISTS (
      SELECT 1 FROM user_entitlements
      WHERE user_name = CURRENT_USER()
        AND segment_id = {industry}_user_rap.segment_id
    );
```

**For Session variable:**
```sql
CREATE OR REPLACE ROW ACCESS POLICY {industry}_session_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    -- If session variable not set, deny all (fail-safe)
    GETVARIABLE('current_{segment_name}') IS NOT NULL
    AND
    segment_id = GETVARIABLE('current_{segment_name}');
```

**For Hierarchical:**
```sql
CREATE OR REPLACE ROW ACCESS POLICY {industry}_hierarchical_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    -- Executive level sees all
    IS_ROLE_IN_SESSION('{INDUSTRY}_EXECUTIVE')
    OR
    -- Manager level sees multiple segments
    (IS_ROLE_IN_SESSION('{INDUSTRY}_MANAGER') AND EXISTS (
      SELECT 1 FROM manager_segments
      WHERE manager_role = CURRENT_ROLE()
        AND segment_id = {industry}_hierarchical_rap.segment_id
    ))
    OR
    -- Rep level sees single segment
    EXISTS (
      SELECT 1 FROM entitlements
      WHERE role_name = CURRENT_ROLE()
        AND segment_id = {industry}_hierarchical_rap.segment_id
    );
```

### 5.2 Attach RAP to Table

```sql
ALTER TABLE {base_table} ADD ROW ACCESS POLICY {industry}_{pattern}_rap 
  ON ({segment_column});
```

### 5.3 Verify RAP

```sql
-- Test as admin (should see all)
USE ROLE {INDUSTRY}_ADMIN;
SELECT segment_id, COUNT(*) AS row_count 
FROM {base_table} 
GROUP BY segment_id 
ORDER BY segment_id;

-- Test as segment role (should see filtered)
USE ROLE {INDUSTRY}_SEGMENT_1;
SELECT segment_id, COUNT(*) AS row_count 
FROM {base_table} 
GROUP BY segment_id;

-- Expected: Only rows where segment_id matches SEGMENT_1
```

---

## Step 6: Optional DDM (Dynamic Data Masking)

**Ask** user:

```
Would you like to add column masking (DDM) for sensitive data?
Options:
1. Yes - Mask PII columns (SSN, email, phone, etc.)
2. No - Skip masking
```

**If "Yes":**

**Load** `reference/ddm-patterns.md` and apply masking based on industry:

| Industry | Columns to Mask |
|----------|-----------------|
| Healthcare | SSN, DOB, diagnosis |
| Finance | SSN, account_number, balance |
| SaaS | email, credit_card |
| Retail | customer_email, phone |
| Insurance | SSN, policy_number, claim_amount |

**Example masking policy:**
```sql
CREATE OR REPLACE MASKING POLICY mask_ssn AS (val STRING) RETURNS STRING ->
  CASE 
    WHEN IS_ROLE_IN_SESSION('{INDUSTRY}_ADMIN') THEN val
    ELSE 'XXX-XX-' || RIGHT(val, 4)
  END;

ALTER TABLE {base_table} MODIFY COLUMN ssn SET MASKING POLICY mask_ssn;
```

---

## Step 7: Semantic View Integration

**Routing based on RAP pattern selected in Step 2:**

### If Session Variable RAP:

Session variables work natively with semantic views. **Recommend** creating a semantic view:

```
Session variable RAPs work natively with semantic views since the session 
context is preserved.

Would you like to create a semantic view over this data?
Options:
1. Yes - Create semantic view with Cortex Analyst integration
2. No - Skip semantic view
```

**If "Yes":** Load `reference/semantic-view-integration.md` and generate semantic model YAML.

### If Role-based, User-based, or Hierarchical RAP:

These patterns require Cortex Agent to work with semantic views (Agent can impersonate roles).

**Ask** user:

```
Role/user-based RAPs require Cortex Agent configuration to work with semantic views.
The Agent can execute queries under different roles to demonstrate RAP filtering.

Would you like to configure a Cortex Agent with a semantic view?
Options:
1. Yes - Create semantic view + Cortex Agent configuration
2. No - Skip (use direct SQL queries instead)
```

**If "Yes":** 
- Load `reference/semantic-view-integration.md`
- Generate semantic model YAML
- Generate Cortex Agent configuration with role impersonation

**If "No":**
- Note that Streamlit app will use direct SQL queries
- Proceed to Step 8

---

## Step 8: Streamlit App

**Ask** user:

```
Would you like to create a Streamlit app showcasing the RAP?
Options:
1. Yes - Create two-panel comparison app
2. No - Skip Streamlit app
```

**If "Yes":**

**Load** `streamlit/app-template.md` and generate the Streamlit app.

### App Features:

| Feature | Description |
|---------|-------------|
| **Admin Panel** | Full data access using admin role/credentials |
| **Restricted Panel** | RAP-filtered view using segment role/session var |
| **Query Interface** | Natural language (if semantic view) or SQL input |
| **Sample Questions** | Pre-built queries relevant to selected industry |
| **Result Comparison** | Side-by-side display showing row filtering |

### Query Interface Mode:

**If semantic view was created (Step 7):**
- Natural language query input
- Cortex Analyst processes queries
- Sample questions in natural language

**If no semantic view:**
- SQL query input field
- Direct query execution
- Sample questions as SQL snippets

### Sample Questions (Load from `streamlit/sample-queries.md`):

Industry-specific sample questions will be displayed:

| Industry | Sample Questions |
|----------|------------------|
| Healthcare | "Show patient counts by facility", "List recent encounters" |
| Finance | "Revenue by region", "Top accounts by balance" |
| SaaS | "Active users by tenant", "Monthly feature usage" |
| Retail | "Sales by store location", "Top selling products" |
| Insurance | "Claims by agent", "Policy renewals this month" |

### Generated App Structure:

```python
# streamlit_app.py
import streamlit as st
import snowflake.connector

st.set_page_config(layout="wide")
st.title("{Industry} RAP Demo")

col1, col2 = st.columns(2)

with col1:
    st.header("Admin View (Full Access)")
    # Admin connection/role
    # Shows all data
    
with col2:
    st.header("Restricted View (RAP Filtered)")
    # Restricted connection/role
    # Shows filtered data

# Query input section
if semantic_view_enabled:
    query = st.text_input("Ask a question in natural language:")
    # Use Cortex Analyst
else:
    query = st.text_area("Enter SQL query:")
    # Direct execution

# Sample questions sidebar
st.sidebar.header("Sample Questions")
for q in sample_questions:
    if st.sidebar.button(q):
        # Execute sample question
```

---

## Step 9: Generate Demo Script

Generate a complete demo script that can be run to demonstrate RAP:

```sql
-- ============================================
-- {INDUSTRY} RAP DEMO SCRIPT
-- Generated by RAP Demo Skill
-- ============================================

-- Section 1: Show current setup
SHOW ROW ACCESS POLICIES IN SCHEMA RAP_DEMO.{INDUSTRY};
DESCRIBE ROW ACCESS POLICY {industry}_{pattern}_rap;

-- Section 2: Admin view (sees all data)
USE ROLE {INDUSTRY}_ADMIN;
SELECT '{INDUSTRY}_ADMIN' AS current_role, segment_id, COUNT(*) AS rows
FROM {base_table}
GROUP BY segment_id
ORDER BY segment_id;

-- Section 3: Restricted view (sees filtered data)
USE ROLE {INDUSTRY}_SEGMENT_1;
SELECT '{INDUSTRY}_SEGMENT_1' AS current_role, segment_id, COUNT(*) AS rows
FROM {base_table}
GROUP BY segment_id;

-- Section 4: Compare results side-by-side
-- [Visual comparison in presentation]

-- Section 5: Demonstrate with realistic queries
-- [Industry-specific sample queries]
```

---

## Industry Templates Quick Reference

| Industry | Segmentation Column | Base Table | Key Entities |
|----------|---------------------|------------|--------------|
| Healthcare | `facility_id` | `patients` | Patients, Encounters, Claims |
| Finance | `region_id` | `accounts` | Accounts, Transactions, Customers |
| SaaS | `tenant_id` | `users` | Users, Subscriptions, Usage |
| Retail | `store_id` | `sales` | Sales, Inventory, Customers |
| Insurance | `agent_id` | `policies` | Policies, Claims, Customers |

---

## Troubleshooting

### RAP Not Filtering Data

1. **Check policy attachment:**
   ```sql
   SELECT * FROM TABLE(INFORMATION_SCHEMA.POLICY_REFERENCES(
     POLICY_NAME => '{policy_name}'
   ));
   ```

2. **Verify entitlements:**
   ```sql
   SELECT * FROM entitlements WHERE role_name = CURRENT_ROLE();
   ```

3. **Test policy expression:**
   ```sql
   SELECT {segment_column}, 
     EXISTS (SELECT 1 FROM entitlements WHERE ...) AS would_be_visible
   FROM {base_table};
   ```

### Session Variable Not Working

1. **Verify variable is set:**
   ```sql
   SELECT GETVARIABLE('current_{segment_name}');
   ```

2. **Set variable before query:**
   ```sql
   ALTER SESSION SET current_{segment_name} = 'SEGMENT_001';
   ```

### Performance Issues

Load `reference/performance-tips.md` for:
- Memoizable function patterns
- Table clustering on segment columns
- Entitlements table optimization
