В этой статье мы разберём процесс базовой настройки PgAdmin для работы с логами TG Support Bot.

ВНИМАНИЕ! Ранее PgAdmin работал напрямую через IP адрес с указанием порта к которому прикреплён docker compose контейнер. Сейчас PgAdmin работает на отдельном поддомене.

## Авторизация
Откройте в браузере адрес:
```
https://pgadmin.{ваш_домен}
```

Данные для входа указываются в **.env** файле:
* PGADMIN_EMAIL
* PGADMIN_PASSWORD

## Подключение к PgSQL
Для подключения в БД, необходимо сделать следующее:

1) Нажать на кнопку "Add new server"
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/a871036d-c209-4c6f-b78e-8d9e1926536e" />

2) Указать название подключения для отображения в меню.
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/b688adb5-4712-4f33-b966-74f86c717502" />

3) Прописать доступы для БД
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/6b73e6e8-5e74-4fcb-874e-4444f05cf321" />

