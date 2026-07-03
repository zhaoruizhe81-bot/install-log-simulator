# Spark 安装日志模板

## 截图点 1: 环境检查 - Java 和 Scala

```
[1] 环境检查 - Java 和 Scala
=====================================
[root@spark-node1 ~]# java -version
java version "1.8.0_381"
Java(TM) SE Runtime Environment (build 1.8.0_381-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.381-b09, mixed mode)
[root@spark-node1 ~]# scala -version
Scala code runner version 2.12.18 -- Copyright 2002-2023, LAMP/EPFL
[root@spark-node1 ~]#
```

## 截图点 2: 下载 Spark 安装包

```
[2] 下载 Spark 安装包
=====================================
[root@spark-node1 ~]# wget https://downloads.apache.org/spark/spark-3.5.0/spark-3.5.0-bin-hadoop3.tgz
--2024-01-16 09:15:23--  https://downloads.apache.org/spark/spark-3.5.0/spark-3.5.0-bin-hadoop3.tgz
Resolving downloads.apache.org (downloads.apache.org)... 135.181.214.133
Connecting to downloads.apache.org (downloads.apache.org)|135.181.214.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 467384320 (445M) [application/x-gzip]
Saving to: 'spark-3.5.0-bin-hadoop3.tgz'

spark-3.5.0-bin-hadoop3.tgz    100%[===================>] 445.81M  8.23MB/s    in 58s

2024-01-16 09:16:21 (7.75 MB/s) - 'spark-3.5.0-bin-hadoop3.tgz' saved [467384320/467384320]
[root@spark-node1 ~]#
```

## 截图点 3: 解压 Spark 安装包

```
[3] 解压 Spark 安装包
=====================================
[root@spark-node1 ~]# tar -zxvf spark-3.5.0-bin-hadoop3.tgz -C /opt/
spark-3.5.0-bin-hadoop3/
spark-3.5.0-bin-hadoop3/bin/
spark-3.5.0-bin-hadoop3/bin/spark-class
spark-3.5.0-bin-hadoop3/bin/spark-shell
spark-3.5.0-bin-hadoop3/bin/spark-submit
...
spark-3.5.0-bin-hadoop3/python/pyspark/worker.py
[root@spark-node1 ~]# ln -s /opt/spark-3.5.0-bin-hadoop3 /opt/spark
[root@spark-node1 ~]#
```

## 截图点 4: 配置环境变量

```
[4] 配置环境变量
=====================================
[root@spark-node1 ~]# vi /etc/profile.d/spark.sh
[root@spark-node1 ~]# cat /etc/profile.d/spark.sh
export SPARK_HOME=/opt/spark
export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
[root@spark-node1 ~]# source /etc/profile
[root@spark-node1 ~]# echo $SPARK_HOME
/opt/spark
[root@spark-node1 ~]#
```

## 截图点 5: 配置 spark-env.sh

```
[5] 配置 spark-env.sh
=====================================
[root@spark-node1 ~]# cp $SPARK_HOME/conf/spark-env.sh.template $SPARK_HOME/conf/spark-env.sh
[root@spark-node1 ~]# vi $SPARK_HOME/conf/spark-env.sh
[root@spark-node1 ~]# cat $SPARK_HOME/conf/spark-env.sh | grep -v '^#' | grep -v '^$'
export JAVA_HOME=/usr/java/jdk1.8.0_381
export SPARK_MASTER_HOST=spark-node1
export SPARK_MASTER_PORT=7077
export SPARK_WORKER_CORES=4
export SPARK_WORKER_MEMORY=4g
export SPARK_WORKER_INSTANCES=1
[root@spark-node1 ~]#
```

## 截图点 6: 配置 slaves

```
[6] 配置 workers 文件
=====================================
[root@spark-node1 ~]# cp $SPARK_HOME/conf/workers.template $SPARK_HOME/conf/workers
[root@spark-node1 ~]# vi $SPARK_HOME/conf/workers
[root@spark-node1 ~]# cat $SPARK_HOME/conf/workers
spark-node1
[root@spark-node1 ~]#
```

## 截图点 7: 启动 Spark Master

```
[7] 启动 Spark Master
=====================================
[root@spark-node1 ~]# $SPARK_HOME/sbin/start-master.sh
starting org.apache.spark.deploy.master.Master, logging to /opt/spark/logs/spark-root-org.apache.spark.deploy.master.Master-1-spark-node1.out
[root@spark-node1 ~]#
```

## 截图点 8: 启动 Spark Worker

```
[8] 启动 Spark Worker
=====================================
[root@spark-node1 ~]# $SPARK_HOME/sbin/start-worker.sh spark://spark-node1:7077
starting org.apache.spark.deploy.worker.Worker, logging to /opt/spark/logs/spark-root-org.apache.spark.deploy.worker.Worker-1-spark-node1.out
[root@spark-node1 ~]#
```

## 截图点 9: 进程检查

```
[9] 进程检查 - jps
=====================================
[root@spark-node1 ~]# jps
13456 Master
13678 Worker
13790 Jps
[root@spark-node1 ~]#
```

## 截图点 10: 验证 Web UI

```
[10] 验证 Spark Web UI
=====================================
[root@spark-node1 ~]# netstat -tulnp | grep -E '8080|7077'
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN      13456/java
tcp        0      0 0.0.0.0:7077            0.0.0.0:*               LISTEN      13456/java
[root@spark-node1 ~]# echo "Spark Master Web UI: http://spark-node1:8080"
Spark Master Web UI: http://spark-node1:8080
[root@spark-node1 ~]#
```

## 截图点 11: 运行 Spark 示例

```
[11] 运行 Spark Pi 示例
=====================================
[root@spark-node1 ~]# spark-submit --class org.apache.spark.examples.SparkPi \
> --master spark://spark-node1:7077 \
> $SPARK_HOME/examples/jars/spark-examples_2.12-3.5.0.jar
24/01/16 09:35:12 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
SLF4J: Class path contains multiple SLF4J bindings.
...
Pi is roughly 3.1418714187187187
[root@spark-node1 ~]#
```

## 截图点 12: 启动 Spark Shell

```
[12] 启动 Spark Shell
=====================================
[root@spark-node1 ~]# spark-shell --master spark://spark-node1:7077
24/01/16 09:40:15 WARN Utils: Service 'SparkUI' could not bind on port 4040. Attempting port 4041.
Spark context Web UI available at http://spark-node1:4041
Spark context available as 'sc' (master = spark://spark-node1:7077, app id = app-20240116094015-0001)
Spark session available as 'spark'.
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 3.5.0
      /_/

Using Scala version 2.12.18 (OpenJDK 64-Bit Server VM, Java 1.8.0_381)
Type in expressions to have them evaluated.
Type :help for more information.

scala> val data = 1 to 10
data: scala.collection.immutable.Range.Inclusive = Range(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

scala> val rdd = sc.parallelize(data)
rdd: org.apache.spark.rdd.RDD[Int] = ParallelCollectionRDD[0] at parallelize at <console>:24

scala> rdd.count()
res0: Long = 10

scala> rdd.reduce(_ + _)
res1: Int = 55

scala> :quit
[root@spark-node1 ~]#
```
