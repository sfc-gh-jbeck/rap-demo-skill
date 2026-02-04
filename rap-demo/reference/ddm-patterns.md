# Dynamic Data Masking (DDM) Patterns

Column-level protection using Snowflake masking policies, complementing row-level RAPs.

## Overview

DDM masks sensitive column values based on user context. Unlike RAPs (which filter rows), DDM transforms column values while keeping rows visible.

```
┌─────────────────────────────────────────────────────────────┐
│  RAP vs DDM                                                  │
├─────────────────────────────────────────────────────────────┤
│  RAP:  Filters ROWS - user doesn't see entire records       │
│  DDM:  Masks COLUMNS - user sees records but values hidden  │
│                                                             │
│  Example: Sales rep sees their region's customers,          │
│           but SSN/credit card columns are masked            │
└─────────────────────────────────────────────────────────────┘
```

---

## Basic Masking Policy Syntax

```sql
CREATE OR REPLACE MASKING POLICY policy_name 
  AS (val DATA_TYPE) RETURNS DATA_TYPE ->
    CASE 
      WHEN condition THEN val        -- Show real value
      ELSE masked_value              -- Show masked value
    END;
```

---

## Pattern 1: Full Mask (Role-Based)

Completely hides value for unauthorized roles.

```sql
CREATE OR REPLACE MASKING POLICY mask_ssn 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HR_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('COMPLIANCE') THEN val
      ELSE '***-**-****'
    END;
```

---

## Pattern 2: Partial Mask (Last N Characters)

Shows partial information for identification without full exposure.

```sql
-- Show last 4 digits of SSN
CREATE OR REPLACE MASKING POLICY mask_ssn_partial 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HR_ADMIN') THEN val
      ELSE 'XXX-XX-' || RIGHT(val, 4)
    END;

-- Show last 4 digits of credit card
CREATE OR REPLACE MASKING POLICY mask_credit_card 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('BILLING_ADMIN') THEN val
      ELSE '****-****-****-' || RIGHT(val, 4)
    END;

-- Show first letter and domain of email
CREATE OR REPLACE MASKING POLICY mask_email 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('ADMIN') THEN val
      ELSE LEFT(val, 1) || '****@' || SPLIT_PART(val, '@', 2)
    END;
```

---

## Pattern 3: Date Masking (Reduce Precision)

Reduces date precision for privacy while maintaining analytics capability.

```sql
-- Mask DOB to year only
CREATE OR REPLACE MASKING POLICY mask_dob 
  AS (val DATE) RETURNS DATE ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HR_ADMIN') THEN val
      ELSE DATE_TRUNC('YEAR', val)
    END;

-- Mask timestamp to day only
CREATE OR REPLACE MASKING POLICY mask_timestamp 
  AS (val TIMESTAMP) RETURNS TIMESTAMP ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('ANALYST') THEN val
      ELSE DATE_TRUNC('DAY', val)
    END;
```

---

## Pattern 4: Numeric Masking (Range/Bucket)

Masks exact values while preserving range for analytics.

```sql
-- Mask salary to ranges
CREATE OR REPLACE MASKING POLICY mask_salary 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HR_ADMIN') THEN val
      ELSE FLOOR(val / 10000) * 10000  -- Round to nearest 10K
    END;

-- Mask to NULL for unauthorized
CREATE OR REPLACE MASKING POLICY mask_balance 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('FINANCE') THEN val
      ELSE NULL
    END;
```

---

## Pattern 5: Conditional Masking (Multi-Factor)

Combines multiple conditions for complex access rules.

```sql
CREATE OR REPLACE MASKING POLICY mask_patient_diagnosis 
  AS (val STRING) RETURNS STRING ->
    CASE 
      -- Treating physician sees all
      WHEN IS_ROLE_IN_SESSION('PHYSICIAN') THEN val
      -- Nurse sees partial (category only)
      WHEN IS_ROLE_IN_SESSION('NURSE') THEN SPLIT_PART(val, ':', 1)
      -- Billing sees generic
      WHEN IS_ROLE_IN_SESSION('BILLING') THEN 'MEDICAL_TREATMENT'
      -- Others see nothing
      ELSE 'RESTRICTED'
    END;
```

---

## Pattern 6: User-Based Masking

Masks based on specific users rather than roles.

```sql
CREATE OR REPLACE MASKING POLICY mask_confidential 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN CURRENT_USER() IN ('CEO', 'CFO', 'LEGAL_COUNSEL') THEN val
      ELSE '[CONFIDENTIAL]'
    END;
```

---

## Industry-Specific Masking Sets

### Healthcare (HIPAA)

```sql
-- SSN
CREATE OR REPLACE MASKING POLICY healthcare_mask_ssn 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN') THEN val
    ELSE 'XXX-XX-' || RIGHT(val, 4) END;

-- Date of Birth
CREATE OR REPLACE MASKING POLICY healthcare_mask_dob 
  AS (val DATE) RETURNS DATE ->
    CASE WHEN IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN') THEN val
    ELSE DATE_TRUNC('YEAR', val) END;

-- Diagnosis
CREATE OR REPLACE MASKING POLICY healthcare_mask_diagnosis 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('PHYSICIAN') THEN val
      WHEN IS_ROLE_IN_SESSION('NURSE') THEN LEFT(val, 3) || '***'
      ELSE 'PROTECTED_HEALTH_INFO'
    END;

-- Medical Record Number
CREATE OR REPLACE MASKING POLICY healthcare_mask_mrn 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN') THEN val
    ELSE 'MRN-****' END;
```

