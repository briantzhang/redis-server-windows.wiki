# Redis for Windows

以 [tporadowski/redis](https://github.com/tporadowski/redis) 的 `v5.0.14.1`（提交 `ec77f72dc`）为底座的 Windows x64 单机版，选择性回移 Redis 6.0–7.2 的单机命令。二进制包在 [Releases](https://github.com/briantzhang/redis-server-windows/releases)。

它不是 Redis 官方 6、7 或 8 发行版。`redis-server --version` 报告的版本号形如 `v=5.0.14.1-bp20`，其中的后缀是这个仓库自己的提交。

## 当前版本

| 项 | 值 |
| --- | --- |
| 最新发布 | [v5.0.14.1-bp20-r1](https://github.com/briantzhang/redis-server-windows/releases/tag/v5.0.14.1-bp20-r1) |
| 平台 | Windows x64，单机，非集群，默认只监听 127.0.0.1，不开防火墙 |
| 代码分支 | `backport/5.0.14.1` |
| 许可证 | BSD 三条款，见仓库根目录的 `COPYING`；源文件头部保留原著作权声明，hiredis、jemalloc、lua 各自携带自己的许可证 |

## 本 Wiki

- [一分钟跑起来](https://github.com/briantzhang/redis-server-windows/wiki/一分钟跑起来)
- [回移了什么](https://github.com/briantzhang/redis-server-windows/wiki/回移了什么)
- [不在这个版本里](https://github.com/briantzhang/redis-server-windows/wiki/不在这个版本里)
- [版本沿革](https://github.com/briantzhang/redis-server-windows/wiki/版本沿革)
