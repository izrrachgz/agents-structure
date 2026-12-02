# Relational query design and refactoring

## Keep query structure simple

- Use the fewest query layers needed to express the result clearly. Flatten wrappers that only pass rows through, remove unused subqueries, and consolidate repeated work when the queries are equivalent. Keep a subquery or named common table expression when it makes a distinct step clear or preserves required behavior such as grouping, existence checks, or selecting the top rows.
- Check row cardinality, duplicates, and null handling before changing query shape. An `EXISTS` filter retains each qualifying outer row once. A join can repeat that row when several children match. Compare before-and-after execution plans when performance motivates the refactor. Optimizers can merge or materialize query layers depending on the engine and statement. [PostgreSQL subquery expressions](https://www.postgresql.org/docs/18/functions-subquery.html) · [MySQL derived-table optimization](https://dev.mysql.com/doc/refman/8.4/en/derived-table-optimization.html) · [Indexing and plan measurement](database-indexing.md#measure-and-maintain-indexes)

## Use consistent aliases

- Use meaningful table and column aliases that follow the project's naming and casing conventions. Use each alias consistently within its scope, qualify column references in multi-table queries, and give distinct names to different roles in a self-join. Avoid aliases that are reserved words in the target SQL dialect. Preserve result column names that callers depend on. [PostgreSQL SQL keywords](https://www.postgresql.org/docs/18/sql-keywords-appendix.html)

## Keep only the sorts that affect behavior

- Remove unnecessary `ORDER BY` clauses from intermediate queries and final results. Keep the outermost `ORDER BY` when callers require ordered output. Keep ordering that affects row selection, pagination, window functions, or order-sensitive aggregates. Use a unique tie-breaker when top-row selection or pagination requires a deterministic order. [PostgreSQL row ordering](https://www.postgresql.org/docs/18/queries-order.html) · [LIMIT and OFFSET](https://www.postgresql.org/docs/18/queries-limit.html) · [Aggregate functions](https://www.postgresql.org/docs/18/functions-aggregate.html)
- Verify a refactor with representative results, including duplicate matches, nulls, and tied sort keys where relevant. Compare row counts, values, and any promised order or page boundaries. [Testing standard](testing.md#specify-evidence-for-each-material-risk)
