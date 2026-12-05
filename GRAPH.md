# Граф: правила и сценарии

[README](README.md) · [Матрицы](MATRICES.md)

🟢 **Обычный** — допустимое действие или штатное поведение. 🩷 **Отрицательный** — попытка нарушить правило, неверный ввод или отказ/прерывание.

**Цвет не показывает успех или баг.** Результат указан отдельно. ПЛАН означает, что выполнение не подтверждено; АНАЛИЗ КОДА — статическую запись; ТЕСТ В КОДЕ — наличие assertions без заявления о свежем запуске.

**Normal (green) / negative (pink) describe scenario kind, not pass/fail.** Planned branches are not executed coverage. Original evidence and CI scope remain unchanged.

[PNG](docs/assets/boundary-matrix-graph.png) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas?raw=true) · [ZIP](docs/assets/boundary-matrix-graph.zip?raw=true)

## Obsidian

Скачай ZIP и распакуй. В Obsidian выбери **Open folder as vault / Открыть папку как хранилище**, затем открой `boundary-matrix-graph.canvas`. Ветки и карточки можно двигать. Изменение расположения не меняет результаты. В Canvas использованы обычные текстовые карточки и связи; плагины не требуются.

## Правила и сценарии

| Раздел / правило | 🟢 Обычный | 🩷 Отрицательный | Записанный результат правила |
| --- | --- | --- | --- |
| AUTHENTICATION / [SEED-01](#seed-01) | Подписанный действующим ключом JWT<br>**ПЛАН · НЕ ПРОВЕРЕНО** | JWT с поддельной подписью<br>**ПЛАН · НЕ ПРОВЕРЕНО** | analysis: identified_and_source_confirmed; runtime: not_performed |
| AUTHORIZATION / [SEED-02](#seed-02) | Чтение собственного item<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Чтение чужого item<br>**ПЛАН · НЕ ПРОВЕРЕНО** | analysis: identified_and_source_confirmed; runtime: not_performed |
| AUTHORIZATION / [SEED-03](#seed-03) | Администратор запрашивает список пользователей<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Обычный пользователь запрашивает общий список<br>**ПЛАН · НЕ ПРОВЕРЕНО** | analysis: identified_and_source_confirmed; runtime: not_performed |
| AUTHORIZATION / [SEED-04](#seed-04) | Изменение разрешённых полей своего профиля<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Попытка назначить себе admin через профиль<br>**ПЛАН · НЕ ПРОВЕРЕНО** | analysis: identified_and_source_confirmed; runtime: not_performed |
| PUBLIC-DATA / [SEED-05](#seed-05) | Публичный ответ содержит только разрешённые поля<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Проверка утечки password hash в ответе<br>**ПЛАН · НЕ ПРОВЕРЕНО** | analysis: identified_and_source_confirmed; runtime: not_performed |

## SEED-01

**Правило:** Token signatures must be verified.

**Записанный результат / статус:** analysis: identified_and_source_confirmed; runtime: not_performed

[Исходная строка](https://github.com/Keedz1Off/fastapi-appsec-mutation-benchmark/blob/957aa97108911ecb7452ae0cbcae2f60e9ec0bb5/matrices/boundaries.json)

### 🟢 Обычный

Подписанный действующим ключом JWT

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

JWT с поддельной подписью

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** See original scope and evidence; this is a presentation update.

## SEED-02

**Правило:** An ordinary user must not read another user's item.

**Записанный результат / статус:** analysis: identified_and_source_confirmed; runtime: not_performed

[Исходная строка](https://github.com/Keedz1Off/fastapi-appsec-mutation-benchmark/blob/957aa97108911ecb7452ae0cbcae2f60e9ec0bb5/matrices/boundaries.json)

### 🟢 Обычный

Чтение собственного item

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Чтение чужого item

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** See original scope and evidence; this is a presentation update.

## SEED-03

**Правило:** Only administrators may list all users.

**Записанный результат / статус:** analysis: identified_and_source_confirmed; runtime: not_performed

[Исходная строка](https://github.com/Keedz1Off/fastapi-appsec-mutation-benchmark/blob/957aa97108911ecb7452ae0cbcae2f60e9ec0bb5/matrices/boundaries.json)

### 🟢 Обычный

Администратор запрашивает список пользователей

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Обычный пользователь запрашивает общий список

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** See original scope and evidence; this is a presentation update.

## SEED-04

**Правило:** Self-service profile updates must not grant administrator privileges.

**Записанный результат / статус:** analysis: identified_and_source_confirmed; runtime: not_performed

[Исходная строка](https://github.com/Keedz1Off/fastapi-appsec-mutation-benchmark/blob/957aa97108911ecb7452ae0cbcae2f60e9ec0bb5/matrices/boundaries.json)

### 🟢 Обычный

Изменение разрешённых полей своего профиля

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Попытка назначить себе admin через профиль

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** See original scope and evidence; this is a presentation update.

## SEED-05

**Правило:** Public user responses must not expose password hashes.

**Записанный результат / статус:** analysis: identified_and_source_confirmed; runtime: not_performed

[Исходная строка](https://github.com/Keedz1Off/fastapi-appsec-mutation-benchmark/blob/957aa97108911ecb7452ae0cbcae2f60e9ec0bb5/matrices/boundaries.json)

### 🟢 Обычный

Публичный ответ содержит только разрешённые поля

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Проверка утечки password hash в ответе

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** See original scope and evidence; this is a presentation update.

## Обновление

Источником представления служит `docs/graph-scenarios.json`. Исходные матрицы и исторические измерения при перерисовке не меняются.

```sh
python scripts/render_boundary_graph.py
python scripts/render_boundary_graph.py --check
```
