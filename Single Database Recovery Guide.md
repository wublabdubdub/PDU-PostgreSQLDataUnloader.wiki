This article addresses the scenario where a single database directory in PostgreSQL becomes unusable and provides a detailed explanation of how to use PDU for data recovery.

# 1. Initializing a Specified Database Directory
Use the command `restore db <database name> <path>` to initialize the specified database directory.
```
PDU.public=# restore db testdb /home/14pg/data/base/24576;
[Initializing] Restoring the table structure for database 'testdb'...
      -pg_schema:</home/14pg/data/base/24576/2615>
      -pg_class:</home/14pg/data/base/24576/1259> Total 11213 rows
      -pg_attribute:</home/14pg/data/base/24576/1249> Total 189519 rows
      Schemas:
        ▌ public 1071 tables
Table bak2410_hi_sys_ety_cd is missing column information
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
        ▌ nsdzda 211 tables
        ▌ srm 1865 tables
        ▌ textile_page 14 tables
```

## 1.1 Note
If a directory corresponding to the database name already exists in the current PDU directory, an error will be reported.  
Based on the principle of non-interference, PDU refuses any operations other than reading the database directory. Therefore, the user must manually delete the corresponding directory.
```
PDU.public=# restore db testdb /home/14pg/data/base/24576;
Path <testdb> is not empty. Please confirm the input format is `restore db database_name path_name`, or delete the folder <testdb> under PDU.
```

# 2. Entering the Export Mode for a Specified Database

## 2.1 Viewing Current Databases
Use the `\l;` command to view the selectable databases. In the result below, **testdb** is the manually initialized directory, i.e., the business database. **restore(PDU)** is a database built into PDU for recovering data in special scenarios.
```
PDU.public=# \l;

┌───────────────────┐
│   Database Name   │
├───────────────────┤
│    testdb         │
│    restore(PDU)   │
└───────────────────┘
```

