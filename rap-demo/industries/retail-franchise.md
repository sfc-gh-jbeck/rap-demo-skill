# Retail/Franchise RAP Demo

Franchise location data with store-based access control.

## Data Model

| Table | Description | Segmentation |
|-------|-------------|--------------|
| `stores` | Store/franchise locations | `store_id` |
| `sales` | Transaction data | `store_id` |
| `inventory` | Product inventory | `store_id` |
| `employees` | Store employees | `store_id` |

## Schema Definition

```sql
-- Stores table
CREATE OR REPLACE TABLE stores (
  store_id STRING NOT NULL,
  store_name STRING,
  region STRING,
  district STRING,
  address STRING,
  city STRING,
  state STRING,
  zip STRING,
  store_type STRING,        -- FLAGSHIP, STANDARD, OUTLET
  square_footage INT,
  opened_date DATE,
  PRIMARY KEY (store_id)
);

-- Sales table
CREATE OR REPLACE TABLE sales (
  sale_id STRING NOT NULL,
  store_id STRING NOT NULL,
  transaction_date TIMESTAMP,
  product_id STRING,
  product_name STRING,
  category STRING,
  quantity INT,
  unit_price NUMBER(10,2),
  total_amount NUMBER(10,2),
  payment_method STRING,
  customer_id STRING,
  PRIMARY KEY (sale_id)
);

-- Inventory table
CREATE OR REPLACE TABLE inventory (
  inventory_id STRING NOT NULL,
  store_id STRING NOT NULL,
  product_id STRING,
  product_name STRING,
  category STRING,
  quantity_on_hand INT,
  reorder_point INT,
  last_restocked DATE,
  PRIMARY KEY (inventory_id)
);

-- Employees table
CREATE OR REPLACE TABLE employees (
  employee_id STRING NOT NULL,
  store_id STRING NOT NULL,
  first_name STRING,
  last_name STRING,
  email STRING,             -- Sensitive: mask with DDM
  phone STRING,
  role STRING,              -- MANAGER, ASSOCIATE, CASHIER
  hire_date DATE,
  hourly_rate NUMBER(6,2),  -- Sensitive: mask with DDM
  PRIMARY KEY (employee_id)
);
```

## Entitlements Structure

```sql
-- Store entitlements
CREATE OR REPLACE TABLE store_entitlements (
  role_name STRING NOT NULL,
  store_id STRING NOT NULL,
  PRIMARY KEY (role_name, store_id)
);

-- Sample entitlements (hierarchical)
INSERT INTO store_entitlements VALUES
  ('RETAIL_ADMIN', 'ALL'),
  -- District managers see multiple stores
  ('DISTRICT_NORTH', 'STORE_001'),
  ('DISTRICT_NORTH', 'STORE_002'),
  ('DISTRICT_NORTH', 'STORE_003'),
  ('DISTRICT_SOUTH', 'STORE_004'),
  ('DISTRICT_SOUTH', 'STORE_005'),
  -- Store managers see single store
  ('MANAGER_STORE_001', 'STORE_001'),
  ('MANAGER_STORE_002', 'STORE_002'),
  ('MANAGER_STORE_003', 'STORE_003'),
  ('MANAGER_STORE_004', 'STORE_004'),
  ('MANAGER_STORE_005', 'STORE_005');
```

## Test Roles

```sql
-- Create roles
CREATE ROLE IF NOT EXISTS RETAIL_ADMIN;
CREATE ROLE IF NOT EXISTS DISTRICT_NORTH;
CREATE ROLE IF NOT EXISTS DISTRICT_SOUTH;
CREATE ROLE IF NOT EXISTS MANAGER_STORE_001;
CREATE ROLE IF NOT EXISTS MANAGER_STORE_002;
CREATE ROLE IF NOT EXISTS MANAGER_STORE_003;
CREATE ROLE IF NOT EXISTS MANAGER_STORE_004;
CREATE ROLE IF NOT EXISTS MANAGER_STORE_005;

-- Grant access
GRANT USAGE ON DATABASE RAP_DEMO TO ROLE RETAIL_ADMIN;
GRANT USAGE ON SCHEMA RAP_DEMO.RETAIL TO ROLE RETAIL_ADMIN;
GRANT SELECT ON ALL TABLES IN SCHEMA RAP_DEMO.RETAIL TO ROLE RETAIL_ADMIN;
-- Repeat for other roles...
```

