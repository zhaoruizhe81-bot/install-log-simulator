# Hadoop 安装日志模板

## 截图点 1: 环境检查 - Java 版本

```
[1] 环境检查 - Java 版本
=====================================
[root@hadoop-node1 ~]# java -version
java version "1.8.0_381"
Java(TM) SE Runtime Environment (build 1.8.0_381-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.381-b09, mixed mode)
[root@hadoop-node1 ~]#
```

## 截图点 2: 环境检查 - 系统资源

```
[2] 环境检查 - 系统资源
=====================================
[root@hadoop-node1 ~]# free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       2.1Gi        11Gi       15Mi       2.1Gi        12Gi
Swap:         4.0Gi          0B       4.0Gi
[root@hadoop-node1 ~]# df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        98G   15G   78G  17% /
devtmpfs        7.8G     0  7.8G   0% /dev
tmpfs           7.8G     0  7.8G   0% /dev/shm
tmpfs           1.6G  8.9M  1.6G   1% /run
tmpfs           7.8G     0  7.8G   0% /sys/fs/cgroup
[root@hadoop-node1 ~]#
```

## 截图点 3: 下载安装包

```
[3] 下载 Hadoop 安装包
=====================================
[root@hadoop-node1 ~]# wget https://downloads.apache.org/hadoop/common/hadoop-3.3.5/hadoop-3.3.5.tar.gz
--2024-01-15 10:23:45--  https://downloads.apache.org/hadoop/common/hadoop-3.3.5/hadoop-3.3.5.tar.gz
Resolving downloads.apache.org (downloads.apache.org)... 135.181.214.133
Connecting to downloads.apache.org (downloads.apache.org)|135.181.214.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 726734517 (693M) [application/x-gzip]
Saving to: 'hadoop-3.3.5.tar.gz'

hadoop-3.3.5.tar.gz    100%[===================>] 693.11M  8.52MB/s    in 89s

2024-01-15 10:25:14 (7.87 MB/s) - 'hadoop-3.3.5.tar.gz' saved [726734517/726734517]
[root@hadoop-node1 ~]#
```

## 截图点 4: 解压安装包

```
[4] 解压 Hadoop 安装包
=====================================
[root@hadoop-node1 ~]# tar -zxvf hadoop-3.3.5.tar.gz -C /opt/
hadoop-3.3.5/
hadoop-3.3.5/bin/
hadoop-3.3.5/bin/hadoop
hadoop-3.3.5/bin/hdfs
hadoop-3.3.5/bin/yarn
hadoop-3.3.5/bin/mapred
...
hadoop-3.3.5/share/doc/hadoop/hadoop-project-dist/hadoop-common/SingleCluster.html
hadoop-3.3.5/share/doc/hadoop/hadoop-project-dist/hadoop-common/ClusterSetup.html
[root@hadoop-node1 ~]# chown -R root:root /opt/hadoop-3.3.5
[root@hadoop-node1 ~]#
```

## 截图点 5: 配置环境变量

```
[5] 配置环境变量
=====================================
[root@hadoop-node1 ~]# vi /etc/profile.d/hadoop.sh
[root@hadoop-node1 ~]# cat /etc/profile.d/hadoop.sh
export HADOOP_HOME=/opt/hadoop-3.3.5
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
[root@hadoop-node1 ~]# source /etc/profile
[root@hadoop-node1 ~]# echo $HADOOP_HOME
/opt/hadoop-3.3.5
[root@hadoop-node1 ~]#
```

## 截图点 6: 配置 core-site.xml

```
[6] 配置 core-site.xml
=====================================
[root@hadoop-node1 ~]# vi $HADOOP_HOME/etc/hadoop/core-site.xml
[root@hadoop-node1 ~]# cat $HADOOP_HOME/etc/hadoop/core-site.xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>/opt/hadoop-3.3.5/tmp</value>
    </property>
</configuration>
[root@hadoop-node1 ~]#
```

## 截图点 7: 配置 hdfs-site.xml

