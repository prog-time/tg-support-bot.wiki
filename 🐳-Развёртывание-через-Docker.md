## Установите зависимости
Убедитесь, что на вашей системе установлены:
* Docker
* Docker Compose

Проверьте в терминале:
```
docker -v
docker-compose -v
```
## Настройки домена
Для работы бота вам необходимо зарегистрировать домен, арендовать VPS (или выделенный сервер) и настроить DNS для домена, указав в "A" записи адрес выделенного сервера. 

## Клонируйте репозиторий
```
git clone https://github.com/prog-time/tg-support-bot.git
```

## Настройте окружение
Создайте файл .env на основе примера:
```
cp .env.example .env
```

Заполните минимальные обязательные переменные:
```
APP_URL=https://your-domain.com
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_GROUP_ID=-1001234567890
TELEGRAM_SECRET_KEY=your_custom_key
```
_Для получения Telegram Group ID и Bot Token см. инструкцию подключения Telegram-бота._

## Соберите и запустите контейнеры
```
docker-compose up -d --build
```

Будут запущены сервисы:
* nginx — веб-сервер
* app — Laravel-приложение
* postgres — база данных
* pgadmin — админка для PostgreSQL
* grafana и loki — для логов и мониторинга

## Установите зависимости и миграции
Зайдите в контейнер Laravel:
```
docker-compose exec app bash
```
Внутри контейнера:
```
composer install
php artisan migrate
```

## Настройка SSL на сервере (Nginx + Let's Encrypt)
### Установите nginx и certbot
```
sudo apt update
sudo apt install nginx certbot python3-certbot-nginx
```
### Настройте прокси-конфиг для Nginx
Создайте файл /etc/nginx/sites-available/{домен}:
```
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass         http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```
### Активируйте конфигурацию:
```
sudo ln -s /etc/nginx/sites-available/support-bot /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```
### Выпустите SSL-сертификат
```
sudo certbot --nginx -d your-domain.com
```
### Убедитесь, что в .env Laravel указан правильный внешний URL
```
APP_URL=https://your-domain.com
```

## Установка вебхука (Telegram)
```
curl https://your-domain.com/api/telegram/set_webhook
```

## Полезные адреса
* Приложение: https://your-domain.com
* Grafana: http://localhost:3000
* pgAdmin: http://localhost:5050


