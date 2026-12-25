# Breeze 1.2.2

下载：[Breeze-1.2.2.zip](https://github.com/Caesar1486/Breeze/releases/latest)

适用核心：Nukkit-MOT 2026-12-25 快照（api 1.0.0 / 1.0.9 / 1.0.13 / 1.0.14 / 1.0.15）

## 功能
- 定时扫描 + 事件双模式清理掉落物
- 白名单永久保留、黑名单生成即清、世界过滤、清理前广播

## 命令
| 命令 | 说明 |
|---|---|
| `/breeze clean` | 立即清理一次 |
| `/breeze toggle` | 开关自动清理 |
| `/breeze reload` | 重载配置 |
| `/breeze status` | 查看状态 |

权限：`breeze.admin`（默认 OP）

## 配置
`enable`、`interval-seconds`（默认 120）、`broadcast`、`announce`、`whitelist`、`blacklist`、`worlds`

## 安装
1. 把 `Breeze-1.2.2.jar` 放进 `plugins/`
2. 重启，日志出现 `Enabling Breeze v1.2.2`
3. 配置白/黑名单与间隔后重启

## 更新记录

### 1.2.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git-9f7f41f），重新编译并通过服务端启动验证

### 1.2.1
1. 修复原版逻辑错误：此前只有黑名单物品会被清，普通掉落物永远不会被定时扫描清掉
2. 拆成两套判断：**白名单=永远保留**、**黑名单=生成时立刻清**、两者都不在=等定时扫描清理
3. 修正调度参数与计数器同名导致的编译错误
4. 带自定义名称的物品默认保留（`keep-renamed-items: true`），不再误清玩家重命名的贵重物品
5. `worlds` 留空时启动会给出明确警告，避免无意清全服

## 已知限制
- 以实体为单位清理，重要物品请加入白名单
- 定时清理只处理“既不在白名单也不在黑名单”的掉落物
