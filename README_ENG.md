# MessengerAgregator_Analytics

[English](/README_ENG.md) · [Русский](/README.md) · [English (PDF)](/README_ENG.pdf) · [Русский (PDF)](/README.pdf)

## Message and conversation archive

MessengerAgregator_Analytics receives events from messaging services, stores conversation history in PostgreSQL and serves it over HTTP. The web client can load earlier messages, and operators can find a PACT conversation and read its messages in SQLAdmin.

### How the service connects to other systems

```mermaid
mindmap
  root((Analytics))
    TLT / Telethon
      Sends Telegram events
    Web client
      Requests conversation history
    PostgreSQL
      Stores events and conversations
    S3 / MinIO
      Stores files referenced by events
    Operator
      Opens PACT conversations in SQLAdmin
    PACT
      Sends webhooks and serves API requests
```

Each line connects Analytics to a participant. The S3 connection is indirect. Analytics archives the object metadata, while S3 stores the file.

### Service integrations

| Integration | Data exchanged |
|---|---|
| Telegram via TLT | An external manager handles live conversations and sends normalized events to Analytics, which stores their history. |
| PACT | PACT sends webhooks. On request, the adapter also retrieves conversations and messages from the external PACT API. |
| PostgreSQL | SQLAlchemy uses a synchronous connection for initialization and asynchronous sessions to handle requests. |
| S3 / MinIO | External object storage holds the files. Analytics records the bucket, key, endpoint and URI it receives in PostgreSQL. |
| RabbitMQ | The repository includes a Compose configuration for the broker. The FastAPI application currently has no queue handlers registered. |

**Source files**

- [main.py](/main.py)
- [PROJECT_ARCHITECTURE.md](/PROJECT_ARCHITECTURE.md)

## How a message edit enters the archive

When a client sends a message and then edits it, the archive receives two events. The edit handler uses the source message ID to find the previous record. If it finds one, it includes the original text and a description of the changes in the edit record.

### One message, two archive records

```mermaid
flowchart TD
    a["NewMessage<br/>Meeting at 10"]
    b["MessageEdited<br/>Meeting at 11"]
    c["New record<br/>message text"]
    d["Look up ev_id<br/>previous text"]
    e["Archive record 41<br/>action = new"]
    f["Archive record 42<br/>action = edited"]
    a --> c
    b --> d
    c --> e
    d --> f
```

The message text and archive IDs are examples.

### How the Global API handles events

| Incoming event | Handler behavior |
|---|---|
| NewMessage, ClientSentNewMessage | Adds fields for the new message and passes the event on for storage. |
| MessageEdited | Looks up the message by ev_id. If a previous record exists, compares the two versions of the text. |
| MessageDeleted, MessageRead | For deletions, iterates over the message IDs. For read events, looks up the message by ev_max_id and retries the lookup if needed. |
| ChatAction, UserUpdate | Adds details about the chat action or the change to the user. |

> **What HTTP 200 means.** The Global API validates auth_data and the request body schema. An event on the configured skip list can receive HTTP 200 even if the handler skips the write. To confirm that a specific message was saved, look it up in the archive for the same account and conversation.

**Source files**

- [fast_api/app_global_api_webhooks/router_global_api_webhooks.py](/fast_api/app_global_api_webhooks/router_global_api_webhooks.py)
- [utils_specific/get_additional_event_data.py](/utils_specific/get_additional_event_data.py)

## What PostgreSQL stores

The global archive keeps events in a single table. In the PACT model, a conversation has messages. Attachments and other message details reference the local message key.

### PACT table relationships

```mermaid
flowchart TD
    c["webhook_conversation<br/>local conversation"]
    m["webhook_message<br/>conversation message"]
    a["message_attachments<br/>attachments"]
    d["message_details<br/>details"]
    r["message_reactions<br/>reactions"]
    c --> m
    m --> a
    m --> d
    m --> r
```

Each arrow runs from a parent record to a table that holds a foreign key. The diagram shows part of the model.

### Where to find a record

