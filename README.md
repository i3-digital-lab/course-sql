# course-sql — учебная база для занятия 3

`docstore.db` — база SQLite с документами курса: таблицы `sources` (5 источников) и `documents` (40 документов).

В данных специально есть ошибки — их вы исправите на занятии: опечатки в категориях и документы с пустым текстом.

## Как забрать базу в свой проект

1. Откройте `docstore.db` на странице https://github.com/i3-digital-lab/course-sql и нажмите **Download raw file** (значок загрузки справа).
2. Положите файл в свой репозиторий: `docstore-фамилия/sql/docstore.db`.

## Схема

```
sources                        documents
┌─────────────┐               ┌──────────────────┐
│ id   PK     │◄─────┐        │ id           PK  │
│ name        │      └────────│ source_id    FK  │
│ url         │               │ title            │
└─────────────┘               │ text             │
                              │ category         │
                              │ published_at     │
                              └──────────────────┘
```

## Пересобрать базу

```bash
python build_db.py
```
