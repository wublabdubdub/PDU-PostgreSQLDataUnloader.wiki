This article provides a detailed guide on using PDU for data recovery in PostgreSQL databases, specifically for scenarios where data is lost due to accidental `DELETE` operations.

# Attention
- The principle of recovering deleted data involves extracting and integrating data from WAL files.
- Therefore, it is essential to ensure that the corresponding WAL files have been archived. For testing purposes, it is recommended that after executing a delete operation, you should run the commands `select pg_switch_wal;` and `checkpoint;` to ensure the WAL files have been archived to the ARCHIVE_DEST.

# 1. Initialization
- Fill in `PGDATA` and `ARCHIVE_DEST` (the database directory and archive directory) in `pdu.ini`.
```
[root@node1 xman]# cat pdu.ini
#Postgresql Data Directory
PGDATA=/home/14pg/data/
#Postgresql Archive Directory
ARCHIVE_DEST=/isoTest/14wal
#the Disk that dropScan need to scan
DISK_PATH=
#The number of data blocks skipped during dropScan. The smaller the value, the more comprehensive the disk coverage, and the slower the speed.
BLOCK_INTERVAL=20
#PGDATA to be excluded during dropscan.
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
Assuming the table to recover accidentally deleted records from is **`t_cas_paymentbill_e`** in the **public** schema of the **postgres** database.
- Use `use database_name` and `set schema_name` to enter the database and schema. In this case, **`use postgres`** and **`set public`**.
- Execute `scan table_name` to scan the corresponding table. In this case, **`scan t_cas_paymentbill_e`**.

```
PDU.public=# use postgres;
┌────────────────────────────────────────┐
│          Schema           │  Tab Num   │
├────────────────────────────────────────┤
│    public                 │  16216     │
└────────────────────────────────────────┘
postgres.public=# scan t_cas_paymentbill_e;

Scanning deleted Records for table<t_cas_paymentbill_e>...


▌ Scanning Archived Wal Directory
   StartWal: 000000030000052500000050
   EndWal: 0000000300000525000000EF

▌ Time Range Restore Mode [Displayed all within Time Range]
────────────────────────────────────────
▌ End of Scanning, current time range:
  Start: 2025-03-05 05:05:38.006348 EST
  End: 2025-03-05 06:00:19.515825 EST

▌ Time Range Details
┌─────────────────────────────────────────────────────────┐
 Start Time: 2025-03-05 05:05:38.006348 EST
 End Time: 2025-03-05 06:00:19.515825 EST
 LSN: 525/532B3990 - 525/DCAF8FD0    
 Recommanded startwal: 000000030000052500000053    
 Recommanded endwal: 0000000300000525000000DC    
       -------------------.--------------------
 ● Datafile OID: 144835    ● Toasfile OID: 64598
 ● Records deleted in the Time Range: 9648
└─────────────────────────────────────────────────────────┘

  [!] Note: The 'Recommended startwal' indicates the suggested value to set for startwal during transaction recovery
            The 'Recommended endwal' mandates that startwal must be set to this value, otherwise recovery may fail

Execution Time 38.30 seconds
```
## 2.1 Interpreting the Scan Command Output
```
▌ Scanning Archived Wal Directory
   StartWal: 000000030000052500000050
   EndWal: 0000000300000525000000EF
```
- The start and end WAL files scanned in the archive directory, determined by the PDU parameters `startwal` and `endwal`. By default, these parameters are empty, meaning scanning from the first file to the last file in `archive_dest`.

```
▌ Time Range Restore Mode [Displayed all within Time Range]
────────────────────────────────────────
▌ End of Scanning, current time range:
  Start: 2025-03-05 05:05:38.006348 EST
  End: 2025-03-05 06:00:19.515825 EST
