# Healthcare RAP Demo

HIPAA-compliant patient data with facility-based access control.

## Data Model

| Table | Description | Segmentation |
|-------|-------------|--------------|
| `patients` | Patient demographics | `facility_id` |
| `encounters` | Patient visits/encounters | `facility_id` |
| `claims` | Insurance claims | `facility_id` |

## Schema Definition

```sql
-- Patients table
CREATE OR REPLACE TABLE patients (
  patient_id STRING NOT NULL,
  facility_id STRING NOT NULL,
  first_name STRING,
  last_name STRING,
  ssn STRING,           -- Sensitive: mask with DDM
  dob DATE,             -- Sensitive: mask with DDM
  gender STRING,
  address STRING,
  phone STRING,
  insurance_provider STRING,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (patient_id)
);

-- Encounters table
CREATE OR REPLACE TABLE encounters (
  encounter_id STRING NOT NULL,
  patient_id STRING NOT NULL,
  facility_id STRING NOT NULL,
  provider_id STRING,
  encounter_date TIMESTAMP,
  encounter_type STRING,
  diagnosis_code STRING,  -- Sensitive: mask with DDM
  diagnosis_desc STRING,
  treatment STRING,
  notes STRING,
  PRIMARY KEY (encounter_id)
);

-- Claims table
CREATE OR REPLACE TABLE claims (
  claim_id STRING NOT NULL,
  patient_id STRING NOT NULL,
  encounter_id STRING,
  facility_id STRING NOT NULL,
  claim_date DATE,
  claim_amount NUMBER(12,2),
  paid_amount NUMBER(12,2),
  status STRING,
  payer STRING,
  PRIMARY KEY (claim_id)
);
```

## Entitlements Structure

```sql
-- Facility entitlements
CREATE OR REPLACE TABLE facility_entitlements (
  role_name STRING NOT NULL,
  facility_id STRING NOT NULL,
  access_level STRING DEFAULT 'full',
  PRIMARY KEY (role_name, facility_id)
);

-- Sample entitlements
INSERT INTO facility_entitlements VALUES
  ('HEALTHCARE_ADMIN', 'ALL', 'full'),
  ('HOSPITAL_NORTH', 'FACILITY_001', 'full'),
  ('HOSPITAL_SOUTH', 'FACILITY_002', 'full'),
  ('HOSPITAL_CENTRAL', 'FACILITY_003', 'full'),
  ('REGIONAL_MANAGER_EAST', 'FACILITY_001', 'full'),
  ('REGIONAL_MANAGER_EAST', 'FACILITY_002', 'full'),
  ('REGIONAL_MANAGER_WEST', 'FACILITY_003', 'full');
```

## Test Roles

```sql
-- Create roles
CREATE ROLE IF NOT EXISTS HEALTHCARE_ADMIN;
CREATE ROLE IF NOT EXISTS HOSPITAL_NORTH;
CREATE ROLE IF NOT EXISTS HOSPITAL_SOUTH;
CREATE ROLE IF NOT EXISTS HOSPITAL_CENTRAL;
CREATE ROLE IF NOT EXISTS REGIONAL_MANAGER_EAST;
CREATE ROLE IF NOT EXISTS REGIONAL_MANAGER_WEST;

-- Grant schema access
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE HEALTHCARE_ADMIN;
GRANT USAGE ON SCHEMA RAP_DEMO.HEALTHCARE TO ROLE HEALTHCARE_ADMIN;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.HEALTHCARE TO ROLE HEALTHCARE_ADMIN;

-- Repeat for other roles...
```

## RAP Definitions

**IMPORTANT - Demo vs Production:**
- For demos (all roles granted to same user): Use `CURRENT_ROLE() = 'ROLE_NAME'`
- `IS_ROLE_IN_SESSION()` returns TRUE for any role the user *has*, not just the active role

### Role-Based RAP

```sql
-- Use distinct argument name (facility_id_arg) to avoid reference confusion
CREATE OR REPLACE ROW ACCESS POLICY healthcare_facility_rap
  AS (facility_id_arg STRING) RETURNS BOOLEAN ->
    -- For demos: check entitlements only (works with any role configuration)
    EXISTS (
      SELECT 1 FROM facility_entitlements e
      WHERE e.role_name = CURRENT_ROLE()
        AND (e.facility_id = facility_id_arg 
             OR e.facility_id = 'ALL')
    );
```

### Session Variable RAP

```sql
CREATE OR REPLACE ROW ACCESS POLICY healthcare_session_rap
  AS (facility_id STRING) RETURNS BOOLEAN ->
    GETVARIABLE('current_facility') IS NOT NULL
    AND facility_id = GETVARIABLE('current_facility');
```

### Hierarchical RAP

