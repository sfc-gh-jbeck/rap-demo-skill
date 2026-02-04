# Financial Services RAP Demo

Regional branch data with relationship manager access control.

## Data Model

| Table | Description | Segmentation |
|-------|-------------|--------------|
| `accounts` | Customer accounts | `region_id` |
| `transactions` | Account transactions | `region_id` |
| `customers` | Customer information | `region_id` |

## Schema Definition

```sql
-- Customers table
CREATE OR REPLACE TABLE customers (
  customer_id STRING NOT NULL,
  region_id STRING NOT NULL,
  first_name STRING,
  last_name STRING,
  ssn STRING,              -- Sensitive: mask with DDM
  email STRING,
  phone STRING,
  address STRING,
  customer_segment STRING,  -- RETAIL, COMMERCIAL, WEALTH
  relationship_manager STRING,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (customer_id)
);

-- Accounts table
CREATE OR REPLACE TABLE accounts (
  account_id STRING NOT NULL,
  customer_id STRING NOT NULL,
  region_id STRING NOT NULL,
  account_type STRING,      -- CHECKING, SAVINGS, INVESTMENT, LOAN
  account_number STRING,    -- Sensitive: mask with DDM
  balance NUMBER(15,2),     -- Sensitive: mask with DDM
  credit_limit NUMBER(15,2),
  status STRING,
  opened_date DATE,
  PRIMARY KEY (account_id)
);

-- Transactions table
CREATE OR REPLACE TABLE transactions (
  transaction_id STRING NOT NULL,
  account_id STRING NOT NULL,
  region_id STRING NOT NULL,
  transaction_date TIMESTAMP,
  transaction_type STRING,  -- DEPOSIT, WITHDRAWAL, TRANSFER, PAYMENT
  amount NUMBER(12,2),
  merchant STRING,
  category STRING,
  PRIMARY KEY (transaction_id)
);
```

## Entitlements Structure

```sql
-- Region entitlements
CREATE OR REPLACE TABLE region_entitlements (
  role_name STRING NOT NULL,
  region_id STRING NOT NULL,
  access_level STRING DEFAULT 'full',
  PRIMARY KEY (role_name, region_id)
);

-- Sample entitlements
INSERT INTO region_entitlements VALUES
  ('FINANCE_ADMIN', 'ALL', 'full'),
  ('BRANCH_NORTHEAST', 'REGION_NE', 'full'),
  ('BRANCH_SOUTHEAST', 'REGION_SE', 'full'),
  ('BRANCH_MIDWEST', 'REGION_MW', 'full'),
  ('BRANCH_WEST', 'REGION_W', 'full'),
  ('REGIONAL_VP_EAST', 'REGION_NE', 'full'),
  ('REGIONAL_VP_EAST', 'REGION_SE', 'full'),
  ('REGIONAL_VP_WEST', 'REGION_MW', 'full'),
  ('REGIONAL_VP_WEST', 'REGION_W', 'full');
```

## Test Roles

```sql
-- Create roles
CREATE ROLE IF NOT EXISTS FINANCE_ADMIN;
CREATE ROLE IF NOT EXISTS BRANCH_NORTHEAST;
CREATE ROLE IF NOT EXISTS BRANCH_SOUTHEAST;
CREATE ROLE IF NOT EXISTS BRANCH_MIDWEST;
CREATE ROLE IF NOT EXISTS BRANCH_WEST;
CREATE ROLE IF NOT EXISTS REGIONAL_VP_EAST;
CREATE ROLE IF NOT EXISTS REGIONAL_VP_WEST;

-- Grant access
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE FINANCE_ADMIN;
GRANT USAGE ON SCHEMA RAP_DEMO.FINANCE TO ROLE FINANCE_ADMIN;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.FINANCE TO ROLE FINANCE_ADMIN;
-- Repeat for other roles...
```

## RAP Definitions

**IMPORTANT - Demo vs Production:**
- For demos (all roles granted to same user): Use `CURRENT_ROLE() = 'ROLE_NAME'`
- `IS_ROLE_IN_SESSION()` returns TRUE for any role the user *has*, not just the active role

### Role-Based RAP

```sql
-- Use distinct argument name (region_id_arg) to avoid reference confusion
CREATE OR REPLACE ROW ACCESS POLICY finance_region_rap
  AS (region_id_arg STRING) RETURNS BOOLEAN ->
    -- For demos: check entitlements only (works with any role configuration)
    EXISTS (
      SELECT 1 FROM region_entitlements e
      WHERE e.role_name = CURRENT_ROLE()
        AND (e.region_id = region_id_arg 
             OR e.region_id = 'ALL')
    );
```

### Session Variable RAP

```sql
CREATE OR REPLACE ROW ACCESS POLICY finance_session_rap
  AS (region_id STRING) RETURNS BOOLEAN ->
    GETVARIABLE('current_region') IS NOT NULL
    AND region_id = GETVARIABLE('current_region');
```

