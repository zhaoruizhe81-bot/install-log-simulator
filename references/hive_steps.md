# Hive 安装步骤要点

## 前置条件

1. Hadoop 集群正常运行
2. Java 1.8+ 安装
3. MySQL/PostgreSQL/Derby 作为 Metastore（生产环境推荐 MySQL）

## 安装步骤

1. **下载安装**
   - 从 Apache 官网下载 Hive 二进制包
   - 解压到安装目录（如 /opt/hive）

2. **配置环境变量**
   ```bash
   export HIVE_HOME=/opt/hive
   export PATH=$PATH:$HIVE_HOME/bin
   ```

3. **创建 HDFS 目录**
   ```bash
   hdfs dfs -mkdir -p /user/hive/warehouse
   hdfs dfs -mkdir -p /user/hive/tmp
   hdfs dfs -chmod g+w /user/hive/warehouse
   hdfs dfs -chmod g+w /user/hive/tmp
   ```

4. **配置文件**
   - `conf/hive-site.xml`: Metastore 连接、仓库目录
   - `conf/hive-env.sh`: HADOOP_HOME 路径

5. **初始化 Metastore**
   ```bash
   schematool -dbType <derby|mysql|postgres> -initSchema
   ```

6. **启动服务**
   - `hive` 启动 CLI
   - `hive --service metastore` 启动 Metastore 服务
   - `hive --service hiveserver2` 启动 HiveServer2

## Metastore 配置（MySQL）

```xml
<property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://localhost:3306/hive?createDatabaseIfNotExist=true</value>
</property>
<property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
</property>
<property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>hive</value>
</property>
<property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>hive</value>
</property>
```

## 常用命令

```bash
# CLI 操作
hive -e "SELECT * FROM table"
hive -f script.sql

# Beeline 连接
beeline -u jdbc:hive2://localhost:10000

# Metastore 操作
schematool -dbType mysql -info
schematool -dbType mysql -initSchema
```

## 常见问题

1. **Metastore 初始化失败**: 检查数据库连接
2. **权限问题**: 检查 HDFS 目录权限
3. **驱动缺失**: 将 MySQL JDBC 驱动放到 $HIVE_HOME/lib
