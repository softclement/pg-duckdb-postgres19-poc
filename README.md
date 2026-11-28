# pg_duckdb PoC on PostgreSQL 19 (WSL2 + Podman, no sudo)

Run DuckDB's vectorized engine **inside PostgreSQL 19** using the `pg_duckdb` extension.

Repo: https://github.com/softclement/pg-duckdb-postgres19-poc

### Why `pgduckdb/pgduckdb:19-v1.2.2` and not `postgres:19`

This lab uses `docker.io/pgduckdb/pgduckdb:19-v1.2.2` instead of the plain `docker.io/library/postgres:19`.

- **Saves time:** the extension is already compiled. With plain `postgres:19` you must build `pg_duckdb` from source, and that build also compiles DuckDB.
- **Saves memory and CPU:** the DuckDB compile is heavy, which matters on a WSL2 laptop.
- **Ready to use:** the image already sets `shared_preload_libraries = 'pg_duckdb'` and creates the extension.
- **Fewer moving parts:** no build tools or dev packages to install, and no compiler errors to debug.
- **Maintained by the extension project:** the version tag (`v1.2.2`) matches the `pg_duckdb` release that added PostgreSQL 19 builds.
- **Same database:** it is still community PostgreSQL 19.0, so every SQL command in this lab is the same either way.

---

## Index

