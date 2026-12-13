# Проєктування схеми бази даних PostgreSQL

## 1. Загальна інформація

Для зберігання футбольної інформації обрано PostgreSQL — реляційну систему керування базами даних.

Структура бази розробляється з урахуванням необхідності зберігання інформації про країни, змагання, сезони, команди, гравців, матчі та статистику. Також передбачається можливість імпорту інформації з декількох зовнішніх джерел.

Для забезпечення цілісності даних використовуватимуться первинні ключі (Primary Key), зовнішні ключі (Foreign Key), унікальні обмеження (UNIQUE), перевірки значень (CHECK) та індекси (INDEX).

У назвах таблиць PostgreSQL використовуватиметься формат snake_case. Наприклад, логічній сутності Match відповідатиме таблиця matches.

## 2. Основні таблиці

### 2.1. countries — країни

| Поле       | Тип даних    | Обмеження               | Опис                 |
|            |              |                         |                      |
| id         | BIGINT       | PK, IDENTITY            | Ідентифікатор країни |
| name       | VARCHAR(100) | NOT NULL                | Назва країни         |
| iso_code   | CHAR(2)      | UNIQUE                  | Код країни           |
| flag_url   | TEXT         | NULL                    | Посилання на прапор  |
| created_at | TIMESTAMPTZ  | NOT NULL, DEFAULT NOW() | Дата створення       |

### 2.2. competitions — змагання

| Поле             | Тип даних    | Обмеження              | Опис                   |
|                  |              |                        |                        |
| id               | BIGINT       | PK, IDENTITY           | Ідентифікатор змагання |
| country_id       | BIGINT       | FK, NULL               | Країна                 |
| name             | VARCHAR(150) | NOT NULL               | Назва змагання         |
| competition_type | VARCHAR(30)  | NOT NULL               | Тип змагання           |
| gender           | VARCHAR(20)  | NULL                   | Категорія змагання     |
| level            | SMALLINT     | NULL                   | Рівень змагання        |
| is_active        | BOOLEAN      | NOT NULL, DEFAULT TRUE | Активність             |

Зовнішній ключ country_id посилається на countries(id).

Для міжнародних змагань country_id може бути NULL.

Допустимі типи змагань: league, cup, international, other.

### 2.3. seasons — сезони

| Поле           | Тип даних   | Обмеження    | Опис                 |
|                |             |              |                      |
| id             | BIGINT      | PK, IDENTITY | Ідентифікатор сезону |
| competition_id | BIGINT      | FK, NOT NULL | Змагання             |
| name           | VARCHAR(30) | NOT NULL     | Назва сезону         |
| start_date     | DATE        | NOT NULL     | Дата початку         |
| end_date       | DATE        | NOT NULL     | Дата завершення      |

Зовнішній ключ competition_id посилається на competitions(id).

Додаткові обмеження:
- UNIQUE (competition_id, name).
- CHECK (end_date >= start_date).

### 2.4. teams — команди

| Поле         | Тип даних    | Обмеження    | Опис                  |
|              |              |              |                       |
| id           | BIGINT       | PK, IDENTITY | Ідентифікатор команди |
| country_id   | BIGINT       | FK, NULL     | Країна                |
| name         | VARCHAR(150) | NOT NULL     | Повна назва           |
| short_name   | VARCHAR(50)  | NULL         | Скорочена назва       |
| founded_year | SMALLINT     | NULL         | Рік заснування        |
| logo_url     | TEXT         | NULL         | Посилання на логотип  |

Зовнішній ключ country_id посилається на countries(id).

### 2.5. players — гравці

| Поле                   | Тип даних    | Обмеження       | Опис                 |
|                        |              |                 |                      |
| id                     | BIGINT       | PK, IDENTITY    | Ідентифікатор гравця |
| nationality_country_id | BIGINT       | FK, NULL        | Країна громадянства  |
| first_name             | VARCHA (100) | NOT NULL        | Ім'я                 |
| last_name              | VARCHAR(100) | NOT NULL        | Прізвище             |
| birth_date             | DATE         | NULL            | Дата народження      |
| position               | VARCHAR(30)  | NULL            | Ігрова позиція       |

