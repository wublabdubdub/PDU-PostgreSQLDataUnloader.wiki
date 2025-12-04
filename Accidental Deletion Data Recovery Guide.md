This article provides a detailed guide on using PDU for data recovery in PostgreSQL databases, specifically for scenarios where data is lost due to accidental `DELETE` operations.

# 1. Initialization
- Fill in `PGDATA` and `ARCHIVE_DEST` (the database directory and archive directory) in `pdu.ini`.
```
[root@node1 xman]# cat pdu.ini
#PostgreSQL data directory
PGDATA=/home/14pg/data
#PostgreSQL archive directory
ARCHIVE_DEST=/home/14pg/wal_arch
#Disk path that dropScan needs to scan
DISK_PATH=/dev/mapper/data2-lv2
#Number of data blocks to skip during dropScan. Smaller values provide more comprehensive disk coverage but are slower.
BLOCK_INTERVAL=20
#PGDATA path to exclude during dropscan
PGDATA_EXCLUDE=
```
- Enter the pdu directory and execute `b;` to complete initialization.
```
[root@node1 xman]# ./pdu

╔══════════════════════════════════════════════════════╗
║  Copyright 2024-2025 ZhangChen. All rights reserved  ║
║  PDU: PostgreSQL Data Unloader                       ║
║  Version 3.0.25.10  (2025-10-13)                     ║
║  Valid Until 2026-01-09 10:00:00                     ║
╚══════════════════════════════════════════════════════╝

  Current DB Supported Version:
  ──────────────────────────
  • PostgreSQL 14

╔═══════════════════════════════════════════╗
║           PROFESSIONAL EDITION            ║
╠═══════════════════════════════════════════╣
║ • Licensed to xx                          ║
║ • Full functionality                      ║
║ • Max 1000 GB Per Table                   ║
║ • Max 200 Columns Per Table               ║
║ • Max 100000 Object Per Schema            ║
╚═══════════════════════════════════════════╝

  Contact Me:
  ───────────────────
  • WeChat: x1987LJ2020929
  • Email:  1109315180@qq.com
  • Tel:    15251853831


PDU.public=# b;

Starting initialization...
 -pg_database:</home/14pg/data/global/1262>

Database:postgres
      -pg_schema:</home/14pg/data/base/13023/2615>
      -pg_class:</home/14pg/data/base/13023/1259> Total 80 rows
      -pg_attribute:</home/14pg/data/base/13023/1249> Total 2971 rows
      Schemas:
        ▌ public 0 tables

Database:xmandb
      -pg_schema:</home/14pg/data/base/24576/2615>
      -pg_class:</home/14pg/data/base/24576/1259> Total 11213 rows
      -pg_attribute:</home/14pg/data/base/24576/1249> Total 189519 rows
      Schemas:
        ▌ public 1071 tables
        ▌ bbp 193 tables
        ▌ clothes_space 66 tables
        ▌ demo 10 tables
        ▌ ding 10 tables
        ▌ ecm 83 tables
        ▌ emr 221 tables
        ▌ group_access_control 0 tables
        ▌ hihis 1709 tables
        ▌ keycloak 90 tables
        ▌ msax 24 tables
        ▌ msax_ac 25 tables
        ▌ msax_app 6 tables
        ▌ msax_bi 16 tables
        ▌ msax_codegen 3 tables
        ▌ msax_config 12 tables
        ▌ msax_demo 1 tables
        ▌ msax_job 21 tables
        ▌ msax_mp 6 tables
        ▌ msax_pay 6 tables
        ▌ msax_report 17 tables
        ▌ srm 1865 tables
        ▌ textile_page 14 tables
```

# 2. Scanning Deletion Records for a Specific Table
Assuming the table to recover accidentally deleted records from is **`gp_public_invest`** in the **public** schema of the **xmandb** database.
- Use `use database_name` and `set schema_name` to enter the database and schema. In this case, **`use xmandb`** and **`set public`**.
- Execute `scan table_name` to scan the corresponding table. In this case, **`scan gp_public_invest`**.

```
xmandb.public=# scan gp_public_invest;

Scanning deletion records for table <gp_public_invest>...


▌ Scanning Archive Directory
   Start File: 000000010000000100000047
   End File: 000000010000000100000059

▌ Time Range Recovery Mode [Display all within the time range]
────────────────────────────────────────
▌ Scan complete. Current time range:
  Start: 2025-11-15 22:31:01.906512 EST
  End: 2025-11-16 21:36:07.532368 EST

▌ Time Range Details
┌─────────────────────────────────────────────────────────┐
 Start Time: 2025-11-15 22:31:01.906512 EST
 End Time: 2025-11-16 21:36:07.532368 EST
 LSN: 1/48FFB890 - 1/59ADFDF8
 Recommended startwal: 000000010000000100000048
 Recommended endwal: 000000010000000100000059
       -------------------.--------------------
 ● Data File OID: 40998     ● Toast File OID: 41001
 ● Rows Deleted in This Interval: 18450
└─────────────────────────────────────────────────────────┘

  [!] Note: The recommended startwal only suggests setting the startwal to this value for transaction recovery.
            The recommended endwal indicates that startwal *must* be set to this value for the transaction recovery, otherwise recovery may fail.

```
## 2.1 Interpreting the Scan Command Output
```
▌ Scanning Archive Directory
   Start File: 000000010000000100000047
   End File: 000000010000000100000059
```
- The start and end WAL files scanned in the archive directory, determined by the PDU parameters `startwal` and `endwal`. By default, these parameters are empty, meaning scanning from the first file to the last file in `archive_dest`.