```sql
CREATE OR REPLACE ROW ACCESS POLICY healthcare_hierarchical_rap
  AS (facility_id STRING) RETURNS BOOLEAN ->
    -- Admin level: see all
    IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN')
    OR
    -- Regional manager: see multiple facilities
    EXISTS (
      SELECT 1 FROM facility_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND role_name LIKE 'REGIONAL_MANAGER%'
        AND facility_id = healthcare_hierarchical_rap.facility_id
    )
    OR
    -- Facility level: see single facility
    EXISTS (
      SELECT 1 FROM facility_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND role_name LIKE 'HOSPITAL%'
        AND facility_id = healthcare_hierarchical_rap.facility_id
    );
```

## DDM Policies

```sql
-- Mask SSN
CREATE OR REPLACE MASKING POLICY healthcare_mask_ssn 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN') THEN val
      ELSE 'XXX-XX-' || RIGHT(val, 4)
    END;

-- Mask Date of Birth
CREATE OR REPLACE MASKING POLICY healthcare_mask_dob 
  AS (val DATE) RETURNS DATE ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN') THEN val
      ELSE DATE_TRUNC('YEAR', val)
    END;

-- Mask Diagnosis
CREATE OR REPLACE MASKING POLICY healthcare_mask_diagnosis 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('HEALTHCARE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('PHYSICIAN') THEN val
      ELSE 'PROTECTED_HEALTH_INFO'
    END;

-- Apply masking
ALTER TABLE patients MODIFY COLUMN ssn SET MASKING POLICY healthcare_mask_ssn;
ALTER TABLE patients MODIFY COLUMN dob SET MASKING POLICY healthcare_mask_dob;
ALTER TABLE encounters MODIFY COLUMN diagnosis_desc SET MASKING POLICY healthcare_mask_diagnosis;
```

## Sample Data Generation

### Small Scale (~1,000 rows)

```sql
-- Generate patients
INSERT INTO patients
SELECT 
  'PAT_' || LPAD(SEQ4()::STRING, 6, '0') AS patient_id,
  'FACILITY_00' || (MOD(SEQ4(), 3) + 1) AS facility_id,
  'FirstName_' || SEQ4() AS first_name,
  'LastName_' || SEQ4() AS last_name,
  LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(10, 99, RANDOM())::STRING, 2, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS ssn,
  DATEADD('DAY', -UNIFORM(6570, 36500, RANDOM()), CURRENT_DATE()) AS dob,
  CASE MOD(SEQ4(), 2) WHEN 0 THEN 'M' ELSE 'F' END AS gender,
  SEQ4() || ' Main Street, City, ST 12345' AS address,
  '555-' || LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS phone,
  CASE MOD(SEQ4(), 4) 
    WHEN 0 THEN 'BlueCross'
    WHEN 1 THEN 'Aetna'
    WHEN 2 THEN 'United'
    ELSE 'Medicare'
  END AS insurance_provider,
  CURRENT_TIMESTAMP() AS created_at
FROM TABLE(GENERATOR(ROWCOUNT => 1000));

-- Generate encounters
INSERT INTO encounters
SELECT 
  'ENC_' || LPAD(SEQ4()::STRING, 8, '0') AS encounter_id,
  'PAT_' || LPAD(MOD(SEQ4(), 1000)::STRING, 6, '0') AS patient_id,
  'FACILITY_00' || (MOD(SEQ4(), 3) + 1) AS facility_id,
  'PROV_' || LPAD(UNIFORM(1, 50, RANDOM())::STRING, 3, '0') AS provider_id,
  DATEADD('DAY', -UNIFORM(0, 365, RANDOM()), CURRENT_TIMESTAMP()) AS encounter_date,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'OFFICE_VISIT'
    WHEN 1 THEN 'EMERGENCY'
    WHEN 2 THEN 'PROCEDURE'
    ELSE 'FOLLOW_UP'
  END AS encounter_type,
  'ICD10_' || LPAD(UNIFORM(1, 999, RANDOM())::STRING, 3, '0') AS diagnosis_code,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'Hypertension'
    WHEN 1 THEN 'Diabetes Type 2'
    WHEN 2 THEN 'Upper Respiratory Infection'
    WHEN 3 THEN 'Back Pain'
    ELSE 'Routine Checkup'
  END AS diagnosis_desc,
  'Treatment plan ' || SEQ4() AS treatment,
  'Clinical notes for encounter ' || SEQ4() AS notes
FROM TABLE(GENERATOR(ROWCOUNT => 3000));

-- Generate claims
INSERT INTO claims
SELECT 
  'CLM_' || LPAD(SEQ4()::STRING, 8, '0') AS claim_id,
  'PAT_' || LPAD(MOD(SEQ4(), 1000)::STRING, 6, '0') AS patient_id,
  'ENC_' || LPAD(MOD(SEQ4(), 3000)::STRING, 8, '0') AS encounter_id,
  'FACILITY_00' || (MOD(SEQ4(), 3) + 1) AS facility_id,
  DATEADD('DAY', -UNIFORM(0, 365, RANDOM()), CURRENT_DATE()) AS claim_date,
  ROUND(UNIFORM(100, 10000, RANDOM()), 2) AS claim_amount,
  ROUND(UNIFORM(50, 8000, RANDOM()), 2) AS paid_amount,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'SUBMITTED'
    WHEN 1 THEN 'APPROVED'
    WHEN 2 THEN 'PAID'
    ELSE 'DENIED'
  END AS status,
  CASE MOD(SEQ4(), 4) 
    WHEN 0 THEN 'BlueCross'
    WHEN 1 THEN 'Aetna'
    WHEN 2 THEN 'United'
    ELSE 'Medicare'
  END AS payer
FROM TABLE(GENERATOR(ROWCOUNT => 2000));
```

