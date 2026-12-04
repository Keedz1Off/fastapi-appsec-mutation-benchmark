# Матрицы: короткое представление

[README](README.md) · [Маршрут по кейсу](GUIDE.md) · [Общий словарь MatrixBound](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/READING-GUIDE.md)

Эта страница генерируется из файлов данного репозитория. Она не запускает исходный эксперимент и не добавляет новый результат. Дата, версия, классификация и режим CI описаны в GUIDE.md.

В индексе **5 строк**. Строка матрицы не равна отдельной новой уязвимости.

| ID | Правило | Записанное наблюдение | Статус / тип записи |
| --- | --- | --- | --- |
| [SEED-01](#seed-01) | Token signatures must be verified. | Наблюдение не записано в этом индексе; см. evidence. | analysis: identified_and_source_confirmed; runtime: not_performed |
| [SEED-02](#seed-02) | An ordinary user must not read another user's item. | Наблюдение не записано в этом индексе; см. evidence. | analysis: identified_and_source_confirmed; runtime: not_performed |
| [SEED-03](#seed-03) | Only administrators may list all users. | Наблюдение не записано в этом индексе; см. evidence. | analysis: identified_and_source_confirmed; runtime: not_performed |
| [SEED-04](#seed-04) | Self-service profile updates must not grant administrator privileges. | Наблюдение не записано в этом индексе; см. evidence. | analysis: identified_and_source_confirmed; runtime: not_performed |
| [SEED-05](#seed-05) | Public user responses must not expose password hashes. | Наблюдение не записано в этом индексе; см. evidence. | analysis: identified_and_source_confirmed; runtime: not_performed |

## SEED-01

**Правило:** Token signatures must be verified.

[Исходная матрица](matrices/boundaries.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](evidence/blind-static.json)
- [Открыть запись](evidence/comparison.json)

## SEED-02

**Правило:** An ordinary user must not read another user's item.

[Исходная матрица](matrices/boundaries.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](evidence/blind-static.json)
- [Открыть запись](evidence/comparison.json)

## SEED-03

**Правило:** Only administrators may list all users.

[Исходная матрица](matrices/boundaries.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](evidence/blind-static.json)
- [Открыть запись](evidence/comparison.json)

## SEED-04

**Правило:** Self-service profile updates must not grant administrator privileges.

[Исходная матрица](matrices/boundaries.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](evidence/blind-static.json)
- [Открыть запись](evidence/comparison.json)

## SEED-05

**Правило:** Public user responses must not expose password hashes.

[Исходная матрица](matrices/boundaries.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](evidence/blind-static.json)
- [Открыть запись](evidence/comparison.json)

## Обновление представления

```sh
python scripts/render_matrix_view.py
python scripts/render_matrix_view.py --check
```

Изменение этой страницы не меняет историческое evidence. Результат конкретного нового запуска ищи в его логе и артефактах.
