# AGENTS.md

Репозиторий создан из шаблона `hexlet-components/component-template`. Шаблон ставит общий слой проверок из [dev-quality-gates](https://github.com/mokevnin/dev-quality-gates): mise, hk, commitlint, rumdl, typos, lychee, jactionlint и betterleaks. Проверки под стек репозитория шаблон не знает, их добавляет первая настройка.

## Приложение

Учебный сервис записи на курсы на Fastify и PGlite, перенесённый из `hexlet-components/fastify-school-app`. Тесты зовёт `mise run test`, перед ними собираются ассеты. Линтер, форматтер и остальные проверки зовёт `mise run check`. Коммиты пишутся по Conventional Commits.

## Воркфлоу агента

Файлы _.github/workflows/opencode*.yml_ повторяют примеры курса «Рабочий процесс на GitHub» Хекслета, уроки на них ссылаются. Имена секретов, команду вызова агента и версию `@opencode/cli` меняй вместе с уроками курса. Устройство описано в _README.md_.
