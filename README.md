# Лабораторная № 2 — конструктор PostgreSQL

Графическое приложение на Python и Tkinter. Работает с таблицами схемы `lab_sql` выбранной базы PostgreSQL. Изменения структуры выполняются в транзакциях. Приложение показывает ошибки PostgreSQL и откатывает неудачную операцию.

## Запуск в Windows

Нужны Python 3.10+ с Tkinter и PostgreSQL. Можно использовать установленный PostgreSQL или Docker Desktop.

В PowerShell откройте папку проекта и выполните

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Для Docker вместо установки сервера можно запустить локальную базу

```powershell
docker compose up -d
docker compose ps
```

В окне «Подключение» для Docker укажите хост `localhost`, порт `5433`, базу `lab`, пользователя `lab`, пароль `lab_demo_password`. Для своего сервера введите его реквизиты. Пользователю базы нужны права на создание схемы и таблиц.

Нажмите «Демо-таблицы». Будут созданы `lab_sql.departments` и `lab_sql.employees` с примерами данных. Повторный запуск добавляет отсутствующие записи по ключам и не перезаписывает существующие. Используй учебную базу.

## Файлы

- `app.py` — интерфейс Tkinter.
- `core.py` — построение SQL и транзакционные подключения.
- `schema.sql` — демонстрационные таблицы и данные.
- `test_core.py`, `test_database.py` — тесты.
- `compose.yaml` — необязательный локальный PostgreSQL.
