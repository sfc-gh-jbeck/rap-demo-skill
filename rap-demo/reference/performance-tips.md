# RAP Performance Optimization Tips

Best practices for ensuring Row Access Policies perform well at scale.

## Overview

RAPs add overhead to every query because they're evaluated for each row. These optimizations ensure your RAP-protected tables remain performant.

---

## 1. Memoizable Functions

Cache allowed segments in a memoizable function to avoid repeated subqueries.

### Problem: Repeated Subquery Execution

```sql
-- This subquery runs for EVERY row in the table
CREATE ROW ACCESS POLICY slow_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM entitlements
      WHERE role_name = CURRENT_ROLE()
        AND segment_id = slow_rap.segment_id
    );
```

### Solution: Memoizable Function

```sql
-- Function result is cached for the session
CREATE OR REPLACE FUNCTION allowed_segments()
  RETURNS ARRAY
  MEMOIZABLE
AS $$
  SELECT ARRAY_AGG(segment_id) 
  FROM entitlements 
  WHERE role_name = CURRENT_ROLE()
$$;

-- RAP uses cached array
CREATE OR REPLACE ROW ACCESS POLICY fast_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    ARRAY_CONTAINS(segment_id::VARIANT, allowed_segments());
```

### When to Use

| Scenario | Use Memoizable? |
|----------|-----------------|
| Few segments per role (<100) | Yes |
| Static entitlements | Yes |
| High query volume | Yes |
| Dynamic entitlements (change mid-session) | No (cache won't update) |
| Very high segment cardinality (>10K) | Test both approaches |

---

## 2. Table Clustering

Cluster base tables on the segmentation column for faster RAP evaluation.

```sql
-- Add clustering on segment column
ALTER TABLE sales_data CLUSTER BY (region_id);

-- Verify clustering
SELECT SYSTEM$CLUSTERING_INFORMATION('sales_data', '(region_id)');
```

### Benefits

- Micro-partitions are organized by segment
- RAP filtering can skip entire partitions
- Dramatic improvement for selective queries

### When to Cluster

| Table Size | Segments | Recommendation |
|------------|----------|----------------|
| <1M rows | Any | Optional |
| 1M-100M rows | >10 | Recommended |
| >100M rows | Any | Strongly recommended |

---

## 3. Entitlements Table Optimization

### Add Primary Key/Unique Constraint

```sql
CREATE TABLE entitlements (
  role_name STRING NOT NULL,
  segment_id STRING NOT NULL,
  PRIMARY KEY (role_name, segment_id)
);
```

### Add Index-like Clustering

```sql
ALTER TABLE entitlements CLUSTER BY (role_name);
```

### Keep Entitlements Table Small

```sql
-- Regularly clean up stale entitlements
DELETE FROM entitlements 
WHERE role_name NOT IN (SELECT name FROM SNOWFLAKE.ACCOUNT_USAGE.ROLES);
```

---

## 4. Simple Policy Expressions

### Avoid Complex Nested Subqueries

```sql
-- SLOW: Multiple nested EXISTS
CREATE ROW ACCESS POLICY complex_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM level1
      WHERE role = CURRENT_ROLE()
        AND EXISTS (
          SELECT 1 FROM level2
          WHERE parent_id = level1.id
            AND segment_id = complex_rap.segment_id
        )
    );

-- FASTER: Pre-compute in memoizable function or flatten structure
CREATE FUNCTION allowed_segments_v2()
  RETURNS ARRAY
  MEMOIZABLE
AS $$
  SELECT ARRAY_AGG(DISTINCT l2.segment_id)
  FROM level1 l1
  JOIN level2 l2 ON l1.id = l2.parent_id
  WHERE l1.role = CURRENT_ROLE()
$$;

CREATE ROW ACCESS POLICY simple_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    ARRAY_CONTAINS(segment_id::VARIANT, allowed_segments_v2());
```

### Use Direct Role Checks When Possible

```sql
-- FASTEST: Direct role check (no table lookup)
CREATE ROW ACCESS POLICY direct_rap
  AS (segment_id STRING) RETURNS BOOLEAN ->
    (CURRENT_ROLE() = 'ADMIN')
    OR (CURRENT_ROLE() = 'EAST_TEAM' AND segment_id = 'EAST')
    OR (CURRENT_ROLE() = 'WEST_TEAM' AND segment_id = 'WEST');
```

---

## 5. Avoid Dynamic Tables with Complex RAPs

Dynamic Tables with RAPs that use subqueries are forced into FULL refresh mode.

```sql
-- This forces FULL refresh (expensive)
CREATE DYNAMIC TABLE dt_sales
  TARGET_LAG = '1 hour'
  WAREHOUSE = wh
AS
SELECT * FROM sales_data;  -- Has RAP with EXISTS subquery
```

### Workaround

1. Materialize entitlements into the dynamic table
2. Use simpler RAP on the dynamic table
3. Or avoid Dynamic Tables for RAP-protected data

---

## 6. Query Patterns

### Filter Early

```sql
-- GOOD: Filter on segment column early
SELECT * FROM large_table
WHERE region_id = 'EAST'  -- Helps RAP evaluation
  AND sale_date > '2024-01-01';

-- LESS OPTIMAL: Late filtering
SELECT * FROM large_table
WHERE sale_date > '2024-01-01';  -- RAP must check all rows first
```

### Avoid SELECT *

```sql
-- GOOD: Select specific columns
SELECT sale_id, amount, sale_date
FROM sales_data
WHERE region_id = 'EAST';

-- LESS OPTIMAL: Select all columns
SELECT * FROM sales_data
WHERE region_id = 'EAST';
```

---

## 7. Monitoring RAP Performance

### Check Query Profile

```sql
-- Run your query
SELECT * FROM rap_protected_table WHERE ...;

-- Check query profile for RAP evaluation time
-- Look for "Row Access Policy" in the query profile
```

### Query History Analysis

```sql
SELECT 
  query_id,
  query_text,
  total_elapsed_time,
  rows_produced,
  partitions_scanned,
  partitions_total
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE query_text ILIKE '%rap_protected_table%'
  AND start_time > DATEADD('day', -7, CURRENT_TIMESTAMP())
ORDER BY total_elapsed_time DESC
LIMIT 20;
```

### Compare With/Without RAP

```sql
-- Temporarily remove RAP to baseline
ALTER TABLE my_table DROP ROW ACCESS POLICY my_rap;

-- Run query and note time
SELECT COUNT(*) FROM my_table WHERE region_id = 'EAST';

-- Re-add RAP
ALTER TABLE my_table ADD ROW ACCESS POLICY my_rap ON (region_id);

-- Run same query and compare
SELECT COUNT(*) FROM my_table WHERE region_id = 'EAST';
```

---

## 8. Scaling Recommendations

### Small Scale (<1M rows, <10 segments)

- Simple EXISTS-based RAP is fine
- No special optimization needed

### Medium Scale (1M-100M rows, 10-100 segments)

- Use memoizable functions
- Cluster on segment column
- Index entitlements table

### Large Scale (>100M rows, >100 segments)

- Memoizable functions required
- Clustering required
- Consider partitioning data
- Monitor query performance regularly
- Consider caching query results at application layer

### Enterprise Scale (>1B rows, >1000 segments)

- All above optimizations
- Consider segment-specific materialized views
- Evaluate if RAP is the right solution vs. separate tables/schemas
- Work with Snowflake support for tuning

---

## 9. Common Performance Anti-Patterns

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| RAP with `OR` conditions joining large tables | Full table scans | Use UNION ALL of simpler RAPs |
| Entitlements table with millions of rows | Slow lookups | Aggregate to role level, use memoizable |
| RAP on every table in a complex join | Multiplicative overhead | Apply RAP only to source tables |
| Dynamic entitlements updated frequently | Memoizable cache stale | Use time-bounded caching or direct checks |
| RAP with UDF calls | UDF overhead per row | Inline logic or memoizable |

---

## 10. Testing at Scale

### Generate Test Data

```sql
-- Generate large test dataset
INSERT INTO test_table
SELECT 
  SEQ4() AS id,
  'SEGMENT_' || MOD(SEQ4(), 100) AS segment_id,  -- 100 segments
  RANDOM() * 1000 AS amount,
  DATEADD('day', -MOD(SEQ4(), 365), CURRENT_DATE()) AS date
FROM TABLE(GENERATOR(ROWCOUNT => 10000000));  -- 10M rows
```

### Benchmark Queries

```sql
-- Time query with RAP
SELECT 
  segment_id,
  COUNT(*),
  SUM(amount)
FROM test_table
WHERE date > '2024-01-01'
GROUP BY segment_id;

-- Note: Check query profile for RAP evaluation time
```

---

## Summary Checklist

- [ ] Use memoizable functions for repeated lookups
- [ ] Cluster tables on segment columns
- [ ] Keep entitlements table small and indexed
- [ ] Use simple policy expressions
- [ ] Avoid Dynamic Tables with complex RAPs
- [ ] Filter on segment column early in queries
- [ ] Monitor query performance regularly
- [ ] Test at expected scale before production