## RAP Definitions

**IMPORTANT - Demo vs Production:**
- For demos (all roles granted to same user): Use `CURRENT_ROLE() = 'ROLE_NAME'`
- `IS_ROLE_IN_SESSION()` returns TRUE for any role the user *has*, not just the active role

### Role-Based RAP

```sql
-- Use distinct argument name (store_id_arg) to avoid reference confusion
CREATE OR REPLACE ROW ACCESS POLICY retail_store_rap
  AS (store_id_arg STRING) RETURNS BOOLEAN ->
    -- For demos: check entitlements only (works with any role configuration)
    EXISTS (
      SELECT 1 FROM store_entitlements e
      WHERE e.role_name = CURRENT_ROLE()
        AND (e.store_id = store_id_arg 
             OR e.store_id = 'ALL')
    );
```

### Session Variable RAP

```sql
CREATE OR REPLACE ROW ACCESS POLICY retail_session_rap
  AS (store_id STRING) RETURNS BOOLEAN ->
    GETVARIABLE('current_store') IS NOT NULL
    AND store_id = GETVARIABLE('current_store');
```

### Hierarchical RAP (District → Store)

```sql
CREATE OR REPLACE ROW ACCESS POLICY retail_hierarchical_rap
  AS (store_id STRING) RETURNS BOOLEAN ->
    -- Admin level
    IS_ROLE_IN_SESSION('RETAIL_ADMIN')
    OR
    -- District level (manager sees multiple stores)
    (CURRENT_ROLE() LIKE 'DISTRICT%' AND EXISTS (
      SELECT 1 FROM store_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND store_id = retail_hierarchical_rap.store_id
    ))
    OR
    -- Store level (manager sees single store)
    (CURRENT_ROLE() LIKE 'MANAGER_STORE%' AND EXISTS (
      SELECT 1 FROM store_entitlements
      WHERE role_name = CURRENT_ROLE()
        AND store_id = retail_hierarchical_rap.store_id
    ));
```

## DDM Policies

```sql
-- Mask Employee Email
CREATE OR REPLACE MASKING POLICY retail_mask_email 
  AS (val STRING) RETURNS STRING ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('RETAIL_ADMIN') THEN val
      WHEN CURRENT_ROLE() LIKE 'DISTRICT%' THEN val
      ELSE LEFT(val, 1) || '***@' || SPLIT_PART(val, '@', 2)
    END;

-- Mask Hourly Rate
CREATE OR REPLACE MASKING POLICY retail_mask_rate 
  AS (val NUMBER) RETURNS NUMBER ->
    CASE 
      WHEN IS_ROLE_IN_SESSION('RETAIL_ADMIN') THEN val
      WHEN IS_ROLE_IN_SESSION('HR_MANAGER') THEN val
      ELSE NULL
    END;

-- Apply masking
ALTER TABLE employees MODIFY COLUMN email SET MASKING POLICY retail_mask_email;
ALTER TABLE employees MODIFY COLUMN hourly_rate SET MASKING POLICY retail_mask_rate;
```

## Sample Data Generation

### Small Scale (~1,000 rows)

