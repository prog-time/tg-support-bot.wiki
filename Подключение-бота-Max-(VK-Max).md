## Что такое Max

Max — мессенджер экосистемы VK/Mail.ru. Модуль `app/Modules/Max/` принимает входящие сообщения через вебхук и пересылает их в Telegram-группу поддержки. Ответы менеджеров доставляются пользователю обратно в Max.

Эндпоинт вебхука: `POST /api/max/bot`

---

## 1. Создание бота в Max

1. Перейдите на платформу и авторизуйтесь https://business.max.ru/

<img width="800px" height="fit-content" alt="image" src="https://github.com/user-attachments/assets/8787bfac-ff55-45fd-ae4c-ce5063ceab44" />

2. Заолните форму для создания нового бота в MAX

<img width="800px" height="fit-content" alt="image" src="https://github.com/user-attachments/assets/ac9fe345-bb21-4fe7-8f57-bf8ee06c8d83" />

3. После создания бота, скопируйте полученный **токен** — он понадобится для `MAX_TOKEN`

<img width="800px" height="fit-content" alt="image" src="https://github.com/user-attachments/assets/97fa774d-14ed-4db4-9e3e-7b9692bc3a79" />

---

## 2. Настройка переменных окружения

Откройте `.env` на сервере и добавьте:

```env
MAX_TOKEN="ваш_токен_бота"
MAX_SECRET_KEY="придумайте_произвольный_секретный_ключ"
```

> `MAX_SECRET_KEY` — произвольная строка для верификации запросов от Max.
> Max будет передавать её в заголовке `X-Max-Bot-Api-Secret` при каждом вебхук-запросе.

Перезапустите контейнер, чтобы конфиг применился:

```bash
docker compose restart app
```

---

## 3. Регистрация вебхука

Max не имеет веб-интерфейса для регистрации вебхука. Регистрация выполняется через API с помощью токена бота.

### 3.1. Через curl

```bash
curl -X POST "https://platform-api.max.ru/subscriptions" \
  -H "Authorization: Bearer ВАШ_MAX_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://ВАШ_ДОМЕН/api/max/bot",
    "update_types": ["message_created"],
    "secret": "ВАШ_MAX_SECRET_KEY"
  }'
```

**Ожидаемый ответ:**
```json
{ "success": true }
```

### 3.2. Через Artisan Tinker

```bash
docker exec -it pet php artisan tinker
```

```php
use MaxBotApi\Config;
use MaxBotApi\MaxClient;

$client = new MaxClient(new Config(config('traffic_source.settings.max.token')));
$result = $client->subscriptions->subscribe(
    url: config('app.url') . '/api/max/bot',
    updateTypes: ['message_created'],
    secret: config('traffic_source.settings.max.secret_key'),
);
echo $result ? 'OK' : 'FAILED';
```

### 3.3. Допустимые порты для вебхука

Max принимает вебхуки только на следующих портах:

| Порты |
|---|
| 80, 443 |
| 8080, 8443 |
| 16384–32383 |

---

## 4. Проверка регистрации вебхука

```bash
curl "https://platform-api.max.ru/subscriptions" \
  -H "Authorization: Bearer ВАШ_MAX_TOKEN"
```

**Ожидаемый ответ:**
```json
{
  "subscriptions": [
    {
      "url": "https://ваш-домен.com/api/max/bot",
      "time": 1700000000000,
      "update_types": ["message_created"]
    }
  ]
}
```

---

## 5. Полный чек-лист подключения

- [ ] Бот создан через @metabot, токен получен
- [ ] `MAX_TOKEN` задан в `.env`
- [ ] `MAX_SECRET_KEY` задан в `.env`
- [ ] Контейнер перезапущен (`docker compose restart app`)
- [ ] Вебхук зарегистрирован через API (шаг 3)
- [ ] Регистрация вебхука подтверждена (шаг 4)
- [ ] Ручной тест эндпоинта возвращает `ok` (шаг 5)
- [ ] Тестовое сообщение от пользователя Max появляется в Telegram-группе
- [ ] Ответ менеджера из Telegram доставляется в Max

---

## 6. Диагностика проблем

### 6.1. Вебхук не регистрируется

- Убедитесь, что домен доступен извне и работает по HTTPS
- Проверьте, что порт входит в список допустимых (80, 443, 8080, 8443, 16384–32383)
- Проверьте корректность токена в `MAX_TOKEN`

### 6.2. Эндпоинт возвращает 403

- Убедитесь, что `MAX_SECRET_KEY` в `.env` совпадает со значением `secret` при регистрации вебхука
- Убедитесь, что в curl-запросе передаётся заголовок `X-Max-Bot-Api-Secret` с правильным значением

### 6.3. Сообщение не появляется в Telegram-группе

Проверьте логи приложения:

```bash
docker exec -it pet tail -f storage/logs/laravel.log
```

Или логи Loki (если настроен Grafana):

```bash
docker exec -it pet php artisan queue:work --once
```

Убедитесь, что очередь работает:

```bash
docker exec -it pet php artisan queue:work
```

### 6.4. Удаление вебхука (сброс)

```bash
curl -X DELETE "https://platform-api.max.ru/subscriptions" \
  -H "Authorization: Bearer ВАШ_MAX_TOKEN"
```

После сброса повторно зарегистрируйте вебхук (шаг 3).

---

## Ссылки

- SDK: [prog-time/max-php-sdk](https://github.com/prog-time/max-php-sdk)
- Max Bot API: [dev.max.ru](https://dev.max.ru)
