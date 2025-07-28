TG Support Bot — это Laravel-сервис для организации приватной и структурированной поддержки клиентов через Telegram и ВКонтакте. Бот создаёт отдельные темы (топики) в Telegram-группе для каждого пользователя и синхронизирует сообщения между ними и менеджерами.

## Инструкции по установке:
1) [Создаём бота и группу в Telegram](https://github.com/prog-time/tg-support-bot/wiki/🤖-Создание-бота-и-группы-в-Telegram)
2) [Настраиваем Docker Compose](https://github.com/prog-time/tg-support-bot/wiki/%F0%9F%90%B3-%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0.-%D0%92%D0%B5%D1%80%D1%81%D0%B8%D1%8F-%D1%81-Docker-Compose.)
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