### Memoizable Function RAP (Performance)

```sql
CREATE OR REPLACE FUNCTION allowed_regions()
  RETURNS ARRAY
  MEMOIZABLE
AS $$
  SELECT ARRAY_AGG(region_id)
  FROM region_entitlements
  WHERE role_name = CURRENT_ROLE()
$$;

CREATE OR REPLACE ROW ACCESS POLICY finance_memoized_rap
  AS (region_id STRING) RETURNS BOOLEAN ->
    IS_ROLE_IN_SESSION('FINANCE_ADMIN')
    OR ARRAY_CONTAINS(region_id::VARIANT, allowed_regions());
```

## DDM Policies

```sql
-- Mask SSN
CREATE OR REPLACE MASKING POLICY finance_mask_ssn 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('FINANCE_ADMIN') THEN val
      ELSE 'XXX-XX-' || RIGHT(val, 4)
    END;

-- Mask Account Number
CREATE OR REPLACE MASKING POLICY finance_mask_account_num 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('FINANCE_ADMIN') THEN val
      ELSE '****' || RIGHT(val, 4)
    END;

-- Mask Balance (show ranges for non-admin)
CREATE OR REPLACE MASKING POLICY finance_mask_balance 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('FINANCE_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('RELATIONSHIP_MANAGER') THEN ROUND(val, -3)
      ELSE NULL
    END;

-- Apply masking
ALTER TABLE customers MODIFY COLUMN ssn SET MASKING POLICY finance_mask_ssn;
ALTER TABLE accounts MODIFY COLUMN account_number SET MASKING POLICY finance_mask_account_num;
ALTER TABLE accounts MODIFY COLUMN balance SET MASKING POLICY finance_mask_balance;
```

## Sample Data Generation

### Small Scale (~1,000 rows)

```sql
-- Generate customers
INSERT INTO customers
SELECT 
  'CUST_' || LPAD(SEQ4()::STRING, 6, '0') AS customer_id,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'REGION_NE'
    WHEN 1 THEN 'REGION_SE'
    WHEN 2 THEN 'REGION_MW'
    ELSE 'REGION_W'
  END AS region_id,
  'FirstName_' || SEQ4() AS first_name,
  'LastName_' || SEQ4() AS last_name,
  LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(10, 99, RANDOM())::STRING, 2, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS ssn,
  'customer' || SEQ4() || '@email.com' AS email,
  '555-' || LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS phone,
  SEQ4() || ' Financial Blvd, City, ST 12345' AS address,
  CASE MOD(SEQ4(), 3)
    WHEN 0 THEN 'RETAIL'
    WHEN 1 THEN 'COMMERCIAL'
    ELSE 'WEALTH'
  END AS customer_segment,
  'RM_' || LPAD(UNIFORM(1, 20, RANDOM())::STRING, 3, '0') AS relationship_manager,
  CURRENT_TIMESTAMP() AS created_at
FROM TABLE(GENERATOR(ROWCOUNT => 1000));

-- Generate accounts
INSERT INTO accounts
SELECT 
  'ACCT_' || LPAD(SEQ4()::STRING, 8, '0') AS account_id,
  'CUST_' || LPAD(MOD(SEQ4(), 1000)::STRING, 6, '0') AS customer_id,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'REGION_NE'
    WHEN 1 THEN 'REGION_SE'
    WHEN 2 THEN 'REGION_MW'
    ELSE 'REGION_W'
  END AS region_id,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'CHECKING'
    WHEN 1 THEN 'SAVINGS'
    WHEN 2 THEN 'INVESTMENT'
    ELSE 'LOAN'
  END AS account_type,
  LPAD(UNIFORM(1000000000, 9999999999, RANDOM())::STRING, 10, '0') AS account_number,
  ROUND(UNIFORM(100, 500000, RANDOM()), 2) AS balance,
  CASE WHEN MOD(SEQ4(), 4) = 3 THEN ROUND(UNIFORM(10000, 100000, RANDOM()), 2) ELSE NULL END AS credit_limit,
  CASE MOD(SEQ4(), 10) WHEN 0 THEN 'CLOSED' ELSE 'ACTIVE' END AS status,
  DATEADD('DAY', -UNIFORM(30, 3650, RANDOM()), CURRENT_DATE()) AS opened_date
FROM TABLE(GENERATOR(ROWCOUNT => 2500));

-- Generate transactions
INSERT INTO transactions
SELECT 
  'TXN_' || LPAD(SEQ4()::STRING, 10, '0') AS transaction_id,
  'ACCT_' || LPAD(MOD(SEQ4(), 2500)::STRING, 8, '0') AS account_id,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'REGION_NE'
    WHEN 1 THEN 'REGION_SE'
    WHEN 2 THEN 'REGION_MW'
    ELSE 'REGION_W'
  END AS region_id,
  DATEADD('MINUTE', -UNIFORM(0, 525600, RANDOM()), CURRENT_TIMESTAMP()) AS transaction_date,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'DEPOSIT'
    WHEN 1 THEN 'WITHDRAWAL'
    WHEN 2 THEN 'TRANSFER'
    ELSE 'PAYMENT'
  END AS transaction_type,
  ROUND(UNIFORM(10, 5000, RANDOM()), 2) AS amount,
  CASE MOD(SEQ4(), 6)
    WHEN 0 THEN 'Amazon'
    WHEN 1 THEN 'Walmart'
    WHEN 2 THEN 'Gas Station'
    WHEN 3 THEN 'Restaurant'
    WHEN 4 THEN 'Utility Company'
    ELSE 'Transfer'
  END AS merchant,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'SHOPPING'
    WHEN 1 THEN 'GROCERIES'
    WHEN 2 THEN 'TRANSPORTATION'
    WHEN 3 THEN 'DINING'
    ELSE 'UTILITIES'
  END AS category
FROM TABLE(GENERATOR(ROWCOUNT => 10000));
```

