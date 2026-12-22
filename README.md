# sb-pack-views

Declarative Markdown view templates over `memory/` and the plugin registry: by domain, type, due dates, and recheck status.

This is not Dataview or an arbitrary JavaScript environment. Templates describe what to show; actual search is performed with `sb search`.

## What gets installed

- `plugins/surfaces/sb-pack-views/` — plugin manifest and rules;
- `surfaces/sb-pack-views/queries/by-domain.md` — filter by domain;
- `surfaces/sb-pack-views/queries/by-type.md` — filter by type and status;
- `surfaces/sb-pack-views/queries/due.md` — due dates and overdue items;
- `surfaces/sb-pack-views/queries/recheck.md` — recheck queue;
- `surfaces/sb-pack-views/queries/registry.md` — plugin registry view.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-views /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-views /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Choose a template and set the required filters: `domain`, `type`, `status`, `tags`, `due`, or `recheck`.
2. For text search, for example: `sb search "note title" /path/to/vault --type commitment --limit 20`.
3. Registry views are read-only: preserve license and download metadata.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Filter atoms by `domain`, `type`, `status`, `tags`, `due`, and `recheck`.
- Use `sb search` for FTS5 search and Markdown links for atom navigation.
- Do not add arbitrary JavaScript or remote code.
- Registry views must not expose secrets or modify metadata.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
