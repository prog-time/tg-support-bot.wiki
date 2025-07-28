# ⚙ Базовая настройка файла конфигурации env

В данной статье я расскажу, какие параметры вам необходимо указать при стартовом запуске приложения.

!!! ВАЖНО! НЕ МЕНЯЙТЕ ЗНАЧЕНИЯ ПОРТОВ ДЛЯ DOCKER КОНТЕЙНЕРОВ, ЭТО МОЖЕТ ПРИВЕСТИ К ОТКАЗУ РАБОТУ ПРИЛОЖЕНИЙ !!!

## Базовые параметры для Laravel
```
// название приложения
APP_NAME=MyTgBot
// вывод ошибок
APP_DEBUG=false
// домен
APP_URL="https://test.ru"
```

## Доступы для Telegram
```
TELEGRAM_TOKEN=""
// пароль для защиты запроса
TELEGRAM_SECRET_KEY=""
// ID группы с сообщения
TELEGRAM_GROUP_ID=""
```

## Доступы для ВКонтакте
```
VK_TOKEN=""
VK_CONFIRM_CODE=""
VK_SECRET_CODE=""
```

## Доступы к базе данных
```
DB_CONNECTION=pgsql
DB_HOST=pgdb
DB_PORT=5432
DB_DATABASE=""
DB_USERNAME=""
DB_PASSWORD=""
```

## Docker переменные
```
# Переменные для PgAdmin
PGADMIN_EMAIL=app@domain.com
PGADMIN_PASSWORD=""

# Переменные для Redis
REDIS_HOST=redis
REDIS_PASSWORD=""

# Переменные для Grafana
GRAFANA_USER=admin
GRAFANA_PASSWORD=""
```
