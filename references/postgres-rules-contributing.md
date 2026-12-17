# Postgres Best Practices - Contributor Guide

> Note: the upstream build package (`packages/postgres-best-practices-build`) is not included in this copy. The toolkit routes agents through `SKILL.md` to flat files in `references/`, including one file per rule.

This directory contains Postgres performance optimization rules optimized for AI agents and LLMs.

## Creating a New Rule

1. **Choose a section prefix** based on the category:
   - `query-` Query Performance (CRITICAL)
   - `conn-` Connection Management (CRITICAL)
   - `security-` Security & RLS (CRITICAL)
   - `schema-` Schema Design (HIGH)
   - `lock-` Concurrency & Locking (MEDIUM-HIGH)
   - `data-` Data Access Patterns (MEDIUM)
   - `monitor-` Monitoring & Diagnostics (LOW-MEDIUM)
   - `advanced-` Advanced Features (LOW)

2. **Copy the template**:
   ```bash
   cp references/postgres-rules-template.md \
     references/postgres-rule-query-your-rule-name.md
   ```

3. **Fill in the content** following the template structure and update `references/postgres-rules-index.md` if adding a new section.

## Directory Structure

```
references/
├── postgres-best-practices.md
├── postgres-rules-contributing.md       # This contributor guide
├── postgres-rules-metadata.json
├── postgres-rules-template.md
├── postgres-rules-index.md
├── postgres-rules-authoring.md
└── postgres-rule-<slug>.md              # Individual rules
```

## Rule File Structure

See `references/postgres-rules-template.md` for the complete template. Key elements:

````markdown
---
title: Clear, Action-Oriented Title
impact: CRITICAL|HIGH|MEDIUM-HIGH|MEDIUM|LOW-MEDIUM|LOW
impactDescription: Quantified benefit (e.g., "10-100x faster")
tags: relevant, keywords
---

## [Title]

[1-2 sentence explanation]

**Incorrect (description):**

```sql
-- Comment explaining what's wrong
[Bad SQL example]
```
````

**Correct (description):**

```sql
-- Comment explaining why this is better
[Good SQL example]
```

```
## Writing Guidelines

See `references/postgres-rules-authoring.md` for detailed guidelines. Key principles:

1. **Show concrete transformations** - "Change X to Y", not abstract advice
2. **Error-first structure** - Show the problem before the solution
3. **Quantify impact** - Include specific metrics (10x faster, 50% smaller)
4. **Self-contained examples** - Complete, runnable SQL
5. **Semantic naming** - Use meaningful names (users, email), not (table1, col1)

## Impact Levels

| Level | Improvement | Examples |
|-------|-------------|----------|
| CRITICAL | 10-100x | Missing indexes, connection exhaustion |
| HIGH | 5-20x | Wrong index types, poor partitioning |
| MEDIUM-HIGH | 2-5x | N+1 queries, RLS optimization |
| MEDIUM | 1.5-3x | Redundant indexes, stale statistics |
| LOW-MEDIUM | 1.2-2x | VACUUM tuning, config tweaks |
| LOW | Incremental | Advanced patterns, edge cases |
```