## Sample Questions

### Natural Language (for Semantic View)

1. "What is the total balance by region?"
2. "Show me transaction volume by category"
3. "How many accounts are in each region?"
4. "What is the average account balance by customer segment?"
5. "Show me the top 10 customers by total balance"

### SQL Queries

```sql
-- Total balance by region
SELECT region_id, 
       COUNT(*) AS account_count,
       SUM(balance) AS total_balance
FROM accounts
GROUP BY region_id
ORDER BY total_balance DESC;

-- Transaction volume by category
SELECT category,
       COUNT(*) AS transaction_count,
       SUM(amount) AS total_amount
FROM transactions
GROUP BY category
ORDER BY total_amount DESC;

-- Customers by segment
SELECT customer_segment, region_id, COUNT(*)
FROM customers
GROUP BY customer_segment, region_id
ORDER BY region_id, customer_segment;

-- Account types distribution
SELECT account_type, COUNT(*), AVG(balance)
FROM accounts
WHERE status = 'ACTIVE'
GROUP BY account_type;

-- Recent large transactions
SELECT transaction_date, transaction_type, amount, merchant
FROM transactions
WHERE amount > 1000
ORDER BY transaction_date DESC
LIMIT 20;
```

## Semantic View SQL

**IMPORTANT:** Semantic views use SQL syntax, NOT YAML. The format is:
- `table_alias.semantic_name AS sql_expression`

```sql
CREATE OR REPLACE SEMANTIC VIEW RAP_DEMO.FINANCE.FINANCE_ANALYTICS_VIEW
  TABLES (
    customers AS RAP_DEMO.FINANCE.CUSTOMERS
      PRIMARY KEY (customer_id)
      COMMENT = 'Bank customers',
    accounts AS RAP_DEMO.FINANCE.ACCOUNTS
      PRIMARY KEY (account_id)
      COMMENT = 'Customer accounts',
    transactions AS RAP_DEMO.FINANCE.TRANSACTIONS
      PRIMARY KEY (transaction_id)
      COMMENT = 'Account transactions'
  )
  RELATIONSHIPS (
    accounts(customer_id) REFERENCES customers(customer_id),
    transactions(account_id) REFERENCES accounts(account_id)
  )
  DIMENSIONS (
    accounts.region AS accounts.region_id COMMENT = 'Region (RAP filtered)',
    accounts.type AS accounts.account_type COMMENT = 'Account type',
    customers.segment AS customers.customer_segment COMMENT = 'Customer segment',
    transactions.category AS transactions.category COMMENT = 'Transaction category'
  )
  METRICS (
    accounts.total_balance AS SUM(accounts.balance) COMMENT = 'Total balance',
    accounts.account_count AS COUNT(DISTINCT accounts.account_id) COMMENT = 'Number of accounts',
    transactions.transaction_volume AS SUM(transactions.amount) COMMENT = 'Transaction volume',
    transactions.transaction_count AS COUNT(*) COMMENT = 'Number of transactions'
  )
  COMMENT = 'Finance analytics with regional RAP filtering';
```

## Cortex Agent SQL

```sql
CREATE OR REPLACE AGENT RAP_DEMO.FINANCE.FINANCE_AGENT
  COMMENT = 'Finance analytics agent'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: FinanceAnalyst
      description: "Analyzes accounts, transactions, and customer data"
tool_resources:
  FinanceAnalyst:
    semantic_view: "RAP_DEMO.FINANCE.FINANCE_ANALYTICS_VIEW"
$$;

-- Invoke via Snowsight UI (AI & ML → Agents) or REST API
```