```sql
-- Generate stores
INSERT INTO stores
SELECT 
  'STORE_' || LPAD(SEQ4()::STRING, 3, '0') AS store_id,
  'Store #' || SEQ4() AS store_name,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'NORTHEAST'
    WHEN 1 THEN 'SOUTHEAST'
    WHEN 2 THEN 'MIDWEST'
    ELSE 'WEST'
  END AS region,
  CASE MOD(SEQ4(), 2) WHEN 0 THEN 'NORTH' ELSE 'SOUTH' END AS district,
  SEQ4() || ' Retail Way' AS address,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'New York'
    WHEN 1 THEN 'Atlanta'
    WHEN 2 THEN 'Chicago'
    WHEN 3 THEN 'Los Angeles'
    ELSE 'Seattle'
  END AS city,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'NY'
    WHEN 1 THEN 'GA'
    WHEN 2 THEN 'IL'
    WHEN 3 THEN 'CA'
    ELSE 'WA'
  END AS state,
  LPAD(UNIFORM(10000, 99999, RANDOM())::STRING, 5, '0') AS zip,
  CASE MOD(SEQ4(), 3)
    WHEN 0 THEN 'FLAGSHIP'
    WHEN 1 THEN 'STANDARD'
    ELSE 'OUTLET'
  END AS store_type,
  UNIFORM(5000, 50000, RANDOM()) AS square_footage,
  DATEADD('DAY', -UNIFORM(365, 3650, RANDOM()), CURRENT_DATE()) AS opened_date
FROM TABLE(GENERATOR(ROWCOUNT => 20));

-- Generate sales
INSERT INTO sales
SELECT 
  'SALE_' || LPAD(SEQ4()::STRING, 10, '0') AS sale_id,
  'STORE_' || LPAD(MOD(SEQ4(), 20)::STRING, 3, '0') AS store_id,
  DATEADD('MINUTE', -UNIFORM(0, 525600, RANDOM()), CURRENT_TIMESTAMP()) AS transaction_date,
  'PROD_' || LPAD(UNIFORM(1, 500, RANDOM())::STRING, 4, '0') AS product_id,
  CASE MOD(SEQ4(), 10)
    WHEN 0 THEN 'T-Shirt'
    WHEN 1 THEN 'Jeans'
    WHEN 2 THEN 'Sneakers'
    WHEN 3 THEN 'Jacket'
    WHEN 4 THEN 'Hat'
    WHEN 5 THEN 'Socks'
    WHEN 6 THEN 'Dress'
    WHEN 7 THEN 'Shorts'
    WHEN 8 THEN 'Sweater'
    ELSE 'Accessories'
  END AS product_name,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'APPAREL'
    WHEN 1 THEN 'FOOTWEAR'
    WHEN 2 THEN 'ACCESSORIES'
    WHEN 3 THEN 'OUTERWEAR'
    ELSE 'BASICS'
  END AS category,
  UNIFORM(1, 5, RANDOM()) AS quantity,
  ROUND(UNIFORM(10, 200, RANDOM()), 2) AS unit_price,
  ROUND(UNIFORM(10, 500, RANDOM()), 2) AS total_amount,
  CASE MOD(SEQ4(), 4)
    WHEN 0 THEN 'CASH'
    WHEN 1 THEN 'CREDIT'
    WHEN 2 THEN 'DEBIT'
    ELSE 'MOBILE'
  END AS payment_method,
  'CUST_' || LPAD(UNIFORM(1, 5000, RANDOM())::STRING, 6, '0') AS customer_id
FROM TABLE(GENERATOR(ROWCOUNT => 10000));

-- Generate inventory
INSERT INTO inventory
SELECT 
  'INV_' || LPAD(SEQ4()::STRING, 8, '0') AS inventory_id,
  'STORE_' || LPAD(MOD(SEQ4(), 20)::STRING, 3, '0') AS store_id,
  'PROD_' || LPAD(MOD(SEQ4(), 500)::STRING, 4, '0') AS product_id,
  CASE MOD(SEQ4(), 10)
    WHEN 0 THEN 'T-Shirt'
    WHEN 1 THEN 'Jeans'
    WHEN 2 THEN 'Sneakers'
    WHEN 3 THEN 'Jacket'
    WHEN 4 THEN 'Hat'
    WHEN 5 THEN 'Socks'
    WHEN 6 THEN 'Dress'
    WHEN 7 THEN 'Shorts'
    WHEN 8 THEN 'Sweater'
    ELSE 'Accessories'
  END AS product_name,
  CASE MOD(SEQ4(), 5)
    WHEN 0 THEN 'APPAREL'
    WHEN 1 THEN 'FOOTWEAR'
    WHEN 2 THEN 'ACCESSORIES'
    WHEN 3 THEN 'OUTERWEAR'
    ELSE 'BASICS'
  END AS category,
  UNIFORM(0, 200, RANDOM()) AS quantity_on_hand,
  UNIFORM(10, 50, RANDOM()) AS reorder_point,
  DATEADD('DAY', -UNIFORM(0, 30, RANDOM()), CURRENT_DATE()) AS last_restocked
FROM TABLE(GENERATOR(ROWCOUNT => 2000));

-- Generate employees
INSERT INTO employees
SELECT 
  'EMP_' || LPAD(SEQ4()::STRING, 6, '0') AS employee_id,
  'STORE_' || LPAD(MOD(SEQ4(), 20)::STRING, 3, '0') AS store_id,
  'FirstName_' || SEQ4() AS first_name,
  'LastName_' || SEQ4() AS last_name,
  'employee' || SEQ4() || '@retail.com' AS email,
  '555-' || LPAD(UNIFORM(100, 999, RANDOM())::STRING, 3, '0') || '-' ||
    LPAD(UNIFORM(1000, 9999, RANDOM())::STRING, 4, '0') AS phone,
  CASE MOD(SEQ4(), 10)
    WHEN 0 THEN 'MANAGER'
    WHEN 1 THEN 'MANAGER'
    ELSE CASE MOD(SEQ4(), 2) WHEN 0 THEN 'ASSOCIATE' ELSE 'CASHIER' END
  END AS role,
  DATEADD('DAY', -UNIFORM(30, 1825, RANDOM()), CURRENT_DATE()) AS hire_date,
  ROUND(UNIFORM(12, 35, RANDOM()), 2) AS hourly_rate
FROM TABLE(GENERATOR(ROWCOUNT => 200));
```