```
- The recovery mode used for this scan, including **Time Range Recovery Mode** and **Transaction ID Recovery Mode**. The default is **Time Range Recovery Mode**.
- The time range of transaction commits contained in the scanned WAL files. This range can be restricted using the PDU parameters **`starttime`** and **`endtime`**. Setting these will display scan results only within the specified time range.

```
▌ Time Range Details
┌─────────────────────────────────────────────────────────┐
 Start Time: 2025-03-05 05:05:38.006348 EST
 End Time: 2025-03-05 06:00:19.515825 EST
 LSN: 525/532B3990 - 525/DCAF8FD0    
 Recommanded startwal: 000000030000052500000053    
 Recommanded endwal: 0000000300000525000000DC    
       -------------------.--------------------
 ● Datafile OID: 144835    ● Toasfile OID: 64598
 ● Records deleted in the Time Range: 9648
└─────────────────────────────────────────────────────────┘
```
- The start and end LSNs contained in the scanned WAL logs.
- The start and end WAL files containing the deletion records of the target table.
- The main table file OID and toast table file OID of the target table.
- The number of data rows deleted from the table within the time interval.

## 2.2 Notes for the Scan Phase
- To ensure scanning efficiency, an error will be reported if the number of WAL files in the archive directory exceeds 250.  
For example:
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
- For example, if the accidental deletion occurred around 21:30 on November 16, it is sufficient to set `startwal` to a WAL file from slightly before that time. In this case, setting it to **000000010000000100000047** would work.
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
- Use the `restore del all` command to recover the data identified by the scan.
```
postgres.public=# restore del all;

▌ Scanning Archived Wal Directory
   StartWal: 000000030000052500000050
   EndWal: 0000000300000525000000EF

▌ Time Range Restore Mode [Displayed all within Time Range]
────────────────────────────────────────
|-Records Decoded: 2
Missing FPI blk 272 found during restoreDEL, single record parsing failed

Missing FPI blk 253 found during restoreDEL, single record parsing failed
|-Records Decoded: 9646
▌ Restore Complete
┌───────────────────────────────────────────────────────────────┐
 Table <t_cas_paymentbill_e>
 ● Records Restored: 9648
 ● Success: 9646       ● Failure: 2
 ● File Path: restore/public/t_cas_paymentbill_e_del_2025-03-05 05:05:38.006348 EST_2025-03-05 06:00:19.515825 EST.csv
└───────────────────────────────────────────────────────────────┘
Execution Time 18.49 seconds
```

- In the restore above, there exist 2 missing Full Page Images which results in 2 record parsing failure, such situation might happen when we do not include enough WAL files. 
- **The solution is also simple, just provide more WAL files**.
- The restored data will be put in CSV file named 'restore/public/t_cas_paymentbill_e_del_2025-03-05 05:05:38.006348 EST_2025-03-05 06:00:19.515825 EST.csv',which the user can copy back to database server.

# 4. Performing Recovery Using Transaction Recovery Mode
the default recovery mode is **Time Range Recovery Mode**, and the user can also restore data choosing Transaction Recovery Mode, let me show you.
- set recovery mode into transaction recovery mode
```bash
postgres.public=# p resmode tx;
┌─────────────────────────────────────────────────────────────────┐
│            parameter             │             value            │
├─────────────────────────────────────────────────────────────────┤
│    startwal                      │                              │
│    endwal                        │                              │
│    startlsnt                     │                              │
│    endlsnt                       │                              │
│    starttime                     │                              │
│    endtime                       │                              │
│    resmode(Data Restore Mode)    │              TX              │
│    exmode(Data Export Mode)      │              CSV             │
│    encoding                      │              UTF8            │
│    restype(Data Restore Type)    │              DELETE          │
          ----------------------DropScan----------------------
│    dsoff(DropScan startOffset)   │              0               │
│    blkiter(Block Intervals)      │              20              │
│    itmpcsv(Items Per Csv)        │              100             │
│    idxmode                       │              on              │
└─────────────────────────────────────────────────────────────────┘

```
- scan the table again
```
postgres.public=# scan t_cas_paymentbill_e;

Scanning deleted Records for table<t_cas_paymentbill_e>...


▌ Scanning Archived Wal Directory
   StartWal: 000000030000052500000050
   EndWal: 0000000300000525000000EF