- [0. Status and performance](#0-status-and-performance-confirmed)
- [1. How it works](#1-how-it-works)
- [2. Setup](#2-setup)
- [3. PoCs](#3-pocs)
- [4. Cheat sheet](#4-cheat-sheet)
- [5. Clean-up](#5-clean-up)

---

## 0. Status and performance (confirmed)

Everything in this README was run end to end **three times** from a clean start on WSL2 Ubuntu host `ubuntu-1` with rootless Podman 5.7.0.

| Item | Result |
|---|---|
| PostgreSQL | 19.0 (Debian build) |
| `pg_duckdb` | 1.2.2 |
| DuckDB engine | v2.0.1 |
| Image `pgduckdb/pgduckdb:19-v1.2.2` | Exists (631 MB) |
| Extension pre-created by the image | Yes (`CREATE EXTENSION` shows "already exists") |
| PoCs 1 to 9 | All pass (PIVOT needs an explicit `IN` list) |

### Performance data (5M-row `orders`, 50K-row `customers`)

Times in milliseconds, run 1 / run 2 / run 3. Data is random, so rows differ slightly between runs.

**Same query, two executors on a Postgres table (PoC 2)**

| Query | Postgres executor | DuckDB executor | Postgres ÷ DuckDB |
|---|---|---|---|
| Aggregate by category + year | 706 / 808 / 796 | 786 / 697 / 722 | 0.9x / 1.2x / 1.1x |
| Join `orders` + `customers`, group by country | 610 / 730 / 672 | 480 / 572 / 558 | 1.3x / 1.3x / 1.2x |
| Window: top 3 per category (`row_number`) | not timed / 8,070 / 7,994 | 2,084 / 1,976 / 2,150 | n/a / **4.1x** / **3.7x** |

**DuckDB reading files (PoC 4)**

| Query | Time |
|---|---|
| `count(*)` on 5M-row Parquet | 34 / 33 / 34 |
| Group by category (count, sum) on Parquet | 43 / 41 / 41 |
| `count(*)` over a glob of two Parquet files | 4.8 / 5.0 / 5.6 |
| First 5 rows of a 100K-row CSV | 95 / 142 / 94 |

**Other**

| Step | Time |
|---|---|
| Seed 5M rows (PoC 1) | 8,658 / 8,642 / 9,077 |
| `EXPLAIN` through DuckDB (planning only) | 39 / 31 / 35 |

What the numbers say:

- **Window functions:** DuckDB is about 4x faster on a Postgres table (3.7x to 4.1x; the Postgres sort is the cost).
- **Joins:** about 1.2x to 1.3x faster.
- **Simple aggregations:** no clear win on a Postgres table (0.9x to 1.2x); the difference is within run-to-run noise.
- **Parquet:** the aggregation takes about 41 to 43 ms, versus about 700 to 800 ms on the Postgres table. That is roughly 15 to 20x, but the groupings differ slightly, so treat it as indicative.
- Likely reason (not tested): DuckDB reads Postgres tables through a limited scanner (`duckdb.threads_for_postgres_scan = 2`).
- Takeaway: use `pg_duckdb` for lake files and heavy analytics (windows, joins); export hot analytical data to Parquet.
- Caveats: three runs only, warm cache, shared WSL2 host. Repeat a few times before quoting numbers.

Notes:

- PostgreSQL 19 does **not** embed DuckDB or its SQL dialect.
- DuckDB syntax (`GROUP BY ALL`, `SUMMARIZE`, `PIVOT`) is reached only via `duckdb.query()`.
- The maintainers flagged the DuckDB v2.0.0 based release as experimental. Treat this as a lab, not production.

---

## 1. How it works

```mermaid
flowchart LR
    A[psql] --> B[PostgreSQL 19 parser and planner]
    B -->|default| C[Postgres executor]
    B -->|force_execution, read_* functions, duckdb.query| D[pg_duckdb]
    D --> E[DuckDB engine in-process]
    E --> F[Postgres heap tables]
    E --> G[Parquet, CSV, JSON files in /data]
    E --> H[HTTP objects]
```

- `pg_duckdb` hooks into the planner.
- Queries using `read_*` functions or `duckdb.query()` always go to DuckDB.
- Queries on normal tables go to DuckDB only when `duckdb.force_execution = true`.
- Writes (`UPDATE`, `DELETE`) stay in Postgres.
- File columns are accessed as `r['column']` and need a cast, e.g. `r['amount']::numeric`.

---

## 2. Setup

All commands run as your normal user. **No sudo is used after Podman is installed.**

### 2.1 Install Podman (one-time, needs sudo)

```bash
sudo apt install -y podman
```

### 2.2 Check Podman runs rootless

```bash
podman --version
podman info --format 'rootless={{.Host.Security.Rootless}}'
```

- Expected: a version number and `rootless=true`.
- A warning `"/" is not a shared mount` can be ignored for this lab.

### 2.3 Clone the repo

```bash
git clone https://github.com/softclement/pg-duckdb-postgres19-poc ~/pgduckdb-poc
cd ~/pgduckdb-poc
mkdir -p sql scripts data
chmod 777 data
```

- The repo is cloned into `~/pgduckdb-poc`, the folder every command below assumes.
- If `git` is missing: `sudo apt install -y git`.
- `data/` is not in the repo (generated files). It is created here and shared with the container as `/data`.
- `chmod 777` lets the container's `postgres` user write files into it.
- The SQL and script files already exist in the repo. The `cat > ...` blocks below recreate them, so re-running them is safe.

### 2.4 Environment helper (with psql prompt)

```bash
cat > scripts/env.sh <<'EOF'
export PGD_NAME=pgduck19
export PGD_PORT=5019
export PGD_IMAGE=docker.io/pgduckdb/pgduckdb:19-v1.2.2
pgx() {
  local t=-i
  [ -t 0 ] && t=-it
  podman exec $t "$PGD_NAME" psql -U postgres -v ON_ERROR_STOP=1 "$@"
}
EOF
source scripts/env.sh
```

- `pgx` alone opens an interactive session with the `postgres=#` prompt.
- `pgx < file.sql` runs a SQL file (no terminal, so no prompt, by design).
- Run `source scripts/env.sh` again in every new terminal.

### 2.5 Pull the image

```bash
podman pull "$PGD_IMAGE"
```

- Expected: blobs copy and a final image ID is printed.
- Rootless Podman has its **own** image store. Images pulled earlier with `sudo` are not visible here.

### 2.6 Start PostgreSQL 19 with pg_duckdb

```bash
podman run -d --name "$PGD_NAME" \
  -e POSTGRES_PASSWORD=duckdb \
  -p "$PGD_PORT":5432 \
  -v "$PWD/data":/data:Z \
  "$PGD_IMAGE"
```

### 2.7 Wait until ready

```bash
until podman exec "$PGD_NAME" pg_isready -U postgres; do sleep 2; done
```

- Expected: `accepting connections`.

### 2.8 Verify PostgreSQL 19 + extension + DuckDB

```bash
cat > sql/01_verify.sql <<'EOF'
CREATE EXTENSION IF NOT EXISTS pg_duckdb;
SELECT version();
SELECT extname, extversion FROM pg_extension WHERE extname = 'pg_duckdb';
SHOW shared_preload_libraries;
SELECT * FROM duckdb.query($$ SELECT version() AS duckdb_version $$);
SELECT name, setting FROM pg_settings WHERE name LIKE 'duckdb.%' ORDER BY name;
EOF
pgx < sql/01_verify.sql
```

- Expected: `PostgreSQL 19.0`, `pg_duckdb 1.2.2`, `pg_duckdb` in preload libraries, DuckDB `v2.0.1`, 28 `duckdb.*` settings.
- The `NOTICE: extension "pg_duckdb" already exists` line is normal: the image creates it.

### 2.9 Try the interactive prompt

```bash
pgx
```

- Expected: a `postgres=#` prompt. Type `\dx` to list extensions, `\q` to quit.

---

## 3. PoCs

| # | PoC | Proves |
|---|---|---|
| 1 | Seed data | 5M-row table to analyse |
| 2 | `force_execution` | Same SQL, two engines |
| 3 | Export to Parquet / CSV | Postgres to files |
| 4 | Query files in place | No loading step |
| 5 | Join table + Parquet | Mixed OLTP + OLAP |
| 6 | Load files into tables | Files to Postgres |
| 7 | JSON, text readers | Semi-structured files |
| 8 | DuckDB-only syntax | `GROUP BY ALL`, `PIVOT`, `QUALIFY`, `SUMMARIZE` |
| 9 | Read over HTTPS | Remote CSV without download |

### PoC 1: Seed data

```bash
cat > sql/02_seed.sql <<'EOF'
\timing on
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, country text);
INSERT INTO customers
SELECT g, 'cust_' || g, (ARRAY['IN','US','DE','UK','SG'])[1 + g % 5]
FROM generate_series(1, 50000) g;
CREATE TABLE orders (
  order_id bigint, customer_id int, order_date date,
  category text, quantity int, amount numeric(10,2));
INSERT INTO orders
SELECT g, 1 + (random()*49999)::int, DATE '2024-01-01' + (random()*700)::int,
       (ARRAY['books','toys','grocery','electronics','fashion'])[1 + (random()*4)::int],
       1 + (random()*9)::int, round((random()*500)::numeric, 2)
FROM generate_series(1, 5000000) g;
ANALYZE;
SELECT count(*) FROM orders;
EOF
pgx < sql/02_seed.sql
```

- Confirmed: `INSERT 0 5000000` in about 8.6 to 9.1 seconds, then `5000000`.

### PoC 2: `force_execution`

```bash
cat > sql/03_force_execution.sql <<'EOF'
\timing on
\echo '--- Postgres executor ---'
SET duckdb.force_execution = false;
EXPLAIN (COSTS OFF)
SELECT category, count(*), sum(amount) FROM orders GROUP BY category;
SELECT category, extract(year FROM order_date) AS yr,
       count(*) AS n, sum(amount) AS total, avg(quantity) AS avg_qty
FROM orders GROUP BY 1, 2 ORDER BY 1, 2;
SELECT c.country, count(*) AS n, sum(o.amount) AS total
FROM orders o JOIN customers c USING (customer_id)
GROUP BY c.country ORDER BY total DESC;
SELECT * FROM (
  SELECT category, order_id, amount,
         row_number() OVER (PARTITION BY category ORDER BY amount DESC, order_id) AS rn
  FROM orders) t
WHERE rn <= 3 ORDER BY category, rn;

\echo '--- DuckDB executor ---'
SET duckdb.force_execution = true;
EXPLAIN (COSTS OFF)
SELECT category, count(*), sum(amount) FROM orders GROUP BY category;
SELECT category, extract(year FROM order_date) AS yr,
       count(*) AS n, sum(amount) AS total, avg(quantity) AS avg_qty
FROM orders GROUP BY 1, 2 ORDER BY 1, 2;
SELECT c.country, count(*) AS n, sum(o.amount) AS total
FROM orders o JOIN customers c USING (customer_id)
GROUP BY c.country ORDER BY total DESC;
SELECT * FROM (
  SELECT category, order_id, amount,
         row_number() OVER (PARTITION BY category ORDER BY amount DESC, order_id) AS rn
  FROM orders) t
WHERE rn <= 3 ORDER BY category, rn;
EOF
pgx < sql/03_force_execution.sql
```

- Confirmed: first `EXPLAIN` shows `Parallel Seq Scan`; second shows `Custom Scan (DuckDBScan)` with a `Pgduckdb Postgres Scan` node.
- Confirmed: results are identical, but `avg_qty` prints as `numeric` in Postgres and as a shorter `double` in DuckDB.
- Confirmed (3 runs): the window query is about 4x faster in DuckDB (about 8.0 s vs 2.0 to 2.1 s); joins about 1.2x to 1.3x; the simple aggregation shows no clear gain.
- Full timing tables: [section 0](#0-status-and-performance-confirmed).
- Optional experiment: `SET duckdb.max_workers_per_postgres_scan = 4;` then re-run the DuckDB half.

### PoC 3: Export to Parquet and CSV

```bash
cat > sql/04_export.sql <<'EOF'
COPY (SELECT * FROM orders) TO '/data/orders.parquet' (FORMAT parquet);
COPY (SELECT * FROM orders WHERE order_date <  DATE '2025-01-01')
  TO '/data/orders_part_1.parquet' (FORMAT parquet);
COPY (SELECT * FROM orders WHERE order_date >= DATE '2025-01-01')
  TO '/data/orders_part_2.parquet' (FORMAT parquet);
COPY (SELECT * FROM orders LIMIT 100000)
  TO '/data/orders_sample.csv' (FORMAT csv, HEADER true);
EOF
pgx < sql/04_export.sql
ls -lh data
```

- Confirmed: `COPY 5000000`, two part files that add up to 5,000,000 (e.g. 2,610,601 + 2,389,399; split varies per run), and `COPY 100000`.
- Confirmed: `orders.parquet` is about 69 MB for 5M rows.
- Confirmed (rootless): files are owned by a high numeric user ID (e.g. `100998`) and the Parquet files are mode `600`. That is fine; only the container needs them.

### PoC 4: Query files in place

```bash
cat > sql/05_read_files.sql <<'EOF'
\timing on
SELECT count(*) FROM read_parquet('/data/orders.parquet');

SELECT r['category'] AS category, count(*) AS n, sum(r['amount']::numeric) AS total
FROM read_parquet('/data/orders.parquet') r
GROUP BY 1 ORDER BY 1;

-- glob across files
SELECT count(*) FROM read_parquet('/data/orders_part_*.parquet');

-- CSV
SELECT r['order_id'], r['amount'] FROM read_csv('/data/orders_sample.csv') r LIMIT 5;
EOF
pgx < sql/05_read_files.sql
```

- Confirmed: `5000000` for the file and for the glob; count about 34 ms, group-by about 41 ms, glob count about 5 ms.

### PoC 5: Join a Postgres table with a Parquet file

```bash
cat > sql/06_mixed.sql <<'EOF'
SELECT c.country, count(*) AS n, sum(r['amount']::numeric) AS total
FROM read_parquet('/data/orders.parquet') r
JOIN customers c ON c.customer_id = r['customer_id']::int
GROUP BY c.country ORDER BY total DESC;
EOF
pgx < sql/06_mixed.sql
```

- Confirmed: same per-country totals as PoC 2 (live table and file agree).

### PoC 6: Load files into Postgres tables

```bash
cat > sql/07_ingest.sql <<'EOF'
DROP TABLE IF EXISTS orders_from_parquet, orders_csv_load;

CREATE TABLE orders_from_parquet AS
SELECT r['order_id']::bigint AS order_id, r['customer_id']::int AS customer_id,
       r['order_date']::date AS order_date, r['category']::text AS category,
       r['quantity']::int AS quantity, r['amount']::numeric(10,2) AS amount
FROM read_parquet('/data/orders.parquet') r;
SELECT count(*) FROM orders_from_parquet;

CREATE TABLE orders_csv_load (LIKE orders);
INSERT INTO orders_csv_load
SELECT r['order_id']::bigint, r['customer_id']::int, r['order_date']::date,
       r['category']::text, r['quantity']::int, r['amount']::numeric(10,2)
FROM read_csv('/data/orders_sample.csv') r;
SELECT count(*) FROM orders_csv_load;
EOF
pgx < sql/07_ingest.sql
```

- Confirmed: `5000000` and `100000`.

### PoC 7: JSON and text readers

```bash
cat > data/events.json <<'EOF'
{"user_id":1,"event":"login","ts":"2026-11-01 10:00:00","props":{"device":"mobile"}}
{"user_id":2,"event":"login","ts":"2026-11-01 10:05:00","props":{"device":"web"}}
{"user_id":1,"event":"purchase","ts":"2026-11-01 10:20:00","props":{"device":"mobile"}}
{"user_id":3,"event":"login","ts":"2026-11-02 09:00:00","props":{"device":"web"}}
{"user_id":3,"event":"logout","ts":"2026-11-02 09:30:00","props":{"device":"web"}}
EOF
cat > sql/08_json_text.sql <<'EOF'
SELECT r['event'] AS event, count(*) AS n
FROM read_json('/data/events.json') r GROUP BY 1 ORDER BY n DESC;

-- nested field via DuckDB syntax
SELECT * FROM duckdb.query($$
  SELECT user_id, event, props.device AS device FROM read_json('/data/events.json')
$$);

-- read_text (new in v1.2.0)
SELECT r['filename'], length(r['content']) AS chars
FROM read_text('/data/events.json') r;
EOF
pgx < sql/08_json_text.sql
```

- Confirmed: `login` = 3, `logout` = 1, `purchase` = 1; nested `device` values; `chars` = 420.

### PoC 8: DuckDB-only syntax via `duckdb.query()`

```bash
cat > sql/09_duckdb_syntax.sql <<'EOF'
\echo '--- GROUP BY ALL / ORDER BY ALL ---'
SELECT * FROM duckdb.query($$
  SELECT category, year(order_date) AS yr, round(sum(amount), 2) AS total
  FROM read_parquet('/data/orders.parquet') GROUP BY ALL ORDER BY ALL
$$);

\echo '--- SUMMARIZE ---'
SELECT * FROM duckdb.query($$ SUMMARIZE SELECT * FROM read_parquet('/data/orders.parquet') $$);

\echo '--- PIVOT (explicit IN list is required inside duckdb.query) ---'
SELECT * FROM duckdb.query($$
  PIVOT (SELECT category, year(order_date) AS yr, amount FROM read_parquet('/data/orders.parquet'))
  ON yr IN (2024, 2025) USING round(sum(amount), 0) GROUP BY category ORDER BY category
$$);

\echo '--- SELECT * EXCLUDE ---'
SELECT * FROM duckdb.query($$
  SELECT * EXCLUDE (quantity, customer_id) FROM read_parquet('/data/orders.parquet') LIMIT 3
$$);

\echo '--- QUALIFY (top 2 per category) ---'
SELECT * FROM duckdb.query($$
  SELECT category, order_id, amount FROM read_parquet('/data/orders.parquet')
  QUALIFY row_number() OVER (PARTITION BY category ORDER BY amount DESC, order_id) <= 2
  ORDER BY category, amount DESC
$$);
EOF
pgx < sql/09_duckdb_syntax.sql
```

- Confirmed: `GROUP BY ALL`, `SUMMARIZE`, `PIVOT`, `SELECT * EXCLUDE` and `QUALIFY` all work.
- Gotcha: `PIVOT ... ON yr` alone fails inside `duckdb.query()` (`PIVOT statements without explicit IN clauses are not supported`); list the values: `ON yr IN (2024, 2025)`.
- Confirmed: PIVOT returns 5 rows (one per category) with columns `2024` and `2025`.

### PoC 9: Read a CSV over HTTPS

```bash
cat > sql/10_http.sql <<'EOF'
SELECT r['Pclass']::int AS class, count(*) AS passengers,
       round(avg(r['Survived']::int) * 100, 1) AS survived_pct
FROM read_csv('https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv') r
GROUP BY 1 ORDER BY 1;
EOF
pgx < sql/10_http.sql
```

- Confirmed: class 1 = 216 / 63%, class 2 = 184 / 47.3%, class 3 = 491 / 24.2%.
- Needs internet access from the container.

More concepts (extensions, lake table formats, object storage) can be done as separate PoCs later.

---

## 4. Cheat sheet

| Goal | Command |
|---|---|
| Interactive psql with prompt | `pgx` |
| Run a SQL file | `pgx < sql/file.sql` |
| Enable | `CREATE EXTENSION pg_duckdb;` |
| Route normal tables to DuckDB | `SET duckdb.force_execution = true;` |
| Back to Postgres executor | `SET duckdb.force_execution = false;` |
| Raw DuckDB SQL | `SELECT * FROM duckdb.query($$ ... $$);` |
| PIVOT inside `duckdb.query` | Needs `ON col IN (v1, v2)` |
| Read Parquet | `SELECT r['col']::type FROM read_parquet('/data/f.parquet') r;` |
| Read many files | `read_parquet('/data/part_*.parquet')` |
| Read CSV / JSON / text | `read_csv(...)`, `read_json(...)`, `read_text(...)` |
| Export | `COPY (SELECT ...) TO '/data/x.parquet' (FORMAT parquet);` |
| Load into table | `CREATE TABLE t AS SELECT r['c']::int ... FROM read_parquet(...) r;` |
| List settings | `SELECT name, setting FROM pg_settings WHERE name LIKE 'duckdb.%';` |
| Logs | `podman logs "$PGD_NAME"` |

---

---

## 5. Clean-up

```bash
cd ~
podman rm -f -v "$PGD_NAME"
podman rmi "$PGD_IMAGE"
podman unshare rm -rf ~/pgduckdb-poc/data
rm -rf ~/pgduckdb-poc
unset -f pgx
unset PGD_NAME PGD_PORT PGD_IMAGE
```

- Removes the container, its volume, the image, the data files, the repo folder and shell helpers.
- `podman unshare` is used because rootless containers create files owned by a mapped user ID that plain `rm` cannot delete.
- Optional, only if you no longer need Podman: `sudo apt purge -y podman`.