| Table or key | What it contains |
|---|---|
| webhook_global_api | Account events. The id field serves as the archive cursor. The ev_id field holds the source message ID. |
| webhook_conversation.local_id | The local key for a PACT conversation. Messages reference it through conversation_local_id. |
| webhook_message.local_id | The local message key used by attachments, details, reactions and the audio_message_transcription model. |
| chats_subject_name | Conversation topics. The plus_keywords and minus_keywords lookup tables hold the keywords. |
| admin_auth_role | Accounts that operators use to sign in to SQLAdmin. |

> **Finding an attachment.** In the global archive, s3_bucket and s3_key identify the object. Its metadata also includes s3_endpoint and s3_uri. The file contents live in object storage.

**Source files**

- [db_postgres/postgres_models/webhook_global_model.py](/db_postgres/postgres_models/webhook_global_model.py)
- [db_postgres/postgres_models/_pact_pgs_models](/db_postgres/postgres_models/_pact_pgs_models)

## Retrieve earlier messages

POST /global_msg_aggregator/dialog_messages_archive returns one page of history for a single conversation. The query uses the web account ID and username, the Telethon configuration and the peer column selected by peer_storage_type.

### Example request body

```json
{
  "auth_data": {"username": "<username>", "password": "<password>"},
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

### How the query selects the peer column

| peer_storage_type | Column in webhook_global_api |
|---|---|
| user | ev_peer_id_user_id |
| chat | ev_peer_id_chat_id |
| channel | ev_peer_id_channel_id |

**Source files**

- [fast_api/app_get_dialog_messages_archive/scheme_dialog_messages_archive.py](/fast_api/app_get_dialog_messages_archive/scheme_dialog_messages_archive.py)
- [db_postgres/postgres_queries/qry_get_dialog_messages_archive.py](/db_postgres/postgres_queries/qry_get_dialog_messages_archive.py)

## Two requests for one conversation

In this example, the conversation has three archive records with IDs 40, 41 and 42. The web client requests two records at a time and loads the previous page when the user scrolls up.

### Requests between the client, API and database

```mermaid
sequenceDiagram
    participant P0 as Web client
    participant P1 as Archive API
    participant P2 as PostgreSQL
    Note over P0,P2: First page
    P0->>P1: messages_limit = 2
    P1->>P2: Descending id, up to 3 rows
    P2-->>P1: Found 42, 41, 40
    P1-->>P0: Records [41, 42], cursor 41
    Note over P0,P2: Previous page
    P0->>P1: before_archive_id = 41
    P1->>P2: id #60; 41, up to 3 rows
    P2-->>P1: Found 40
    P1-->>P0: Record [40], has_older = false
```

### How the cursor moves across three events

| Request | archive_messages by archive_id | has_older | Next cursor |
|---|---|---|---|
| First page | [41, 42] | true | 41 |
| before_archive_id = 41 | [40] | false | 40 |

> **When to stop requesting pages.** The database reads rows in descending id order and fetches one extra row to check for older records. The API reverses the page so records appear in ascending id order. While has_older is true, pass next_before_archive_id as the next request’s before_archive_id. The last nonempty page can still include a cursor.

**Source files**

- [fast_api/app_get_dialog_messages_archive/router_get_dialog_messages_archive.py](/fast_api/app_get_dialog_messages_archive/router_get_dialog_messages_archive.py)
- [db_postgres/postgres_queries/qry_get_dialog_messages_archive.py](/db_postgres/postgres_queries/qry_get_dialog_messages_archive.py)

## Web API and operator panel

The web client uses the Global API for Telegram conversations. To inspect a PACT conversation, open /admin_panel, sign in with a SQLAdmin account and select the relevant view.

### Choosing an interface

| Task | Interface | Result |
|---|---|---|
| View an account feed | Global API · all_messages | A numbered page, the number of rows on it and the total number of matching rows. |
| Browse one conversation | Global API · dialog_messages_archive | Cursor-based access to archived events, including text, sender, timestamps and available attachment metadata. |
| Find a PACT conversation | SQLAdmin · conversations | Filter by provider, group status and reply status. |
| Inspect a message | SQLAdmin · messages | Browse existing records and filter by company, conversation or attachment type. |
| Edit lookup tables | SQLAdmin · topics and keywords | Three views for chat topics, positive keywords and negative keywords. |

### Find a conversation’s messages in SQLAdmin

```mermaid
flowchart LR
    u["Conversations<br/>filter by provider"]
    c["Conversation details<br/>local key"]
    m["Messages<br/>filter by conversation"]
    u --> c
    c --> m
