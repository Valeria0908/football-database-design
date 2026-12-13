# ER-діаграма бази футбольних даних

## 1. Призначення діаграми

ER-діаграма (Entity-Relationship Diagram) використовується для візуального представлення структури реляційної бази даних та зв'язків між її таблицями.

У цьому проєкті діаграма відображає основні футбольні сутності, статистичні дані, інформацію про події матчів, а також таблиці для імпорту інформації із зовнішніх джерел.

Для побудови використовується Mermaid ER Diagram.

## 2. ER-діаграма

erDiagram

    COUNTRY {
        bigint id PK
        varchar name
        char iso_code
        varchar flag_url
    }

    COMPETITION {
        bigint id PK
        bigint country_id FK
        varchar name
        varchar competition_type
        varchar gender
        boolean is_active
    }

    SEASON {
        bigint id PK
        bigint competition_id FK
        varchar name
        date start_date
        date end_date
    }

    TEAM {
        bigint id PK
        bigint country_id FK
        varchar name
        varchar short_name
        integer founded_year
        varchar logo_url
    }

    PLAYER {
        bigint id PK
        bigint nationality_country_id FK
        varchar first_name
        varchar last_name
        date birth_date
        varchar position
    }

    TEAM_MEMBERSHIP {
        bigint id PK
        bigint team_id FK
        bigint player_id FK
        date joined_at
        date left_at
        integer shirt_number
    }

    MATCH {
        bigint id PK
        bigint season_id FK
        bigint home_team_id FK
        bigint away_team_id FK
        timestamp match_date
        integer home_score
        integer away_score
        varchar status
    }

    MATCH_EVENT {
        bigint id PK
        bigint match_id FK
        bigint team_id FK
        bigint player_id FK
        bigint related_player_id FK
        varchar event_type
        integer minute
        integer second
    }

    PLAYER_STATISTICS {
        bigint id PK
        bigint match_id FK
        bigint player_id FK
        bigint team_id FK
        integer minutes_played
        integer goals
        integer assists
        decimal xg
    }

    TEAM_MATCH_STATISTICS {
        bigint id PK
        bigint match_id FK
        bigint team_id FK
        decimal possession
        integer total_shots
        integer total_passes
        integer corners
    }

    PLAYER_TRACKING_SAMPLE {
        bigint id PK
        bigint match_id FK
        bigint player_id FK
        bigint timestamp_ms
        decimal x
        decimal y
    }

    DATA_SOURCE {
        bigint id PK
        varchar name
        varchar url
        varchar license_name
        boolean attribution_required
    }

    IMPORT_JOB {
        bigint id PK
        bigint data_source_id FK
        timestamp started_at
        timestamp finished_at
        varchar status
        integer total_records
        integer imported_records
        integer error_records
    }

    RAW_IMPORT_RECORD {
        bigint id PK
        bigint import_job_id FK
        varchar entity_type
        varchar external_id
        jsonb raw_payload
        varchar processing_status
    }

    EXTERNAL_IDENTIFIER {
        bigint id PK
        bigint data_source_id FK
        varchar entity_type
        bigint entity_id
        varchar external_id
    }

    IMPORT_ERROR {
        bigint id PK
        bigint import_job_id FK
        varchar external_id
        text error_message
        timestamp occurred_at
    }

    COUNTRY o|--o{ COMPETITION : "has"
    COUNTRY ||--o{ TEAM : "has"
    COUNTRY o|--o{ PLAYER : "nationality"

    COMPETITION ||--o{ SEASON : "contains"
    SEASON ||--o{ MATCH : "includes"

    TEAM ||--o{ TEAM_MEMBERSHIP : "has"
    PLAYER ||--o{ TEAM_MEMBERSHIP : "joins"

    TEAM ||--o{ MATCH : "home_team"
    TEAM ||--o{ MATCH : "away_team"

    MATCH ||--o{ MATCH_EVENT : "contains"
    TEAM o|--o{ MATCH_EVENT : "associated_with"
    PLAYER o|--o{ MATCH_EVENT : "performs"
    PLAYER o|--o{ MATCH_EVENT : "related_to"

    MATCH ||--o{ PLAYER_STATISTICS : "contains"
    PLAYER ||--o{ PLAYER_STATISTICS : "has"
    TEAM ||--o{ PLAYER_STATISTICS : "belongs_to"

    MATCH ||--o{ TEAM_MATCH_STATISTICS : "contains"
    TEAM ||--o{ TEAM_MATCH_STATISTICS : "has"

    MATCH ||--o{ PLAYER_TRACKING_SAMPLE : "contains"
    PLAYER ||--o{ PLAYER_TRACKING_SAMPLE : "has"

    DATA_SOURCE ||--o{ IMPORT_JOB : "provides"
    IMPORT_JOB ||--o{ RAW_IMPORT_RECORD : "contains"
    IMPORT_JOB ||--o{ IMPORT_ERROR : "records"
    DATA_SOURCE ||--o{ EXTERNAL_IDENTIFIER : "defines"

## 3. Опис основних зв'язків

### 3.1. Країни та змагання

Одна країна може мати декілька футбольних змагань. Кожне національне змагання може бути пов'язане з однією країною. Для міжнародних турнірів країна може бути не вказана.

### 3.2. Змагання та сезони

Одне змагання може проводитися протягом багатьох сезонів. Кожен сезон належить до конкретного змагання.

### 3.3. Сезони та матчі

У межах одного сезону проводиться багато матчів. Кожен матч належить до одного сезону.

### 3.4. Команди та гравці

Між командами та гравцями реалізований зв'язок багато-до-багатьох через таблицю TeamMembership.

Це дозволяє зберігати історію переходів футболістів між командами, дати перебування в команді та номери футболок.

### 3.5. Команди та матчі

Кожен матч має дві команди: господарів і гостей. Одна команда може бути господарем або гостем у багатьох матчах.

У таблиці Match для цього використовуються два зовнішні ключі: home_team_id та away_team_id.

### 3.6. Матчі та події

Один матч може містити багато подій. Кожна подія належить до конкретного матчу та може бути пов'язана з командою, гравцем або іншим учасником події.

### 3.7. Матчі та статистика

Для кожного матчу можуть зберігатися окремі статистичні показники гравців і команд.

Статистика гравців пов'язує матч, футболіста та команду. Статистика команд зберігає загальні показники виступу кожної команди в матчі.

### 3.8. Матчі та трекінг гравців

Один матч може мати багато записів із координатами гравців. Кожен запис містить інформацію про конкретного футболіста та час вимірювання його положення на полі.

### 3.9. Джерела та імпорт даних

Однакове зовнішнє джерело може використовуватися для багатьох запусків імпорту. Кожен запуск зберігає отримані початкові записи та можливі помилки.

Таблиця ExternalIdentifier забезпечує зіставлення внутрішніх записів із відповідними ідентифікаторами зовнішніх джерел.

## 4. Особливості реалізації зв'язків

Для забезпечення цілісності даних використовуватимуться первинні та зовнішні ключі.

Для таблиці Match передбачено перевірку того, що команда господарів і команда гостей не є однаковими.

Для PlayerStatistics потрібно забезпечити унікальність комбінації match_id та player_id. Аналогічно в TeamMatchStatistics комбінація match_id та team_id повинна бути унікальною.

У таблиці ExternalIdentifier передбачено унікальність комбінації data_source_id, entity_type та external_id.

Поле entity_id у таблиці ExternalIdentifier є поліморфним посиланням: воно вказує на запис різної таблиці залежно від entity_type. Тому для нього необхідна додаткова перевірка відповідності типу сутності та наявного запису.

## 5. Висновок

Розроблена ER-діаграма відображає структуру майбутньої бази футбольних даних та основні зв'язки між її таблицями.

Запропонована модель охоплює зберігання інформації про змагання, сезони, команди, гравців, матчі, події та статистику. Додаткові сутності дозволяють організувати імпорт зовнішніх даних, збереження початкових записів та журналювання помилок.

Діаграма стане основою для подальшого проєктування таблиць PostgreSQL, їхніх типів даних, індексів та обмежень.