▌ Tx Restore Mode [Displayed by Tx groups]
────────────────────────────────────────
▌ End of Scanning, current time range:
  Start: 2025-03-05 05:05:38.006348 EST
  End: 2025-03-05 06:00:19.515825 EST

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:06:20.420863 EST
 LSN: 525/532B3990 - 525/532B4470
 Recommanded startwal: 000000030000052500000053
 Recommanded endwal: 000000030000052500000053
       -------------------.--------------------
 ● Tx Number: 1360118630   ● Records deleted by the TX: 1
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:09:15.589940 EST
 LSN: 525/57AA97E0 - 525/57AAAF28
 Recommanded startwal: 000000030000052500000057
 Recommanded endwal: 000000030000052500000057
       -------------------.--------------------
 ● Tx Number: 1360140502   ● Records deleted by the TX: 1
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

...

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:48:56.389241 EST
 LSN: 525/CAA750D0 - 525/CAABCEC0
 Recommanded startwal: 0000000300000525000000CA
 Recommanded endwal: 0000000300000525000000CA
       -------------------.--------------------
 ● Tx Number: 1360536375   ● Records deleted by the TX: 50
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:48:56.659461 EST
 LSN: 525/CAC59128 - 525/CACB4C28
 Recommanded startwal: 0000000300000525000000CA
 Recommanded endwal: 0000000300000525000000CA
       -------------------.--------------------
 ● Tx Number: 1360536417   ● Records deleted by the TX: 50
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:48:56.872903 EST
 LSN: 525/CAD31348 - 525/CAD6F5F0
 Recommanded startwal: 0000000300000525000000CA
 Recommanded endwal: 0000000300000525000000CA
       -------------------.--------------------
 ● Tx Number: 1360536441   ● Records deleted by the TX: 50
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:48:57.125587 EST
 LSN: 525/CAE49258 - 525/CAE9B550
 Recommanded startwal: 0000000300000525000000CA
 Recommanded endwal: 0000000300000525000000CA
       -------------------.--------------------
 ● Tx Number: 1360536457   ● Records deleted by the TX: 50
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:56:24.931723 EST
 LSN: 525/D8E30F70 - 525/D8E31A08
 Recommanded startwal: 0000000300000525000000D8
 Recommanded endwal: 0000000300000525000000D8
       -------------------.--------------------
 ● Tx Number: 1360596835   ● Records deleted by the TX: 1
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

▌ Tx Details
┌─────────────────────────────────────────────────────────┐
 Timestamp: 2025-03-05 05:59:38.314220 EST
 LSN: 525/DCAF61D8 - 525/DCAF8FD0
 Recommanded startwal: 0000000300000525000000DC
 Recommanded endwal: 0000000300000525000000DC
       -------------------.--------------------
 ● Tx Number: 1360621790   ● Records deleted by the TX: 1
 ● Datafiel OID: 144835    ● Toastfile OID: 64598
└─────────────────────────────────────────────────────────┘

  [!] Note: The 'Recommended startwal' indicates the suggested value to set for startwal during transaction recovery
            The 'Recommended endwal' mandates that startwal must be set to this value, otherwise recovery may fail

Execution Time 29.48 seconds

```

- In the Transaction Recovery Mode, the displayed results will be group by Transaction Id, the user can choose the specific transaction id to restore by using command `restore del <Tx Id>`, for example, we want to restore data deleted by transaction 1360536457
```
postgres.public=# restore del 1360536457;

▌ Scanning Archived Wal Directory
   StartWal: 000000030000052500000050
   EndWal: 0000000300000525000000EF

Current startwal setting has significant deviation from recommended value
causing degraded recovery efficiency. Confirm execution? (y/n)  y
▌ Tx Restore Mode [Displayed by Tx groups]
────────────────────────────────────────
|-Records Decoded: 50
▌ Restore Complete
┌───────────────────────────────────────────────────────────────┐
 Table <t_cas_paymentbill_e>
 ● Records Restored: 50
 ● Success: 50         ● Failure: 0
 ● File Path: restore/public/t_cas_paymentbill_e_1360536457.csv
└───────────────────────────────────────────────────────────────┘
Execution Time 17.93 seconds

```