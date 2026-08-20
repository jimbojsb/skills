# skills

Claude Code skills published by [@jimbojsb](https://github.com/jimbojsb), served
as a plugin marketplace named `jimbojsb`.

```
/plugin marketplace add jimbojsb/skills
```

## Plugins

### `db-schema`

Teaches Claude a consistent **column ordering and naming convention**, so tables,
migrations, and column additions come out predictable instead of following
whatever order the columns were thought of.

```
/plugin install db-schema@jimbojsb
```

Provides the `db-ordering-naming` skill. It's model-invoked — ask for a table or
a migration and Claude loads it on its own; no need to name it. To run it
explicitly: `/db-schema:db-ordering-naming`.

Adapted from [Ralph's Database Column Organization](https://gist.github.com/ralphschindler/d40b61d4436ae8b6900f11757ef1f872)
by Ralph Schindler.

#### The convention

Columns are grouped into seven tiers, in this order:

1. **Primary key** — `id`
2. **Foreign keys** — `author_id`, `primary_category_id`
3. **Row-qualifying columns** — `status`, `is_active`
4. **Entity identification** — `name`, `title`, `slug`, `base_url`
5. **Non-string attributes** — `star_rating`, `age`, `comment_count`
6. **String attributes** — `description`, `content`, `notes`
7. **Timestamps** — `created_at`, `updated_at`

Primary keys are named `id`; foreign keys are named `<other_table>_id`, with any
extra context prepended (`primary_user_id`).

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

The convention covers order and key naming only. It says nothing about indexing,
data types, migration file naming, or which ORM you use.

## Updates

This marketplace is unversioned on purpose: with no `version` field in
`plugin.json`, Claude Code resolves the version from the source commit, so every
push here is picked up as an update. There is nothing to tag or bump.

Third-party marketplaces have auto-update **off** by default, so out of the box
you pull updates by hand:

```
/plugin marketplace update jimbojsb
```

To get them automatically instead, opt in once: run `/plugin`, go to the
**Marketplaces** tab, select `jimbojsb`, and choose **Enable auto-update**.
Claude Code then refreshes shortly after each session starts and prompts you to
run `/reload-plugins` when something changed.

Installing with the full `db-schema@jimbojsb` form always refreshes the
marketplace first, so a fresh install gets current content either way.

## Installing a skill without the plugin

A skill is just a directory with a `SKILL.md` in it. To use one without going
through the marketplace, copy it into your personal or project skills directory:

```bash
git clone https://github.com/jimbojsb/skills.git /tmp/jimbojsb-skills
cp -R /tmp/jimbojsb-skills/plugins/db-schema/skills/db-ordering-naming ~/.claude/skills/
```

Use `.claude/skills/` instead of `~/.claude/skills/` to scope it to one project
and check it into that repo. Copy the whole directory — `SKILL.md` links to files
under `references/`.

The tradeoff: same automatic behavior, but no `/plugin update` path, so you'll
re-copy by hand when the convention changes.

## Layout

```
.claude-plugin/marketplace.json
plugins/
  db-schema/
    .claude-plugin/plugin.json
    skills/
      db-ordering-naming/
        SKILL.md
        references/
          column-ordering-source.md   # original gist, verbatim
```

## License

MIT
