---
name: postgres-best-practices
description: "Postgres and Supabase performance rules: missing or wrong indexes, connection pooling, RLS performance, locking, pagination, N+1, vacuum. Read when a Postgres query is slow or when reviewing queries and schema for performance."
---

# Postgres Best Practices (Supabase rule set)

Thirty rule files, each with a wrong and a right SQL example. Read only the files that match the problem.

| Problem area | Rule filename pattern | Start with |
|---|---|---|
| Slow queries, index choice | `references/postgres-rule-query-*.md` | `postgres-rule-query-missing-indexes.md`, `postgres-rule-query-composite-indexes.md` |
| Too many connections, serverless | `references/postgres-rule-conn-*.md` | `postgres-rule-conn-pooling.md`, `postgres-rule-conn-limits.md` |
| Row-Level Security, privileges | `references/postgres-rule-security-*.md` | `postgres-rule-security-rls-performance.md` |
| Types, keys, FK indexes, partitioning | `references/postgres-rule-schema-*.md` | `postgres-rule-schema-foreign-key-indexes.md` |
| Deadlocks, long transactions, queues | `references/postgres-rule-lock-*.md` | `postgres-rule-lock-short-transactions.md`, `postgres-rule-lock-skip-locked.md` |
| Pagination, upsert, batch insert, N+1 | `references/postgres-rule-data-*.md` | `postgres-rule-data-pagination.md`, `postgres-rule-data-n-plus-one.md` |
| Diagnosing | `references/postgres-rule-monitor-*.md` | `postgres-rule-monitor-explain-analyze.md`, `postgres-rule-monitor-pg-stat-statements.md` |
| JSONB, full-text | `references/postgres-rule-advanced-*.md` | |

`references/postgres-rules-index.md` lists every rule with a one-line summary.

## When auditing performance

1. Ask for or run `EXPLAIN (ANALYZE, BUFFERS)` on the slow query. Do not guess from the SQL alone.
2. Check `pg_stat_statements` for the top queries by total time if available.
3. Report each finding as: query, what the plan shows, rule file that applies, concrete fix.
