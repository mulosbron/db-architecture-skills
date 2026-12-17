---
name: database-engineering-toolkit
description: "Use for database work. First choose Mode A for greenfield database design or Mode B for auditing an existing database, then route to the matching agent and focused references."
metadata:
  category: database-architecture
  triggers:
    - database selection or architecture
    - schema design or schema audit
    - PostgreSQL performance or operations
    - database migrations or backfills
    - NoSQL data modeling
    - Prisma, Drizzle, or Neon database work
---

# Database Engineering Toolkit

Use this toolkit for evidence-based database design and review. Select exactly one operating mode before routing work or loading specialist prompts.

## 1. Mode Selection (Mandatory First Step)

| Mode | Use when | Route |
|---|---|---|
| **Mode A: Greenfield Database Design** | The user is planning a new application/data layer and is not asking to audit an existing schema or production database. | [`database-design-agent`](agents/database-design-agent.md) |
| **Mode B: Existing Database Audit** | The user provides an existing repository, schema, query, migration, or database operations context to inspect. | [`database-audit-agent`](agents/database-audit-agent.md) |

A query, migration, or operations request concerning an existing application is Mode B. A new-system architecture or schema request is Mode A. If the intent is ambiguous, ask the user to choose A or B before inspecting, recommending, or dispatching an agent. Dispatch only the selected prompt; do not run both modes by default.

## Repository Layout

The repository contains `README.md`, this `SKILL.md`, and two flat Markdown directories:

- `agents/`: database architecture agent prompts.
- `references/`: flat specialist guides and PostgreSQL rules. Filenames use `module--section--filename`.

This toolkit has no bundled executable scripts or CLI tools. Its behavior is provided by agent instructions and static reference documents.

## 2. Intake and Inspect

Determine only what changes the recommendation:

- Existing database or greenfield design.
- Database engine, ORM, deployment target, and current versions when relevant.
- Read/write volume, peak load, growth expectations, and access patterns.
- Transaction and consistency needs, especially for money, inventory, or bookings.
- Availability, recovery, privacy, compliance, and operational constraints.
- Whether the user wants analysis, a design, migration steps, or code changes.

Ask only for decision-critical information the user has not already provided. For an existing project, inspect its schema, migrations, database/ORM configuration, relevant queries, and deployment setup before making claims. Never read or reproduce secret values from `.env` files. Do not connect to a live database or run database commands unless explicitly authorized.

## 3. Route to References

Load the smallest relevant set of references:

| Need | Reference |
|---|---|
| Database or ORM choice, scaling, replication, caching | [`database-architect`](references/database-architect.md) |
| Relational schema modeling or audit | [`database-design`](references/database-design.md) |
| PostgreSQL types, constraints, indexes, JSONB, partitioning | [`postgresql`](references/postgresql.md) |
| PostgreSQL query, connection, RLS, locking, or monitoring issue | [`postgres-best-practices`](references/postgres-best-practices.md), then the matching `postgres-rule-<slug>.md` |
| Live schema change, backfill, rollback, database/ORM move | [`database-migration`](references/database-migration.md) |
| Backups, roles, privileges, maintenance, destructive operations | [`database-admin`](references/database-admin.md) |
| DynamoDB, Cassandra/ScyllaDB, or MongoDB | [`nosql-expert`](references/nosql-expert.md) |
| Prisma project | [`prisma-expert`](references/prisma-expert.md) |
| Drizzle project | [`drizzle-orm-expert`](references/drizzle-orm-expert.md) |
| Neon-specific behavior | [`using-neon`](references/using-neon.md) |

For PostgreSQL best-practices authoring and source metadata, consult `postgres-rules-contributing.md`, `postgres-rules-index.md`, `postgres-rules-authoring.md`, `postgres-rules-template.md`, and `postgres-rules-metadata.json` as needed.

Mode A and Mode B use their dedicated prompts above; the specialist files in `references/` provide focused technical guidance.

## 4. Work and Report

### Existing data layer

1. Identify the actual engine, ORM, schemas, migrations, and relevant query paths from project files.
2. Report concrete findings with file paths and line references where available; order them by impact and likelihood.
3. Explain the risk and a specific remediation for each finding. Separate verified facts from assumptions and unknown runtime behavior.
4. Recommend changes without editing schema or migration files unless the user asks for implementation.

### New data-layer design

1. Compare only plausible technologies against the workload, consistency, deployment, team, and operational requirements.
2. State the selected option and the decisive trade-offs; do not default automatically to PostgreSQL or a particular ORM.
3. Provide a schema, isolation strategy, indexes, and initial migration only to the level requested and supported by the known requirements.

### Migration or operations task

Explain rollout order, locking and availability risks, backfill strategy, verification, and rollback or recovery. For live systems, prefer expand/migrate/contract and small, observable steps. Never imply that a migration is safe without checking the database engine/version and deployment context.

Dispatch only the prompt selected in Mode Selection. Do not invent results from scripts or tools: none are bundled in this repository.

## Guardrails

- Recommend changes; do not edit schema or migration files unless explicitly asked.
- Treat any database URL or environment that cannot be proven local as production.
- Before suggesting or executing `DROP`, `TRUNCATE`, broad `DELETE`, role removal, or reset operations, identify the target environment and require explicit confirmation.
- Never expose credentials in prose, examples, logs, or reports; read configuration without copying secret values.
- Keep local credentials, caches, generated output, and downloaded assets out of commits.
- Prefer reversible operations, tested backups/restores, bounded backfills, and explicit rollback plans.
- Do not draw an ERD unless asked.
- Do not assume eventual consistency is acceptable for money, inventory, bookings, or other correctness-critical flows.

## Output Contract

Match the response to the request. For audits, give evidence, impact, and remediation. For designs, give the decision, rationale, schema or model, and operational trade-offs. For migration plans, give ordered steps, checks, and recovery. Label assumptions and unverified claims; do not report a recommendation as implemented or validated unless it was actually done and checked.