## Sample Questions

### Natural Language (for Semantic View)

1. "What are total sales by store?"
2. "Which products are selling best?"
3. "Show me low inventory items"
4. "What is the sales trend this month?"
5. "How many employees work at each store?"

### SQL Queries

```sql
-- Total sales by store
SELECT store_id,
       COUNT(*) AS transaction_count,
       SUM(total_amount) AS total_sales
FROM sales
GROUP BY store_id
ORDER BY total_sales DESC;

-- Top selling products
SELECT product_name, category,
       SUM(quantity) AS units_sold,
       SUM(total_amount) AS revenue
FROM sales
GROUP BY product_name, category
ORDER BY revenue DESC
LIMIT 10;

-- Low inventory items
SELECT store_id, product_name, quantity_on_hand, reorder_point
FROM inventory
WHERE quantity_on_hand < reorder_point
ORDER BY quantity_on_hand;

-- Sales by payment method
SELECT payment_method,
       COUNT(*) AS transactions,
       SUM(total_amount) AS total
FROM sales
GROUP BY payment_method;

-- Employee count by store
SELECT store_id, role, COUNT(*) AS employee_count
FROM employees
GROUP BY store_id, role
ORDER BY store_id, role;
```

## Semantic View SQL

**IMPORTANT:** Semantic views use SQL syntax, NOT YAML. The format is:
- `table_alias.semantic_name AS sql_expression`

```sql
CREATE OR REPLACE SEMANTIC VIEW RAP_DEMO.RETAIL.RETAIL_ANALYTICS_VIEW
  TABLES (
    sales AS RAP_DEMO.RETAIL.SALES
      PRIMARY KEY (sale_id)
      COMMENT = 'Sales transactions',
    stores AS RAP_DEMO.RETAIL.STORES
      PRIMARY KEY (store_id)
      COMMENT = 'Store locations'
  )
  RELATIONSHIPS (
    sales(store_id) REFERENCES stores(store_id)
  )
  DIMENSIONS (
    sales.store AS sales.store_id COMMENT = 'Store identifier (RAP filtered)',
    sales.product AS sales.product_name COMMENT = 'Product name',
    sales.category AS sales.category COMMENT = 'Product category',
    sales.payment AS sales.payment_method COMMENT = 'Payment type',
    stores.name AS stores.store_name COMMENT = 'Store display name',
    stores.region AS stores.region COMMENT = 'Geographic region',
    stores.district AS stores.district COMMENT = 'District'
  )
  METRICS (
    sales.total_sales AS SUM(sales.total_amount) COMMENT = 'Total sales revenue',
    sales.transaction_count AS COUNT(*) COMMENT = 'Number of transactions',
    sales.units_sold AS SUM(sales.quantity) COMMENT = 'Total units sold'
  )
  COMMENT = 'Retail analytics with role-based RAP filtering';
```

## Cortex Agent SQL

```sql
-- Create agent (NOT "CREATE CORTEX AGENT")
CREATE OR REPLACE AGENT RAP_DEMO.RETAIL.RETAIL_AGENT
  COMMENT = 'Retail analytics agent'
  FROM SPECIFICATION $$
models:
  orchestration: claude-4-sonnet
tools:
  - tool_spec:
      type: cortex_analyst_text_to_sql
      name: RetailAnalyst
      description: "Analyzes retail sales and store data"
tool_resources:
  RetailAnalyst:
    semantic_view: "RAP_DEMO.RETAIL.RETAIL_ANALYTICS_VIEW"
$$;

-- Invoke via Snowsight UI (AI & ML → Agents) or REST API
-- There is NO SQL function to invoke agents
```