```
[7] 配置 hdfs-site.xml
=====================================
[root@hadoop-node1 ~]# vi $HADOOP_HOME/etc/hadoop/hdfs-site.xml
[root@hadoop-node1 ~]# cat $HADOOP_HOME/etc/hadoop/hdfs-site.xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
    <property>
        <name>dfs.namenode.name.dir</name>
        <value>/opt/hadoop-3.3.5/hdfs/namenode</value>
    </property>
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>/opt/hadoop-3.3.5/hdfs/datanode</value>
    </property>
</configuration>
[root@hadoop-node1 ~]#
```

## 截图点 8: 格式化 NameNode

```
[8] 格式化 NameNode
=====================================
[root@hadoop-node1 ~]# hdfs namenode -format

WARNING: Use of this script to execute namenode format is DEPRECATED!
WARNING: Attempting to execute replacement "hdfs namenode -format" instead.

INFO namenode.NameNode: SHUTDOWN_MSG: Shutting down NameNode
24/01/15 10:35:23 INFO namenode.NameNode: SHUTDOWN_MSG:
/************************************************************
SHUTDOWN_MSG: Shutting down NameNode at hadoop-node1/192.168.1.100
************************************************************/
[root@hadoop-node1 ~]#
```

## 截图点 9: 启动 HDFS

```
[9] 启动 HDFS 服务
=====================================
[root@hadoop-node1 ~]# start-dfs.sh
Starting namenodes on [localhost]
Starting datanodes
Starting secondary namenodes [hadoop-node1]
[root@hadoop-node1 ~]#
```

## 截图点 10: 进程检查 - jps

```
[10] 进程检查 - jps
=====================================
[root@hadoop-node1 ~]# jps
12345 NameNode
12567 DataNode
12789 SecondaryNameNode
12901 Jps
[root@hadoop-node1 ~]#
```

## 截图点 11: HDFS 状态检查

```
[11] HDFS 状态检查
=====================================
[root@hadoop-node1 ~]# hdfs dfsadmin -report
Configured Capacity: 104857600000 (97.66 GB)
Present Capacity: 103795978240 (96.67 GB)
DFS Remaining: 103795813120 (96.67 GB)
DFS Used: 165120 (161.25 KB)
DFS Used%: 0.00%
Under replicated blocks: 0
Blocks with corrupt replicas: 0
Missing blocks: 0
Missing blocks (with replication factor 1): 0

Live datanodes (1):

Name: 192.168.1.100:9866 (hadoop-node1)
Hostname: hadoop-node1
Decommission Status : Normal
Configured Capacity: 104857600000 (97.66 GB)
DFS Used: 165120 (161.25 KB)
Non DFS Used: 1061621760 (1012.26 MB)
DFS Remaining: 51895847936 (48.33 GB)
DFS Used%: 0.00%
DFS Remaining%: 49.48%
Configured Cache Capacity: 0 (0 B)
Cache Used: 0 (0 B)
Cache Remaining: 0 (0 B)
Cache Used%: 0.00%
Cache Remaining%: 0.00%
Last contact: Mon Jan 15 10:38:12 CST 2024
[root@hadoop-node1 ~]#
```

## 截图点 12: 创建测试目录

```
[12] 创建测试目录
=====================================
[root@hadoop-node1 ~]# hdfs dfs -mkdir /test
[root@hadoop-node1 ~]# hdfs dfs -ls /
Found 1 items
drwxr-xr-x   - root supergroup          0 2024-01-15 10:40 /test
[root@hadoop-node1 ~]#
```

## 截图点 13: Web UI 访问提示

```
[13] Web UI 访问提示
=====================================
[root@hadoop-node1 ~]# netstat -tulnp | grep -E '9870|9866'
tcp        0      0 192.168.1.100:9000      0.0.0.0:*               LISTEN      12345/java
tcp        0      0 0.0.0.0:9866            0.0.0.0:*               LISTEN      12567/java
tcp        0      0 0.0.0.0:9870            0.0.0.0:*               LISTEN      12345/java
[root@hadoop-node1 ~]# echo "NameNode Web UI: http://192.168.1.100:9870"
NameNode Web UI: http://192.168.1.100:9870
[root@hadoop-node1 ~]#
```
