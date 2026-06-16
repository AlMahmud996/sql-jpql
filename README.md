# SQL + JPQL Complete Reference

A single-file, offline-ready cheat sheet that maps every major SQL command to its Spring Data JPA / JPQL equivalent — built while preparing for Spring Boot backend work involving entities, repositories, and the N+1 query problem.

## What's inside

The reference is organized into a searchable sidebar with side-by-side SQL and JPQL/JPA code for:

- **DDL** — CREATE TABLE, ALTER TABLE, DROP/TRUNCATE, CREATE INDEX
- **DML** — INSERT, SELECT, WHERE & conditions, UPDATE, DELETE
- **DQL** — ORDER BY, GROUP BY + HAVING, Aggregate functions, all JOIN types (INNER/LEFT/RIGHT/FULL/CROSS/SELF), Subqueries (IN/EXISTS/ALL/ANY/correlated), String functions, Date functions, CASE WHEN, UNION/INTERSECT/EXCEPT, Window functions (RANK, ROW_NUMBER, LAG/LEAD)
- **TCL** — Transactions (COMMIT, ROLLBACK, SAVEPOINT) and `@Transactional`
- **Advanced** — Views (`@Subselect`), Stored Procedures (`@Procedure`), Triggers (`@PrePersist`/`@PreUpdate`), CTEs (including recursive), Constraints, and query optimization with `EXPLAIN`

Each section includes raw SQL on one side and the matching Spring Data JPA approach (derived query methods, `@Query` with JPQL, or native queries where JPQL has no equivalent) on the other.

## How to use it

This is a static HTML file — no build step, no server required.

```bash
git clone https://github.com/AlMahmud996/sql-jpql-reference.git
cd sql-jpql-reference
xdg-open SQL_JPQL_Reference.html
```

Or just open `SQL_JPQL_Reference.html` directly in any browser. Use the search box in the sidebar to jump to a specific command.

## Why this exists

Built as a personal recap reference before implementing entity relationships (`@OneToMany`/`@ManyToOne`), JPQL queries, and N+1 problem fixes (`JOIN FETCH`, `@EntityGraph`) in a real Spring Boot project.

## Author

**Al Mahmud** ([@AlMahmud996](https://github.com/AlMahmud996))
