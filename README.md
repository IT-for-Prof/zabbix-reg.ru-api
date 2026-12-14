# REG.RU Zabbix Templates

Шаблоны мониторинга REG.RU API для Zabbix 7.0 с автообнаружением услуг и ресурсов.

**Автор:** [Konstantin Tyutyunnik](https://itforprof.com)
**Лицензия:** MIT

---

## Шаблоны

| Шаблон | Версия | API | Назначение |
|--------|--------|-----|------------|
| **REG.RU** | 2.2.2 | api.reg.ru | Услуги REG.RU (домены, SSL, хостинг и др.) |
| **REG.RU CLOUD** | 1.5.7 | api.cloudvps.reg.ru | CloudVPS серверы, баланс, снапшоты |

> **Важно:** Шаблоны используют разные API с разной аутентификацией. Если у вас есть и услуги REG.RU, и CloudVPS — подключайте оба шаблона.

---

# REG.RU (Основной шаблон)

Мониторинг услуг REG.RU: домены, SSL, хостинг, VPS и другие.

## Возможности

- **LLD автообнаружение** всех типов услуг
- **4-уровневые алерты** истечения услуг (30/14/7/0 дней)
- **Мониторинг баланса** с алертом низкого баланса
- **Неоплаченные счета** — количество и сумма
- **API ошибки** с текстом ошибки в алерте
- **Dashboard** с виджетами проблем и таблицей услуг

## Установка

### 1. Импорт шаблона

```bash
Configuration → Templates → Import → zabbix-reg.ru-api_template.yaml
```

### 2. Настройка макросов хоста

| Макрос | Значение | Описание |
|--------|----------|----------|
| `{$RR_USERNAME}` | `your_login` | Логин REG.RU |
| `{$RR_PASSWORD}` | `api_password` | API пароль (Secret) |

API пароль настраивается в [личном кабинете REG.RU](https://b2b.reg.ru/user/account/#/settings/api/).

## Макросы

| Макрос | По умолчанию | Описание |
|--------|--------------|----------|
| `{$RR_USERNAME}` | `user@mail.arpa` | Логин аккаунта |
| `{$RR_PASSWORD}` | — | API пароль (Secret) |
| `{$RR_BALANCE_MINIMAL}` | `200` | Порог низкого баланса (RUB) |
| `{$RR_EXPIRE_INFO}` | `30` | Дней до истечения — Information |
| `{$RR_EXPIRE_WARNING}` | `14` | Дней до истечения — Warning |
| `{$RR_EXPIRE_HIGH}` | `7` | Дней до истечения — High |
| `{$RR_EXCLUDE_TYPES}` | `^(srv_parking)$` | Regex исключения типов |
| `{$RR_API_TIMEOUT}` | `30s` | Таймаут HTTP запросов |
| `{$RR_UPDATE_INTERVAL}` | `1h` | Интервал опроса API |
| `{$RR_OUTPUT_FORMAT}` | `json` | Формат ответа API |

## Компоненты

**Items (12):** баланс, кредит, валюта, API статус, ошибки, счета

**LLD Discovery:** автообнаружение всех услуг с 4 item prototypes

**Triggers (6):** API ошибки, низкий баланс, неоплаченные счета, nodata

**Trigger Prototypes (4):** истечение услуг (Disaster/High/Warning/Info)

**Dashboard:** 6 виджетов — баланс, статус, проблемы, таблица услуг, график

---

# REG.RU CLOUD (CloudVPS)

Мониторинг REG.RU CloudVPS: серверы, баланс, снапшоты, IP, VPC.

## Возможности

- **Мониторинг баланса** с каскадными алертами (Warning → High → Disaster)
- **Дни до отключения** с алертами
- **LLD автообнаружение:**
  - VPS серверы (статус, CPU, RAM, диск, IP, регион, стоимость)
  - Снапшоты (размер, дата создания)
  - VPC сети (регион)
- **Инвентаризация ресурсов** — суммарные vCPU, RAM, диск
- **Nodata триггеры** для всех 5 API endpoints
- **Dashboard** с 2 страницами (Overview + Resources)

## Установка

### 1. Импорт шаблона

```bash
Configuration → Templates → Import → zabbix-reg.ru-cloud-api_template.yaml
```

> **Обновление с версии ≤ 1.5.1.** В 1.5.2 из шаблона удалён триггер `RRC: Balance insufficient for month`, в 1.5.4 — LLD-макрос `{#SNAPSHOT_REGLET}`. Импорт **не удаляет** сущности, которых нет в файле, пока в диалоге импорта не отмечены соответствующие чекбоксы `Delete missing` — для **Triggers** и **Discovery rules**. Без них удалённый триггер продолжит срабатывать на уже привязанных хостах. Учтите, что `Delete missing` уберёт и триггеры, добавленные в шаблон вручную.

### 2. Настройка макроса хоста

| Макрос | Значение | Описание |
|--------|----------|----------|
| `{$RRC_API_KEY}` | `your_token` | CloudVPS API Bearer токен (Secret) |

API токен получается в [панели CloudVPS](https://cloudvps.reg.ru/).

## Макросы

| Макрос | По умолчанию | Описание |
|--------|--------------|----------|
| `{$RRC_API_KEY}` | — | API Bearer токен (Secret) |
| `{$RRC_API_TIMEOUT}` | `30s` | Таймаут HTTP запросов |
| `{$RRC_UPDATE_INTERVAL}` | `1h` | Интервал опроса (balance, snapshots, ips, vpcs) |
| `{$RRC_UPDATE_INTERVAL_REGLETS}` | `5m` | Интервал опроса VPS статусов |
| `{$RRC_BALANCE_WARNING}` | `500` | Порог средств (баланс + бонусы) — Warning |
| `{$RRC_BALANCE_HIGH}` | `200` | Порог средств (баланс + бонусы) — High |
| `{$RRC_DAYSLEFT_WARNING}` | `7` | Порог дней — Warning |
| `{$RRC_DAYSLEFT_HIGH}` | `3` | Порог дней — High |
| `{$RRC_SNAPSHOTS_MAX}` | `10` | Макс. количество снапшотов |
| `{$RRC_SNAPSHOTS_SIZE_MAX}` | `107374182400` | Макс. размер снапшотов (100GB) |

## Компоненты

### Master Items (5 HTTP Agents)

| Endpoint | Key | Interval |
|----------|-----|----------|
| `/v1/balance_data` | `rrc-api-balance-data` | 1h |
| `/v1/reglets` | `rrc-api-reglets` | 5m |
| `/v1/snapshots` | `rrc-api-snapshots` | 1h |
| `/v1/ips` | `rrc-api-ips` | 1h |
| `/v1/vpcs` | `rrc-api-vpcs` | 1h |

### Dependent Items (19)

**Billing (8):** balance, bonus, funds, days_left, hours_left, monthly_cost, hourly_cost, api_status

**VPS Summary (6):** total, active, stopped, vcpus_total, memory_total, disk_total

**Resources (5):** snapshots_count, snapshots_size, ipv4_count, ipv6_count, vpc_count

### Discovery Rules (3)

| Discovery | Item Prototypes | Trigger Prototypes |
|-----------|-----------------|-------------------|
| VPS Discovery | 17 (status, vcpus, memory, disk, ip, ipv6, region, prices, backups, image, created, is_blocked, locked, blocks, hostname, last_backup) | 8 |
| Snapshots Discovery | 2 (size, created) | — |
| VPC Discovery | 1 (region) | — |

### Triggers (16)

| Категория | Triggers | Severities |
|-----------|----------|------------|
| **Nodata** | 5 | AVERAGE |
| **Balance** | 3 | DISASTER, HIGH, WARNING |
| **Days Left** | 3 | DISASTER, HIGH, WARNING |
| **API Status** | 1 | HIGH |
| **VPS** | 2 | WARNING, INFO |
| **Snapshots** | 2 | WARNING |

### Trigger Prototypes (8)

| Trigger | Severity | Описание |
|---------|----------|----------|
| VPS: Not active | HIGH | VPS не активен |
| VPS: SUSPENDED (insufficient funds) | HIGH | VPS приостановлен из-за недостатка средств |
| VPS: IP address changed | HIGH | IP изменился (change detection) |
| VPS: Backups were disabled | WARNING | Бэкапы были отключены (change detection) |
| VPS: Locked | WARNING | VPS залочен (миграция/обслуживание) |
| VPS: Backups not configured | INFO | Бэкапы не настроены изначально |
| VPS: Has active blocks | INFO | Есть блокировки (block_smtp и др.) |
| VPS: Has network restrictions | INFO | Есть сетевые ограничения (is_blocked=1, обычно SMTP) |

### Dashboard (2 страницы)

**Overview:**
- Баланс, дней осталось
- Всего VPS, активных VPS, месячная стоимость
- Проблемы (фильтр по tag)
- Таблица VPS статусов
- Графики: баланс, дни до отключения

**Resources:**
- Суммарные vCPU, RAM, Disk
- Количество снапшотов, VPC, IP
- Размер снапшотов

---

## Структура файлов

```
├── zabbix-reg.ru-api_template.yaml        # Шаблон REG.RU
├── zabbix-reg.ru-cloud-api_template.yaml  # Шаблон REG.RU CLOUD
├── README.md                               # Документация и changelog
└── LICENSE                                 # MIT
```

## Требования

- Zabbix Server 7.0+
- Для REG.RU: логин + API пароль
- Для CloudVPS: Bearer API токен

## Changelog

### REG.RU CLOUD

**1.5.7** (2026-12-14)
- fix: триггер `Backups were disabled` не срабатывал никогда: для числового айтема `change()` — разность «новое − прежнее», при отключении бэкапов это `-1`, а не `1`

**1.5.6** (2026-12-14)
- fix: при ответе `/v1/reglets` без списка VPS (HTML-страница защиты, JSON с ошибкой) 23 зависимых айтема отбрасывают значение, а не подставляют `unknown`, пустой IP и ноль VPS. Раньше каждый сбой API давал ложные `Not active`, `No VPS servers found` и, после восстановления, `IP address changed` на каждый VPS. VPS, пропавший из верного ответа, по-прежнему получает `unknown`
- fix: триггер `RRC: API errors (3 consecutive)` срабатывал на первой ошибке: `find(…,#3)` ищет хотя бы одно совпадение среди трёх значений. Теперь `count(…,#3,"regexp","^error")=3`

**1.5.5** (2026-07-30)
- fix: Сумма `balance + bonus` вынесена в отдельный айтем `rrc.funds`, все три триггера рублёвой лестницы переведены на него. В 1.5.4 сумма считалась прямо в выражениях, то есть из двух отдельных айтемов с **разными** `error_handler`: у `rrc.balance` — `DISCARD_VALUE`, у `rrc.bonus` — `CUSTOM_VALUE '0'`. Ответ с кодом 200, но битым телом обнулял бы бонусное слагаемое и мог выдать ложный low-balance или ложный DISASTER на аккаунте, который бонусами и держался; `nodata`-триггер такой случай не ловит, потому что ответ пришёл
- fix: `event_name` рублёвой лестницы вернулись с expression-макроса на `{ITEM.VALUE}` — теперь в имени события снова работает юнит `!RUB` (без него значение рисковало схлопнуться в «43.89K», ровно та регрессия, которую чинила 1.5.1)
- fix: JS прототипа `rrc.snapshot.size[]` получил защиту `|| 0`, как у суммирующего айтема — раньше нечисловое значение давало `NaN` и уводило айтем в unsupported вместо нуля
- Выражение суммы больше не дублируется в шести местах (3 выражения + 3 зависимости); правка порога теперь делается в одном айтеме
- Теперь 19 зависимых айтемов (Billing: 8)

**1.5.4** (2026-07-30)
- fix: **Рублёвая лестница считала не те деньги.** `days_left`/`hours_left` API считает от `balance + bonus_balance`, а триггеры `Low balance (warning)`, `Low balance (high)` и `Balance is zero` смотрели только на `balance` — две лестницы мерили разные суммы. На аккаунте с бонусами `Balance is zero` выдал бы DISASTER при сотнях дней реального запаса. Все три выражения переведены на `last(rrc.balance)+last(rrc.bonus)`, `event_name` показывают сумму через expression-макрос. Проверено на примере из документации: `(2154.55 + 41736.72) / 4.31128 = 10180.9` при заявленных `hours_left: 10180`
- fix: Удалён мёртвый LLD-макрос `{#SNAPSHOT_REGLET}` — брался из поля `reglet_id`, которого в объекте снапшота CloudVPS API нет (всегда пустая строка), и ни в одном ключе, имени или фильтре не использовался
- fix: `Snapshots size exceeded` показывает фактический размер — единственный `event_name` в шаблоне, где не было ни значения, ни порога. Порог остался в описании триггера: рядом с отформатированным «3.45 GB» сырые 107374182400 B читались бы хуже, чем их отсутствие

**1.5.3** (2026-07-29)
- fix: **Размер снапшотов всегда считался нулём.** JS-препроцессинг `rrc.snapshots.size.total` и JSONPath прототипа `rrc.snapshot.size[]` читали поле `size`, которого в ответе CloudVPS API нет — оно называется `size_gigabytes`. `undefined || 0` давал 0 на каждой итерации, айтем показывал 0 B, и это было неотличимо от «снапшотов нет». Триггер `Snapshots size exceeded` не мог сработать ни при каком объёме
- fix: `size_gigabytes` приходит **строкой** (`"1.05"`), поэтому `total += value` давал конкатенацию `"01.052.40"` вместо суммы — добавлен `parseFloat`
- fix: значение в **гигабайтах**, а айтем объявлен в байтах с порогом `{$RRC_SNAPSHOTS_SIZE_MAX}` = 107374182400 B (100 GiB) — добавлено умножение на 1073741824. Макрос, `units` и описание не менялись

**1.5.2** (2026-07-29)
- fix: Удалён триггер `Balance insufficient for month` (`balance < monthly_cost`). Для предоплатного почасового аккаунта это условие истинно почти всегда — баланс редко превышает месячную стоимость, — поэтому триггер жил в PROBLEM постоянно. Вместе с порогом `Low balance (warning)` он давал два алерта об одном факте: на живом хосте они сработали с разницей в 23 часа при остатке в 29 дней. Эскалация по балансу остаётся на лестнице 500 → 200 → 0 RUB, по времени — на `days_left` 7 → 3 → 0
- fix: `Balance is zero` переведён с `=0` на `<=0` — при отрицательном балансе точное равенство не срабатывало и DISASTER не выставлялся вообще. Зависимость `Low balance (high)` обновлена под новое выражение
- fix: `event_name` того же триггера с жёсткого «Баланс 0 RUB!» на `Баланс {ITEM.VALUE} RUB!` — после перехода на `<=0` имя события отрапортовало бы «0 RUB» при фактическом минусе на счету
- Теперь 16 триггеров (Balance: 3 вместо 4)

**1.5.1** (2026-07-13)
- fix: Имя low-balance-проблемы читается по-человечески — `Баланс {ITEM.VALUE1} меньше месячной стоимости {ITEM.VALUE2}` вместо схлопывавшихся «(1.66 KRUB) … (1.66 KRUB)» (единица `!RUB` даёт «1629.17 RUB» вместо «1.66 KRUB»)
- fix: Единица RUB → `!RUB` на `rrc.balance`, `rrc.monthly_cost`, `rrc.hourly_cost`, `rrc.bonus` — префикс `!` отключает авто-масштабирование в KRUB, значения видны в рублях (в именах проблем и на графиках). Проверено на живом Zabbix 7.0

**1.5.0** (2026-06-20)
- fix: `last_backup_date` показывает «никогда» вместо сырого `null` (нормализация в preprocessing item prototype `rrc.reglet.last_backup`)
- fix: Все `event_name` переведены с `{ITEM.LASTVALUE}` на `{ITEM.VALUE}` — recovery-сообщения больше не показывают текущее (восстановленное) значение вместо проблемного (напр. «API errors … : success»)
- feat: **Dependency chain для nodata** — триггеры reglets/snapshots/ips/vpcs зависят от «No data from balance API»; полный отвал API теперь даёт **1 алерт вместо 5**
- fix: Устранён дубликат UUID graph_prototype (совпадал с шаблоном REG.RU) и хенд-крафтнутый последовательный UUID триггера — заменены на случайные
- chore: Добавлен identity-блок (Author/Site/Repo/License) в description и тег `class: cloud`

**1.4.0** (2026-01-24)
- fix: Исправлена логика триггера блокировки VPS
  - `BLOCKED by provider` (HIGH) → `SUSPENDED (insufficient funds)` — теперь срабатывает на `status="suspended"` (реальная проблема с оплатой)
  - Добавлен `Has network restrictions` (INFO) — информирует о `is_blocked=1` (обычно SMTP блокировка портов 25/465)
- Теперь 17 item prototypes и 8 trigger prototypes для VPS

**1.3.0** (2026-01-23)
- feat: Добавлены новые item prototypes: `is_blocked`, `locked`, `blocks`, `ipv6`, `hostname`, `last_backup_date`
- feat: Новые триггеры: BLOCKED by provider (HIGH), IP changed (HIGH), Locked (WARNING), Has active blocks (INFO)
- Теперь 17 item prototypes и 7 trigger prototypes для VPS

**1.2.0** (2026-01-23)
- fix: Исправлены JSONPath пути для VPS данных (`ip`, `region_slug`, `size.price`, `size.price_month`)

**1.1.0** (2026-01-23)
- feat: Улучшен триггер Backups с детектом изменения состояния (change detection)
  - `Backups were disabled` (WARNING) — срабатывает при отключении бэкапов
  - `Backups not configured` (INFO) — информирует о изначально выключенных бэкапах

**1.0.0** (2026-01-23)
- Первоначальный релиз
- 5 Master HTTP Agent items (balance_data, reglets, snapshots, ips, vpcs)
- 18 Dependent items для billing, VPS summary, resources
- 3 Discovery rules (VPS, Snapshots, VPCs)
- 17 Triggers + 3 Trigger prototypes
- Dashboard с 2 страницами

### REG.RU

**2.2.2** (2026-06-20)
- refactor: Триггеры `API error` и `Low balance` переведены на чистую идиому Zabbix 7 — убрана тавтология `(x="" or x<>"")`, которая искусственно тащила лишний айтем ради позиционного макроса. `event_name` теперь использует выражение-макрос `{?last(//rr-api-error-text)}` / `{?last(//rr-currency)}` вместо `{ITEM.VALUE5}` / `{ITEM.VALUE2}`. Проверено на живом инстансе Zabbix 7.0: текст ошибки и валюта подставляются в имя проблемы и замораживаются на момент события (recovery-сообщение сохраняет проблемное значение).

**2.2.1** (2026-06-20)
- fix: услуги без срока (srv_cloudvps и др.) показывают «бессрочно» вместо сырого `0000-00-00` — в `{#EXPIRE_DATE}` (имена/event_name триггеров) и в айтеме Expiration Date

**2.2.0** (2026-06-20)
- feat: **Dependency chain для nodata** — триггеры services/bills зависят от «No data from balance API» (полный отвал API = 1 алерт)
- fix: `event_name` переведены с `{ITEM.LASTVALUE}` на `{ITEM.VALUE}` (корректные recovery-сообщения)
- fix: Прототипы «Expires» получили уникальные имена (`<=7/14/30 days`) вместо трёх одинаковых
- chore: Добавлен identity-блок (Author/Site/Repo/License) в description и тег `class: registrar`

**2.1.2**
- fix: Исправлен *UNKNOWN* в триггерах

## Поддержка

- Сайт: [itforprof.com](https://itforprof.com)

---

**© 2025-2026 [Konstantin Tyutyunnik](https://itforprof.com)**
