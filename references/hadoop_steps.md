# Hadoop 安装步骤要点

## 单机模式安装步骤

1. **环境准备**
   - Java 1.8+ 安装
   - 创建 hadoop 用户（可选）
   - 配置 SSH 免密登录
   - 关闭防火墙或配置端口

2. **下载安装**
   - 从 Apache 官网下载 Hadoop 二进制包
   - 解压到安装目录（如 /opt/hadoop）
   - 创建软链接方便版本管理

3. **配置文件**
   - `etc/hadoop/hadoop-env.sh`: JAVA_HOME 路径
   - `etc/hadoop/core-site.xml`: fs.defaultFS, tmp 目录
   - `etc/hadoop/hdfs-site.xml`: 副本数、存储目录
   - `etc/hadoop/mapred-site.xml`: MapReduce 框架
   - `etc/hadoop/yarn-site.xml`: YARN 配置

4. **格式化 NameNode**
   - 仅首次安装时执行
   - 命令: `hdfs namenode -format`

5. **启动服务**
   - `start-dfs.sh` 启动 HDFS
   - `start-yarn.sh` 启动 YARN

6. **验证**
   - `jps` 检查进程
   - `hdfs dfsadmin -report` 查看 HDFS 状态
   - 访问 Web UI: http://namenode:9870

## 伪分布式模式关键配置

```xml
<!-- core-site.xml -->
<property>
    <name>fs.defaultFS</name>
    <value>hdfs://localhost:9000</value>
</property>

<!-- hdfs-site.xml -->
<property>
    <name>dfs.replication</name>
    <value>1</value>
</property>
```

## 完全分布式模式关键配置

1. 所有节点安装相同版本 Hadoop
2. 配置 hosts 文件解析主机名
3. 配置 SSH 主节点到从节点免密登录
4. `workers` 文件列出所有从节点主机名
5. 同步配置文件到所有节点

## 常用命令

```bash
# HDFS 操作
hdfs dfs -mkdir /path
hdfs dfs -ls /path
hdfs dfs -put localfile /remotefile
hdfs dfs -cat /remotefile

# 服务管理
start-dfs.sh / stop-dfs.sh
start-yarn.sh / stop-yarn.sh

# 进程检查
jps
```

## 常见问题

1. **NameNode ID 不匹配**: 检查 tmp 目录权限
2. **端口冲突**: 检查 9000, 9870, 8088 等端口占用
3. **DataNode 无法启动**: 检查 dfs.datanode.data.dir 权限
