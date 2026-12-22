# sb-pack-views

Содержит декларативные Markdown-шаблоны представлений поверх `memory/` и plugin registry: по домену, типу, срокам и повторной проверке.

## Правила

- Фильтруйте атомы по `domain`, `type`, `status`, `tags`, `due` и `recheck`.
- Используйте `sb search` для FTS5-поиска и Markdown-ссылки для перехода к атомам.
- Не добавляйте произвольный JavaScript или remote code.
- Registry-представления не должны раскрывать секреты или изменять метаданные.

## Файлы

- `plugins/surfaces/sb-pack-views/` — манифест и правила;
- `surfaces/sb-pack-views/queries/by-domain.md` — фильтр по домену;
- `surfaces/sb-pack-views/queries/by-type.md` — фильтр по типу и статусу;
- `surfaces/sb-pack-views/queries/due.md` — сроки и просрочка;
- `surfaces/sb-pack-views/queries/recheck.md` — очередь повторной проверки;
- `surfaces/sb-pack-views/queries/registry.md` — представление реестра плагинов.

Пак декларативный: без исполняемого кода. Шаблоны и правила используются пользователем или агентом; автоматических записей в `memory/` нет.