Зовнішній ключ nationality_country_id посилається на countries(id).

### 2.6. team_memberships — належність гравців до команд

| Поле         | Тип даних | Обмеження    | Опис                        |
|              |           |              |                             |
| id           | BIGINT    | PK, IDENTITY | Ідентифікатор запису        |
| team_id      | BIGINT    | FK, NOT NULL | Команда                     |
| player_id    | BIGINT    | FK, NOT NULL | Гравець                     |
| joined_at    | DATE      | NOT NULL     | Дата приєднання             |
| left_at      | DATE      | NULL         | Дата завершення перебування |
| shirt_number | SMALLINT  | NULL         | Номер футболки              |

Зовнішні ключі team_id та player_id посилаються відповідно на teams(id) та players(id).

Додаткові обмеження:
- CHECK (left_at IS NULL OR left_at >= joined_at).
- CHECK (shirt_number IS NULL OR shirt_number BETWEEN 1 AND 99).
- UNIQUE (team_id, player_id, joined_at).

### 2.7. matches — футбольні матчі

| Поле         | Тип даних    | Обмеження    | Опис                |
|              |              |              |                     |
| id           | BIGINT       | PK, IDENTITY | Ідентифікатор матчу |
| season_id    | BIGINT       | FK, NOT NULL | Сезон               |
| home_team_id | BIGINT       | FK, NOT NULL | Команда господарів  |
| away_team_id | BIGINT       | FK, NOT NULL | Команда гостей      |
| match_date   | TIMESTAMPTZ  | NOT NULL     | Дата та час матчу   | 
| round        | VARCHAR(50)  | NULL         | Тур або раунд       |
| venue        | VARCHAR(150) | NULL         | Стадіон             |
| home_score   | SMALLINT     | NULL         | Голи господарів     |
| away_score   | SMALLINT     | NULL         | Голи гостей         |
| status       | VARCHAR(20)  | NOT NULL     | Статус матчу        |

Зовнішні ключі:
- season_id → seasons(id).
- home_team_id → teams(id).
- away_team_id → teams(id).

Додаткові обмеження:
- CHECK (home_team_id <> away_team_id).
- CHECK (home_score IS NULL OR home_score >= 0).
- CHECK (away_score IS NULL OR away_score >= 0).
- CHECK (status IN ('scheduled', 'live', 'finished', 'postponed', 'cancelled')).

Результат матчу може залишатися NULL до завершення зустрічі.

### 2.8. match_events — події матчів

| Поле              | Тип даних    | Обмеження    | Опис                 | 
|                   |              |              |                      |
| id                | BIGINT       | PK, IDENTITY | Ідентифікатор події  |
| match_id          | BIGINT       | FK, NOT NULL | Матч                 |
| team_id           | BIGINT       | FK, NULL     | Команда              |
| player_id         | BIGINT       | FK, NULL     | Гравець              |
| related_player_id | BIGINT       | FK, NULL     | Пов'язаний гравець   |
| event_type        | VARCHAR(50)  | NOT NULL     | Тип події            |
| period            | SMALLINT     | NULL         | Частина матчу        |
| minute            | SMALLINT     | NULL         | Хвилина              |
| second            | SMALLINT     | NULL         | Секунда              |
| x                 | NUMERIC(8,3) | NULL         | Координата X         |
| y                 | NUMERIC(8,3) | NULL         | Координата Y         |
| end_x             | NUMERIC(8,3) | NULL         | Кінцева координата X |
| end_y             | NUMERIC(8,3) | NULL         | Кінцева координата Y |
| outcome           | VARCHAR(50)  | NULL         | Результат дії        |

Зовнішні ключі:
- match_id → matches(id).
- team_id → teams(id).
- player_id → players(id).
- related_player_id → players(id).

Координати зберігаються у спільній системі координат поля, прийнятій у проєкті. Під час імпорту координати різних джерел потрібно перетворювати до цієї системи.

