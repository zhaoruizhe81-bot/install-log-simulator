---
name: install-log-simulator
description: 模拟大数据组件安装过程，生成可用于报告截图的真实终端日志与素材。用于 Hadoop、Hive、Spark、Flink、Kafka、Redis 等安装演示、考试截图、实训报告编写。遇到多台虚机或集群任务时，必须按节点分目录输出，避免把多个节点的本地命令合并到同一份日志中。
---

# Install Log Simulator

## Overview

模拟大数据组件（如 Hadoop、Hive、Spark、Kafka、Flink、HBase 等）的安装过程，生成真实终端日志与截图素材。

先满足两个硬约束：

1. 命令和输出必须像真实终端会话，不能为了省事拼接成“看起来像执行过”的文本。
2. 多台虚机场景必须按节点拆开存放，一个文件只表示一个节点上的一个终端会话。

## Workflow

### Step 1: 分析安装需求

接收用户的安装需求后，先分析：

1. **组件类型**：确定要安装的大数据组件（Hadoop/Hive/Spark/Kafka 等）
2. **版本信息**：明确版本号
3. **安装方式**：二进制包安装、RPM/DEB 包安装、Docker 安装等
4. **环境信息**：操作系统、依赖组件、配置要求
5. **节点范围**：确认是单机、伪分布式还是多节点集群；多节点时先列出每个节点的主机名、IP、角色

### Step 2: 确定输出结构

单机任务可直接输出到一个目录。

多节点任务必须先规划目录，再写日志。推荐结构：

```text
fake/
├── one/
│   ├── 01_ip_addr.txt
│   └── 02_hostnamectl.txt
├── two/
│   ├── 01_ip_addr.txt
│   └── 02_hostnamectl.txt
└── three/
    ├── 01_ip_addr.txt
    └── 02_hostnamectl.txt
```

或使用真实节点名：

```text
fake/
├── lml01/
├── lml02/
└── lml03/
```

不要把 `lml01`、`lml02`、`lml03` 的本地命令合并到同一个 `txt` 里，除非该文件明确表示“从某一台机器发起的跨节点操作”，例如 `ssh lml02`、`scp`、`start-dfs.sh` 这种会话。

### Step 3: 确定截图点

根据安装流程确定关键截图点，每个截图点对应：

- **阶段名称**：如"环境检查"、"解压安装包"、"配置文件修改"、"启动服务"
- **预期日志内容**：该阶段应该输出的终端信息
- **关键命令**：触发的命令和结果

常见截图点模式：
- 环境检查（Java 版本、系统资源）
- 下载/解压安装包
- 配置文件修改（vi 编辑、文件权限）
- 环境变量配置
- 服务启动（systemctl/start-all.sh）
- 进程检查（jps）
- 端口监听检查（netstat）
- Web UI 访问提示

### Step 4: 生成日志文件

为每个截图点生成模拟日志，写入 txt 文件。默认直接写终端原文，不加人为说明标题，不加 `[1] 步骤名` 这类非终端内容。

```text
[root@node ~]# command
Output line 1
Output line 2
...
[root@node ~]#
```

## 日志格式规范

### 真实性硬约束

1. 一个文件默认只对应一个终端会话。
2. 一个本地检测命令只在当前主机执行，不要在同一张图里无理由切换到第二台、第三台主机。
3. 如果使用 `ssh node2` 进入远端，`exit` 之后提示符必须回到发起主机。
4. Windows `cmd` 或 PowerShell 的当前目录必须连续，不能无故从 `C:\Windows\System32>` 跳到 `C:\Users\...>`。
5. 命令、路径、端口、版本号、主机名必须彼此兼容，不能只借模板中的表面字样。
6. 结尾提示符要与最后一个真实会话状态一致，不要机械补成“最后出现过的主机”。
7. 不要把解释性标题、编号分隔线、伪 UI 文案混进终端正文。

详细规则和反例见 `references/realism_rules.md`。

### 模拟真实细节

1. **提示符**：使用真实的主机名和用户，如 `root@lml01`
2. **时间戳**：只在真实命令通常会出现时加入
3. **警告信息**：加入组件真实可能出现的非致命警告，不滥造
4. **进度条**：只给 `wget`、`rz`、任务执行等常见场景加进度
5. **命令链路**：让前后命令能互相解释，例如先改 hosts，再做 ping；先启动服务，再查端口

### 大数据组件特定模式

#### Hadoop 安装
- NameNode 格式化确认交互
- jps 进程检查输出
- HDFS 状态查询

#### Hive 安装
- Metastore 初始化日志
- Beeline 连接输出
- 建表测试查询

#### Spark 安装
- Master/Worker 启动日志
- Spark-submit 示例运行

#### Kafka 安装
- Zookeeper 连接状态
- Topic 创建输出
- Producer/Consumer 测试

## 资源参考

### templates/ - 日志模板

存放各类组件的日志模板，使用时只借结构，不要原样照抄：
- `templates/hadoop_install.md` - Hadoop 安装日志模板
- `templates/hive_install.md` - Hive 安装日志模板
- `templates/spark_install.md` - Spark 安装日志模板
- `templates/kafka_install.md` - Kafka 安装日志模板

### references/ - 组件安装参考

各组件的真实安装步骤参考：
- `references/hadoop_steps.md` - Hadoop 安装步骤要点
- `references/hive_steps.md` - Hive 安装步骤要点
- `references/common_commands.md` - 常用命令及其输出
- `references/realism_rules.md` - 真实性规则、多节点目录规范、常见反例

## 使用示例

**用户请求**："帮我生成一个 Hadoop 3.3.5 单机安装的日志"

**处理流程**：
1. 确定截图点：环境检查 → 解压 → 配置 → 格式化 → 启动 → 验证
2. 为每个点生成日志
3. 输出到 `hadoop_install_log.txt`

**用户请求**："我需要一个 Kafka 集群安装的日志，3 个节点"

**处理流程**：
1. 先建立按节点拆分的目录，例如 `fake/kafka01`、`fake/kafka02`、`fake/kafka03`
2. 将每个节点的本地检测命令分别写到各自目录
3. 仅把跨节点会话保留在发起节点目录中
4. 再补充需要的节点间通信日志
