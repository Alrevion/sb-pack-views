# sb-pack-views

Содержит декларативные Markdown-шаблоны представлений поверх `memory/` и plugin registry: по домену, типу, срокам и повторной проверке.

Это не Dataview и не среда для произвольного JavaScript. Шаблоны описывают, какие данные показать; фактический поиск выполняется через `sb search`.

## Что установится

- `plugins/surfaces/sb-pack-views/` — манифест и правила;
- `surfaces/sb-pack-views/queries/by-domain.md` — фильтр по домену;
- `surfaces/sb-pack-views/queries/by-type.md` — фильтр по типу и статусу;
- `surfaces/sb-pack-views/queries/due.md` — сроки и просрочка;
- `surfaces/sb-pack-views/queries/recheck.md` — очередь повторной проверки;
- `surfaces/sb-pack-views/queries/registry.md` — представление реестра плагинов.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-views /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-views /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Выберите подходящий шаблон и укажите нужные фильтры: `domain`, `type`, `status`, `tags`, `due` или `recheck`.
2. Для поиска по тексту используйте, например: `sb search "название заметки" /path/to/vault --type commitment --limit 20`.
3. Представления реестра только для чтения: сохраняйте поля лицензии и метаданных скачивания.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Фильтруйте атомы по `domain`, `type`, `status`, `tags`, `due` и `recheck`.
- Используйте `sb search` для FTS5-поиска и Markdown-ссылки для перехода к атомам.
- Не добавляйте произвольный JavaScript или remote code.
- Registry-представления не должны раскрывать секреты или изменять метаданные.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
