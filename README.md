# db-schema-skill

A Claude Code plugin that teaches Claude a consistent **database column ordering
convention**, so tables, migrations, and column additions come out in a
predictable order instead of whatever order the columns were thought of.

Adapted from [Ralph's Database Column Organization](https://gist.github.com/ralphschindler/d40b61d4436ae8b6900f11757ef1f872)
by Ralph Schindler.

## The convention

Columns are grouped into seven tiers, in this order:

1. **Primary key** — `id`
2. **Foreign keys** — `author_id`, `primary_category_id`
3. **Row-qualifying columns** — `status`, `is_active`
4. **Entity identification** — `name`, `title`, `slug`, `base_url`
5. **Non-string attributes** — `star_rating`, `age`, `comment_count`
6. **String attributes** — `description`, `content`, `notes`
7. **Timestamps** — `created_at`, `updated_at`

A blog post table:

```
id
author_id
primary_category_id
status
title
comment_count
content
created_at
updated_at
```

When adding a column to an existing table, Claude places it in its tier rather
than appending it — using positional syntax where the migration tool supports it,
and noting the intended position in a comment where it doesn't (Postgres, for
example, can't reorder columns without a table rewrite).

The convention covers column *order* only. It says nothing about indexing, data
types, migration file naming, or which ORM you use.

## Install

```
/plugin marketplace add jimbojsb/db-schema-skill
/plugin install db-schema-skill@jimbojsb-plugins
```

The skill is model-invoked: Claude loads it on its own when you ask for a table,
a migration, or a new column. You can also run it explicitly:

```
/db-schema-skill:db-column-ordering
```

## Layout

```
.claude-plugin/
  plugin.json
  marketplace.json
skills/
  db-column-ordering/
    SKILL.md
    references/
      column-ordering-source.md   # original gist, verbatim
```

## License

MIT
