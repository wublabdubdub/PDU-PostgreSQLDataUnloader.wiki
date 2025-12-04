This article addresses the scenario of a single data file corruption in PostgreSQL, providing detailed instructions on how to use PDU for data recovery.

# I. Initialization
- Edit the parameter file. For the data file recovery scenario, **only the PGDATA directory needs to be specified**.
```
vim pdu.ini
#PostgreSQL data directory
PGDATA=/home/17pg/data
#PostgreSQL archive directory
ARCHIVE_DEST=/home/17pg/wal_arch
#Disk for dropScan to scan
DISK_PATH=/dev/mapper/centos-root
#Number of data blocks to skip during dropScan. A smaller value provides more comprehensive disk coverage but is slower.
BLOCK_INTERVAL=5

```
- Enter the pdu directory and execute `b;` to complete initialization.
```
[root@node1 xman]# ./pdu

╔══════════════════════════════════════════════════════╗
║  Copyright 2024-2025 ZhangChen. All rights reserved  ║
║  PDU: PostgreSQL Data Unloader                       ║
║  Version 3.0.25.9   (2025-09-03)                     ║
║  Valid Until 2025-12-01 10:00:00                     ║
╚══════════════════════════════════════════════════════╝

  Current DB Supported Version:
  ──────────────────────────
  • PostgreSQL 17

╔═══════════════════════════════════════════╗
║           PROFESSIONAL EDITION            ║
╠═══════════════════════════════════════════╣
║ • Licensed to ZhangChen                   ║
║ • Full functionality                      ║
║ • Max 1000 GB Per Table                   ║
║ • Max 2000 Columns Per Table              ║
║ • Max 100000 Object Per Schema            ║
╚═══════════════════════════════════════════╝

  Contact Me:
  ───────────────────
  • WeChat: x1987LJ2020929
  • Email:  1109315180@qq.com
  • Tel:    15251853831


PDU.public=# b;

Starting initialization...
 -pg_database:</home/17pg/data/global/1262>

Database:postgres
      -pg_schema:</home/17pg/data/base/5/2615>
      -pg_class:</home/17pg/data/base/5/1259> Total 82 rows
      -pg_attribute:</home/17pg/data/base/5/1249> Total 3126 rows
      Schemas:
        ▌ public 0 tables

Database:xman
      -pg_schema:</home/17pg/tbsxman/PG_17_202406281/63999/2615>
      -pg_class:</home/17pg/tbsxman/PG_17_202406281/63999/1259> Total 506 rows
      -pg_attribute:</home/17pg/tbsxman/PG_17_202406281/63999/1249> Total 9232 rows
      Schemas:
        ▌ public 1 table
        ▌ xman 211 tables
PDU.public=#
```
# II. Adding Data Files to PDU

## 1. Copy File
Copy the data file from which data needs to be extracted to the `restore/datafile` path under the pdu directory.
```
[root@node1 xman]# cp /home/17pg/tbsxman/PG_17_202406281/63999/26213 restore/datafile/
```
## 2. Register Table File
Enter pdu, execute `use restore;` + `add <filenode> <table_name> <column_type_list>;` to register the table file we just copied into pdu.
```
restore.public=# add 26213 t_report_payment_detail varchar,bpchar,varchar,date,varchar,varchar,varchar,varchar,varchar,varchar,varchar,timestamptz,varchar,timestamptz,bpchar,varchar;
Addition complete. Please use \dt; to view tables available for unload.
restore.public=# \dt;

┌──────────────────────────────────────────────────┐
│               Table Name               │  Table Size   │
├──────────────────────────────────────────────────┤
│    t_report_payment_detail          │  690.30 MB │
└──────────────────────────────────────────────────┘

        Total 1 table

```

### Note
If the `filenode` does not match the actual table file name, an error will occur. In this case, simply change the `filenode` to the actual data file name copied to the `datafile` path to succeed.
```bash
PDU.public=# use restore;

┌────────────────────────────────────────┐
│          Schema          │  Table Count │
├────────────────────────────────────────┤
│    public                 │  0         │
└────────────────────────────────────────┘
restore.public=# add 26212 t_report_payment_detail varchar,bpchar,varchar,date,varchar,varchar,varchar,varchar,varchar,varchar,varchar,timestamptz,varchar,timestamptz,bpchar,varchar;
Data file 26212 does not exist under restore/datafile. Addition failed.
restore.public=#
```

# III. Parsing the Data File

Directly use the `unload/u tab <table_name>` command to parse the table file.
```
restore.public=# u tab t_report_payment_detail;

#1 Table <t_report_payment_detail> Current data page: 88359  Data parsed: 3779610  Status: Complete


▌ Parsing Complete
┌─────────────────────────────────────────────────────────┐
 Table t_report_payment_detail(restore/datafile/26213)
 ● Data Pages: 88359          ● Total Rows: 3779610
 ● Success: 3779610      ● Failed: 0
 ● File Path: restore/public/t_report_payment_detail.csv0
└─────────────────────────────────────────────────────────┘
Time taken: 32.70 seconds
```