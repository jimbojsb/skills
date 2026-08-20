---
name: db-column-ordering
description: Order columns in a consistent, predictable tier order when creating a database table, writing or editing a migration, or adding a column to an existing table. Use for any schema-definition work — raw SQL DDL, ORM migrations (Laravel, Rails, Django, Prisma, Drizzle, Alembic, EF Core), or schema files — in any SQL database.
---

# Database Column Ordering

Columns in a table are ordered by **tier**, not by the order they were thought of.
The result is that any table in the schema can be read top-to-bottom the same way:
identity first, relationships next, then the qualifying and human-readable fields,
then the bulk attributes, then timestamps last.

Apply this whenever you create a table, write a migration, or add a column.

## The tiers

Columns are grouped into seven tiers, in this order:

| # | Tier | Examples |
|---|------|----------|
| 1 | Primary key | `id` |
| 2 | Foreign keys | `author_id`, `primary_category_id` |
| 3 | Row-qualifying columns | `status`, `is_active`, `type` |
| 4 | Entity identification (human-readable) | `name`, `first_name`, `last_name`, `title`, `slug`, `base_url` |
| 5 | Non-string attributes | `star_rating`, `is_admin`, `age`, `birthdate`, `comment_count` |
| 6 | String attributes | `short_description`, `description`, `content`, `notes` |
| 7 | Timestamps | `created_at`, `updated_at`, `deleted_at` |

Each tier applies in order, and only if the table actually needs a column of that
kind — skip tiers that don't apply rather than inventing columns to fill them.

Within a tier, order by whatever reads best: relatedness, importance, or how the
columns are grouped conceptually (`first_name` before `last_name`,
`short_description` before `description`).

### Distinguishing tier 3 from tier 5

Both can hold booleans and enums; the difference is *what the column is for*.

- **Tier 3 (row-qualifying)** — a high-level piece of information that
  differentiates *sets* of rows and is commonly used as search/filter criteria.
  `status`, `is_published`, `type`, `is_active`.
- **Tier 5 (attribute)** — describes the individual entity rather than
  partitioning the table. `is_admin`, `star_rating`, `comment_count`.

If you'd routinely put it in a `WHERE` clause to select a working subset of the
table, it's tier 3.

### Distinguishing tier 4 from tier 6

Both are strings; the difference is whether the column *identifies* the row.

- **Tier 4** — what a human would use to recognize or refer to this row in a list:
  `name`, `title`, `slug`, `email`, `base_url`.
- **Tier 6** — prose and free-form text the row *contains*: `description`,
  `content`, `notes`, `body`.

## Worked example — a blog post table

```
id                     -- 1: primary key
author_id              -- 2: foreign key
primary_category_id    -- 2: foreign key
status                 -- 3: row-qualifying
title                  -- 4: human identification
comment_count          -- 5: non-string attribute
content                -- 6: string attribute
created_at             -- 7: timestamp
updated_at             -- 7: timestamp
```

## Adding a column to an existing table

Do **not** simply append the new column to the end of the table. Determine which
tier it belongs to and place it in the correct position relative to the existing
columns.

Respect whatever the project's migration tool actually supports:

- If the tool supports positional adds (e.g. MySQL `AFTER`, Laravel's `->after()`),
  use it to place the column in its tier.
- If the tool has no way to control position (most Postgres-backed tools —
  Postgres itself cannot reorder columns without rewriting the table), **do not**
  force a table rebuild to achieve ordering. Add the column normally and note the
  intended logical position in a comment in the migration, or in the migration
  message:

  ```
  // logical position: tier 3 (row-qualifying), belongs after `status`
  ```

The physical order of an existing table is not worth a destructive rewrite; the
convention governs how tables are *authored*, and the note preserves intent for
whoever next rebuilds or documents the table.

## Per-column checklist

For each column, in order — the first match wins:

1. Is it a primary key? → **tier 1**
2. Is it a foreign key? → **tier 2**
3. Does it qualify or filter the row at a high level? → **tier 3**
4. Does it identify the row to a human? → **tier 4**
5. Is it a non-string attribute? → **tier 5**
6. Is it a string attribute? → **tier 6**
7. Is it a timestamp? → **tier 7**

## Non-goals

This convention governs column *order* only. It does not dictate:

- indexing strategy
- column data types
- migration file naming or structure
- any particular schema-definition language or ORM

## Source

Adapted from [Ralph's Database Column Organization](https://gist.github.com/ralphschindler/d40b61d4436ae8b6900f11757ef1f872)
by Ralph Schindler. The full original text is preserved in
[`references/column-ordering-source.md`](references/column-ordering-source.md).
