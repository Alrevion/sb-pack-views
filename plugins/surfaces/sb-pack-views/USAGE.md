# sb-pack-views

Declarative Markdown view templates over `memory/` and the plugin registry: by domain, type, due dates, and recheck status.

## Rules

- Filter atoms by `domain`, `type`, `status`, `tags`, `due`, and `recheck`.
- Use `sb search` for FTS5 search and Markdown links for atom navigation.
- Do not add arbitrary JavaScript or remote code.
- Registry views must not expose secrets or modify metadata.

## Files

- `plugins/surfaces/sb-pack-views/` — plugin manifest and rules;
- `surfaces/sb-pack-views/queries/by-domain.md` — filter by domain;
- `surfaces/sb-pack-views/queries/by-type.md` — filter by type and status;
- `surfaces/sb-pack-views/queries/due.md` — due dates and overdue items;
- `surfaces/sb-pack-views/queries/recheck.md` — recheck queue;
- `surfaces/sb-pack-views/queries/registry.md` — plugin registry view.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
