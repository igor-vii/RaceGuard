# Схема базы данных (MVP, PostgreSQL 16)

Модульный монолит, но схема сразу разложена по «будущим сервисам»: каталоги (автобусы/водители), заказы, рейсы/назначения, уведомления, финансы.

## 1. Диаграмма связей (упрощённо)

```
clients 1───* orders 1───* trips *───1 buses
   │                        │
   │                        *───1 drivers
   └──* order_templates ────┘ (генерация trips)
              │
trips 1───* trip_events (отметки водителя/диспетчера)
trips 1───* incidents (проблемы)
drivers 1───* documents (права, медсправка)
buses 1───* maintenance_records (ТО/ремонт)
users (диспетчеры/админы)
rates 1───* payouts (финансовый контур, готовим с MVP)
```

## 2. Таблицы

### 2.1 Пользователи системы

`users`
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| full_name | text | |
| login | text unique | |
| password_hash | text | bcrypt/argon2 |
| role | enum(admin, dispatcher) | |
| is_active | boolean | |
| created_at | timestamptz | |

### 2.2 Клиенты (мини-CRM)

`clients`
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| name | text | Компания или физлицо |
| contact_person | text | |
| phone | text | |
| email | text null | |
| kind | enum(company, individual) | |
| notes | text | |
| is_active | boolean | |

### 2.3 Заказы и шаблоны

`orders`
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| client_id | FK clients | |
| kind | enum(one_time, contract) | Разовый / контракт |
| status | enum(new, confirmed, in_progress, done, cancelled) | |
| passengers | int | |
| price_total | numeric(12,2) null | Сумма заказа (можно позднее) |
| start_date, end_date | date | Период действия (для контракта) |
| notes | text | |
| created_by | FK users | |
| created_at | timestamptz | |

`order_templates` (шаблон регулярного развоза)
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| order_id | FK orders | Контракт |
| title | text | «Утренний развоз на Прогресс» |
| weekdays | int[] | {1,2,3,4,5} (пн=1) |
| depart_time | time | |
| arrive_time | time | Ориентир |
| from_address, to_address | text | |
| passengers | int | |
| horizon_days | int default 14 | Горизонт генерации |

### 2.4 Автобусы

`buses`
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| plate | text unique | Госномер |
| model | text | |
| capacity | int | Вместимость |
| status | enum(in_service, maintenance, repair) | В работе / ТО / ремонт |
| status_until | date null | «до {дата}» для ТО/ремонта |
| license_expiry | date | Срок лицензии (партнёра — в settings) |
| notes | text | |

`maintenance_records` (ТО/ремонт)
| Поле | Тип |
|---|---|
| id | bigserial PK |
| bus_id | FK buses |
| kind | enum(maintenance, repair, pretrip_check) |
| done_at | date |
| next_due_at | date null | Дата следующего ТО |
| notes | text |

### 2.5 Водители и документы

`drivers`
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| full_name | text | |
| phone | text | |
| telegram_chat_id | bigint null | Заполняется при привязке бота |
| license_categories | text[] | {D, C} |
| license_expiry | date | Срок прав |
| medical_expiry | date | Срок медсправки |
| status | enum(available, on_trip, rest) | Доступен / на рейсе / отдых |
| rate_type | enum(per_trip, per_hour, per_shift) | Ставка (финансовый контур) |
| rate_value | numeric(12,2) | |
| is_active | boolean | |

`driver_documents` (расширяемость: новые типы документов без ALTER)
| Поле | Тип |
|---|---|
| id | bigserial PK |
| driver_id | FK drivers |
| kind | text | «medcert», «license», «bank_details»… |
| valid_from, valid_to | date |
| payload | jsonb | Реквизиты файла/номера |

### 2.6 Рейсы, события, инциденты

`trips`
| Поле | Тип | Комментарий |
|---|---|---|
| id | bigserial PK | |
| order_id | FK orders null | Null — создан вручную |
| template_id | FK order_templates null | Сгенерирован шаблоном |
| trip_date | date | |
| depart_time, arrive_time | time | |
| from_address, to_address | text | |
| passengers | int | |
| bus_id | FK buses null | Назначение |
| driver_id | FK drivers null | Назначение |
| status | enum(created, assigned, departed, done, problem, cancelled) | |
| odometer_km | int null | Километраж (для расчётов) |
| created_by | FK users | |

Индексы: `(trip_date, status)`, `(driver_id, trip_date)`, `(bus_id, trip_date)` — под проверки пересечений и доску дня.

`trip_events` (журнал, кто и что сделал)
| Поле | Тип |
|---|---|
| id | bigserial PK |
| trip_id | FK trips |
| actor | enum(driver, dispatcher, system) |
| actor_ref | bigint null | driver_id / user_id |
| kind | enum(assigned, unassigned, departed, done, problem, note, waybill_generated) |
| payload | jsonb | Текст проблемы, причина отказа валидации |
| created_at | timestamptz |

`incidents` (проблемы, требующие реакции)
| Поле | Тип |
|---|---|
| id | bigserial PK |
| trip_id | FK trips |
| reported_by | FK drivers null |
| kind | enum(breakdown, delay, client_issue, other) |
| text | text |
| status | enum(open, resolved) |
| resolved_by | FK users null |

### 2.7 Финансовый контур (закладка с MVP)

`rates` — история ставок водителя
| Поле | Тип |
|---|---|
| id | bigserial PK |
| driver_id | FK drivers |
| valid_from | date |
| rate_type | enum(per_trip, per_hour, per_shift) |
| rate_value | numeric(12,2) |

`payouts` — расчётные листы (генерируются отчётом)
| Поле | Тип |
|---|---|
| id | bigserial PK |
| driver_id | FK drivers |
| period_from, period_to | date |
| trips_count | int |
| amount | numeric(12,2) |
| status | enum(draft, approved, paid) |

## 3. Правила валидации назначения (SQL-скелет)

Модуль `validation` выполняет перечисленные запросы и собирает **все** нарушения:

```sql
-- 1. Пересечение рейсов водителя (с буфером B минут)
SELECT t.id
FROM trips t
WHERE t.driver_id = :driver_id
  AND t.status NOT IN ('cancelled')
  AND t.trip_date = :trip_date
  AND (t.depart_time - make_interval(mins => :buffer)) < :arrive_time
  AND (t.arrive_time  + make_interval(mins => :buffer)) > :depart_time;

-- 2. Документы водителя
SELECT 1 FROM drivers
WHERE id = :driver_id
  AND (:trip_date > medical_expiry OR :trip_date > license_expiry);

-- 3. Автобус доступен
SELECT status, status_until FROM buses
WHERE id = :bus_id AND status <> 'in_service';

-- 4. Вместимость
SELECT 1 FROM buses WHERE id = :bus_id AND capacity >= :passengers;
```

Аналогичные проверки пересечения — для `bus_id`. Результат: список нарушений с человекочитаемыми причинами; запись причин — в `trip_events.payload`.

## 4. Соглашения

- Все даты/время — локальные (timezone партнёра), в БД `timestamptz` там, где важна история.
- Мягкие удаления: `is_active` для справочников; рейсы не удаляются — `cancelled`.
- Every mutation → `trip_events`/audit-лог: система должна отвечать «кто назначил и почему разрешилось».
- Миграции — Alembic; схема меняется только миграциями.
