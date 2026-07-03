# Install Log Simulator

> 一个 [Claude Code Skill](https://docs.claude.com/en/docs/claude-code/skills)，模拟大数据组件（Hadoop、Hive、Spark、Kafka、Flink、HBase、Redis 等）的安装过程，生成可用于报告截图的真实终端日志与素材。

## 适用场景

- 大数据组件安装演示、实训报告编写
- 考试/作业截图素材生成
- 单机、伪分布式、多节点集群安装日志模拟

## 核心约束

1. **真实性**：命令与输出必须像真实终端会话，不能拼接成“看起来像执行过”的文本。
2. **节点隔离**：多台虚机场景必须按节点拆开存放 —— 一个文件只表示一个节点上的一个终端会话；跨节点操作（`ssh`、`scp`、`start-dfs.sh`）才保留在发起节点目录中。

推荐的多节点目录结构：

```text
fake/
├── lml01/
│   ├── 01_ip_addr.txt
│   └── 02_hostnamectl.txt
├── lml02/
└── lml03/
```

## 工作流程

1. **分析安装需求** —— 组件类型、版本、安装方式、环境、节点范围（多节点时先列出每个节点的主机名/IP/角色）
2. **确定输出结构** —— 单机直接输出到一个目录；多节点先规划按节点拆分的目录
3. **确定截图点** —— 环境检查、解压安装包、配置文件修改、服务启动、进程/端口检查、Web UI 等
4. **生成日志文件** —— 直接写终端原文，不加人为标题或编号分隔线

## 目录结构

```text
install-log-simulator/
├── SKILL.md                 # Skill 定义与工作流
├── README.md
├── LICENSE
├── templates/               # 各组件日志模板（借结构，不照抄）
│   ├── hadoop_install.md
│   ├── hive_install.md
│   ├── spark_install.md
│   └── kafka_install.md
└── references/              # 各组件安装步骤参考
    ├── hadoop_steps.md
    ├── hive_steps.md
    ├── common_commands.md
    └── realism_rules.md     # 真实性规则、多节点目录规范、反例
```

## 使用示例

**单机**：「帮我生成一个 Hadoop 3.3.5 单机安装的日志」
→ 环境检查 → 解压 → 配置 → 格式化 → 启动 → 验证，逐个截图点生成日志。

**集群**：「我需要一个 Kafka 集群安装的日志，3 个节点」
→ 先建 `fake/kafka01`、`fake/kafka02`、`fake/kafka03`，本地检测命令分别写到各自目录，跨节点会话保留在发起节点。

## 安装

将本目录放入 Claude Code 的 skills 目录即可（如 `~/.claude/skills/install-log-simulator/`），Claude Code 会自动识别 `SKILL.md`。

## License

[MIT](./LICENSE)
