---
name: impala-to-fabric
description: 'Convert Apache Impala (Hive-compatible) DDL and SQL queries to Microsoft Fabric Warehouse (T-SQL). Use when migrating Impala schemas, queries, or data pipelines to Fabric Warehouse or Lakehouse.'
argument-hint: 'Provide the Impala SQL to convert, or describe the migration task'
---

# Impala to Fabric Warehouse Conversion Guide

## Overview

Rules and best practices for converting Apache Impala (Hive-compatible) DDL and queries to Microsoft Fabric Warehouse (T-SQL).

## DDL Conversion Rules

### Table Definitions

| Impala | Fabric Warehouse | Notes |
|--------|-----------------|-------|
| `CREATE EXTERNAL TABLE` | `CREATE TABLE` | Fabric does not support external tables |
| `PARTITIONED BY (col type)` | Move columns to regular column list | Remove partition clause |
| `ROW FORMAT DELIMITED FIELDS TERMINATED BY ...` | Remove | |
| `STORED AS PARQUET` / `TEXTFILE` | Remove | |
| `LOCATION '/path/...'` | Remove | |

### Data Type Mapping

| Impala Type | Fabric Warehouse Type | Notes |
|-------------|----------------------|-------|
| `string` | `VARCHAR(N)` | Set appropriate N based on actual data length (with margin) |
| `timestamp` | `DATETIME2(6)` | **Precision is mandatory** (0-6). Cannot be omitted |
| `smallint` | `smallint` | No change |
| `int` | `int` | No change |

### Determining VARCHAR Size

- Avoid `VARCHAR(8000)` (negatively impacts storage and performance)
- Check actual maximum data length and add **1.5-2x margin**
- Guidelines: actual 8 chars → `VARCHAR(20)`, actual 18 chars → `VARCHAR(30)`

## Query Conversion Rules

### Function Conversion

| Impala | Fabric Warehouse (T-SQL) | Notes |
|--------|--------------------------|-------|
| `nvl(x, y)` | `ISNULL(x, y)` | |
| `cast(x as string)` | `CAST(x AS VARCHAR(10))` | |
| `lpad(cast(x as string), 4, '0')` | `RIGHT('0000' + CAST(x AS VARCHAR(10)), 4)` | |
| `substr(str, pos)` | `SUBSTRING(str, pos, LEN(str))` | T-SQL requires 3 arguments |
| `substr(str, pos, len)` | `SUBSTRING(str, pos, len)` | |
| `substr(str, 0, 1)` | `SUBSTRING(str, 1, 1)` | **Impala pos=0 maps to T-SQL pos=1** |
| `from_unixtime(unix_timestamp(col), 'fmt')` | `FORMAT(col, 'fmt')` | |
| `count(*)` (large tables) | `count_big(*)` | **Required when exceeding int limit (~2.1 billion)** |

### Syntax Conversion

| Impala | Fabric Warehouse (T-SQL) | Notes |
|--------|--------------------------|-------|
| `LIMIT N` | `TOP N` (after SELECT) | |
| `ORDER BY col DESC NULLS LAST` | `ORDER BY col DESC` | T-SQL DESC places NULLs last by default |
| `INSERT OVERWRITE TABLE t PARTITION(...)` | `DROP TABLE IF EXISTS t; CREATE TABLE t AS SELECT ...` | CTAS is fastest |
| `INSERT OVERWRITE DIRECTORY '/path'` | See below | |
| `/* +CLUSTERED */` and other hints | Remove | |

### Converting INSERT OVERWRITE DIRECTORY

The original operation materializes query results to files. Fabric Warehouse has no direct equivalent, so materialize to a table instead.

**Without ORDER BY** → CTAS (fastest):
```sql
DROP TABLE IF EXISTS export_XXX;
CREATE TABLE export_XXX AS
SELECT ... FROM ...;
```

**With ORDER BY** → SELECT INTO:
```sql
DROP TABLE IF EXISTS export_XXX;
SELECT ...
INTO export_XXX
FROM ...
ORDER BY ...;
```

### Performance Considerations

| Method | Write Mode | ORDER BY Support | Recommendation |
|--------|-----------|-----------------|----------------|
| `CREATE TABLE AS SELECT` (CTAS) | Parallel distributed | Not supported | **Fastest** |
| `SELECT INTO` | Single-threaded | Supported | Only when ORDER BY is required |
| `TRUNCATE + INSERT INTO` | Single-threaded | Supported | Only when preserving existing table schema |

- CTAS uses parallel distributed writes with minimal logging — fastest approach
- SELECT INTO is still faster than plain SELECT in execution time (bulk write optimization path is applied by the engine)

## Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| `count(*)` overflow | Result exceeds int limit (2,147,483,647) | Use `count_big(*)` |
| `DATETIME2` error | Precision not specified | Explicitly use `DATETIME2(6)` |
| CTAS + ORDER BY error | CTAS does not support ORDER BY | Use SELECT INTO instead |
| Duplicate column names in SELECT INTO | Same column name in multiple tables | Add column aliases |
