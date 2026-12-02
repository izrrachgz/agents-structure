# Relational database indexing

Design indexes for the queries, data distribution, and read/write mix the application actually uses. B-tree indexes are a common starting point for equality, range, and ordered access. Check the target engine and version for supported index types, operators, and deployment options. [PostgreSQL index types](https://www.postgresql.org/docs/18/indexes-types.html) · [SQL Server index design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)

For query structure, aliases, and sorting, see the [relational query design standard](database-queries.md).

## Design around the workload

- Start with the SQL sent by the application, including ORM-generated SQL and its parameter types. Prioritize frequently executed or expensive predicates and joins, and consider ordering or grouping when ordered access lowers the query cost. Test typical and skewed values, such as small and large tenants. A scan can be cheaper for small tables or queries that return much of a table.
- Evaluate the share of rows a predicate matches. A standalone status or boolean index often has limited benefit when common values match many rows. A rare value can still be selective. Consider a composite or filtered index when the workload consistently targets that combination or subset.
- In a composite B-tree index, favor leading keys that match the query's equality predicates, followed by keys needed for a range or ordering. Order equality keys with related queries and reusable leading prefixes in mind. For `(a, b, c)`, equality on `a` and a range on `b` usually bound the scan. A condition on `c` can still filter entries in the index. Some planners can use later keys through skip scans or other strategies, so verify the actual plan. [PostgreSQL multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) · [SQLite optimizer overview](https://sqlite.org/optoverview.html)
- Match the full sort order when it matters. For `WHERE tenant_id = :tenant_id ORDER BY created_at DESC, id DESC`, test `(tenant_id, created_at DESC, id DESC)`. The `id` tie-breaker makes the ordering deterministic when it is unique within the tenant. Check mixed sort directions and null ordering against the target engine. [PostgreSQL indexes and ordering](https://www.postgresql.org/docs/18/indexes-ordering.html)

## Write predicates that support index bounds

A search argument that lets the optimizer derive index bounds is often called SARGable. Keep predicates compatible with the indexed key and preserve the original comparison, null, rounding, and time-zone semantics when rewriting a query.

| Query pattern | Approach to evaluate |
| --- | --- |
| Extracting a year or date from a timestamp | Use a half-open range such as `created_at >= :start AND created_at < :end`. Derive both boundaries in the intended calendar or time zone and bind them using the column's type. |
| Applying a function such as `LOWER(email)` | Use an indexed expression, an indexed computed or generated column, or a stored normalized key where supported. Keep normalization and collation consistent between writes and lookups. |
| Casting the indexed column for comparison | Bind a parameter with the column's compatible type. Inspect the plan for implicit conversions on the indexed side. |
| Searching text with a wildcard | A prefix such as `LIKE 'sonora%'` can use B-tree bounds when the engine, collation, and operator support it. For substring searches, choose an index designed for the required search semantics where supported. |

## Choose index coverage and protect constraints

- Consider a covering index for a hot query that needs few columns. Where supported, put search and sort columns in the key and add only the payload needed for coverage with `INCLUDE` or the engine's equivalent. Check the actual plan and table lookups. PostgreSQL can still fetch heap pages to check row visibility even when the index holds every requested column. [PostgreSQL index-only scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) · [SQL Server index design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
- Use a partial or filtered index when a recurring query targets a stable subset, such as active jobs. Verify that the optimizer can prove the actual query predicate implies the index predicate, including with the application's parameterized statements. Compare the smaller index's benefit with the cost of rows entering or leaving the subset. [PostgreSQL partial indexes](https://www.postgresql.org/docs/18/indexes-partial.html) · [SQL Server filtered indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes)
- Check that an existing index supports referencing foreign-key columns when child lookups, joins, or parent updates and deletes warrant it. A suitable composite index can serve these checks. PostgreSQL and SQL Server leave creation of the referencing index to the schema author. SQLite generally benefits from explicit child-key indexes. InnoDB creates a suitable referencing index when one is absent. Check the engine's requirements before adding or removing a foreign-key index. [PostgreSQL constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) · [SQL Server foreign keys](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints) · [SQLite foreign keys](https://www.sqlite.org/foreignkeys.html) · [MySQL foreign keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

## Measure and maintain indexes

Capture comparable before-and-after plans and workload measurements with representative row counts, distributions, parameter values, and current optimizer statistics. Check estimated and actual rows where available, logical reads or buffers, sorts, table lookups, and query latency. Measure write throughput or latency and index size when the change affects a write-heavy table. Judge success by the workload and its resource use. [Testing standard](testing.md#specify-evidence-for-each-material-risk)

| Engine | Plan or measurement tools |
| --- | --- |
| PostgreSQL | Use `EXPLAIN` for estimates and `EXPLAIN (ANALYZE, BUFFERS)` for measured execution. [PostgreSQL EXPLAIN guide](https://www.postgresql.org/docs/18/using-explain.html) |
| MySQL | Use `EXPLAIN` and `EXPLAIN ANALYZE` for supported statements. [MySQL EXPLAIN reference](https://dev.mysql.com/doc/refman/8.4/en/explain.html) |
| SQL Server | Inspect the estimated or actual plan. Use `SET STATISTICS IO ON` to measure reads. [SQL Server index design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) · [STATISTICS IO](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-io-transact-sql) |
| SQLite | Use `EXPLAIN QUERY PLAN` for access paths. Measure elapsed time separately. [SQLite query plan guide](https://sqlite.org/eqp.html) |

The actual execution plan and `EXPLAIN ANALYZE` methods above run the statement. Use an isolated environment to measure statements with side effects or replay an expensive workload.

- Keep indexes as narrow as the workload allows. Account for storage, cache pressure, and write amplification, including log volume when relevant. Consider how clustered key choice affects index size and write behavior on engines that use clustered storage. If an index grows disproportionately, measure space utilization and its impact before scheduling maintenance. [SQL Server index design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
- Review overlapping or apparently unused indexes across a full workload cycle, including infrequent jobs and reporting queries. Account for counter resets and the instances where reads run. Before removal, check uniqueness or constraint roles, predicates, ordering, coverage, and the cost of the replacement plan. A shared leading prefix alone is insufficient evidence for removal. [PostgreSQL index statistics](https://www.postgresql.org/docs/18/monitoring-stats.html) · [SQL Server index usage statistics](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-usage-stats-transact-sql) · [MySQL unused index view](https://dev.mysql.com/doc/refman/8.4/en/sys-schema-unused-indexes.html)
- Apply index changes through the project's migration and deployment workflow. For large or busy tables, check build time, lock behavior, temporary disk demand, and replication impact. Choose an online or concurrent build where supported and appropriate. Document recovery from an interrupted build or a regressed workload. [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html) · [Operational readiness](operational-readiness.md#model-failure-and-recovery)
