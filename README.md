# Analytics SQL Repository

Welcome to the **Analytics SQL** repository a curated collection of SQL scripts designed to address common business intelligence and analytics use cases across marketing, finance, operations, and product domains.

This repository is structured for clarity, reusability, and cross-functional collaboration in data analytics projects. Each subfolder contains modular and task-specific queries that can be used in reporting, dashboards, data pipelines, or ad hoc analysis.

---

## Structure
```text
analytics-sql/
.
│
├── datasets/                 
├── docs/                    
├── scripts/                   
│   ├── finance/
│   │   └── ...            
│   │
│   ├── marketing/
│   │   └── ...    
│   │
│   ├── operations/
│   │   └── ...    
│   │
│   ├── product/
│   │   └── ...
│   │
│   └── utils/                 
│       └── ...
│
├── LICENSE                    
└── README.md    

```

---

## Use Cases

- Build dashboards and KPI scorecards using BI tools like Power BI, Tableau, or Looker.
- Develop automated reports for finance and marketing teams.
- Run ad hoc analyses to support product or operations strategy.
- Support experimentation, forecasting, and segmentation pipelines.

---

## SQLite Quickstart

This repo includes SQL written for multiple engines. A ready-to-run SQLite version of the inventory projection is provided.

### 1) Create sample SQLite DB (Products + Orders)
Run in your shell from the repo root:

```bash
sqlite3 analytics.db <<'SQL'
PRAGMA foreign_keys = ON;

DROP TABLE IF EXISTS Products;
DROP TABLE IF EXISTS Orders;

CREATE TABLE Products (
    ID_PRODUCT INTEGER PRIMARY KEY,
    name TEXT,
    current_inventory INTEGER,
    turnover_rate INTEGER
);

CREATE TABLE Orders (
    ID_ORDER INTEGER PRIMARY KEY,
    ID_PRODUCT INTEGER,
    delivery_date TEXT,
    amount INTEGER,
    FOREIGN KEY (ID_PRODUCT) REFERENCES Products(ID_PRODUCT)
);

INSERT INTO Products (ID_PRODUCT, name, current_inventory, turnover_rate) VALUES
    (1, 'Product A', 100, 5),
    (2, 'Product B', 200, 3),
    (3, 'Product C', 150, 4),
    (4, 'Product D', 50, 6),
    (5, 'Product E', 300, 2),
    (6, 'Product F', 75, 4),
    (7, 'Product G', 250, 3),
    (8, 'Product H', 120, 5),
    (9, 'Product I', 40, 7),
    (10, 'Product J', 180, 4);

INSERT INTO Orders (ID_ORDER, ID_PRODUCT, delivery_date, amount) VALUES
    (1, 1, '2023-09-15', 50),
    (2, 2, '2023-09-16', 100),
    (3, 3, '2023-09-17', 75),
    (4, 4, '2023-09-18', 30),
    (5, 5, '2023-09-19', 150),
    (6, 6, '2023-09-20', 80),
    (7, 7, '2023-09-21', 60),
    (8, 8, '2023-09-22', 90),
    (9, 9, '2023-09-23', 120),
    (10, 10, '2023-09-24', 40),
    (11, 1, '2023-09-25', 55),
    (12, 2, '2023-09-26', 85),
    (13, 3, '2023-09-27', 70),
    (14, 4, '2023-09-28', 45),
    (15, 5, '2023-09-29', 110),
    (16, 6, '2023-09-30', 65),
    (17, 7, '2023-10-01', 95),
    (18, 8, '2023-10-02', 75),
    (19, 9, '2023-10-03', 125),
    (20, 10, '2023-10-04', 50);
SQL
```

### 2) Run inventory projection (SQLite)
Execute the SQLite-compatible query at `scripts/operations/inventory_projection_sqlite.sql`:

```bash
sqlite3 analytics.db \
  ".read scripts/operations/inventory_projection_sqlite.sql"
```

### 3) Export results to CSV
To export a full 365-day projection for all products to `datasets/inventory_projection.csv`:

```bash
sqlite3 analytics.db <<'SQL'
.headers on
.mode csv
.output datasets/inventory_projection.csv
.read scripts/operations/inventory_projection_sqlite.sql
SQL
```

You can change the horizon by editing the `WHERE DayNumber < 365` line in the SQL.

---

## Project Workflow (DBeaver-only)

1) Setup sample data
- Open `scripts/operations/setup_sample_sqlite.sql` in a SQL Editor connected to your SQLite DB and execute it.

2) Create reusable views
- Run `scripts/operations/views_sqlite.sql` to create:
  - `v_inventory_projection` (daily projection)
  - `v_inventory_eom` (end-of-month snapshot)
  - `v_inventory_low` (low inventory days)

3) Explore
- Examples:
  - `SELECT * FROM v_inventory_projection WHERE ID_PRODUCT = 1 ORDER BY InventoryDate;`
  - `SELECT * FROM v_inventory_eom ORDER BY ID_PRODUCT, Month;`
  - `SELECT * FROM v_inventory_low ORDER BY ID_PRODUCT, InventoryDate;`

4) Materialize and index (optional)
- Run `scripts/operations/materialize_inventory_projection_sqlite.sql` to create `InventoryProjection` table with indexes.

5) Export
- In DBeaver, run a SELECT and use Export Resultset to CSV/Excel/Parquet.

---

## One-file reference

If you want a single file with all SQLite SQL used in this project (setup, projection, views, and materialization), open:

- `docs/all_sqlite.sql`

Run sections as needed inside DBeaver.