```

Find the conversation and copy its local_id. Use that ID in the conversation filter in the message list.

> **If a record is missing from the panel.** The five SQLAdmin views cover PACT conversations and lookup tables. To find normalized Telegram events, query the Global API for the same web account. For a single conversation, also specify config_name and the peer.

**Source files**

- [admin_panel/admin_views/_pact_admin_views](/admin_panel/admin_views/_pact_admin_views)
- [fast_api/app_get_paginated_messages/router_get_all_messages.py](/fast_api/app_get_paginated_messages/router_get_all_messages.py)

## Registered routes

Combine each group’s prefix with a suffix to get the full path. Both groups use POST for every operation listed below. See main.py for route registration and /docs for the request schemas in Swagger UI.

### Global API   /global_msg_aggregator

| Suffix | Purpose |
|---|---|
| /global_api_webhooks/ | Receive a normalized event. Pass credentials in auth_data. |
| /global_api_health_check | Check HTTP connectivity and credentials. Put username and password at the top level of the JSON body. |
| /all_messages | Read the web account feed. Pass current_page and messages_per_page in pagination_data. |
| /dialog_messages_archive | Retrieve history for the selected conversation. The default page size is 200 events. |

### PACT and debugging   /aggregator_api

| Suffix | Purpose |
|---|---|
| /webhooks_1/ | Receive a PACT webhook. The handler covers channel authorization, conversations, messages and attachments. |
| /pct_all_conversations/ | Request a company’s conversations from the external PACT API. |
| /conversation_messages/ | Request messages for a specific PACT conversation. |
| /message_data_by_id/ | Retrieve a single message by ID through the PACT API. |
| /develop_test_endpoint/ | Placeholder handler for debugging. |

> **Opening the API in a browser.** GET / redirects to Swagger UI. Schema documentation is also available at /redoc, and the machine-readable contract is at /openapi.json. The modules for company lookup, conversation details and emergency calls have no registered routes.

> **Known issue with incoming PACT webhooks.** The validation helper returns a dictionary, but the incoming PACT webhook handler reads its .object attribute. Events that reach this line fail before the handler can save them.

**Source files**

- [main.py](/main.py)
- [utils_common/validate_log_pydantic_errors.py](/utils_common/validate_log_pydantic_errors.py)
- [fast_api/_pact_fastapi_aps/app_pact_webhooks/router_pact_webhooks.py](/fast_api/_pact_fastapi_aps/app_pact_webhooks/router_pact_webhooks.py)

## Where to find the implementation

The main.py entry point creates the FastAPI application, registers routes and mounts SQLAdmin. The directories below contain the request handlers, storage code and local configuration.

### Key project paths

```text
MessengerAgregator_Analytics/
├── main.py                         startup, routes, admin panel
├── requirements.txt                Python dependencies
├── fast_api/                       HTTP handlers and Pydantic schemas
│   ├── app_global_api_webhooks/    incoming events
│   ├── app_get_dialog_messages_archive/
│   ├── app_get_paginated_messages/
│   └── _pact_fastapi_aps/          PACT webhooks and client
├── db_postgres/
│   ├── postgres_conn/              connections and sessions
│   ├── postgres_init/              table and role creation
│   ├── postgres_models/            SQLAlchemy tables
│   └── postgres_queries/           feed and archive queries
├── admin_panel/                    views and templates
├── configs/                        settings and filters
├── utils_specific/                 event enrichment
├── utils_common/                   shared functions
├── meta_classes/                   singleton metaclass
├── docker_compose/                 infrastructure and runbooks
├── _docs/                          sample configuration
└── _tests/                         tests and contracts
```

### Files to read together

| Task | Related code |
|---|---|
| Add an event | See the schema in app_global_api_webhooks, the corresponding handler branch, the event enrichment code in utils_specific and the fields in webhook_global_model.py. |
| Change a page of conversation history | See the schema and route in app_get_dialog_messages_archive, the SQL query in qry_get_dialog_messages_archive.py and the contract test in _tests/fast_api. |
| Add a table | Define the ORM model and import it in db_tables_init_imports.py. Startup calls metadata.create_all. Changes to existing tables require a separate step. |

**Source files**

- [db_postgres/postgres_init/db_tables_init_imports.py](/db_postgres/postgres_init/db_tables_init_imports.py)
- [_tests/fast_api/test_dialog_messages_archive_contract.py](/_tests/fast_api/test_dialog_messages_archive_contract.py)

## API and storage settings

The Global API requires Python 3.12, the dependencies in requirements.txt and a reachable PostgreSQL instance. The application reads settings at import time. Prepare the local configuration files before running main.py from the repository root.

### Prepare the local configuration

| Files | Settings to check |
|---|---|
| .configs_api.ini, .env | API host, port, credentials and session key. The application reads separate test credentials from .env. |
| .configs_postgres.ini | The host, port, database name and credentials must match the PostgreSQL instance you intend to use. |
| .configs_sqladmin.ini | Initial accounts for the admin panel. Before startup, check the flags that control creation of debug users. |
| .configs_pact_api.ini, .configs_s3_minio.ini | PACT URL and token, and S3 settings. The loader reads both configurations even when you use only the archive. |

> **Starting from a fresh checkout.** Find the samples in _docs/msgs_aggreg_sensitive_config_samples/. Make working copies without the .example suffix, fill in your values and check the section names against configs/settings.py. For example, the standard Linux profile reads API_unix_localhost and POSTGRES_unix_localhost. For PostgreSQL in Compose, create docker_compose/.env_local_postgres from .env.postgres.example.

### How an event references a file

```mermaid
flowchart LR
    w["Incoming webhook<br/>file metadata"]
    p["PostgreSQL row<br/>s3_bucket + s3_key"]
    s["S3 / MinIO object<br/>file contents"]
    w --> p
    p --> s
