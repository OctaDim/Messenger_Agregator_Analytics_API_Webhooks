# MessengerAgregator_Analytics

[English](/README_ENG.md) · [Русский](/README.md) · [English (PDF)](/README_ENG.pdf) · [Русский (PDF)](/README.pdf)

## Архив сообщений и диалогов

MessengerAgregator_Analytics принимает события мессенджеров, сохраняет историю в PostgreSQL и отдаёт её по HTTP. Сайт может подгрузить старую переписку, а оператор — найти беседу PACT и просмотреть её сообщения в SQLAdmin.

### Карта связей сервиса

```mermaid
mindmap
  root((Analytics))
    TLT / Telethon
      Передаёт события Telegram
    Веб-кабинет
      Запрашивает историю диалога
    PostgreSQL
      Хранит события и беседы
    S3 / MinIO
      Хранит файлы по ссылкам из событий
    Оператор
      Открывает беседы PACT в SQLAdmin
    PACT
      Присылает вебхуки и отвечает на запросы API
```

Луч связывает сервис с участником обмена. Для S3 связь косвенная: в архив попадают только метаданные объекта.

### Что проходит через границу сервиса

| Подключение | Обмен данными |
|---|---|
| Telegram через TLT | Внешний менеджер работает с живыми диалогами и отправляет нормализованные события. Analytics отвечает за сохранённую историю. |
| PACT | Поставщик присылает вебхуки. По отдельным запросам адаптер читает беседы и сообщения из внешнего PACT API. |
| PostgreSQL | SQLAlchemy использует синхронное соединение для инициализации и асинхронные сессии для обработки запросов. |
| S3 / MinIO | Внешнее объектное хранилище для файлов. Analytics записывает в PostgreSQL полученные bucket, key, endpoint и URI. |
| RabbitMQ | В репозитории есть Compose для брокера. В текущем приложении FastAPI обработчики очереди не зарегистрированы. |

**В репозитории**

- [main.py](main.py)
- [PROJECT_ARCHITECTURE.md](PROJECT_ARCHITECTURE.md)

## Как правка попадает в историю

Клиент присылает новое сообщение, затем меняет его текст. Для архива это два события. По идентификатору сообщения обработчик правки ищет предыдущую запись и, если находит её, добавляет старый текст и описание изменений.

### Одно сообщение, две архивные записи

```mermaid
flowchart TD
    a["NewMessage<br/>«Встреча в 10»"]
    b["MessageEdited<br/>«Встреча в 11»"]
    c["Новая запись<br/>текст сообщения"]
    d["Поиск по ev_id<br/>предыдущий текст"]
    e["Архивная запись 41<br/>action = new"]
    f["Архивная запись 42<br/>action = edited"]
    a --> c
    b --> d
    c --> e
    d --> f
```

Условный пример. Текст и номера записей приведены для иллюстрации.

### Обработка Global API

| Входное событие | Действие обработчика |
|---|---|
| NewMessage, ClientSentNewMessage | Дополняет событие полями нового сообщения и передаёт данные на запись. |
| MessageEdited | Ищет сообщение по ev_id. При наличии старой записи вычисляет различия в тексте. |
| MessageDeleted, MessageRead | Для удаления перебирает идентификаторы. Для прочтения ищет сообщение по ev_max_id с повторными попытками. |
| ChatAction, UserUpdate | Дополняет сведения о действии в чате или об изменении пользователя. |

> **Что означает HTTP 200.** Global API проверяет auth_data и схему тела. Событие из настроенного списка пропуска может получить HTTP 200 без записи. Для проверки приёма конкретного сообщения найдите его в архиве того же аккаунта и диалога.

**В репозитории**

- [fast_api/app_global_api_webhooks/router_global_api_webhooks.py](fast_api/app_global_api_webhooks/router_global_api_webhooks.py)
- [utils_specific/get_additional_event_data.py](utils_specific/get_additional_event_data.py)

## Что хранится в PostgreSQL

Глобальный архив хранит события в одной таблице. В модели PACT беседа связана с сообщениями, а вложения и дополнительные сведения ссылаются на локальный ключ сообщения.

### Связи таблиц PACT

```mermaid
flowchart TD
    c["webhook_conversation<br/>локальная беседа"]
    m["webhook_message<br/>сообщение беседы"]
    a["message_attachments<br/>вложения"]
    d["message_details<br/>детали"]
    r["message_reactions<br/>реакции"]
    c --> m
    m --> a
    m --> d
    m --> r
```

Стрелка ведёт от родительской записи к таблице с внешним ключом. Показана часть модели.

### Как найти данные

