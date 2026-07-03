# Hive 安装日志模板

## 截图点 1: 环境检查 - HDFS 运行状态

```
[1] 环境检查 - HDFS 运行状态
=====================================
[root@hadoop-node1 ~]# jps
12345 NameNode
12567 DataNode
12789 SecondaryNameNode
12901 Jps
[root@hadoop-node1 ~]# hdfs dfs -ls /
Found 1 items
drwxr-xr-x   - root supergroup          0 2024-01-15 10:40 /test
[root@hadoop-node1 ~]#
```

## 截图点 2: 下载 Hive 安装包

```
[2] 下载 Hive 安装包
=====================================
[root@hadoop-node1 ~]# wget https://downloads.apache.org/hive/hive-3.1.3/apache-hive-3.1.3-bin.tar.gz
--2024-01-15 14:23:45--  https://downloads.apache.org/hive/hive-3.1.3/apache-hive-3.1.3-bin.tar.gz
Resolving downloads.apache.org (downloads.apache.org)... 135.181.214.133
Connecting to downloads.apache.org (downloads.apache.org)|135.181.214.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 288490647 (275M) [application/x-gzip]
Saving to: 'apache-hive-3.1.3-bin.tar.gz'

apache-hive-3.1.3-bin.tar.gz    100%[===================>] 275.18M  7.82MB/s    in 38s

2024-01-15 14:24:23 (7.32 MB/s) - 'apache-hive-3.1.3-bin.tar.gz' saved [288490647/288490647]
[root@hadoop-node1 ~]#
```

## 截图点 3: 解压 Hive 安装包

```
[3] 解压 Hive 安装包
=====================================
[root@hadoop-node1 ~]# tar -zxvf apache-hive-3.1.3-bin.tar.gz -C /opt/
apache-hive-3.1.3-bin/
apache-hive-3.1.3-bin/bin/
apache-hive-3.1.3-bin/bin/beeline
apache-hive-3.1.3-bin/bin/hive
apache-hive-3.1.3-bin/bin/hiveconfig.sh
...
apache-hive-3.1.3-bin/hcatalog/sbin/hcat
[root@hadoop-node1 ~]# ln -s /opt/apache-hive-3.1.3-bin /opt/hive
[root@hadoop-node1 ~]#
```

## 截图点 4: 配置环境变量

```
[4] 配置环境变量
=====================================
[root@hadoop-node1 ~]# vi /etc/profile.d/hive.sh
[root@hadoop-node1 ~]# cat /etc/profile.d/hive.sh
export HIVE_HOME=/opt/hive
export PATH=$PATH:$HIVE_HOME/bin
[root@hadoop-node1 ~]# source /etc/profile
[root@hadoop-node1 ~]# echo $HIVE_HOME
/opt/hive
[root@hadoop-node1 ~]#
```

## 截图点 5: 创建 Hive HDFS 目录

```
[5] 创建 Hive HDFS 目录
=====================================
[root@hadoop-node1 ~]# hdfs dfs -mkdir -p /user/hive/warehouse
[root@hadoop-node1 ~]# hdfs dfs -mkdir -p /user/hive/tmp
[root@hadoop-node1 ~]# hdfs dfs -chmod g+w /user/hive/warehouse
[root@hadoop-node1 ~]# hdfs dfs -chmod g+w /user/hive/tmp
[root@hadoop-node1 ~]# hdfs dfs -ls /user/hive
Found 2 items
drwxrwxr-x   - root supergroup          0 2024-01-15 14:30 /user/hive/tmp
drwxrwxr-x   - root supergroup          0 2024-01-15 14:30 /user/hive/warehouse
[root@hadoop-node1 ~]#
```

## 截图点 6: 配置 hive-site.xml

```
[6] 配置 hive-site.xml
=====================================
[root@hadoop-node1 ~]# vi $HIVE_HOME/conf/hive-site.xml
[root@hadoop-node1 ~]# cat $HIVE_HOME/conf/hive-site.xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
    <property>
        <name>javax.jdo.option.ConnectionURL</name>
        <value>jdbc:derby:;databaseName=/opt/hive/metastore_db;create=true</value>
    </property>
    <property>
        <name>hive.metastore.warehouse.dir</name>
        <value>/user/hive/warehouse</value>
    </property>
    <property>
        <name>hive.exec.scratchdir</name>
        <value>/user/hive/tmp</value>
    </property>
    <property>
        <name>hive.downloaded.resources.dir</name>
        <value>/user/hive/tmp/resources</value>
    </property>
</configuration>
[root@hadoop-node1 ~]#
```