```

The bucket and key in the archive record identify the MinIO object. The file contents stay in object storage.

**Source files**

- [configs/settings.py](/configs/settings.py)
- [_docs/msgs_aggreg_sensitive_config_samples/README.md](/_docs/msgs_aggreg_sensitive_config_samples/README.md)
- [docker_compose/S3_MINIO_RUNBOOK.md](/docker_compose/S3_MINIO_RUNBOOK.md)

## Start the database and verify the archive

Once the configuration is ready, start PostgreSQL locally or connect to an existing instance. If your database is already running, skip the Docker Compose command.

### Run from the repository root after configuration

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
docker compose --env-file docker_compose/.env_local_postgres \
  -f docker_compose/local_docker-compose_postgres.yaml up -d
python main.py
```

### Verify the running service

| Check | Expected result |
|---|---|
| Open /docs at API_HOST:API_PORT | Swagger UI lists the routes. Call global_api_health_check with username and password to confirm API access. |
| Request a conversation’s archive | HTTP 200 with an archive_messages array, which may be empty. This request checks that the service can read from PostgreSQL. |
| Check the contract without a database | The unittest command below checks route registration and peer column selection. |

### Static archive contract test

```bash
python -m unittest _tests.fast_api.test_dialog_messages_archive_contract
```

> **If the application fails to start.** For NoSectionError, compare the section name in your local INI file with the profile in settings.py. If the database connection fails, check that PostgreSQL is ready and that the published port is correct. The main.py entry point creates tables before starting Uvicorn.

**Source files**

- [main.py](/main.py)
- [docker_compose/POSTGRES_RUNBOOK.md](/docker_compose/POSTGRES_RUNBOOK.md)
- [_tests/fast_api/test_dialog_messages_archive_contract.py](/_tests/fast_api/test_dialog_messages_archive_contract.py)
