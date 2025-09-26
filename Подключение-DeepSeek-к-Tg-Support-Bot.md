Эта инструкция описывает, как настроить DeepSeek для работы с TG Support Bot.

## Оплата аккаунта DeepSeek
Для оплаты аккаунта DeepSeek вы можете использовать зарубежные карты или Telegram бот [WantToPayBot](https://t.me/WantToPayBot?start=w17851188--SSXZB) для создания виртуальной карты.

<img width="727" height="442" alt="image" src="https://github.com/user-attachments/assets/8d02f73c-5238-42bc-a736-4d4798e896e0" />

## Получение API-ключа DeepSeek
1. Перейдите в [DeepSeek API](https://platform.deepseek.com/) (нужна регистрация).
2. Сгенерируйте новый Client Secret.
3. Скопируйте его и добавьте в **.env**:
```
DEEPSEEK_CLIENT_SECRET=ваш_api_ключ
```

## Настройка DeepSeek в .env
Добавьте или измените следующие параметры в файле **.env**:
```
DEEPSEEK_CLIENT_SECRET=ваш_api_ключ
DEEPSEEK_BASE_URL=https://api.deepseek.com/chat/completions
DEEPSEEK_MODEL=deepseek-chat
DEEPSEEK_MAX_TOKENS=1000
DEEPSEEK_TEMPERATURE=0.7
```
Описание:

* **DEEPSEEK_CLIENT_SECRET** — ваш API-ключ DeepSeek.

* **DEEPSEEK_BASE_URL** — базовый URL API DeepSeek (по умолчанию https://api.deepseek.com/chat/completions).

* **DEEPSEEK_MODEL** — используемая модель (например: deepseek-chat).

* **DEEPSEEK_MAX_TOKENS** — максимальное число токенов в ответе.

* **DEEPSEEK_TEMPERATURE** — уровень креативности (0 = строгие ответы, 1 = креативные).

## Включение AI-помощника
Для включения AI через DeepSeek, необходимо указать параметры в **.env**:
```
AI_ENABLED=true
AI_DEFAULT_PROVIDER=deepseek
```