### 2.9. player_statistics — статистика гравців

| Поле             | Тип даних    | Обмеження    | Опис                 |
|                  |              |              |                      |
| id               | BIGINT       | PK, IDENTITY | Ідентифікатор запису |
| match_id         | BIGINT       | FK, NOT NULL | Матч                 |
| player_id        | BIGINT       | FK, NOT NULL | Гравець              |
| team_id          | BIGINT       | FK, NOT NULL | Команда              |
| minutes_played   | SMALLINT     | DEFAULT 0    | Зіграні хвилини      |
| goals            | SMALLINT     | DEFAULT 0    | Голи                 |
| assists          | SMALLINT     | DEFAULT 0    | Гольові передачі     |
| shots            | SMALLINT     | DEFAULT 0    | Удари                |
| shots_on_target  | SMALLINT     | DEFAULT 0    | Удари у площину      |
| passes           | SMALLINT     | DEFAULT 0    | Передачі             |
| completed_passes | SMALLINT     | DEFAULT 0    | Точні передачі       |
| tackles          | SMALLINT     | DEFAULT 0    | Відбори              |
| interceptions    | SMALLINT     | DEFAULT 0    | Перехоплення         |
| yellow_cards     | SMALLINT     | DEFAULT 0    | Жовті картки         |
| red_cards        | SMALLINT     | DEFAULT 0    | Червоні картки       |
| xg               | NUMERIC(6,3) | NULL         | Очікувані голи       |

Зовнішні ключі match_id, player_id та team_id посилаються відповідно на matches(id), players(id) і teams(id).

Додаткові обмеження:
- UNIQUE (match_id, player_id).
- Значення лічильників не можуть бути від'ємними.
- shots_on_target не може перевищувати shots.
- completed_passes не може перевищувати passes.

### 2.10. team_match_statistics — статистика команд у матчах

| Поле            | Тип даних    | Обмеження    | Опис                 |
|                 |              |              |                      |
| id              | BIGINT       | PK, IDENTITY | Ідентифікатор запису |
| match_id        | BIGINT       | FK, NOT NULL | Матч                 |
| team_id         | BIGINT       | FK, NOT NULL | Команда              |
| possession      | NUMERIC(5,2) | NULL         | Володіння м'ячем у % |
| total_shots     | SMALLINT     | DEFAULT 0    | Загальні удари       |
| shots_on_target | SMALLINT     | DEFAULT 0    | Удари у площину      |
| total_passes    | SMALLINT     | DEFAULT 0    | Передачі             |
| pass_accuracy   | NUMERIC(5,2) | NULL         | Точність передач у % |
| corners         | SMALLINT     | DEFAULT 0    | Кутові               |
| fouls           | SMALLINT     | DEFAULT 0    | Фоли                 |

Зовнішні ключі match_id та team_id посилаються на matches(id) та teams(id).

Додаткові обмеження:
- UNIQUE (match_id, team_id).
- Значення лічильників не можуть бути від'ємними.
- possession та pass_accuracy повинні бути в діапазоні від 0 до 100.

### 2.11. player_tracking_samples — координати гравців

| Поле               | Тип даних    | Обмеження    | Опис                           |
|                    |              |              |                                |
| id                 | BIGINT       | PK, IDENTITY | Ідентифікатор запису           |
| match_id           | BIGINT       | FK, NOT NULL | Матч                           |
| player_id          | BIGINT       | FK, NULL     | Гравець                        |
| tracking_object_id | VARCHAR(100) | NOT NULL     | Ідентифікатор об'єкта трекінгу |
| timestamp_ms       | BIGINT       | NOT NULL     | Час вимірювання у мс           |
| x                  | NUMERIC(8,3) | NOT NULL     | Координата X                   |
| y                  | NUMERIC(8,3) | NOT NULL     | Координата Y                   |

Зовнішні ключі match_id та player_id посилаються на matches(id) та players(id).

Поле player_id може бути NULL, оскільки демонстраційні набори можуть містити анонімізованих гравців.

