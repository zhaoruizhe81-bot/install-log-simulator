# 常用命令及输出参考

## Java 版本检查

```bash
[root@server ~]# java -version
java version "1.8.0_381"
Java(TM) SE Runtime Environment (build 1.8.0_381-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.381-b09, mixed mode)
```

## 进程检查 - jps

```bash
[root@server ~]# jps
12345 NameNode
12567 DataNode
12789 SecondaryNameNode
12901 ResourceManager
13023 NodeManager
13145 Jps
```

## 端口检查 - netstat

```bash
[root@server ~]# netstat -tulnp | grep java
tcp        0      0 0.0.0.0:9000            0.0.0.0:*               LISTEN      12345/java
tcp        0      0 0.0.0.0:9870            0.0.0.0:*               LISTEN      12345/java
tcp        0      0 0.0.0.0:9866            0.0.0.0:*               LISTEN      12567/java
tcp        0      0 0.0.0.0:8088            0.0.0.0:*               LISTEN      12901/java
```

## 系统资源检查

```bash
[root@server ~]# free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       2.1Gi        11Gi       15Mi       2.1Gi        12Gi
Swap:         4.0Gi          0B       4.0Gi

[root@server ~]# df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        98G   15G   78G  17% /
```

## 下载文件 - wget

```bash
[root@server ~]# wget https://example.com/file.tar.gz
--2024-01-15 10:23:45--  https://example.com/file.tar.gz
Resolving example.com... 93.184.216.34
Connecting to example.com|93.184.216.34|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 123456789 (117M) [application/x-gzip]
Saving to: 'file.tar.gz'

file.tar.gz         100%[===================>] 117.74M  8.52MB/s    in 15s

2024-01-15 10:24:00 (7.87 MB/s) - 'file.tar.gz' saved [123456789/123456789]
```

## 解压文件 - tar

```bash
[root@server ~]# tar -zxvf file.tar.gz -C /opt/
file/
file/bin/
file/bin/script.sh
file/conf/
file/conf/config.xml
...
```

## 文件权限 - chmod

```bash
[root@server ~]# chmod +x script.sh
[root@server ~]# chmod -R 755 /opt/directory
```

## 查看文件内容 - cat

```bash
[root@server ~]# cat /etc/profile.d/env.sh
export JAVA_HOME=/usr/java/jdk1.8.0_381
export PATH=$PATH:$JAVA_HOME/bin
```

## 编辑文件 - vi 输出示例

vi 编辑器没有输出，但在日志中通常表示为：

```bash
[root@server ~]# vi config.xml
[root@server ~]# cat config.xml
```

## 创建目录 - mkdir

```bash
[root@server ~]# mkdir -p /path/to/directory
[root@server ~]# ls -la /path/to/
total 4
drwxr-xr-x 2 root root 4096 Jan 15 10:30 .
drwxr-xr-x 3 root root 4096 Jan 15 10:30 ..
```

## 系统服务管理 - systemctl

```bash
[root@server ~]# systemctl start service-name
[root@server ~]# systemctl status service-name
● service-name.service - Service Description
   Loaded: loaded (/usr/lib/systemd/system/service-name.service; enabled)
   Active: active (running) since Mon 2024-01-15 10:30:00 CST; 5s ago
 Main PID: 12345 (java)
    Tasks: 25
```

## SSH 免密登录检查

```bash
[root@server ~]# ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
...

[root@server ~]# ssh-copy-id root@remote-server
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
...
Number of key(s) added: 1
```

## 主机名解析 - hosts

```bash
[root@server ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain
192.168.1.10 node1
192.168.1.11 node2
192.168.1.12 node3
```