```
▌ Time Range Recovery Mode [Display all within the time range]
────────────────────────────────────────
▌ Scan complete. Current time range:
  Start: 2025-11-15 22:31:01.906512 EST
  End: 2025-11-16 21:36:07.532368 EST
```
- The recovery mode used for this scan, including **Time Range Recovery Mode** and **Transaction ID Recovery Mode**. The default is **Time Range Recovery Mode**.
- The time range of transaction commits contained in the scanned WAL logs. This range can be restricted using the PDU parameters **`starttime`** and **`endtime`**. Setting these will display scan results only within the specified time range.

```
▌ Time Range Details
┌─────────────────────────────────────────────────────────┐
 Start Time: 2025-11-15 22:31:01.906512 EST
 End Time: 2025-11-16 21:36:07.532368 EST
 LSN: 1/48FFB890 - 1/59ADFDF8
 Recommended startwal: 000000010000000100000048
 Recommended endwal: 000000010000000100000059
       -------------------.--------------------
 ● Data File OID: 40998     ● Toast File OID: 41001
 ● Rows Deleted in This Interval: 18450
└─────────────────────────────────────────────────────────┘
```
- The start and end LSNs contained in the scanned WAL logs.
- The start and end WAL files containing the deletion records of the target table.
- The main table file OID and toast table file OID of the target table.
- The number of data rows deleted from the table within the time interval.

## 2.2 Notes for the Scan Phase
To ensure scanning efficiency, an error will be reported if the number of WAL files in the archive directory exceeds 250.
```
xmandb.public=# scan gp_public_invest;

Scanning deletion records for table <gp_public_invest>...


▌ Scanning Archive Directory
   Start File: 000000010000000000000001
   End File: 000000010000000100000059

▌ Time Range Recovery Mode [Display all within the time range]
────────────────────────────────────────
The current WAL file range contains 345 files, exceeding the limit of 250. It is recommended to set the parameters startwal and endwal. This execution will be aborted.

```
- When this occurs, it is recommended to set the `startwal` parameter (the starting WAL file for scanning) to resolve the issue.
- For example, if the accidental deletion occurred around 21:30 on November 16, it is sufficient to set `startwal` to a WAL log from slightly before that time. In this case, setting it to **000000010000000100000047** would work.
```
-rw-------. 1 14pg 14pg 16777216 Nov 15 22:30 000000010000000100000042
-rw-------. 1 14pg 14pg 16777216 Nov 15 22:30 000000010000000100000043
-rw-------. 1 14pg 14pg 16777216 Nov 15 22:30 000000010000000100000044
-rw-------. 1 14pg 14pg 16777216 Nov 15 22:30 000000010000000100000045
-rw-------. 1 14pg 14pg 16777216 Nov 15 22:31 000000010000000100000046
-rw-------. 1 14pg 14pg 16777216 Nov 15 22:31 000000010000000100000047
-rw-------. 1 14pg 14pg 16777216 Nov 16 21:36 000000010000000100000048
-rw-------. 1 14pg 14pg 16777216 Nov 16 21:36 000000010000000100000049
-rw-------. 1 14pg 14pg 16777216 Nov 16 21:36 00000001000000010000004A
-rw-------. 1 14pg 14pg 16777216 Nov 16 21:36 00000001000000010000004B
```
# 3. Recovering Data Within the Time Range
Use the `restore del all` command to recover the data identified by the scan.
```
xmandb.public=# restore del all;

▌ Scanning Archive Directory
   Start File: 000000010000000100000048
   End File: 00000001000000010000005A

▌ Time Range Recovery Mode
────────────────────────────────────────
|-Parsed Data Rows: 18450
▌ Parsing Complete
┌───────────────────────────────────────────────────────────────┐
 Table gp_public_invest
 ● Total Rows Recovered: 18450
 ● Success: 18450      ● Failed: 0
 ● File Path: restore/public/gp_public_invest_0.csv
└───────────────────────────────────────────────────────────────┘
Time taken: 13.28 seconds
```


# 4. Performing Recovery Using Transaction Recovery Mode

```
xmandb.public=# scan gp_public_invest;

Scanning deletion records for table <gp_public_invest>...


▌ Scanning Archive Directory
   Start File: 000000010000000100000048
   End File: 00000001000000010000005A

▌ Transaction Recovery Mode [Grouped by transaction ID]
────────────────────────────────────────
▌ Scan complete. Current time range:
  Start: 2025-11-15 22:31:44.102119 EST
  End: 2025-11-16 21:36:54.064996 EST

▌ Transaction Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-11-16 21:36:07.532368 EST
 LSN: 1/48FFB890 - 1/59ADFDF8
 Recommended startwal: 000000010000000100000048
 Recommended endwal: 000000010000000100000059
       -------------------.--------------------
 ● Transaction ID: 15354          ● Rows Deleted in This Transaction: 18450
 ● Data File OID: 40998     ● Toast File OID: 41001
└─────────────────────────────────────────────────────────┘

  [!] Note: The recommended startwal only suggests setting the startwal to this value for transaction recovery.
            The recommended endwal indicates that startwal *must* be set to this value for the transaction recovery, otherwise recovery may fail.

Time taken: 0.54 seconds
```