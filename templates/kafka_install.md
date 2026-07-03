# Kafka 安装日志模板

## 截图点 1: 环境检查 - Java 版本

```
[1] 环境检查 - Java 版本
=====================================
[root@kafka-node1 ~]# java -version
java version "1.8.0_381"
Java(TM) SE Runtime Environment (build 1.8.0_381-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.381-b09, mixed mode)
[root@kafka-node1 ~]#
```

## 截图点 2: 下载 Kafka 安装包

```
[2] 下载 Kafka 安装包
=====================================
[root@kafka-node1 ~]# wget https://downloads.apache.org/kafka/3.6.0/kafka_2.13-3.6.0.tgz
--2024-01-17 10:20:35--  https://downloads.apache.org/kafka/3.6.0/kafka_2.13-3.6.0.tgz
Resolving downloads.apache.org (downloads.apache.org)... 135.181.214.133
Connecting to downloads.apache.org (downloads.apache.org)|135.181.214.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 118456789 (113M) [application/x-gzip]
Saving to: 'kafka_2.13-3.6.0.tgz'

kafka_2.13-3.6.0.tgz      100%[===================>] 112.98M  7.85MB/s    in 16s

2024-01-17 10:20:51 (7.23 MB/s) - 'kafka_2.13-3.6.0.tgz' saved [118456789/118456789]
[root@kafka-node1 ~]#
```

## 截图点 3: 解压 Kafka 安装包

```
[3] 解压 Kafka 安装包
=====================================
[root@kafka-node1 ~]# tar -zxvf kafka_2.13-3.6.0.tgz -C /opt/
kafka_2.13-3.6.0/
kafka_2.13-3.6.0/bin/
kafka_2.13-3.6.0/bin/kafka-server-start.sh
kafka_2.13-3.6.0/bin/kafka-server-stop.sh
kafka_2.13-3.6.0/bin/kafka-topics.sh
...
kafka_2.13-3.6.0/libs/jackson-databind-2.14.2.jar
[root@kafka-node1 ~]# ln -s /opt/kafka_2.13-3.6.0 /opt/kafka
[root@kafka-node1 ~]#
```

## 截图点 4: 配置环境变量

```
[4] 配置环境变量
=====================================
[root@kafka-node1 ~]# vi /etc/profile.d/kafka.sh
[root@kafka-node1 ~]# cat /etc/profile.d/kafka.sh
export KAFKA_HOME=/opt/kafka
export PATH=$PATH:$KAFKA_HOME/bin
[root@kafka-node1 ~]# source /etc/profile
[root@kafka-node1 ~]# echo $KAFKA_HOME
/opt/kafka
[root@kafka-node1 ~]#
```

## 截图点 5: 配置 server.properties

```
[5] 配置 server.properties
=====================================
[root@kafka-node1 ~]# vi $KAFKA_HOME/config/server.properties
[root@kafka-node1 ~]# grep -E '^broker.id|^log.dirs|^zookeeper.connect' $KAFKA_HOME/config/server.properties
broker.id=0
log.dirs=/tmp/kafka-logs
zookeeper.connect=localhost:2181
[root@kafka-node1 ~]#
```

## 截图点 6: 启动 Zookeeper

```
[6] 启动 Zookeeper
=====================================
[root@kafka-node1 ~]# $KAFKA_HOME/bin/zookeeper-server-start.sh -daemon $KAFKA_HOME/config/zookeeper.properties
[root@kafka-node1 ~]# sleep 5
[root@kafka-node1 ~]# netstat -tulnp | grep 2181
tcp6       0      0 :::2181                 :::*                    LISTEN      12345/java
[root@kafka-node1 ~]#
```

## 截图点 7: 启动 Kafka Broker

```
[7] 启动 Kafka Broker
=====================================
[root@kafka-node1 ~]# $KAFKA_HOME/bin/kafka-server-start.sh -daemon $KAFKA_HOME/config/server.properties
[root@kafka-node1 ~]# sleep 10
[root@kafka-node1 ~]#
```

## 截图点 8: 进程检查

```
[8] 进程检查 - jps
=====================================
[root@kafka-node1 ~]# jps
12345 QuorumPeerMain
12567 Kafka
12679 Jps
[root@kafka-node1 ~]#
```

## 截图点 9: 验证 Kafka 端口

```
[9] 验证 Kafka 端口
=====================================
[root@kafka-node1 ~]# netstat -tulnp | grep -E '9092|2181'
tcp6       0      0 :::9092                 :::*                    LISTEN      12567/java
tcp6       0      0 :::2181                 :::*                    LISTEN      12345/java
[root@kafka-node1 ~]#
```

## 截图点 10: 创建 Topic

```
[10] 创建 Topic
=====================================
[root@kafka-node1 ~]# kafka-topics.sh --create \
> --topic test-topic \
> --bootstrap-server localhost:9092 \
> --partitions 3 \
> --replication-factor 1
Created topic test-topic.
[root@kafka-node1 ~]#
```

## 截图点 11: 查看 Topic 列表

```
[11] 查看 Topic 列表
=====================================
[root@kafka-node1 ~]# kafka-topics.sh --list --bootstrap-server localhost:9092
test-topic
[root@kafka-node1 ~]# kafka-topics.sh --describe --topic test-topic --bootstrap-server localhost:9092
Topic: test-topic   TopicId: abc123xyz456   PartitionCount: 3       ReplicationFactor: 1
        Topic: test-topic   Partition: 0    Leader: 0       Replicas: 0     Isr: 0
        Topic: test-topic   Partition: 1    Leader: 0       Replicas: 0     Isr: 0
        Topic: test-topic   Partition: 2    Leader: 0       Replicas: 0     Isr: 0
[root@kafka-node1 ~]#
```

## 截图点 12: 启动 Producer

```
[12] 启动 Producer 并发送消息
=====================================
[root@kafka-node1 ~]# kafka-console-producer.sh --topic test-topic --bootstrap-server localhost:9092
>Hello Kafka
>This is a test message
>Message 3
>^C[root@kafka-node1 ~]#
```

## 截图点 13: 启动 Consumer

```
[13] 启动 Consumer 并接收消息
=====================================
[root@kafka-node1 ~]# kafka-console-consumer.sh --topic test-topic --bootstrap-server localhost:9092 --from-beginning
Hello Kafka
This is a test message
Message 3
^CProcessed a total of 3 messages
[root@kafka-node1 ~]#
```

## 截图点 14: 查看 Consumer Group

```
[14] 查看 Consumer Group
=====================================
[root@kafka-node1 ~]# kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
console-consumer-12345
[root@kafka-node1 ~]# kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group console-consumer-12345
GROUP                TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
console-consumer-12345 test-topic     0          1              1               0
console-consumer-12345 test-topic     1          1              1               0
console-consumer-12345 test-topic     2          1              1               0
[root@kafka-node1 ~]#
```
