# Filtering Data with SQL: `WHERE`, Operators and Pattern Matching

Worked examples of filtering rows in SQL, run from Python with `sqlite3` and pandas against two SQLite databases: a model-car retailer (`data.sqlite`) and a small `cats` table (`pets_database.db`).

| Technique | Example |
|---|---|
| Filter on a computed column | employees whose first initial is "L" (`substr`) |
| Numeric transformation | order lines whose price rounds to \$30 (`CAST(round(...))`) |
| Dates | orders placed in January (`strftime('%m', …)`); late shipments (`julianday(shipped) - julianday(required) > 0`) |
| Comparison operators | cats aged 5+ (`>=`) |
| Ranges | cats aged 1–3 (`BETWEEN`, inclusive) |
| Missing values | cats with no owner (`IS NULL`, not `= NULL`) |
| Pattern matching | names starting with "M" (`LIKE 'M%'`); 4-letter names with "a" second (`LIKE '_a__'`) |
| Aggregation | number of cats owned by owner 1 (`COUNT`) |

Includes a deliberate example of a common mistake: comparing to an unquoted string, which SQL reads as a column name.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Flatiron School / Moringa School SQL lesson, with all code-along exercises completed.*