| Таблица / ключ | Что искать |
|---|---|
| webhook_global_api | События аккаунта. Поле id служит курсором архива, ev_id хранит идентификатор сообщения у источника. |
| webhook_conversation.local_id | Локальный ключ беседы PACT. Сообщение ссылается на него через conversation_local_id. |
| webhook_message.local_id | К нему привязаны вложения, детали, реакции и модель audio_message_transcription. |
| chats_subject_name | Тематики бесед. Справочники plus_keywords и minus_keywords хранят ключевые слова. |
| admin_auth_role | Учётные записи для входа оператора в SQLAdmin. |

> **Где искать вложение.** В глобальном архиве s3_bucket и s3_key указывают на объект. s3_endpoint и s3_uri поступают вместе с метаданными. Тело файла хранится отдельно от строки события.

**В репозитории**

- [db_postgres/postgres_models/webhook_global_model.py](db_postgres/postgres_models/webhook_global_model.py)
- [db_postgres/postgres_models/_pact_pgs_models](db_postgres/postgres_models/_pact_pgs_models)

## Как подгрузить старые сообщения

POST /global_msg_aggregator/dialog_messages_archive возвращает страницу одного диалога. Запрос ограничен идентификатором и именем веб-аккаунта, конфигурацией Telethon и полем собеседника, выбранным по peer_storage_type.

### Пример тела запроса

```json
{
  "auth_data": {"username": "<логин>", "password": "<пароль>"},
  "web_account_data": {
    "web_account_id": "demo-01", "web_account_username": "demo"
  },
  "dialog_request_data": {
    "messenger_type": "telegram", "config_name": "demo-session",
    "peer_id": 701, "peer_type": "PeerUser",
    "peer_storage_type": "user", "messages_limit": 2
  }
}
```

### Как выбирается поле собеседника

| peer_storage_type | Колонка webhook_global_api |
|---|---|
| user | ev_peer_id_user_id |
| chat | ev_peer_id_chat_id |
| channel | ev_peer_id_channel_id |

**В репозитории**

- [fast_api/app_get_dialog_messages_archive/scheme_dialog_messages_archive.py](fast_api/app_get_dialog_messages_archive/scheme_dialog_messages_archive.py)
- [db_postgres/postgres_queries/qry_get_dialog_messages_archive.py](db_postgres/postgres_queries/qry_get_dialog_messages_archive.py)

## Два запроса к истории диалога

В примере у выбранного диалога три архивные записи с идентификаторами 40, 41 и 42. Веб-кабинет запрашивает по две записи и подгружает более раннюю страницу, когда пользователь прокручивает переписку вверх.

### Обмен между кабинетом, API и базой

```mermaid
sequenceDiagram
    participant P0 as Веб-кабинет
    participant P1 as Архивный API
    participant P2 as PostgreSQL
    Note over P0,P2: Первая страница
    P0->>P1: messages_limit = 2
    P1->>P2: По убыванию id, до 3 строк
    P2-->>P1: Найдены 42, 41, 40
    P1-->>P0: Записи [41, 42], курсор 41
    Note over P0,P2: Более ранняя страница
    P0->>P1: before_archive_id = 41
    P1->>P2: id #60; 41, до 3 строк
    P2-->>P1: Найдена 40
    P1-->>P0: Запись [40], has_older = false
```

### Курсор на примере трёх событий

| Запрос | archive_messages по archive_id | has_older | Следующий курсор |
|---|---|---|---|
| Первая страница | [41, 42] | true | 41 |
| before_archive_id = 41 | [40] | false | 40 |

> **Когда остановить подгрузку.** База читает строки по убыванию id и берёт одну запасную. API разворачивает страницу в порядок возрастания id. Пока has_older равен true, передавайте next_before_archive_id. На последней непустой странице курсор тоже может быть заполнен.

**В репозитории**

- [fast_api/app_get_dialog_messages_archive/router_get_dialog_messages_archive.py](fast_api/app_get_dialog_messages_archive/router_get_dialog_messages_archive.py)
- [db_postgres/postgres_queries/qry_get_dialog_messages_archive.py](db_postgres/postgres_queries/qry_get_dialog_messages_archive.py)

## API сайта и панель оператора

Для переписки Telegram сайт обращается к Global API. Для разбора беседы PACT оператор открывает /admin_panel, входит под учётной записью SQLAdmin и выбирает нужное представление.

### Что открыть для конкретной задачи

