# DNF 服务：集成 DNF 服务器管理平台

本仓库 fork 自 [1995chen/dnf](https://github.com/1995chen/dnf)。原项目将 DNF 服务、数据库及初始化脚本整合进 Docker，支持通过环境变量快速部署；感谢原作者及相关项目为服务容器化所做的工作。本仓库在此基础上集成了 Web 管理平台，提供一套可通过图形界面管理的 DNF 服务端。

这里把游戏服务简称为**服务**，把 DNF 服务器管理平台简称为**平台**。集成镜像包含服务、数据库、Java 运行环境和平台，一个容器即可启动整套服务。

## 相关项目

- [原项目：1995chen/dnf](https://github.com/1995chen/dnf)：本仓库的上游项目。
- [DNF 服务器管理平台：dnf-server-public](https://github.com/onlyGuo/dnf-server-public)：开放的 Web 后台，可独立部署，也可与服务部署在同一宿主机或容器。
- [DNFLogin 登录器](https://github.com/onlyGuo/DNFLogin)：配套登录器，使用平台提供的登录、配置和版本更新接口。
- [PVF/NPK 解析器](https://github.com/onlyGuo/dnf_parser)：平台用于解析游戏资源的项目。

## 更新进度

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
