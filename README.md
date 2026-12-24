# system-journal

Скилл для [Kimi Code](https://www.kimi.com/code/), который в конце сессии записывает подтверждённые изменения в Linux-системе в отдельный журнал под Git: что поменялось, какие файлы и настройки затронуты, как проверить результат и как откатить изменения.

## Установка

```bash
git clone https://github.com/ppljc/system-journal-skill.git \
  ~/.kimi-code/skills/system-journal
```

Скилл также можно разместить в `~/.agents/skills/system-journal` или в `.kimi-code/skills/system-journal` внутри проекта.

## Использование

В конце сессии напишите агенту, например:

- «Запиши изменения системы»
- «Подведи итог сегодняшних правок в журнал»

Или вызовите скилл вручную:

```text
/skill:system-journal
/skill:system-journal запиши только изменения GNOME
```

Скилл создаст записи вида:

```text
~/system-journal/
├── INDEX.md
├── 2026/
│   └── 2026-12-24-gnome-theme.md
└── .git/
```

Для автоматических коммитов в репозитории журнала должны быть настроены `user.name` и `user.email` (глобально или локально для `~/system-journal`). Сам скилл глобальные настройки Git не меняет.

## Обновление

```bash
git -C ~/.kimi-code/skills/system-journal pull
```

## Лицензия

MIT
