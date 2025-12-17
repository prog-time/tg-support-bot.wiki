Эта инструкция описывает, как настроить GigaChat для работы с TG Support Bot.

## Получение API-ключа GigaChat

Для подключения GigaChat API, вам необходимо перейти в личный кабинет, в раздел "Настройка API". Здесь вам необходимо скопировать ключи доступа, которые в дальнейшем нужно будет записать в .env.

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/4fbc38ce-e610-4536-bd68-74b4dbcebe11" />

Вот все параметры которые нужны для подключение AI помощника через GigaChat:
```
GIGACHAT_CLIENT_SECRET - Authorization key
GIGACHAT_BASE_URL - статичное значение "https://gigachat.devices.sberbank.ru/api/v1"
GIGACHAT_CLIENT_ID - Client ID
GIGACHAT_MODEL - на текущий момент доступна модель GigaChat-2-Max
GIGACHAT_MAX_TOKENS=1000
GIGACHAT_TEMPERATURE=0.7
GIGACHAT_CERT_PATH - путь к cert файлу, который вы положите в проект, в директорию certs
```

## Получение сертификата Минцифры

Для отправки запросов необходимо получить сертификат безопасности.

https://developers.sber.ru/docs/ru/gigachat/certificates

По итогу вы получите файл с расширением **.crt**, который необходимо поместить в директорию **storage/certs**.

Путь к файлу указываем в параметр **GIGACHAT_CERT_PATH**. Путь указываем относительно директории storage.
```
GIGACHAT_CERT_PATH="certs/russian_trusted_root_ca_pem.crt"
```


