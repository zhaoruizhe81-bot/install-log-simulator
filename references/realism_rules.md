# 真实性规则

## 目标

让安装日志和截图素材看起来像真实终端会话，而不是把多个片段拼接出来的“伪执行结果”。

## 一文件一会话

- 默认把一个 `txt` 看作一个终端会话。
- 默认把一个本地检测命令限制在一个节点上。
- 只有发起机视角的跨节点操作才允许在一个文件里出现多个主机提示符，例如：
  - `ssh node2`
  - `scp`
  - `start-dfs.sh`
  - `xsync`

## 多节点目录规范

多台虚机必须按节点分目录。优先使用真实节点名，也允许用户自定义如 `one/two/three`。

推荐：

```text
fake/
├── lml01/
│   ├── 01_ip_addr.txt
│   ├── 02_route_n.txt
│   └── 03_hostnamectl.txt
├── lml02/
│   ├── 01_ip_addr.txt
│   ├── 02_route_n.txt
│   └── 03_hostnamectl.txt
└── lml03/
    ├── 01_ip_addr.txt
    ├── 02_route_n.txt
    └── 03_hostnamectl.txt
```

不要使用这种会误导截图的结构：

```text
fake/
└── 01_ip_addr.txt
```

因为这种单文件很容易被写成三台机器本地命令的拼接图。

## 提示符一致性

- `ssh node2` 后进入 `node2`
- `exit` 后回到发起主机
- 文件最后的提示符必须是当前真实停留的主机
- Windows 命令行路径必须连续，除非中间真的执行了 `cd`

## 常见反例

### 反例 1：本地命令拼接三台机器

```text
[root@node1 ~]# ip addr show ens33
...
[root@node2 ~]# ip addr show ens33
...
[root@node3 ~]# ip addr show ens33
...
```

问题：这不是一台终端里自然发生的本地检查，应拆成三个文件。

### 反例 2：退出 SSH 后仍停留在远端主机

```text
[root@node1 ~]# ssh node3
[root@node3 ~]# exit
logout
Connection to node3 closed.
[root@node3 ~]#
```

问题：最后一行应回到 `node1`。

### 反例 3：Windows 路径无故跳变

```text
C:\Windows\System32>type hosts
...
C:\Users\Administrator>
```

问题：没有 `cd`，路径不应改变。

## 生成时的检查清单

- 检查每个文件是否只服务于一个节点视角
- 检查所有提示符是否和会话流转一致
- 检查命令输出是否和主机名、IP、端口、版本号兼容
- 检查终端正文中没有人为标题、编号分隔线、说明文案
- 检查多节点素材是否已经按节点落到不同目录