Поле tracking_object_id дозволяє зберігати початковий ідентифікатор об'єкта навіть за відсутності інформації про реального гравця.

Координати зберігаються у нормалізованому діапазоні від 0 до 100.

Додаткове обмеження: UNIQUE (match_id, tracking_object_id, timestamp_ms).

## 3. Таблиці імпорту даних

### 3.1. data_sources — джерела даних

| Поле                 | Тип даних    | Обмеження        | Опис                   |
|                      |              |                  |                        |
| id                   | BIGINT       | PK, IDENTITY     | Ідентифікатор джерела  |
| name                 | VARCHAR(150) | NOT NULL, UNIQUE | Назва джерела          |
| url                  | TEXT         | NOT NULL         | Адреса джерела         |
| data_format          | VARCHAR(30)  | NULL             | Формат даних           |
| license_name         | VARCHAR(150) | NULL             | Назва ліцензії         |
| attribution_required | BOOLEAN      | DEFAULT FALSE    | Необхідність атрибуції |

### 3.2. import_jobs — завдання імпорту

| Поле             | Тип даних   | Обмеження    | Опис                  |
|                  |             |              |                       |
| id               | BIGINT      | PK, IDENTITY | Ідентифікатор запуску |
| data_source_id   | BIGINT      | FK, NOT NULL | Джерело               |
| started_at       | TIMESTAMPTZ | NOT NULL     | Початок               |
| finished_at      | TIMESTAMPTZ | NULL         | Завершення            |
| status           | VARCHAR(20) | NOT NULL     | Статус                |
| total_records    | INTEGER     | DEFAULT 0    | Усього записів        |
| imported_records | INTEGER     | DEFAULT 0    | Імпортовано           |
| skipped_records  | INTEGER     | DEFAULT 0    | Пропущено             |
| error_records    | INTEGER     | DEFAULT 0    | Помилки               |

Зовнішній ключ data_source_id посилається на data_sources(id).

Допустимі статуси: pending, running, completed, completed_with_errors, failed.

### 3.3. raw_import_records — початкові імпортовані записи

| Поле              | Тип даних    | Обмеження    | Опис             | 
|                   |              |              |                  |
| id                | BIGINT       | PK, IDENTITY | Ідентифікатор    |
| import_job_id     | BIGINT       | FK, NOT NULL | Завдання імпорту |
| entity_type       | VARCHAR(50)  | NOT NULL     | Тип сутності     |
| external_id       | VARCHAR(150) | NULL         | Зовнішній ID     |
| raw_payload       | JSONB        | NOT NULL     | Початкові дані   |
| processing_status | VARCHAR(20)  | NOT NULL     | Статус обробки   |
| processed_at      | TIMESTAMPTZ  | NULL         | Дата обробки     |

Зовнішній ключ import_job_id посилається на import_jobs(id).

### 3.4. external_identifiers — зовнішні ідентифікатори

| Поле           | Тип даних    | Обмеження    | Опис                 |
|                |              |              |                      |
| id             | BIGINT       | PK, IDENTITY | Ідентифікатор запису |
| data_source_id | BIGINT       | FK, NOT NULL | Джерело              |
| entity_type    | VARCHAR(50)  | NOT NULL     | Тип сутності         |
| entity_id      | BIGINT       | NOT NULL     | Внутрішній ID        |
| external_id    | VARCHAR(150) | NOT NULL     | Зовнішній ID         |

Зовнішній ключ data_source_id посилається на data_sources(id).

Додаткові обмеження:
- UNIQUE (data_source_id, entity_type, external_id).
- UNIQUE (data_source_id, entity_type, entity_id).

Поле entity_id є універсальним посиланням на різні основні таблиці залежно від entity_type. Через таку поліморфну структуру відповідність внутрішнього ідентифікатора потрібно додатково перевіряти на рівні логіки застосунку або спеціальних механізмів бази даних.

### 3.5. import_errors — помилки імпорту

