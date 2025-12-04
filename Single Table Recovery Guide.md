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

Initializing...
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
        ▌ public 1 tables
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
│               TableName             │  Tab Size  │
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
│          Schema           │  Tab Num   │
├────────────────────────────────────────┤
│    public                 │  0         │
└────────────────────────────────────────┘
restore.public=# add 26212 t_report_payment_detail varchar,bpchar,varchar,date,varchar,varchar,varchar,varchar,varchar,varchar,varchar,timestamptz,varchar,timestamptz,bpchar,varchar;
There is not datafile <26212> in path [restore/datafile]，adding datafile Failed
restore.public=#
```

# III. Parsing the Data File

Directly use the `unload/u tab <table_name>` command to parse the table file.
```
restore.public=# u tab t_report_payment_detail;

#1 Tab<t_report_payment_detail> Current Page: 88342  Records decoded: 3778871  State: Running

        |-Block 88360 Empty Page Or Page Corruptted, Skipped

        |-Block 88363 Empty Page Or Page Corruptted, Skipped

        |-Block 88366 Empty Page Or Page Corruptted, Skipped

        |-Block 88369 Empty Page Or Page Corruptted, Skipped

        |-Block 88372 Empty Page Or Page Corruptted, Skipped

        |-Block 88375 Empty Page Or Page Corruptted, Skipped

        |-Block 88378 Empty Page Or Page Corruptted, Skipped

        |-Block 88381 Empty Page Or Page Corruptted, Skipped

#1 Tab<t_report_payment_detail> Current Page: 88386  Records decoded: 3779610  State: Complete


▌ Decode Complete
┌─────────────────────────────────────────────────────────┐
 Table t_report_payment_detail(restore/datafile/163078)
 ● Pages: 88386          ● 3779610 Records in total
 ● Success: 3779610      ● Faliure: 0
 ● File Path: restore/public/t_report_payment_detail.csv0
└─────────────────────────────────────────────────────────┘
Execution Time 44.41 seconds
```
# IV. Parsing the Data File with TOAST File

> What if there is a toast file and I don't know the toast filenode?

- It is very common to see a datafile following a TOASt file,when we know both of the filenode, we just copy the two files into `restore/datafile` and execute the `u tab ` command.
- When we do not know the filenode of the TOAST file,PDU will tell like this:
```
restore.public=# u tab gp_public_invest;

#1 Tab<gp_public_invest> Current Page: 1790  Records parsed: 11576  State: Running

        |-Block 1831 Empty Page Or Page Corruptted, Skipped

        |-Block 1834 Empty Page Or Page Corruptted, Skipped

        |-Block 1837 Empty Page Or Page Corruptted, Skipped

        |-Block 1840 Empty Page Or Page Corruptted, Skipped

        |-Block 1843 Empty Page Or Page Corruptted, Skipped

        |-Block 1846 Empty Page Or Page Corruptted, Skipped

        |-Block 1849 Empty Page Or Page Corruptted, Skipped

        |-Block 1852 Empty Page Or Page Corruptted, Skipped

        |-Block 1855 Empty Page Or Page Corruptted, Skipped

        |-Block 1858 Empty Page Or Page Corruptted, Skipped

        |-Block 1861 Empty Page Or Page Corruptted, Skipped

        |-Block 1864 Empty Page Or Page Corruptted, Skipped

        |-Block 1867 Empty Page Or Page Corruptted, Skipped

        |-Block 1870 Empty Page Or Page Corruptted, Skipped

        |-Block 1873 Empty Page Or Page Corruptted, Skipped

        |-Block 1876 Empty Page Or Page Corruptted, Skipped

        |-Block 1879 Empty Page Or Page Corruptted, Skipped

        |-Block 1882 Empty Page Or Page Corruptted, Skipped

        |-Block 1885 Empty Page Or Page Corruptted, Skipped

        |-Block 1888 Empty Page Or Page Corruptted, Skipped

        |-Block 1891 Empty Page Or Page Corruptted, Skipped

        |-Block 1894 Empty Page Or Page Corruptted, Skipped

        |-Block 1897 Empty Page Or Page Corruptted, Skipped

        |-Block 1900 Empty Page Or Page Corruptted, Skipped

        |-Block 1903 Empty Page Or Page Corruptted, Skipped

#1 Tab<gp_public_invest> Current Page: 1908  Records parsed: 11842  State: Complete


▌ Parse Complete
┌─────────────────────────────────────────────────────────┐
 Table gp_public_invest(restore/datafile/177866)
 ● Pages: 1908           ● 18450 Records in total
 ● Success: 11842        ● Faliure: 6608
 ● File Path: restore/public/gp_public_invest.csv0
