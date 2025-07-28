TG Support Bot — это Laravel-сервис для организации приватной и структурированной поддержки клиентов через Telegram и ВКонтакте. Бот создаёт отдельные темы (топики) в Telegram-группе для каждого пользователя и синхронизирует сообщения между ними и менеджерами.

## Инструкции по установке:
1) [Создаём бота и группу в Telegram](https://github.com/prog-time/tg-support-bot/wiki/🤖-Создание-бота-и-группы-в-Telegram)
2) [Настраиваем Docker Compose](https://github.com/prog-time/tg-support-bot/wiki/Настройка-через-Docker-Compose)
https://github.com/prog-time/tg-support-bot/wiki/🐳-Подключение-и-настройка-проекта.-Версия-с-Docker-Compose.
3) [Подключение ВКонтакте](https://github.com/prog-time/tg-support-bot/wiki/🔗-Интеграция-с-ВКонтакте-(Callback-API))

## 📌 Основные возможности
* 🧵 Создание топиков в Telegram-группе для каждого клиента
* 🕵️‍♂️ Приватность: клиент не видит менеджеров, общается только с ботом
* 📎 Поддержка текстов, фото, файлов, голосовых, контактов и т.д.
* 🐳 Быстрый запуск через Docker Compose
* 📊 Мониторинг логов и метрик через Grafana + Loki

## 🔐 Безопасность и SSL
Поддержка HTTPS обязательна для работы с VK и Telegram.
См. раздел: Настройка SSL

## 🛠 Технологии проекта
* Laravel 10
* Telegram Bot API
* VK Callback API
* Docker / Docker Compose
* PostgreSQL
* Redis
* Grafana + Loki
* PgAdmin

## 🤝 Вклад в проект
Проект с открытым исходным кодом.
Открывайте Issues, присылайте Pull Requests, предлагайте улучшения.

## 📄 Лицензия
Проект распространяется под лицензией MIT.

