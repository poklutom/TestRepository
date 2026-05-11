# Log file parser for Oracle

This repository contains the working version of the log import design from the ChatGPT discussion:

- Oracle DDL for the import tables and statistics view
- migration / ALTER scripts for older versions of the schema
- a streaming Python parser for very large log files
- Oracle SQL queries for rule statistics and validation

The parser is designed for large files, including multi-GB logs. It reads the file line by line, keeps only the current pattern/calculation in memory, and inserts into Oracle in batches using `python-oracledb` and `executemany()`.

## Repository layout

```text
src/parse_log_to_oracle.py
sql/ddl/001_create_tables.sql
sql/ddl/002_create_view_v_log_calc_fact_stats.sql
sql/alter/001_add_roll_dir.sql
sql/alter/002_add_calc_stats_columns.sql
sql/queries/001_matching_rule_distribution.sql
sql/queries/002_addition_roll_dir_stats.sql
sql/queries/003_roll_dir_conditions_detail.sql
sql/queries/004_roll_dir_condition_errors.sql
sql/queries/005_roll_dir_condition_summary.sql
requirements.txt
```

## Install Python dependency

```bash
python -m pip install -r requirements.txt
```

## Run import

```bash
python src/parse_log_to_oracle.py \
  --file path/to/logfile.log \
  --dsn host:1521/service_name \
  --user oracle_user \
  --password oracle_password
```

Optional arguments:

```bash
--batch-size 10000
--encoding utf-8
--dry-run
```

## Important query convention

For ROLL_DIR validation queries, use the statistics view and filter by calculation table name:

```sql
from v_log_calc_fact_stats
where calc_table_name = 'ROLL_DIR'
```

This reflects the latest correction from the discussion.