## 2.2 Entering a Database and Viewing Schemas
Use `use database_name;` to select and enter the corresponding database.
```
PDU.public=# use testdb;

┌────────────────────────────────────────┐
│         Schema         │  Table Count  │
├────────────────────────────────────────┤
│    public              │  1071         │
│    bbp                 │  193          │
│    clothes_space       │  66           │
│    demo                │  10           │
│    ding                │  10           │
│    ecm                 │  83           │
│    emr                 │  221          │
│    group_access_control│  0            │
│    hihis               │  1709         │
│    keycloak            │  90           │
│    msax                │  24           │
│    msax_ac             │  25           │
│    msax_app            │  6            │
│    msax_bi             │  16           │
│    msax_codegen        │  3            │
│    msax_config         │  12           │
│    msax_demo           │  1            │
│    msax_job            │  21           │
│    msax_mp             │  6            │
│    msax_pay            │  6            │
│    msax_report         │  17           │
│    nsdzda              │  211          │
│    srm                 │  1865         │
│    textile_page        │  14           │
└────────────────────────────────────────┘
testdb.public=#
```
After entering the database, **all schemas within the current database along with their table counts** are automatically displayed. You can also use `\dn;` to view the schemas in the current database.
```
testdb.public=# \dn;

┌────────────────────────────────────────┐
│         Schema         │  Table Count  │
├────────────────────────────────────────┤
│    public              │  1071         │
│    bbp                 │  193          │
│    clothes_space       │  66           │
│    demo                │  10           │
│    ding                │  10           │
│    ecm                 │  83           │
│    emr                 │  221          │
│    group_access_control│  0            │
│    hihis               │  1709         │
│    keycloak            │  90           │
│    msax                │  24           │
│    msax_ac             │  25           │
│    msax_app            │  6            │
│    msax_bi             │  16           │
│    msax_codegen        │  3            │
│    msax_config         │  12           │
│    msax_demo           │  1            │
│    msax_job            │  21           │
│    msax_mp             │  6            │
│    msax_pay            │  6            │
│    msax_report         │  17           │
│    nsdzda              │  211          │
│    srm                 │  1865         │
│    textile_page        │  14           │
└────────────────────────────────────────┘

      24 rows selected
testdb.public=#
```
# 3. Exporting Data from a Specified Schema
- Use `unload/u sch schema_name;` to export all table data from the corresponding schema.
```
testdb.public=# u sch public;

#1 Table<act_ge_bytearray> Current data page: 72  Parsed data: 1674  Status: Complete


▌ Parsing Complete
┌─────────────────────────────────────────────────────────┐
 Table act_ge_bytearray(/home/14pg/data/base/24576//38218)
 ● Data pages: 72          ● Total rows: 1674
 ● Success: 1674      ● Failed: 0
 ● File path: testdb/public/act_ge_bytearray.csv0
└─────────────────────────────────────────────────────────┘

#1 Table<act_ge_property> Current data page: 1  Parsed data: 6  Status: Complete


▌ Parsing Complete
┌─────────────────────────────────────────────────────────┐
 Table act_ge_property(/home/14pg/data/base/24576//38223)
 ● Data pages: 1           ● Total rows: 6
 ● Success: 6         ● Failed: 0
 ● File path: testdb/public/act_ge_property.csv0
└─────────────────────────────────────────────────────────┘

#1 Table<act_hi_actinst> Current data page: 853  Parsed data: 25444  Status: Complete


▌ Parsing Complete
┌─────────────────────────────────────────────────────────┐
 Table act_hi_actinst(/home/14pg/data/base/24576//38228)
 ● Data pages: 853         ● Total rows: 25444
 ● Success: 25444     ● Failed: 0
 ● File path: testdb/public/act_hi_actinst.csv0
└─────────────────────────────────────────────────────────┘

................Omitted.................


▌ Parsing Complete
┌─────────────────────────────────────────────────────────┐
 Table zzgzichan(/home/14pg/data/base/24576//43564)
 ● Data pages: 0           ● Total rows: 0
 ● Success: 0         ● Failed: 0
 ● File path: testdb/public/zzgzichan.csv0
└─────────────────────────────────────────────────────────┘
Time taken: 37.80 seconds


┌───────────────────────────────────────────────────────────────┐
                Schema<public> Total 1071 tables
              ● Success: 693  ● No data: 378  ● Failed: 0
  ● Success log: log/testdb_unload_schema_public_err.txt
  ● Failure log: log/testdb_unload_schema_public_succ.txt
└───────────────────────────────────────────────────────────────┘
┌───────────────────────────────────────────────────────────────┐
  COPY Command Export Complete
 ● File path: testdb/COPY/public_copy.sql  ● CSV file count: 1071
└───────────────────────────────────────────────────────────────┘
┌───────────────────────────────────────────────────────────────┐
  DDL Export Complete
 ● File path: testdb/DDL/public_ddl.sql  ● Total tables: 1071
└───────────────────────────────────────────────────────────────┘
testdb.public=#
```
## 3.1 How to Use the Exported Data
### 3.1.1 Composition of Exported Data
- The data exported using the `unload/u sch schema_name;` command consists of three parts: table data (CSV files), COPY statements (SQL file), and DDL statements (SQL file).
### 3.1.2 Paths of Exported Data
- CSV files for table data are located under the **`database_name/schema_name/`** path in the same directory as the PDU software.
- The SQL file containing COPY statements is located under the **`database_name/COPY/`** path in the same directory as the PDU software.
- The SQL file containing DDL statements is located under the **`database_name/DDL/`** path in the same directory as the PDU software.
### 3.1.3 Usage of Exported Data
- For recovery in a production environment, it is generally recommended to create a new empty database with the same structure as the source database and pre-create the table objects. Use the COPY statements generated by PDU to import the exported CSV files into the new database to achieve data recovery.
- For recovery in a test environment, you can use the DDL statements generated by PDU to create a new target database. **Please note that the DDL statements generated by PDU only include `CREATE TABLE` statements. Any objects other than tables, including indexes, views, etc., will not be exported.** Then, use the COPY statements generated by PDU to import the exported CSV files into the new database to achieve data recovery.