| Задача | Интерфейс | Результат |
|---|---|---|
| Посмотреть ленту аккаунта | Global API · all_messages | Нумерованная страница, число строк в ней и общий размер выборки. |
| Пролистать один диалог | Global API · dialog_messages_archive | Архивные события по курсору, текст, автор, даты и доступные метаданные вложений. |
| Найти беседу PACT | SQLAdmin · беседы | Отбор по провайдеру, признаку группы и состоянию ответа. |
| Разобрать сообщение | SQLAdmin · сообщения | Просмотр существующих записей. Фильтры по компании, беседе и типу вложения. |
| Изменить справочники | SQLAdmin · тематики и слова | Три представления для тематик чатов, положительных и отрицательных ключевых слов. |

### Путь оператора в SQLAdmin

```mermaid
flowchart LR
    u["Беседы<br/>фильтр по провайдеру"]
    c["Карточка беседы<br/>локальный ключ"]
    m["Сообщения<br/>фильтр по беседе"]
    u --> c
    c --> m
```

Сначала найдите беседу и возьмите её local_id. В списке сообщений используйте фильтр по беседе.

> **Если записи нет в панели.** Пять представлений SQLAdmin относятся к беседам PACT и справочникам. Нормализованные события Telegram проверяйте в Global API по тому же веб-аккаунту. Для одного диалога укажите также config_name и peer.

**В репозитории**

- [admin_panel/admin_views/_pact_admin_views](admin_panel/admin_views/_pact_admin_views)
- [fast_api/app_get_paginated_messages/router_get_all_messages.py](fast_api/app_get_paginated_messages/router_get_all_messages.py)

## Зарегистрированные маршруты

Префикс и суффикс в таблицах образуют полный путь. Все операции в двух группах используют POST. Список регистрации находится в main.py, схемы запросов доступны в Swagger UI по /docs.

### Global API   /global_msg_aggregator

| Суффикс | Назначение |
|---|---|
| /global_api_webhooks/ | Принять нормализованное событие. Учётные данные передаются в auth_data. |
| /global_api_health_check | Проверить HTTP и учётные данные. JSON верхнего уровня содержит username и password. |
| /all_messages | Получить ленту веб-аккаунта. В pagination_data передаются current_page и messages_per_page. |
| /dialog_messages_archive | Получить историю выбранного диалога. Размер страницы по умолчанию — 200 событий. |

### PACT и отладка   /aggregator_api

| Суффикс | Назначение |
|---|---|
| /webhooks_1/ | Входящий вебхук PACT. Обработчик содержит ветви для авторизации канала, бесед, сообщений и вложений. |
| /pct_all_conversations/ | Запросить беседы компании во внешнем PACT API. |
| /conversation_messages/ | Запросить сообщения указанной беседы в PACT. |
| /message_data_by_id/ | Прочитать отдельное сообщение по ID через PACT API. |
| /develop_test_endpoint/ | Отладочный обработчик-заглушка. |

> **Вход через браузер.** GET / перенаправляет в Swagger UI. Описание схем также доступно по /redoc, машиночитаемый контракт — по /openapi.json. Модули получения компаний, деталей беседы и экстренного звонка отсутствуют в списке опубликованных маршрутов.

> **Особенность входящего PACT-вебхука.** В текущем коде помощник валидации возвращает словарь, а обработчик обращается к нему как к объекту через .object. Для событий, доходящих до этого обращения, обработка прерывается до сохранения. Это касается входящего вебхука PACT.

**В репозитории**

- [main.py](main.py)
- [utils_common/validate_log_pydantic_errors.py](utils_common/validate_log_pydantic_errors.py)
- [fast_api/_pact_fastapi_aps/app_pact_webhooks/router_pact_webhooks.py](fast_api/_pact_fastapi_aps/app_pact_webhooks/router_pact_webhooks.py)

## Где искать реализацию

Точка входа main.py собирает FastAPI, регистрирует маршруты и подключает SQLAdmin. Ниже показаны каталоги, через которые проходит запрос, и файлы для настройки локального окружения.

### Структура проекта · основные пути

```text
MessengerAgregator_Analytics/
├── main.py                         запуск, маршруты, панель
├── requirements.txt                зависимости Python
├── fast_api/                       HTTP и схемы Pydantic
│   ├── app_global_api_webhooks/    входящие события
│   ├── app_get_dialog_messages_archive/
│   ├── app_get_paginated_messages/
│   └── _pact_fastapi_aps/          вебхуки и клиент PACT
├── db_postgres/
│   ├── postgres_conn/              соединения и сессии
│   ├── postgres_init/              создание таблиц и ролей
│   ├── postgres_models/            таблицы SQLAlchemy
│   └── postgres_queries/           запросы ленты и архива
├── admin_panel/                    представления и шаблоны
├── configs/                        настройки и фильтры
├── utils_specific/                 дополнение событий
├── utils_common/                   общие функции
├── meta_classes/                   метакласс singleton
├── docker_compose/                 инфраструктура и runbook
├── _docs/                          образцы конфигурации
└── _tests/                         проверки и контракты
```

