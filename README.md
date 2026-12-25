# Breeze

掉落物扫地机：定时扫描 + 事件双模式清理，专治长期开服后掉落物堆成山、TPS 往下掉。

物品判断按顺序走三条：在白名单 → 永远保留；在黑名单 → 一生成就清；都不在 → 等定时扫描清理。定时清理前会提前广播倒计时（默认 30 秒），给玩家时间捡东西。带自定义名称的物品默认保留，不误清玩家重命名过的贵重物品。`worlds` 留空表示清理所有世界，启动时会给一条警告。

## English

**Breeze — a dropped-item sweeper for Nukkit-MOT.**

Three rules in order: whitelist items are always kept, blacklist items are removed the moment they spawn, everything else waits for the periodic sweep. A countdown broadcast runs before each sweep, and renamed items are kept by default. An empty `worlds` list means every world (with a startup warning).

[![Release](https://img.shields.io/github/v/release/Caesar1486/Breeze)](https://github.com/Caesar1486/Breeze/releases)
![Nukkit-MOT](https://img.shields.io/badge/Nukkit--MOT-2026--12--25%20snapshot-blue)
![Java](https://img.shields.io/badge/Java-17%2B-orange)

## 安装

1. 把 `Breeze-1.2.2.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling Breeze v1.2.2`
3. 按需改 `plugins/Breeze/config.yml`（白/黑名单、间隔、世界），改完重启

Linux 服务端一条命令：

```bash
cd /path/to/server && curl -fL -o /tmp/Breeze.zip https://github.com/Caesar1486/Breeze/releases/latest/download/Breeze-1.2.2.zip && unzip -o /tmp/Breeze.zip '*.jar' -d plugins/ && rm /tmp/Breeze.zip
```

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Nukkit-MOT（2026-12-25 快照实测，git 9f7f41f） |
| plugin api | 1.0.0 / 1.0.9 / 1.0.13 / 1.0.14 / 1.0.15 |
| Java | 17+ |
| 前置 | 无 |

## 命令

| 命令 | 说明 |
| --- | --- |
| `/breeze clean` | 立即清理一轮（带提前提示） |
| `/breeze toggle` | 开关自动清理 |
| `/breeze reload` | 重载配置 |
| `/breeze status` | 查看开关、间隔、世界等状态 |

权限 `breeze.admin`（默认 OP）。

## 配置

文件在 `plugins/Breeze/config.yml`。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `enable` | `true` | 总开关 |
| `interval-seconds` | `120` | 自动清理间隔（秒） |
| `broadcast` | `true` | 清理后是否全服广播结果 |
| `announce.enabled` | `true` | 清理前是否提前提示 |
| `announce.seconds` | `30` | 提前多少秒提示 |
| `announce.message` | 见配置 | 提示文本，`{seconds}` 自动替换 |
| `whitelist` | 钻石 / 铁锭 / 金锭 / 绿宝石 | 永远保留的物品，`ID` 或 `ID:数据值` |
| `blacklist` | 腐肉 | 一生成就清的物品 |
| `worlds` | `[]` | 生效世界，留空 = 全部 |
| `keep-renamed-items` | `true` | 带自定义名称的物品保留 |

## 更新记录

### 1.2.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git 9f7f41f），重新编译并实测启动

### 1.2.1
1. 修复只有黑名单物品会被清、普通掉落物永远等不到定时扫描的问题
2. 白名单 = 永远保留，黑名单 = 生成即清，其余等定时扫描
3. 带自定义名称的物品默认保留（`keep-renamed-items`）
4. `worlds` 留空时启动给出明确警告

## 已知限制

- 以实体为单位清理，重要物品请加白名单
- 定时清理只处理既不在白名单也不在黑名单里的掉落物
- 物品 ID 按旧版数字 ID 识别，填错只会不生效，不会误清

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。