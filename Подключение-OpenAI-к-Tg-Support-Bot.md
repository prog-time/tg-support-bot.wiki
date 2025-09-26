Эта инструкция описывает, как настроить OpenAI для работы с TG Support Bot.

## Оплата аккаунта OpenAI
Для оплаты аккаунта OpenAI вы можете использовать зарубежные карты или Telegram бот [WantToPayBot](https://t.me/WantToPayBot?start=w17851188--SSXZB) для создания виртуальной карты.

<img width="727" height="442" alt="image" src="https://github.com/user-attachments/assets/8d02f73c-5238-42bc-a736-4d4798e896e0" />

## Получение API-ключа OpenAI
1) Перейдите в [OpenAI API Keys](https://platform.openai.com/account/api-keys)
2) Сгенерируйте новый ключ.
3) Скопируйте его и добавьте в **.env**:
```
OPENAI_API_KEY=ваш_api_ключ
```

## Настройка OpenAI в .env
Добавьте или измените следующие параметры в файле **.env**:
```
OPENAI_API_KEY=ваш_api_ключ
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini
OPENAI_MAX_TOKENS=2000
OPENAI_TEMPERATURE=0.7
```
Описание:
* **OPENAI_API_KEY** — API-ключ OpenAI.
* **OPENAI_BASE_URL** — базовый URL API (по умолчанию https://api.openai.com/v1).
* **OPENAI_MODEL** — используемая модель (например: gpt-4o-mini, gpt-4o, gpt-3.5-turbo).
* **OPENAI_MAX_TOKENS** — максимальное число токенов в ответе.
* **OPENAI_TEMPERATURE** — уровень креативности (0 = строгие ответы, 1 = креативные).

## Включение AI-помощника
Для включения AI, необходимо указать параметры в **.env**
```
AI_ENABLED=true
AI_DEFAULT_PROVIDER=openai
```