### Что читать вместе

| Задача | Связанные части проекта |
|---|---|
| Добавить событие | Схема в app_global_api_webhooks, ветвь в обработчике, обогащение в utils_specific, поля в webhook_global_model.py. |
| Изменить страницу истории | Схема и маршрут app_get_dialog_messages_archive, SQL-запрос qry_get_dialog_messages_archive.py, контракт в _tests/fast_api. |
| Добавить таблицу | ORM-модель и её импорт в db_tables_init_imports.py. На старте используется metadata.create_all. Изменение существующих таблиц требует отдельного шага. |

**В репозитории**

- [db_postgres/postgres_init/db_tables_init_imports.py](db_postgres/postgres_init/db_tables_init_imports.py)
- [_tests/fast_api/test_dialog_messages_archive_contract.py](_tests/fast_api/test_dialog_messages_archive_contract.py)

## Настройки API и хранилищ

Для Global API нужны Python 3.12, зависимости из requirements.txt и доступный PostgreSQL. Настройки читаются при импорте. Запускайте main.py из корня репозитория после подготовки локальных файлов.

### Подготовить локальные параметры

| Файлы | Что согласовать |
|---|---|
| .configs_api.ini, .env | Адрес, порт, учётные данные API и ключ сессии. Отдельная пара для тестов читается из .env. |
| .configs_postgres.ini | Хост, порт, база и учётные данные должны соответствовать выбранному экземпляру PostgreSQL. |
| .configs_sqladmin.ini | Учётные записи для начального заполнения панели. Перед запуском проверьте флаги создания отладочных пользователей. |
| .configs_pact_api.ini, .configs_s3_minio.ini | URL и токен PACT, параметры S3. Загрузчик читает обе конфигурации даже при работе только с архивом. |

> **На чистой копии.** Образцы лежат в _docs/msgs_aggreg_sensitive_config_samples/. Создайте рабочие копии без .example, подставьте свои значения и сверьте имена секций с configs/settings.py. Например, обычный профиль Linux читает API_unix_localhost и POSTGRES_unix_localhost. Для Compose PostgreSQL подготовьте docker_compose/.env_local_postgres по образцу .env.postgres.example.

### Как ссылка связывает событие с файлом

```mermaid
flowchart LR
    w["Входящий вебхук<br/>метаданные файла"]
    p["Строка PostgreSQL<br/>s3_bucket + s3_key"]
    s["Объект S3 / MinIO<br/>содержимое файла"]
    w --> p
    p --> s
```

Пара bucket и key в архивной записи указывает на объект в MinIO. Байты файла остаются в объектном хранилище.

**В репозитории**

- [configs/settings.py](configs/settings.py)
- [_docs/msgs_aggreg_sensitive_config_samples/README.md](_docs/msgs_aggreg_sensitive_config_samples/README.md)
- [docker_compose/S3_MINIO_RUNBOOK.md](docker_compose/S3_MINIO_RUNBOOK.md)

## От запуска базы до проверки архива

После подготовки конфигурации запустите локальный PostgreSQL или подключитесь к существующему экземпляру. Для подключения к уже работающей базе пропустите команду Docker Compose.

### Команды из корня · после настройки файлов

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
docker compose --env-file docker_compose/.env_local_postgres \
  -f docker_compose/local_docker-compose_postgres.yaml up -d
python main.py
```

### Как проверить запуск

| Проверка | Ожидаемый результат |
|---|---|
| Открыть /docs на API_HOST:API_PORT | Swagger UI показывает маршруты. Вызов global_api_health_check с username и password подтверждает доступ к API. |
| Запросить архив диалога | HTTP 200 и массив archive_messages, в том числе пустой. Этот запрос проверяет чтение из PostgreSQL. |
| Проверить контракт без БД | Команда unittest ниже проверяет регистрацию маршрута и выбор поля собеседника. |

### Статическая проверка контракта архива

```bash
python -m unittest _tests.fast_api.test_dialog_messages_archive_contract
```

> **Если приложение не стартует.** При ошибке NoSectionError сравните имя секции в локальном INI с профилем в settings.py. При ошибке подключения к БД проверьте готовность PostgreSQL и опубликованный порт. Создание таблиц запускается из main.py до Uvicorn.

**В репозитории**

- [main.py](main.py)
- [docker_compose/POSTGRES_RUNBOOK.md](docker_compose/POSTGRES_RUNBOOK.md)
- [_tests/fast_api/test_dialog_messages_archive_contract.py](_tests/fast_api/test_dialog_messages_archive_contract.py)