### Financial Services

```sql
-- Account Number
CREATE OR REPLACE MASKING POLICY finance_mask_account 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('FINANCE_ADMIN') THEN val
    ELSE '****' || RIGHT(val, 4) END;

-- Balance
CREATE OR REPLACE MASKING POLICY finance_mask_balance 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('FINANCE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('RELATIONSHIP_MANAGER') THEN ROUND(val, -3)
      ELSE NULL
    END;

-- Transaction Amount
CREATE OR REPLACE MASKING POLICY finance_mask_amount 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE WHEN IS_ROLE_IN_SESSION('FINANCE_ADMIN') THEN val
    ELSE ROUND(val, -2) END;
```

### SaaS Multi-Tenant

```sql
-- Email
CREATE OR REPLACE MASKING POLICY saas_mask_email 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('SAAS_ADMIN') THEN val
    ELSE LEFT(val, 1) || '***@' || SPLIT_PART(val, '@', 2) END;

-- API Key
CREATE OR REPLACE MASKING POLICY saas_mask_api_key 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('SAAS_ADMIN') THEN val
    ELSE LEFT(val, 4) || '************************' END;

-- Credit Card
CREATE OR REPLACE MASKING POLICY saas_mask_cc 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('BILLING_ADMIN') THEN val
    ELSE '****-****-****-' || RIGHT(val, 4) END;
```

### Retail/Franchise

```sql
-- Customer Phone
CREATE OR REPLACE MASKING POLICY retail_mask_phone 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('RETAIL_ADMIN') THEN val
    ELSE '(***) ***-' || RIGHT(val, 4) END;

-- Customer Address
CREATE OR REPLACE MASKING POLICY retail_mask_address 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('RETAIL_ADMIN') THEN val
    ELSE SPLIT_PART(val, ',', -1) END;  -- Show only city/state
```

### Insurance

```sql
-- Policy Number
CREATE OR REPLACE MASKING POLICY insurance_mask_policy 
  AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('INSURANCE_ADMIN') THEN val
    ELSE 'POL-****-' || RIGHT(val, 4) END;

-- Claim Amount
CREATE OR REPLACE MASKING POLICY insurance_mask_claim 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('INSURANCE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('CLAIMS_ADJUSTER') THEN val
      ELSE ROUND(val, -3)
    END;
```

---

## Applying Masking Policies

```sql
-- Apply to a column
ALTER TABLE customers MODIFY COLUMN ssn SET MASKING POLICY mask_ssn;
ALTER TABLE customers MODIFY COLUMN email SET MASKING POLICY mask_email;
ALTER TABLE customers MODIFY COLUMN dob SET MASKING POLICY mask_dob;

-- Remove from a column
ALTER TABLE customers MODIFY COLUMN ssn UNSET MASKING POLICY;

-- View applied policies
SELECT * FROM TABLE(INFORMATION_SCHEMA.POLICY_REFERENCES(
  REF_ENTITY_NAME => 'MY_DB.MY_SCHEMA.CUSTOMERS',
  REF_ENTITY_DOMAIN => 'TABLE'
));
```

---

## Combining RAP + DDM

Best practice: Use RAP for row filtering + DDM for column protection.

```sql
-- Step 1: Create RAP (filter rows by region)
CREATE ROW ACCESS POLICY region_rap
  AS (region_id STRING) RETURNS BOOLEAN ->
    EXISTS (SELECT 1 FROM entitlements WHERE role_name = CURRENT_ROLE() AND region_id = region_rap.region_id);

-- Step 2: Create DDM (mask sensitive columns)
CREATE MASKING POLICY mask_ssn AS (val STRING) RETURNS STRING ->
    CASE WHEN IS_ROLE_IN_SESSION('HR_ADMIN') THEN val ELSE 'XXX-XX-' || RIGHT(val, 4) END;

-- Step 3: Apply both
ALTER TABLE employees ADD ROW ACCESS POLICY region_rap ON (region_id);
ALTER TABLE employees MODIFY COLUMN ssn SET MASKING POLICY mask_ssn;

-- Result: User sees only their region's employees, with SSN masked
```

---

## Testing Masking Policies

```sql
-- Check what current role would see
SELECT 
  customer_id,
  ssn,                    -- Will show masked or real based on role
  email,                  -- Will show masked or real based on role
  CURRENT_ROLE() AS tested_as_role
FROM customers
LIMIT 5;

-- Compare across roles
USE ROLE HR_ADMIN;
SELECT customer_id, ssn FROM customers LIMIT 3;

USE ROLE SALES_REP;
SELECT customer_id, ssn FROM customers LIMIT 3;
```