| Поле          | Тип даних    | Обмеження               | Опис                    |
|               |              |                         |                         |
| id            | BIGINT       | PK, IDENTITY            | Ідентифікатор помилки   |
| import_job_id | BIGINT       | FK, NOT NULL            | Завдання імпорту        |
| external_id   | VARCHAR(150) | NULL                    | Проблемний зовнішній ID |
| error_message | TEXT         | NOT NULL                | Опис помилки            |
| occurred_at   | TIMESTAMPTZ  | NOT NULL, DEFAULT NOW() | Час помилки             |
| raw_payload   | JSONB        | NULL                    | Дані проблемного запису |

Зовнішній ключ import_job_id посилається на import_jobs(id).

## 4. Індекси бази даних

Індекси потрібні для прискорення пошуку, фільтрації та об'єднання записів із різних таблиць.

Передбачаються такі індекси:

| Індекс                   | Таблиця                 | Призначення                       |
|                          |                         |                                   |
| idx_competitions_country | competitions            | Пошук змагань за країною          |
| idx_seasons_competition  | seasons                 | Пошук сезонів змагання            |
| idx_teams_country        | teams                   | Пошук команд за країною           |
| idx_memberships_player   | team_memberships        | Пошук команд гравця               |
| idx_matches_season_date  | matches                 | Пошук матчів сезону за датою      |
| idx_matches_home_team    | matches                 | Матчі команди-господаря           |
| idx_matches_away_team    | matches                 | Матчі команди-гостя               |
| idx_match_events_match   | match_events            | Події конкретного матчу           |
| idx_player_stats_player  | player_statistics       | Статистика гравця                 |
| idx_tracking_match_time  | player_tracking_samples | Пошук координат за матчем і часом |
| idx_import_jobs_source   | import_jobs             | Історія імпорту джерела           |
| idx_raw_records_status   | raw_import_records      | Пошук необроблених записів        |
| idx_import_errors_job    | import_errors           | Перегляд помилок запуску          |

Первинні ключі та унікальні обмеження автоматично створюють відповідні індекси PostgreSQL. Для зовнішніх ключів індекси створюються окремо, коли це потрібно для оптимізації запитів.

## 5. Основні обмеження цілісності

Під час проєктування бази передбачаються такі правила:

1. Кожен запис повинен мати унікальний первинний ключ.
2. Зовнішні ключі повинні посилатися на наявні записи відповідних таблиць.
3. Команда господарів та команда гостей одного матчу не можуть збігатися.
4. Кількість голів, передач, ударів та інших лічильників не може бути від'ємною.
5. Дата завершення сезону не може передувати даті початку.
6. Повторний запис статистики одного гравця в межах одного матчу не допускається.
7. Ідентифікатор зовнішнього запису повинен бути унікальним у межах одного джерела та типу сутності.
8. Відсоткові показники повинні перебувати в межах від 0 до 100.
9. Дані про незавершені матчі можуть містити NULL у полях рахунку.
10. Відсутність даних про анонімізованого гравця не повинна блокувати імпорт координат.

## 6. Правила видалення та оновлення записів

Для важливих довідникових таблиць, таких як країни, команди, гравці та змагання, доцільно використовувати обмеження видалення RESTRICT або NO ACTION, щоб випадково не втратити пов'язані футбольні дані.

Для таблиць технічного імпорту можна передбачити CASCADE у випадках, коли допоміжний запис не має самостійної цінності без батьківського запису. Наприклад, записи помилок можуть бути пов'язані із завданням імпорту.

Зовнішні ідентифікатори та початкові імпортовані записи не повинні автоматично видалятися при звичайному редагуванні футбольних сутностей.

## 7. Висновок

Запропонована схема PostgreSQL визначає структуру основних таблиць, типи даних, первинні та зовнішні ключі, індекси й обмеження цілісності.

Окрему увагу приділено зберіганню початкових імпортованих записів, зв'язуванню зовнішніх ідентифікаторів та журналюванню помилок. Це забезпечує можливість обробки різних форматів футбольних даних без втрати інформації про їхнє походження.

Схема є проєктною специфікацією. Фактичне створення бази даних та виконання SQL-команд передбачатиметься на наступному етапі розробки системи.