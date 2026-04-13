# Sinaibot v2

`sinaibot-v2` — обычная копия `sinaibot-v1` без GitHub fork-связи.

Проект представляет собой Telegram-бота на Go. Бот работает через long polling, обрабатывает текстовые сообщения и события новых участников, поддерживает AI-команды (`/ai`, `/billing`), пишет логи на диск и генерирует PNG-капчи через Python-скрипт.

## Структура репозитория

- `README.md` — описание проекта и запуск
- `src/go.mod` — Go-модуль (`go 1.21`)
- `src/main.go` — точка входа, сессии, `/ai`, `/billing`, логика капчи, списки `allowedchats` и `auth_users`
- `src/teleapi.go` — клиент Telegram Bot API и загрузка токенов
- `src/teleupd.go` — long polling и разбор update-событий
- `src/ai.go` — вызовы OpenAI и локальных моделей, обновление биллинга
- `src/utils.go` — логирование, работа с файлами, запуск генератора капчи, чтение истории сообщений
- `src/python/captcha.py` — генератор капчи на Pillow
- `src/python/arial.ttf` — шрифт для капчи
- `src/govnobot` — закоммиченный собранный бинарник
- `src/python/venv/` — закоммиченный Python virtualenv

## Что умеет бот

- Получает обновления из Telegram через long polling.
- Обрабатывает команды в разрешенных чатах.
- Отвечает на `/billing`, читая `/home/sinaibot/openai_billing`.
- Обрабатывает `/ai -model=... -context=... <текст>`.
- Отслеживает новых участников и генерирует PNG-капчи в `/home/sinaibot/captcha/`.
- Пишет историю сообщений в `/home/sinaibot/msgs`.
- Пишет ошибки в `/home/sinaibot/log`.

## Пути, которые использует код

Сейчас в коде захардкожены следующие пути:

- `/home/sinaibot/tgkeys2`
- `/home/sinaibot/openai_token`
- `/home/sinaibot/openai_token2`
- `/home/sinaibot/openai_billing`
- `/home/sinaibot/msgs`
- `/home/sinaibot/log`
- `/home/sinaibot/captcha/`

Форматы файлов:

- `/home/sinaibot/tgkeys2`
  Первая строка — основной Telegram-токен, вторая — alert-токен.

- `/home/sinaibot/openai_billing`
  Четыре строки:

```text
0.000000
0.000000
0.000000
0
```

Важно: текущий код вручную отрезает последний байт у `openai_token` и `openai_token2`. На практике эти файлы должны заканчиваться переводом строки, иначе токен будет обрезан неправильно.

## Внешние зависимости

Бот умеет обращаться к следующим внешним сервисам:

- Telegram Bot API
- OpenAI Chat Completions API
- `http://127.0.0.1:10100/v1/completions`
- `http://127.0.0.1:10101/v1/completions`
- `http://localhost:11434/api/generate`
- `http://localhost:10110/translate`

Если локальные сервисы не запущены, соответствующие AI-режимы работать не будут.

## Быстрый запуск

1. Создать runtime-файлы и каталоги:

```bash
mkdir -p /home/sinaibot/captcha
touch /home/sinaibot/log
touch /home/sinaibot/msgs
printf '0.000000\n0.000000\n0.000000\n0\n' > /home/sinaibot/openai_billing
```

2. Заполнить секреты:

```text
/home/sinaibot/tgkeys2
/home/sinaibot/openai_token
/home/sinaibot/openai_token2
```

3. Запускать бота из каталога `src/`.
   Это важно, потому что генератор капчи вызывается через относительные пути `python/venv/bin/activate` и `python/captcha.py`.

```bash
cd src
go build -o govnobot .
./govnobot
```

Для локальной разработки:

```bash
cd src
go run .
```

## Что еще важно знать

- Разрешенные чаты захардкожены в `src/main.go` в переменной `allowedchats`.
- Список авторизованных пользователей захардкожен в `src/main.go` в `auth_users`.
- Путь к Telegram-токенам захардкожен в `src/teleapi.go`.
- Пути к логам и истории сообщений захардкожены в `src/utils.go`.
- В репозиторий уже закоммичены бинарник и Python virtualenv. Они могут быть устаревшими или привязанными к конкретной машине.

## Что желательно почистить потом

- Удалить из репозитория `src/govnobot` и собирать бинарник отдельно.
- Удалить `src/python/venv/` и пересоздать чистое окружение.
- Вынести абсолютные пути, chat ID и списки пользователей в конфиг.
- Добавить нормальный deployment-скрипт или systemd unit.
- Добавить тесты на разбор команд и обработку update-событий.