└─────────────────────────────────────────────────────────┘
toast file 177869 does not exist, all related records will not be parsed
FAIL PARSING TABLE<gp_public_invest>,please check log log/restore_public_unload_gp_public_invest_err.txt
Execution Time 0.21 seconds
```

- We can see PDU automatically detects the TOAST filendoe `177869` we need and skip the record related to TOAST file.

**What we need to do is to**
1. copy the file `177869` to path `restore/datafile` and unload again.
```
[root@node1 xman]# cp /home/18pg/data/base/161441/177869 restore/datafile/
```
2. edit the meta file of restore database

```
[root@node1 xman]# vim restore/meta/public_tables.txt
```
- Find the row of the table and replace `TOASTOID` and `TOASTNODE` with real ones.
```
163078  163078  TOASTOID        TOASTNODE       2200    t_report_payment_detail ATTR    int8,int8,varchar,varchar,varchar,varchar,varchar,varchar,varchar,numeric,varchar,numeric,varchar,timestamp,varchar,varchar,varchar,varchar,int4,varchar,numeric,varchar,numeric,numeric,numeric,varchar,varchar,varchar,numeric,varchar,numeric,numeric        32      MOD     8,8,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,8,-1,-1,-1,-1,4,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1     d,d,i,i,i,i,i,i,i,i,i,i,i,d,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i
177866  177866  TOASTOID        TOASTNODE       2200    gp_public_invest        ATTR    varchar,bpchar,varchar,varchar,varchar,varchar,varchar,varchar,varchar,varchar,date,varchar,varchar,varchar,varchar,timestamptz,varchar,timestamptz,bpchar,varchar      20      MOD     -1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,-1,-1,-1,-1,8,-1,8,-1,-1        i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,d,i,d,i,i
```
- And finally we get:
```

163078  163078  TOASTOID        TOASTNODE       2200    t_report_payment_detail ATTR    int8,int8,varchar,varchar,varchar,varchar,varchar,varchar,varchar,numeric,varchar,numeric,varchar,timestamp,varchar,varchar,varchar,varchar,int4,varchar,numeric,varchar,numeric,numeric,numeric,varchar,varchar,varchar,numeric,varchar,numeric,numeric        32      MOD     8,8,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,8,-1,-1,-1,-1,4,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1     d,d,i,i,i,i,i,i,i,i,i,i,i,d,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,i
177866  177866  177869  177869  2200    gp_public_invest        ATTR    varchar,bpchar,varchar,varchar,varchar,varchar,varchar,varchar,varchar,varchar,date,varchar,varchar,varchar,varchar,timestamptz,varchar,timestamptz,bpchar,varchar      20      MOD     -1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,-1,-1,-1,-1,8,-1,8,-1,-1        i,i,i,i,i,i,i,i,i,i,i,i,i,i,i,d,i,d,i,i

```

3. unload again

```
restore.public=# u tab gp_public_invest;

#1 Tab<gp_public_invest> Current Page: 1827  Records parsed: 18426  State: Running

        |-Block 1831 Empty Page Or Page Corruptted, Skipped

        |-Block 1834 Empty Page Or Page Corruptted, Skipped

        |-Block 1837 Empty Page Or Page Corruptted, Skipped

        |-Block 1840 Empty Page Or Page Corruptted, Skipped

        |-Block 1843 Empty Page Or Page Corruptted, Skipped

        |-Block 1846 Empty Page Or Page Corruptted, Skipped

        |-Block 1849 Empty Page Or Page Corruptted, Skipped

        |-Block 1852 Empty Page Or Page Corruptted, Skipped

        |-Block 1855 Empty Page Or Page Corruptted, Skipped

        |-Block 1858 Empty Page Or Page Corruptted, Skipped

        |-Block 1861 Empty Page Or Page Corruptted, Skipped

        |-Block 1864 Empty Page Or Page Corruptted, Skipped

        |-Block 1867 Empty Page Or Page Corruptted, Skipped

        |-Block 1870 Empty Page Or Page Corruptted, Skipped

        |-Block 1873 Empty Page Or Page Corruptted, Skipped

        |-Block 1876 Empty Page Or Page Corruptted, Skipped

        |-Block 1879 Empty Page Or Page Corruptted, Skipped

        |-Block 1882 Empty Page Or Page Corruptted, Skipped

        |-Block 1885 Empty Page Or Page Corruptted, Skipped

        |-Block 1888 Empty Page Or Page Corruptted, Skipped

        |-Block 1891 Empty Page Or Page Corruptted, Skipped

        |-Block 1894 Empty Page Or Page Corruptted, Skipped

        |-Block 1897 Empty Page Or Page Corruptted, Skipped

        |-Block 1900 Empty Page Or Page Corruptted, Skipped

        |-Block 1903 Empty Page Or Page Corruptted, Skipped

#1 Tab<gp_public_invest> Current Page: 1908  Records parsed: 18450  State: Complete


▌ Parse Complete
┌─────────────────────────────────────────────────────────┐
 Table gp_public_invest(restore/datafile/177866)
 ● Pages: 1908           ● 18450 Records in total
 ● Success: 18450        ● Faliure: 0
 ● File Path: restore/public/gp_public_invest.csv0
└─────────────────────────────────────────────────────────┘
Execution Time 5.94 seconds
```