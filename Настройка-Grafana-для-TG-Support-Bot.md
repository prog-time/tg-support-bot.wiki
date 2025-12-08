В этой статье мы разберём процесс базовой настройки Grafana для работы с логами TG Support Bot.

ВНИМАНИЕ!
Ранее Grafana работала напрямую через IP адрес с указанием порта к которому прикреплён docker compose контейнер.
Сейчас Grafana работает на отдельном поддомене https://grafana.{ваш_домен}.

## Авторизация
Откройте в браузере адрес:
```
https://grafana.{ваш_домен}
```

Данные для входа указываются в **.env** файле:
* GRAFANA_USER
* GRAFANA_PASSWORD

## Подключение Loki
После входа в Grafana необходимо подключить Loki, чтобы просматривать логи бота.
1) Перейдите в раздел Connections.

2) В поиске введите Loki и выберите его из списка.
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/b17fb69b-acce-44f6-8b2f-1eee3187ceba" />

3) На странице подключения укажите адрес Loki.

По умолчанию это:
```
http://loki:3100
```

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/99d61a38-2a22-41eb-86ef-23a9863d4096" />

4) Нажмите **"Save & test"** для сохранения и проверки подключения.

## Просмотр логов
Чтобы открыть логи, выполните следующие шаги:

1) Перейдите в раздел Explore.
2) В качестве источника данных выберите подключённый Loki.

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/f017984f-f836-4b17-a0a0-5a78e7a32127" />

На этом базовая настройка Grafana завершена! 🎉