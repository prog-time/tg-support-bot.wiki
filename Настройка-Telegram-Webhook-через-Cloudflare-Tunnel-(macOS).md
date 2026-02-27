Данная инструкция позволяет быстро пробросить локальный сервер наружу с помощью cloudflared и подключить Telegram Webhook для разработки и тестирования бота.

***

Данная инструкция была предложена пользователем из Telegram сообщества. Автор бота для технической поддержки не проверял работу данной способа установки!

Инструкцию подготовил:
[@Flatroy](https://github.com/Flatroy)

***


## Требования
* macOS
* установленный [Homebrew](https://brew.sh/)
* Telegram Bot
* локально запущенный проект (например http://localhost:8000)

## Шаг 1 — Установка cloudflared

Откройте терминал и выполните:
```bash
brew install cloudflared
```
Проверьте установку:
```bash
cloudflared --version
```

## Шаг 2 — Запуск локального сервера

Убедитесь, что ваш проект уже запущен.

Пример:
```bash
http://localhost:8000
```
Если порт другой — используйте его далее.

## Шаг 3 — Создание публичного туннеля

Запустите:
```bash
cloudflared tunnel --url http://localhost:8000
```

После запуска вы увидите ссылку вида:
```bash
https://something-random.trycloudflare.com
```
Скопируйте её — это публичный адрес вашего сервера.

## Шаг 4 — Установка Telegram Webhook

1. Получите секрет из .env
```env
TELEGRAM_SECRET_KEY=xxx
```
2. Сформируйте URL вебхука
```
https://<ваш-домен>.trycloudflare.com/api/telegram/bot?max_connections=45&drop_pending_updates=true&secret_token=xxx
```

## Шаг 5 — Зарегистрируйте webhook в Telegram

Выполните команду в браузере или терминале:
```
https://api.telegram.org/bot<ВАШ_BOT_TOKEN>/setWebhook?url=https://<ваш-домен>.trycloudflare.com/api/telegram/bot?max_connections=45&drop_pending_updates=true&secret_token=xxx
```

## Проверка
Проверьте статус:
```
https://api.telegram.org/bot<ВАШ_BOT_TOKEN>/getWebhookInfo
```

Должно вернуться:
```
{
  "ok": true,
  "result": {
    "url": "https://...",
    "pending_update_count": 0
  }
}
```


## 💡 Полезные советы

Cloudflare URL меняется при каждом запуске → нужно заново ставить webhook

Для постоянного URL используйте cloudflared tunnel login + named tunnel

Если бот не отвечает:
* проверьте порт
* проверьте secret_token
* убедитесь, что сервер запущен
* проверьте логи cloudflared