## 截图点 7: 初始化 Metastore

```
[7] 初始化 Metastore
=====================================
[root@hadoop-node1 ~]# schematool -dbType derby -initSchema
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/opt/hive/lib/log4j-slf4j-impl-2.17.1.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/opt/hadoop-3.3.5/share/hadoop/common/lib/slf4j-log4j12-1.7.30.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]
Metastore connection URL:     jdbc:derby:;databaseName=/opt/hive/metastore_db;create=true
Metastore Connection Driver :     org.apache.derby.jdbc.EmbeddedDriver
Metastore connection User:     APP
Starting metastore schema initialization to 3.1.0
Initialization script hive-schema-3.1.0.derby.sql
Initialization script completed
schemaTool completed
[root@hadoop-node1 ~]#
```

## 截图点 8: 启动 Hive CLI

```
[8] 启动 Hive CLI
=====================================
[root@hadoop-node1 ~]# hive
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/opt/hive/lib/log4j-slf4j-impl-2.17.1.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/opt/hadoop-3.3.5/share/hadoop/common/lib/slf4j-log4j12-1.7.30.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]

Logging initialized using configuration in jar:file:/opt/hive/lib/hive-common-3.1.3.jar!/hive-log4j2.properties Async: true
Hive Session ID = 12345678-1234-1234-1234-123456789abc
Hive-on-MR is deprecated in Hive 2 and may not be available in the future versions. Consider using a different execution engine (i.e. spark, tez) or using Hive 1.X releases.
hive> show databases;
default
Time taken: 2.345 seconds, Fetched: 1 row(s)
hive>
```

## 截图点 9: 创建测试表

```
[9] 创建测试表
=====================================
hive> CREATE TABLE test_table (id INT, name STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
OK
Time taken: 3.456 seconds
hive> SHOW TABLES;
test_table
Time taken: 0.123 seconds, Fetched: 1 row(s)
hive> DESCRIBE test_table;
id                     int
name                   string
Time taken: 0.234 seconds, Fetched: 2 row(s)
hive>
```

## 截图点 10: 插入测试数据

```
[10] 插入测试数据
=====================================
hive> INSERT INTO test_table VALUES (1, 'Alice'), (2, 'Bob'), (3, 'Charlie');
Query ID = root_20240115144512_abc123456
Total jobs = 1
Launching Job 1 out of 1
...
Hadoop job information for Stage-1: number of mappers: 1; number of reducers: 1
2024-01-15 14:45:34,567 Stage-1 map = 0%,  reduce = 0%
2024-01-15 14:45:45,678 Stage-1 map = 100%,  reduce = 100%
Ended Job = job_1705304712345_0001
Moving data to: hdfs://localhost:9000/user/hive/warehouse/test_table
MapReduce Jobs Launched:
Stage-Stage-1: Map: 1  Reduce: 1   HDFS Read: 12345 HDFS Write: 23456 SUCCESS
Total MapReduce CPU Time Spent: 4500 msec
OK
Time taken: 23.456 seconds
hive> SELECT * FROM test_table;
OK
1    Alice
2    Bob
3    Charlie
Time taken: 1.234 seconds, Fetched: 3 row(s)
hive> exit;
[root@hadoop-node1 ~]#
```

## 截图点 11: 验证 HDFS 数据文件

```
[11] 验证 HDFS 数据文件
=====================================
[root@hadoop-node1 ~]# hdfs dfs -ls /user/hive/warehouse/test_table
Found 1 items
-rwxrwxrwx   1 root supergroup         23 2024-01-15 14:46 /user/hive/warehouse/test_table/000000_0
[root@hadoop-node1 ~]# hdfs dfs -cat /user/hive/warehouse/test_table/000000_0
1,Alice
2,Bob
3,Charlie
[root@hadoop-node1 ~]#
```
