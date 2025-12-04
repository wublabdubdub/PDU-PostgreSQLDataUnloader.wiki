本文针对Postgresql中单个数据库目录无法正常使用的场景，详细说明如何使用PDU进行数据恢复


# 一、初始化指定的数据库目录
使用命令`restore db <库名> <路径>`，对指定的数据库目录进行初始化
```
PDU.public=# restore db testdb /home/14pg/data/base/24576;
[初始化中] 正在恢复数据库 'testdb' 的表结构...
      -pg_schema:</home/14pg/data/base/24576/2615>
      -pg_class:</home/14pg/data/base/24576/1259> 共11213行
      -pg_attribute:</home/14pg/data/base/24576/1249> 共189519行
      模式:
        ▌ public 1071张表
表 bak2410_hi_sys_ety_cd 缺少列信息
        ▌ bbp 193张表
        ▌ clothes_space 66张表
        ▌ demo 10张表
        ▌ ding 10张表
        ▌ ecm 83张表
        ▌ emr 221张表
        ▌ group_access_control 0张表
        ▌ hihis 1709张表
        ▌ keycloak 90张表
        ▌ msax 24张表
        ▌ msax_ac 25张表
        ▌ msax_app 6张表
        ▌ msax_bi 16张表
        ▌ msax_codegen 3张表
        ▌ msax_config 12张表
        ▌ msax_demo 1张表
        ▌ msax_job 21张表
        ▌ msax_mp 6张表
        ▌ msax_pay 6张表
        ▌ msax_report 17张表
        ▌ nsdzda 211张表
        ▌ srm 1865张表
        ▌ textile_page 14张表
```


## 1.1 注意
如果当前PDU目录下已经存在库名对应的目录，则会报错。  
出于不干涉原则的考虑，PDU拒绝除了读取数据库目录以外的任何操作，因此需要用户自行删除对应的目录。
```
PDU.public=# restore db testdb /home/14pg/data/base/24576;
路径<testdb>非空 ,请确认输入格式为 restore db 库名 路径名 ,或删除PDU下的文件夹 <testdb>
```


# 二、进入指定的数据库导出模式

## 2.1 查看当前数据库
使用`\l;`命令查看可选择的数据库，下面的结果中**testdb**是我们手动初始化的目录，即业务库。**restore(PDU)** 是PDU自带用于恢复特殊场景数据使用的库。
```
PDU.public=# \l;

┌───────────────────┐
│     数据库名      │
├───────────────────┤
│    testdb         │
│    restore(PDU)   │
└───────────────────┘
```

## 2.2 进入数据库，导出模式
使用`use 库名;`选择并进入对应的数据库。
```
PDU.public=# use testdb;

┌────────────────────────────────────────┐
│          模式             │  表数量    │
├────────────────────────────────────────┤
│    public                 │  1071      │
│    bbp                    │  193       │
│    clothes_space          │  66        │
│    demo                   │  10        │
│    ding                   │  10        │
│    ecm                    │  83        │
│    emr                    │  221       │
│    group_access_control   │  0         │
│    hihis                  │  1709      │
│    keycloak               │  90        │
│    msax                   │  24        │
│    msax_ac                │  25        │
│    msax_app               │  6         │
│    msax_bi                │  16        │
│    msax_codegen           │  3         │
│    msax_config            │  12        │
│    msax_demo              │  1         │
│    msax_job               │  21        │
│    msax_mp                │  6         │
│    msax_pay               │  6         │
│    msax_report            │  17        │
│    nsdzda                 │  211       │
│    srm                    │  1865      │
│    textile_page           │  14        │
└────────────────────────────────────────┘
testdb.public=#
```
进入数据库后使用会自动显示**当前库下的所有模式+模式里的表数量**，也可使用\dn查看当前库下的模式
```
testdb.public=# \dn;

┌────────────────────────────────────────┐
│          模式             │  表数量    │
├────────────────────────────────────────┤
│    public                 │  1071      │
│    bbp                    │  193       │
│    clothes_space          │  66        │
│    demo                   │  10        │
│    ding                   │  10        │
│    ecm                    │  83        │
│    emr                    │  221       │
│    group_access_control   │  0         │
│    hihis                  │  1709      │
│    keycloak               │  90        │
│    msax                   │  24        │
│    msax_ac                │  25        │
│    msax_app               │  6         │
│    msax_bi                │  16        │
│    msax_codegen           │  3         │
│    msax_config            │  12        │
│    msax_demo              │  1         │
│    msax_job               │  21        │
│    msax_mp                │  6         │
│    msax_pay               │  6         │
│    msax_report            │  17        │
│    nsdzda                 │  211       │
│    srm                    │  1865      │
│    textile_page           │  14        │
└────────────────────────────────────────┘

      24 rows selected
testdb.public=#
```