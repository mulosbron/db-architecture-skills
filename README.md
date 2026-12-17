# Database Engineering Toolkit

Specialized AI-agent guidance for database selection, schema design, PostgreSQL performance, safe migrations, administration, NoSQL modeling, and ORM/provider-specific work.

## Repository Layout

```text
database-engineering-toolkit/
├── README.md
├── SKILL.md
├── agents/       # Database architecture agent prompts
└── references/   # Flat specialist guides, Postgres rules, and metadata
```

Reference files are flat and use `module--section--filename` names. There are no bundled executable scripts or CLI tools in this toolkit; the package consists of agent instructions and Markdown/metadata references.

## Start Here

Read [`SKILL.md`](SKILL.md) for intake, routing, safety boundaries, and the output contract. The central workflow asks only for missing decision-critical information, inspects relevant project files, then loads the smallest set of specialist references needed.

Install the toolkit in an agent skills directory so the root `SKILL.md` is discoverable. For example:

```bash
mkdir -p ~/.agents/skills/database-engineering-toolkit
cp -R README.md SKILL.md agents references ~/.agents/skills/database-engineering-toolkit/
```

## Operating Modes

Choose exactly one mode before routing the request:

| Mode | Use for | Agent prompt |
|---|---|---|
| **A: Greenfield database design** | Selecting a database/ORM and designing a new application's data layer. | [`database-design-agent`](agents/database-design-agent.md) |
| **B: Existing database audit** | Reviewing an existing codebase, schema, query, migration, or operations setup. | [`database-audit-agent`](agents/database-audit-agent.md) |

If the request does not make the mode clear, ask the user to choose A or B. Do not dispatch both prompts by default.

The agents must not expose secrets from `.env` files or change schemas/migrations unless explicitly asked.

## Specialist Guides

### Architecture and Schema Design

- [Database architecture](references/database-architect.md): technology and ORM selection, scaling, replication, sharding, and caching.
- [Database design](references/database-design.md): schema modeling and existing-schema audits.
- [NoSQL modeling](references/nosql-expert.md): DynamoDB, Cassandra/ScyllaDB, and MongoDB.

### PostgreSQL and Operations

- [PostgreSQL design](references/postgresql.md): types, constraints, index choices, JSONB, and partitioning.
- [Postgres best-practices router](references/postgres-best-practices.md): selects from 30 focused rules listed below.
- [Database administration](references/database-admin.md): backups, roles, privileges, maintenance, and destructive-operation safety.
- [Safe database migrations](references/database-migration.md): expand/migrate/contract, backfills, rollback, and cross-database moves.
- [Neon](references/using-neon.md): Neon-specific branching, connection, and serverless guidance.

### ORM Guides

- [Prisma](references/prisma-expert.md)
- [Drizzle ORM](references/drizzle-orm-expert.md)

## Postgres Rule Index

The best-practices router links to the following individual rule files. Each rule contains focused incorrect/correct SQL examples and trade-offs.

| Area | Rules |
|---|---|
| Advanced features | [Full-text search](references/postgres-rule-advanced-full-text-search.md), [JSONB indexing](references/postgres-rule-advanced-jsonb-indexing.md) |
| Connections | [Idle timeouts](references/postgres-rule-conn-idle-timeout.md), [connection limits](references/postgres-rule-conn-limits.md), [pooling](references/postgres-rule-conn-pooling.md), [prepared statements](references/postgres-rule-conn-prepared-statements.md) |
| Data access | [Batch inserts](references/postgres-rule-data-batch-inserts.md), [N+1 queries](references/postgres-rule-data-n-plus-one.md), [cursor pagination](references/postgres-rule-data-pagination.md), [upserts](references/postgres-rule-data-upsert.md) |
| Locking | [Advisory locks](references/postgres-rule-lock-advisory.md), [deadlock prevention](references/postgres-rule-lock-deadlock-prevention.md), [short transactions](references/postgres-rule-lock-short-transactions.md), [SKIP LOCKED](references/postgres-rule-lock-skip-locked.md) |
| Monitoring | [EXPLAIN ANALYZE](references/postgres-rule-monitor-explain-analyze.md), [pg_stat_statements](references/postgres-rule-monitor-pg-stat-statements.md), [VACUUM/ANALYZE](references/postgres-rule-monitor-vacuum-analyze.md) |
| Query/index design | [Composite indexes](references/postgres-rule-query-composite-indexes.md), [covering indexes](references/postgres-rule-query-covering-indexes.md), [index types](references/postgres-rule-query-index-types.md), [missing indexes](references/postgres-rule-query-missing-indexes.md), [partial indexes](references/postgres-rule-query-partial-indexes.md) |
| Schema | [Data types](references/postgres-rule-schema-data-types.md), [foreign-key indexes](references/postgres-rule-schema-foreign-key-indexes.md), [lowercase identifiers](references/postgres-rule-schema-lowercase-identifiers.md), [partitioning](references/postgres-rule-schema-partitioning.md), [primary keys](references/postgres-rule-schema-primary-keys.md) |
| Security | [Privileges](references/postgres-rule-security-privileges.md), [RLS basics](references/postgres-rule-security-rls-basics.md), [RLS performance](references/postgres-rule-security-rls-performance.md) |

### Postgres Rule-Set Support Files

- [Rule-set contributor guide](references/postgres-rules-contributing.md)
- [Rule sections](references/postgres-rules-index.md)
- [Rule authoring guidelines](references/postgres-rules-authoring.md)
- [Rule template](references/postgres-rules-template.md)
- [Source metadata](references/postgres-rules-metadata.json)

## Guide Dependencies

Specialist guides depend on other bundled references as follows:

| Guide | Related toolkit references |
|---|---|
| `database-admin` | Postgres best-practices router; connection, monitoring, and security rules; database migration guide |
| `database-architect` | Database design, PostgreSQL, NoSQL, Prisma, Drizzle, and Neon guides |
| `database-design` | PostgreSQL guide and schema rules |
| `database-migration` | PostgreSQL guide; data-type, constraint, locking, and index rules |
| `drizzle-orm-expert` | PostgreSQL guide and query/index rules |
| `nosql-expert` | Database architecture guide |
| `postgres-best-practices` | All 30 rule files plus section, authoring, and template references |
| `postgresql` | PostgreSQL schema/index rules and advanced JSONB/full-text rules |
| `prisma-expert` | PostgreSQL guide and query/index rules when using Postgres |
| `using-neon` | PostgreSQL guide and connection-pooling/prepared-statement rules |

All related references are linked directly from the guide or from this index. No local script/tool dependencies are required.

## Example Requests

- “Audit this database layer. Inspect the current schema and migrations, then report integrity, indexing, type, and migration risks. Do not edit files.”
- “Design the database for a multi-tenant invoicing SaaS. Ask only for missing requirements, then recommend a database/ORM, schema, isolation strategy, and first migration.”
- “This query is slow on a large table. Use its `EXPLAIN (ANALYZE, BUFFERS)` plan to identify the bottleneck and explain the read/write trade-off of the fix.”
- “Plan a zero-downtime rename and type change for a live table. Include application rollout phases, batched backfill, rollback, and verification.”

## Local Data and Safety

Never expose credentials or copy secret values into reports. Treat an unverified database URL as production. Do not edit schema or migration files unless asked, and require explicit confirmation before destructive operations against a database that may contain production data.
