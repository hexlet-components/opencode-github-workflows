<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=opencode-github-workflows">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Агент OpenCode в GitHub Actions

[![CI](https://github.com/hexlet-components/opencode-github-workflows/actions/workflows/main.yml/badge.svg)](https://github.com/hexlet-components/opencode-github-workflows/actions/workflows/main.yml)
[![Check](https://github.com/hexlet-components/opencode-github-workflows/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/opencode-github-workflows/actions/workflows/check.yml)

</div>

Компонент создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=opencode-github-workflows), образовательного проекта.

Пример репозитория, где агент [OpenCode](https://opencode.ai/) работает в GitHub Actions. Он нужен студентам курса [«Рабочий процесс на GitHub»](https://ru.hexlet.io/courses/ai-assisted-development-github-workflow) и проекта «Календарь звонков (продолжение)» программы «ИИ для разработчиков». Воркфлоу здесь те же, что в уроках, а на вкладке Actions, в issue и pull request видно, как они отработали. Приложение это учебный сервис записи на курсы на [Fastify](https://fastify.dev/), взятый из [fastify-school-app](https://github.com/hexlet-components/fastify-school-app).

Уроки ссылаются на файлы этого репозитория. Если поменять в нём имя секрета, команду вызова или версию CLI, пример разойдётся с текстом курса.

## Воркфлоу агента

| Файл | Когда запускается | Что делает агент |
| --- | --- | --- |
| _.github/workflows/opencode.yml_ | Комментарий с `/oc` или `/opencode` в issue или pull request | Выполняет задачу из комментария, правит код в ветке PR или открывает новый PR |
| _.github/workflows/opencode-triage.yml_ | Новое issue | Разбирает обращение, задаёт вопросы и предлагает следующий шаг |
| _.github/workflows/opencode-review.yml_ | Новый или обновлённый pull request | Читает diff и результаты CI и публикует ревью, код не меняет |
| _.github/workflows/opencode-audit.yml_ | Раз в неделю и вручную | Ищет TODO, FIXME и HACK и ведёт по ним issue |

Каждый воркфлоу ставит OpenCode 2 пакетом `@opencode/cli` закреплённой версии и вызывает агента командой `opencode run --standalone --auto --archived`. Флаги описаны в [разделе про CI документации OpenCode](https://opencode.ai/docs/cli/commands/#ci). Переменная `OPENCODE_CONFIG_CONTENT` запрещает агенту вопросы, потому что на раннере ответить некому, а у ревьюера ещё и правки и все команды оболочки, кроме чтения. Файл _opencode.json_ закрывает файловым инструментам агента доступ за пределы репозитория, оболочку агента он не ограничивает.

## Секреты и токены

Агенту нужны два секрета в **Settings → Secrets and variables → Actions**.

- `OPENCODE_API_KEY` это ключ модели из [opencode.ai/console](https://opencode.ai/console). Как его выпустить, описано в [справке Хекслета](https://help.hexlet.io/ai/opencode).
- `AGENT_GITHUB_TOKEN` это [fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) с доступом только к этому репозиторию и правами на чтение и запись для Contents и Pull requests.

Токенов два, потому что у них разное поведение. Комментарии и issue агент публикует через [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token). События от этого токена новых запусков не создают, поэтому ответ агента с `/oc` не вызывает агента снова. Ветку и PR агент отправляет через `AGENT_GITHUB_TOKEN`, и на его PR запускаются CI и авторевью. Прав на Actions и Workflows у этого токена нет, так что агент не может удалить историю запусков или переписать воркфлоу.

## Кто может вызвать агента

Репозиторий публичный, а вызов агента тратит ключ Хекслета. Поэтому каждое задание с агентом проверяет логин автора по переменной репозитория `AGENT_USERS`, в которой лежит JSON-массив, например `["login1","login2"]`. Комментарий, issue или PR от других людей завершает задание до шага с секретами. Аудит по расписанию работает, только когда переменная задана, поэтому в форке без настройки он пропускается. PR из форков секретов не получают, и авторевью их пропускает.

В своём репозитории вместо списка удобнее сравнивать автора с владельцем, `github.event.comment.user.login == github.repository_owner`. В репозитории организации так не получится, владелец здесь это сама организация.

## Запуск

```sh
mise run setup
mise run test
```

`make <задача>` вызывает ту же задачу mise. Приложение запускается командой `mise run dev`.

## Проверки

`mise run check` гоняет тот же набор, что CI: разметку, опечатки, ссылки, workflows и проверки стека.
