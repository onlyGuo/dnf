# DNF 服务：集成 DNF 服务器管理平台

本仓库 fork 自 [1995chen/dnf](https://github.com/1995chen/dnf)。原项目将 DNF 服务、数据库及初始化脚本整合进 Docker，支持通过环境变量快速部署；感谢原作者及相关项目为服务容器化所做的工作。本仓库在此基础上集成了 Web 管理平台，提供一套可通过图形界面管理的 DNF 服务端。

这里把游戏服务简称为**服务**，把 DNF 服务器管理平台简称为**平台**。集成镜像包含服务、数据库、Java 运行环境和平台，一个容器即可启动整套服务。

## 相关项目

- [原项目：1995chen/dnf](https://github.com/1995chen/dnf)：本仓库的上游项目。
- [DNF 服务器管理平台：dnf-server-public](https://github.com/onlyGuo/dnf-server-public)：开放的 Web 后台，可独立部署，也可与服务部署在同一宿主机或容器。
- [DNFLogin 登录器](https://github.com/onlyGuo/DNFLogin)：配套登录器，使用平台提供的登录、配置和版本更新接口。
- [PVF/NPK 解析器](https://github.com/onlyGuo/dnf_parser)：平台用于解析游戏资源的项目。

## 更新进度

### 2026-11-29 · 20261129-004824
- 修复 PVF 编辑器中 `物品组名 [item group name]` 选择后无法清除的问题。
- 发布镜像 `guoshengkai/dnf:20261129-004824` 与 `guoshengkai/dnf-server:20261129-004824`（及 `latest`）。

### 2026-11-29 · 20261129-001210
- **PVF 在线编辑改为 SSE 流式推送 + 异步频道重启**：保存与删除 PVF 物品不再阻塞等待频道重启，前端实时显示各阶段进度，服务端异步触发并校验频道重启状态。
- **修复 `PvfBinaryCodec` 重打包兼容性**：目录树改用无符号 32 位整数排序、新增条目使用与 `df_game_r` 一致的 DJB2 + NUL 路径哈希，并保留 `stringtable.bin` 与目录路径原始字节，解决新增/编辑装备后频道无法启动的问题。
- **补全消耗品属性词条与文档要求**：补齐属性抗性/独立/暴击率等 30 余项 `[stat change]` 词条及百分比格式解析，修正 HP/MP 回复默认值与 `[/custom animation]` 闭合顺序，并在快速开始中明确标注宿主机内存从 8G 起步。
- 发布镜像 `guoshengkai/dnf:20261129-001210` 与 `guoshengkai/dnf-server:20261129-001210`（及 `latest`）。

### 2026-11-28 · 20261128-215100
- 全面重构 PVF 编辑弹窗布局（分区卡片、固定顶部分页栏、3 列图标卡片、带标签两行技能规则卡片），并修复消耗品编辑识别及 `[hp recovery]`/`[mp recovery]`/`[stat change]` 参数顺序解析与列表行宽截断问题。
- 发布镜像 `guoshengkai/dnf:20261128-215100` 与 `guoshengkai/dnf-server:20261128-215100`（及 `latest`）。

### 2026-11-28 · 20261128-212630
- 修复 PVF 编辑器“武器动画”分页 `Variation [0, 1]` 排版挤压遮挡及“基础信息”冷却时间标签换行错位问题。
- 发布镜像 `guoshengkai/dnf:20261128-212630` 与 `guoshengkai/dnf-server:20261128-212630`（及 `latest`）。

### 2026-11-28 · 20261128-211930
- 全面优化 PVF 在线编辑器 UI 排版与细节：弹窗自适应视口宽度、说明文本换行可读化、`触发特效与技能` 卡片化排版避免换行错位、补全 `skill data up` 与 `creation rate` 中文词条说明并修复 `ResizeObserver` 控制台报错。
- 发布镜像 `guoshengkai/dnf:20261128-211930` 与 `guoshengkai/dnf-server:20261128-211930`（及 `latest`）。

### 2026-11-28 · 20261128-210450
- 修复技能 `[level property]` 三元组步长解析问题（每项为 `(标志位, 槽位号, 缩放系数)`，`i += 3`），彻底解决部分技能成长/静态数据槽位漏解析或错位的问题。
- 发布镜像 `guoshengkai/dnf:20261128-210450` 与 `guoshengkai/dnf-server:20261128-210450`（及 `latest`）。

### 2026-11-28 · 20261128-205315
- 完善全部职业技能成长与静态数据槽位适配：`parseLevelPropertySlots` 改为按 `<...>` 占位符逐一对齐（解决同行多占位符如 `A~B`、`A + B` 导致 429 个技能槽位错位的问题），完整覆盖 PVF 内全部带 `[level property]` 的技能脚本。
- 发布镜像 `guoshengkai/dnf:20261128-205315` 与 `guoshengkai/dnf-server:20261128-205315`（及 `latest`）。

### 2026-11-28 · 20261128-204610
- 完善 PVF 编辑器**技能静态/成长数据中文槽位适配**与**文本简体化**：
  - 技能效果增强（`[skill data up]`）现已从各技能 `.skl` 脚本自动解析 `[level property]` 描述，选择技能后槽位索引下拉框直接显示实际效果名称（如 `波动眼 · 天照冷却时间`、`小冰柱数量`、`持续时间` 等）。
  - 物品名称、说明与背景描述等 PVF 文本统一转为简体中文展示与编辑。
- 发布镜像 `guoshengkai/dnf:20261128-204610` 与 `guoshengkai/dnf-server:20261128-204610`（及 `latest`）。

### 2026-11-28 · 20261128-202910
- 修复 PVF 编辑器 `[skill data up]`（技能效果增强）的字段解析与显示 BUG：完整区分并下拉可选适用范围（地下城/全场景/PK场）、修改类型（冷却时间/MP消耗/技能成长数值/静态数值/无色消耗）、数据槽位索引及单位（% / +），解决同时存在冷却与耗蓝词条时显示一致及保存覆盖的问题。
- 发布镜像 `guoshengkai/dnf:20261128-202910` 与 `guoshengkai/dnf-server:20261128-202910`（及 `latest`）。

### 2026-11-28 · 20261128-202400
- 修复 PVF 技能目录与脚本的 `n_string.lst` 本地化字符串解析：各职业技能 ID 下拉列表及脚本中引用的技能名称现已正确解析为中文技能名称（如 `格挡` 等）。
- 发布镜像 `guoshengkai/dnf:20261128-202400` 与 `guoshengkai/dnf-server:20261128-202400`（及 `latest`）。

### 2026-11-28 · 20261128-201715
- **PVF 在线编辑器**进一步升级为全选项化与特效联动：
  - 武器类型（短剑/太刀/巨剑/光剑等全职业武器）、防具材质（布/皮/轻/重/板甲）与物品组名均改为下拉选择并自动联动对应参数与职业。
  - 新增**触发特效与技能**可视化配置：支持按职业联动选择技能中文名增减技能等级（`[skill levelup]`）与技能伤害/效果增强（`[skill data up]`），以及图形化配置攻击时、受击时、施放时、定时/每分钟触发的各类属性增益、白字附加伤害、黄字/暴伤、异常状态、回血回蓝与重置技能冷却等 `[if]/[then]` 特效。
- 发布镜像 `guoshengkai/dnf:20261128-201715` 与 `guoshengkai/dnf-server:20261128-201715`（及 `latest`）。

### 2026-11-28 · 20261128-201220
- 增强 **PVF 在线编辑器**：
  - 全部一级词条支持下拉可选并提供中文名称与参数说明，交易类型、职业、音效、异常状态、增益属性等均支持中文选项联动，并按武器/称号/防具/时装/消耗品/礼包/附魔自动推荐与联动对应表单。
  - 新增**复制物品**功能：支持在 PVF 列表一键复制现有物品，自动生成全新 ID 与脚本路径进行二次修改保存。
- 发布镜像 `guoshengkai/dnf:20261128-201220` 与 `guoshengkai/dnf-server:20261128-201220`（及 `latest`）。

### 2026-11-28 · 20261128-200304
- **PVF 管理**新增**在线图形化编辑与导出**功能：
  - 支持对 PVF 中的**装备（含武器、称号及全装备部位）**和**消耗品/可堆叠道具**进行可视化新增、编辑与删除，覆盖全面的一级词条（基础信息、图标与 `ImagePacks2` 在线可视化帧浏览挑选、武器多组图层动画 `[animation job]`/`[variation]`/`[layer variation]`/`[equipment ani script]`、称号自定义动画 `[custom animation]`、攻防/四维/速度/暴击/属强/异常抗性、消耗品回复与属性增益，以及完整一级词条高级编辑）。
  - 编辑保存后直接重打包 `Script.pvf` 并原子应用到服务端且重启活跃频道生效，同时支持在后台一键下载 `Script.pvf` 与 `ImagePacks2.zip`。
- 发布镜像 `guoshengkai/dnf:20261128-200304` 与 `guoshengkai/dnf-server:20261128-200304`（及 `latest`）。

### 2026-11-28 · 20261128-193711
- 角色“附加 Buff”新增**自定义 Buff**页：不依赖 PVF 消耗品，由游戏服务端直接计算——① **经验倍率**（×1.1～×50 任意倍率，地下城通关经验按倍率结算）；② **掉落品质（幸运点）**（按服务端幸运点档位 ×1.5/×2/×3/×4 提升稀有/传说掉落几率，持续时间内自动维持，到期恢复）。
- `mail_notify.so` 新增 `action=6`（自定义经验倍率/幸运点维持），均通过 `df_game_r` 函数指纹校验后才启用。
- 攻速/移速/施放速度/暴击等属性由客户端按自身 PVF 计算，服务端无法注入任意数值，仍只能使用 PVF 已有道具附加。
- 发布镜像 `guoshengkai/dnf:20261128-193711` 与 `guoshengkai/dnf-server:20261128-193711`（及 `latest`）。

### 2026-11-28 · 20261127-235931
- 完全重做后台左侧导航栏，改为浅色极简分层架构与分组直达菜单（支持收起图标 Tooltip 与左侧高亮指示条），并统一修复顶栏用户信息样式。
- 新增**服务器配置**页面与后端能力（`/api/v1/admin/server-config`），支持直接从 `df_game_r` 二进制读取与校验最高等级（默认 70 级，支持预设与 1~127 级自定义），修改后自动写入并重启运行中频道立即生效；同时在启动阶段自动校准持久化 `df_game_r` 并更新默认集成镜像的等级二进制为 70 级。
- 修复 `patch_monitor.py` 重复集成构建幂等性，并发布更新镜像 `guoshengkai/dnf:20261127-235931` 与 `guoshengkai/dnf-server:20261127-235931`（及 `latest`）。

### 2026-11-27 · 20261127-232622
- 新增**制裁管理**模块，支持统一检索与一键解除全库各类账号/角色/IP 封禁与交易限制（包括 `member_punish_info` `punish_type=11` 等导致的游戏中无法交易与无法删号问题），并在账号/角色管理页面提供快捷制裁与解封入口。
- 更新 32 位 `mail_notify.so`（新增 `action=5` 在线处罚同步），在角色或账号在线时直接刷新 `df_game_r` 内存中的 `CUser::TradePunishType` 状态或执行踢线，解除制裁无需重登即可生效。
- 全面升级后台管理系统与登录页 UI 视觉风格，并同步构建发布 `guoshengkai/dnf:20261127-232622` 与 `guoshengkai/dnf-server:20261127-232622`（及 `latest`）。

### 2026-11-27 · 20261127-230938

- 修复**自动清理任务**导致客户端崩溃及服务端 `0x192`（402）防外挂限制的问题：提交阶段改为直接调用 `CUser::quest_reward` 避开每秒 2 次的 `quest_action(0x24)` 频率校验；对无法通过常规交付结束的任务（如击杀/寻人/过图/前置条件类或背包已满）先通过 `quest_action(0x22)` 通知客户端释放活跃任务栏位，再标记完成并同步 QP/任务点数与清榜数据，避免服务端与客户端活跃任务栏位失步导致崩溃。
- 修复在线金币下发触发 `MakeItemPacket(2180)` 的异常：将 `CUser::SendUpdateItemList` 的 `space` 参数由 `3` 更正为 `0`（`INVEN_TYPE=1, slot=0`），正确向客户端同步金币数量变化。
- 优化自动清理任务材料下发逻辑：在同轮新接任务后扣减 `[depend give item]` 已发放的任务道具，避免任务栏背包被重复材料占满；同步更新 32 位在线组件 `mail_notify.so`。
- 一体化服务 `guoshengkai/dnf` 与独立平台 `guoshengkai/dnf-server` 已发布固定版本 `20261127-230938`，同步更新 `latest`。

### 2026-11-27 · 20261127-004303

- 角色管理新增**附加 Buff**（要求角色在线）：从已加载 PVF 的效果道具中解析可用 Buff，支持多选并自定义持续时间，直接写入在线角色状态并同步游戏客户端。
- 角色管理新增**自动清理任务**交互弹窗（要求角色在线）：仅处理普通任务和主线任务，每轮最多自动接取 20 个并直接下发所需物品/金币、自动完成与清榜同步，循环执行直到无剩余可接普通/主线任务，实时展示当前轮次、活跃任务与日志。
- 在线完成任务（`overTasks`）优化为：角色在线时直接下发收集物品和金币并刷新背包客户端，离线时保持邮件发送方式。
- 一体化服务 `guoshengkai/dnf` 和独立平台 `guoshengkai/dnf-server` 已发布固定版本 `20261127-004303`，同步更新 `latest`。

### 2026-11-05 · 文档维护

- 新增更新进度，补齐近期功能和镜像发布记录。后续每次提交同步追加对应记录。

### 2026-11-05 · 20261105-203131

- 集成平台支持在线完成任务。后台可将已接任务实时推进到可交付状态，玩家无需切换角色，已通过游戏内实测。
- 收集类任务继续通过邮件补发材料。执行前核对实时任务列表，任务状态变化时提示重试。
- 一体化服务和独立平台均已发布固定版本 `20261105-203131`，同步更新 `latest`。

### 2026-11-05 · 20261105-094955

- 集成在线邮件通知组件，后台发送邮件后，在线角色可立即收到新邮件通知，无需重新选择角色，已通过游戏内实测。
- 通知组件随已启用频道自动加载，无需指定加载频道，容器重启后自动恢复。
- 统一镜像名称。`guoshengkai/dnf` 提供完整一体化服务，`guoshengkai/dnf-server` 提供独立平台，两个项目的部署说明同步更新。

## 相对原项目的主要变化

- **统一管理入口**：平台提供账号、角色、邮件、物品、任务等 GM 运营功能，也能通过页面管理服务；日常操作不再依赖单独的本地 GM 工具。后台按账号角色控制权限，管理员也可以作为玩家登录游戏。
- **角色与背包**：编辑角色属性、浏览和修改背包及快捷栏，向角色发送邮件和物品；受支持的服务可向在线角色即时通知新邮件，无需重新选择角色。
- **频道运维**：新增、编辑、启用、停用和重启频道，无需为单个频道变更重启整个容器或重新运行整套服务。可选择游戏默认类型、地下城、交易、亡者峡谷、普通决斗场、自由决斗场和公平决斗场。页面显示频道进程内存及每频道约 1 GB 的预估。
- **动态地址**：默认通告地址和各频道地址均可配置固定 IPv4 或 DDNS。单频道地址改变时只重启该频道；默认地址改变涉及共用中继和 STUN，还会重新加载相关公共进程和已启用频道。
- **PVF 与资源**：在后台浏览 PVF 中的物品属性，上传自定义 PVF，或上传 `ImagePacks2` ZIP 更新物品图标。更换 PVF 后会重启运行中的频道。
- **登录器和客户端**：后台集中配置登录器标题、背景、整包地址与更新版本，以及客户端的服务器地址、等级上限、画质、自动拾取等选项，具体生效范围取决于配套客户端的实现。
- **数据库与密钥**：超管可浏览数据库、编辑数据并执行 SQL；也可上传匹配的公私钥对或重新生成密钥，并同步至服务。

平台与 DNFLogin 提供统一的管理和登录入口；使用平台管理不需要额外运行本地 GM 工具。

## 快速开始

> **系统要求**：宿主机**内存从 8G 起步**（单个游戏频道约占用 1 GB 内存，加上 MySQL、公共服务、PVF 解析缓存及 `--shm-size 8g` 共享内存需求，8 GB 以下内存易触发 OOM 或进程异常退出）。

在 Linux 宿主机安装 Docker 后，将以下地址和密码替换为自己的配置，然后运行：

```bash
mkdir -p /srv/dnf/data /srv/dnf/mysql /srv/dnf/log /srv/dnf/platform

docker run -d --name dnf --hostname dnf --restart unless-stopped \
  --network host --cap-add NET_ADMIN --shm-size 8g \
  -e DNF_HOST_NETWORK=true \
  -e PUBLIC_IP=服务器可访问的IPv4 \
  -e SERVER_GROUP=3 \
  -e SERVER_GROUP_DB=cain \
  -e OPEN_CHANNEL=11,52 \
  -e DNF_DB_ROOT_PASSWORD=替换数据库密码 \
  -e DNF_DB_GAME_PASSWORD=替换为8位密码 \
  -e WEB_USER=替换Supervisor用户名 \
  -e WEB_PASS=替换Supervisor密码 \
  -v /srv/dnf/data:/data \
  -v /srv/dnf/mysql:/var/lib/mysql \
  -v /srv/dnf/log:/home/neople/game/log \
  -v /srv/dnf/platform:/data/dnf-admin \
  guoshengkai/dnf:latest
```

`DNF_DB_GAME_PASSWORD` 需要 8 位。首次启动后访问 `http://服务器地址:8003/login`；没有超管时，已有的第一个账号会被设为超管，空账号库的第一个注册账号会成为超管。完成启动后，可在平台配置频道及 DDNS。

`/srv/dnf` 保存数据库、PVF、频道配置、密钥和日志，请按需备份。`OPEN_CHANNEL` 只在首次导入时使用，后续在平台管理频道。

## 端口

以下为默认的 3 区配置：

| 用途 | 端口 |
| --- | --- |
| 平台 | TCP 8003 |
| 游戏公共服务 | TCP/UDP 7001、7300；UDP 2311–2313 |
| 频道 11 | TCP 30011、UDP 31011 |
| 频道 52 | TCP 30052、UDP 31052 |

新增频道时，3 区的 TCP 端口为 `30000 + 频道号`，UDP 端口为 `31000 + 频道号`。例如 27 号频道使用 TCP 30027 和 UDP 31027；请在宿主机防火墙及云安全组中按需放行。

数据库兼容端口为 TCP 3000，是否对外开放请根据自己的环境配置防火墙。

## 功能预览

### 角色、背包和邮件

![角色管理](doc/platform-screenshots/role-management.png)

![角色背包与快捷栏](doc/platform-screenshots/inventory-management.png)

![发送邮件与选择物品](doc/platform-screenshots/mail-items.png)

### PVF 和频道

![PVF 管理](doc/platform-screenshots/pvf-management.png)

![频道管理](doc/platform-screenshots/channel-management.png)

### 登录器和客户端

![登录器配置](doc/platform-screenshots/launcher-settings.png)

![版本管理](doc/platform-screenshots/launcher-versions.png)

![客户端配置](doc/platform-screenshots/client-settings.png)

### 数据库管理

![数据库管理](doc/platform-screenshots/database-management.png)

## 镜像

| 镜像 | 内容 | 已发布架构 |
| --- | --- | --- |
| `guoshengkai/dnf:latest` | 服务、数据库与平台的一体化镜像 | `linux/amd64` |
| `guoshengkai/dnf-server:latest` | 独立平台镜像，需连接已有数据库 | `linux/amd64` |

```bash
docker pull guoshengkai/dnf:latest
```

镜像发布信息见 Docker Hub 的[一体化服务](https://hub.docker.com/r/guoshengkai/dnf)和[独立平台](https://hub.docker.com/r/guoshengkai/dnf-server)。

上面的启动示例在 Linux 宿主机使用 host 网络；独立部署平台的示例见[平台项目 README](https://github.com/onlyGuo/dnf-server-public)。宿主机网络使容器共享宿主机网络栈，不需要 `-p` 映射；端口直接占用宿主机端口。详见 [Docker host 网络文档](https://docs.docker.com/engine/network/drivers/host/)。

## 构建与其他资料

从服务项目构建集成镜像的操作、替换平台 JAR 和版本同步见[集成构建说明](build/Centos7-DNF/WEB_INTEGRATION.md)，更多服务管理细节见[服务集成说明](build/Centos7-DNF/web/integration/README.md)。原项目的[环境准备](doc/PrepareLinux.md)、[其他部署方式](doc/OtherDeploy.md)和[服务架构图](doc/ArchitectureDiagram.md)可供参考；其中旧版镜像示例不等同于本文的集成镜像。

上游相关社区项目：[XanderYe/dnf](https://github.com/XanderYe/dnf)、[llnut/dnf](https://github.com/llnut/dnf)。

从旧版升级时，如曾安装宿主机守护服务，需停用该服务并清理其遗留规则。

原项目声明该项目仅供学习使用。
