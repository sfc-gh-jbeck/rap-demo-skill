# Row Access Policy Demo Skill for Snowflake

Set up multi-tenant Row Access Policy (RAP) demonstrations with industry-specific dummy data, optional semantic view integration, and Streamlit visualization.

## Overview

A comprehensive skill for creating RAP demos that showcase data isolation patterns:

| Skill | Purpose |
|-------|---------|
| `rap-demo` | Complete RAP demo workflow - industry data, policies, semantic views, Streamlit apps |

## Trigger Words

The skill is triggered by mentions of:

| Category | Trigger Words |
|----------|---------------|
| **Security** | row access policy, RAP, data isolation, multi-tenant, tenant isolation, data segmentation |
| **Patterns** | entitlement, mapping table, role-based access, user-based access, memoizable function |
| **Context** | CURRENT_ROLE, CURRENT_USER, session variable, GETVARIABLE |
| **Cortex** | semantic view RAP, multi-tenant semantic view |
| **Industries** | healthcare data, patient data, franchise data, regional data, SaaS multi-tenant |
| **Demo** | RAP demo, security demo, isolation demo |

## Directory Structure

```
skills/
└── rap-demo/
    ├── SKILL.md                    # Main skill (entry point)
    ├── reference/
    │   ├── rap-patterns.md         # RAP SQL patterns & templates
    │   ├── ddm-patterns.md         # DDM (masking) patterns
    │   ├── semantic-view-integration.md  # Semantic views + RAP
    │   └── performance-tips.md     # Memoization, clustering
    ├── industries/
    │   ├── healthcare.md           # HIPAA patient data
    │   ├── finance.md              # Regional branch data
    │   ├── saas.md                 # Multi-tenant application
    │   ├── retail-franchise.md     # Franchise/location data
    │   └── insurance.md            # Agent/policyholder data
    └── streamlit/
        ├── app-template.md         # Streamlit app generation guide
        └── sample-queries.md       # Industry-specific sample queries
```

## RAP Patterns Supported

| Pattern | Context Function | Use Case |
|---------|------------------|----------|
| Role-based | `CURRENT_ROLE()` | Static role→segment mapping |
| User-based | `CURRENT_USER()` | Per-user entitlements |
| Hierarchical | `IS_ROLE_IN_SESSION()` | Executive override |
| Session variable | `GETVARIABLE()` | Dynamic tenant context |
| Memoizable | Custom function | High cardinality optimization |

## Workflow Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         RAP DEMO SKILL WORKFLOW                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. Select Industry ──→ Healthcare, Finance, SaaS, Retail, Insurance       │
│          ↓                                                                  │
│   2. Choose RAP Pattern ──→ Role/User/Session Variable/Hierarchical         │
│          ↓                                                                  │
│   3. Configure Scale ──→ Small (demo) / Medium (POC) / Large (realistic)    │
│          ↓                                                                  │
│   4. Create Infrastructure ──→ Tables, Entitlements, Roles                  │
│          ↓                                                                  │
│   5. Apply RAP & DDM ──→ Row policies, optional column masking              │
│          ↓                                                                  │
│   6. Semantic View? ──→ If session vars: recommended                        │
│          │               If role/user: optional with Cortex Agent           │
│          ↓                                                                  │
│   7. Streamlit App? ──→ Two-panel comparison (admin vs restricted)          │
│          │               NL queries (semantic view) or SQL (direct)         │
│          ↓                                                                  │
│   8. Generate Demo Script ──→ Comparison queries, presentation ready        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Quick Start Examples

### Role-Based RAP
```sql
CREATE ROW ACCESS POLICY region_rap
  AS (region_id STRING) RETURNS BOOLEAN ->
    EXISTS (
      SELECT 1 FROM entitlements
      WHERE role_name = CURRENT_ROLE()
        AND region_id = region_rap.region_id
    );
```

### Session Variable RAP (for Semantic Views)
```sql
CREATE ROW ACCESS POLICY tenant_rap
  AS (tenant_id STRING) RETURNS BOOLEAN ->
    tenant_id = GETVARIABLE('current_tenant');
```

## Streamlit App Features

The generated Streamlit app provides:

- **Admin Panel**: Full data access with administrative credentials
- **Restricted Panel**: RAP-filtered view showing data isolation
- **Query Interface**: Natural language (with semantic view) or SQL input
- **Sample Questions**: Pre-built queries relevant to the selected industry
- **Side-by-Side Comparison**: Visual demonstration of row filtering

## Documentation

- [RAP Patterns Reference](rap-demo/reference/rap-patterns.md)
- [DDM Patterns Reference](rap-demo/reference/ddm-patterns.md)
- [Semantic View Integration](rap-demo/reference/semantic-view-integration.md)
- [Performance Tips](rap-demo/reference/performance-tips.md)