## Sample Questions

### Natural Language (for Semantic View)

1. "How many patients are at each facility?"
2. "What is the total claim amount by facility?"
3. "Show me the most common diagnoses"
4. "What is the average claim amount by payer?"
5. "How many encounters happened last month?"

### SQL Queries

```sql
-- Patient count by facility
SELECT facility_id, COUNT(*) AS patient_count
FROM patients
GROUP BY facility_id
ORDER BY facility_id;

-- Total claims by facility
SELECT facility_id, 
       COUNT(*) AS claim_count,
       SUM(claim_amount) AS total_claimed,
       SUM(paid_amount) AS total_paid
FROM claims
GROUP BY facility_id;

-- Most common diagnoses
SELECT diagnosis_desc, COUNT(*) AS occurrence
FROM encounters
GROUP BY diagnosis_desc
ORDER BY occurrence DESC
LIMIT 10;

-- Claims by status
SELECT status, COUNT(*), AVG(claim_amount)
FROM claims
GROUP BY status;

-- Recent encounters
SELECT encounter_date, encounter_type, diagnosis_desc
FROM encounters
ORDER BY encounter_date DESC
LIMIT 20;
```

## Semantic View SQL

**IMPORTANT:** Semantic views use SQL syntax, NOT YAML. The format is:
- `table_alias.semantic_name AS sql_expression`

```sql
CREATE OR REPLACE SEMANTIC VIEW RAP_DEMO.HEALTHCARE.HEALTHCARE_ANALYTICS_VIEW
  TABLES (
    patients AS RAP_DEMO.HEALTHCARE.PATIENTS
      PRIMARY KEY (patient_id)
      COMMENT = 'Patient demographics',
    encounters AS RAP_DEMO.HEALTHCARE.ENCOUNTERS
      PRIMARY KEY (encounter_id)
      COMMENT = 'Patient encounters',
    claims AS RAP_DEMO.HEALTHCARE.CLAIMS
      PRIMARY KEY (claim_id)
      COMMENT = 'Insurance claims'
  )
  RELATIONSHIPS (
    encounters(patient_id) REFERENCES patients(patient_id),
    claims(patient_id) REFERENCES patients(patient_id)
  )
  DIMENSIONS (
    patients.facility AS patients.facility_id COMMENT = 'Facility (RAP filtered)',
    patients.gender AS patients.gender COMMENT = 'Patient gender',
    patients.insurance AS patients.insurance_provider COMMENT = 'Insurance provider',
    encounters.type AS encounters.encounter_type COMMENT = 'Encounter type',
    claims.status AS claims.status COMMENT = 'Claim status'
  )
  METRICS (
    patients.patient_count AS COUNT(DISTINCT patients.patient_id) COMMENT = 'Number of patients',
    encounters.encounter_count AS COUNT(*) COMMENT = 'Number of encounters',
    claims.total_claimed AS SUM(claims.claim_amount) COMMENT = 'Total claimed',
    claims.total_paid AS SUM(claims.paid_amount) COMMENT = 'Total paid'
  )
  COMMENT = 'Healthcare analytics with facility-based RAP filtering';
```

## Cortex Agent SQL

```sql
CREATE OR REPLACE AGENT RAP_DEMO.HEALTHCARE.HEALTHCARE_AGENT
  COMMENT = 'Healthcare analytics agent'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: HealthcareAnalyst
      description: "Analyzes patient, encounter, and claims data"
tool_resources:
  HealthcareAnalyst:
    semantic_view: "RAP_DEMO.HEALTHCARE.HEALTHCARE_ANALYTICS_VIEW"
$$;

-- Invoke via Snowsight UI (AI & ML → Agents) or REST API
```
