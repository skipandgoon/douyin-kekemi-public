# 克克咪 · 抖音直播监听与数据面板

**多直播间监听、弹幕公屏、在线观众、礼物统计、日榜周榜与主持管理。**

克克咪（Kekemi）是一个可自行部署的 Douyin Live Dashboard。输入抖音号、直播间链接或用户主页链接，在同一个网页里查看直播互动、在线名单、麦位和礼物数据。数据按直播间隔离，支持成员、管理员和超级管理员分工使用。

[English](README.en.md) · [完整功能](docs/FEATURES.md) · [配置与部署](docs/DEPLOYMENT.md) · [隐私与数据](docs/PRIVACY.md) · [更新记录](CHANGELOG.md)

## 本仓库：fork 说明

- **上游**：[kkray983681062-bit/douyin-kekemi-public](https://github.com/kkray983681062-bit/douyin-kekemi-public)（本 fork 基于 commit `1d40965`）
- **本仓库**：[skipandgoon/douyin-kekemi-public](https://github.com/skipandgoon/douyin-kekemi-public)

在 NAS 上实际跑了一段时间之后按使用需要补的改动，都是自用向的小功能，不改上游的数据结构和既有接口语义。

| # | 改动 | 说明 |
| --- | --- | --- |
| 1 | 抖音官方在线人数 | 解析 `WebcastRoomStatsMessage` / `WebcastRoomUserSeqMessage`，在线名单上方显示「抖音显示在线 N 人 · 本场累计观看 X万+」。原「当前在线 N 人」易误读，改成「在线名单 N 人」（该接口固定只返回 100 条、不能翻页） |
| 2 | 默认视图「全部」 | 进入页面默认落在 📋全部，而不是 🎯神秘人；停止监听后按当前视图重渲染（原来写死跳回神秘人） |
| 3 | ttwid 自动续期 | ttwid 约 1 小时过期，过期后 `profile/other` 返回 HTTP 200 + 空 body，自动监听会**静默**失效（不报错、不打日志）。改为 30 分钟 TTL 自动续期 + 空响应刷新重试一次 |
| 4 | 默认监控名单网页可配 | 页头新增 `⚙ 默认监控`，对应 `GET/POST /api/default_watch`；名单存 `data/default_watch.json`，**保存后以文件为准**（含保存成空名单），没保存过才读环境变量 `DEFAULT_WATCH_IDS`；保存即触发一轮 `auto_watch_tick()`，从名单里删掉的号不会掐断正在监听的厅 |
| 5 | 榜单导出 Excel | 日榜 / 周榜页右上角「📥 导出 Excel」，`GET /api/export/ranks/<room_id>?scope=daily`，周榜另带 `scope=weekly&week_start=<时间戳>`；openpyxl 生成 3 个 sheet：说明 / 游客榜 / 主持榜 |
| 6 | 日间模式 | 页头 ☀️ / 🌙 切换，主题记在 `localStorage`；样式全部走 `html[data-theme="light"]` 覆盖，不进深色主题的规则 |
| 7 | Unicode 数学字母符号 | 抖音昵称里大量 𝑇 / 𝒞 这类字符：搜索筛选按 NFKC 归一；字体栈加数学字体兜底，避免渲染成方块；**导出 Excel 一律原样保留，不做替换** |

涉及文件：`web_listener.py`、`static/app.js`、`templates/index.html`、`static/style.css`，以及 `kekemi_auth/web.py`（仅把 `POST /api/default_watch` 归到管理员级改动）。

> 说明：`data/default_watch.json` 与 `mystery_history.db` 同目录（都在 `data` 卷里），重建容器不会丢。

## 现有功能

| 模块 | 能做什么 |
| --- | --- |
| 多直播间监听 | 输入抖音号、主页链接或直播间链接；默认同时监听 10 个房间，上限可配置；按房间切换数据 |
| 自动监听 | 用环境变量设置常驻房间，轮询开播状态；下播后等待下一场；另支持临时房间 |
| 在线观众与麦位 | 展示接口可获取的在线观众、麦上主持和本轮上麦票数，结合本厅当日累计票数展示 |
| 神秘人 / 匿名用户 | 展示当前在厅的匿名用户；依据可用标识与已有身份记录匹配，可解析时补充昵称和公开资料；证据不足时保持匿名 |
| 弹幕公屏 | 展示文字聊天、送礼人、礼物及可确定的收礼主持；不展示进场刷屏；支持去重、翻看冻结与新消息提示 |
| 日榜 | 按北京时间统计本厅当日游客送出票数、主持收到票数；默认展示前 20 名，可展开 |
| 主持周榜 / 游客周榜 | 按房间查看周榜、可用历史时段及明细；同一已匹配身份的不同标识合并统计 |
| 榜单导出 | 日榜 / 周榜一键导出 Excel：说明 / 游客榜 / 主持榜 三个 sheet（本 fork 新增） |
| 日间模式 | 页头一键切换日间 / 夜间配色（本 fork 新增） |
| 礼物库 | 搜索礼物、查看价格来源和未定价名称；维护礼物及皮肤名称对应单价，保留修改历史 |
| 礼物归属修正 | 按送礼人或收礼主持搜索，修正归属及备注；保留原始互动记录 |
| 主持文字静默提醒 | 按厅订阅、铃铛面板、未读计数及浏览器通知；默认 15 分钟无文字发言提醒，按 2 小时档计数并形成聊天快照 |
| 账号与权限 | 邀请码注册、管理员审核、登录、密码找回；暂停 / 恢复账号、角色管理、强制下线及受限删除 |
| 用户备注 | 超级管理员可管理账号备注；备注不向普通成员公开 |
| 性能与运维 | SSE、增量拉取、gzip、ETag / 304、短时缓存、后台标签页暂停常规轮询；健康检查与版本指纹 |

**静默提醒依据公屏文字消息，不采集或分析麦克风音频，不能据此认定主持没有说话。**

### 权限分工

| 角色 | 主要权限 |
| --- | --- |
| 已审核成员 | 查看允许访问的直播间、神秘人、在线名单、公屏和日榜 |
| 管理员 | 成员能力，以及周榜、礼物库、归属修正、静默提醒和账号审核管理 |
| 超级管理员 | 管理员能力，以及解析 / 启动 / 停止监听、临时房间、角色调整、强制下线、账号删除和私人备注 |

权限由后端检查。正式部署启用登录；本地免登录模式仅用于开发。

## 快速开始

需要 Python 3.10+、Node.js 20+ 和本人有权使用的抖音网页 Cookie。

```bash
git clone https://github.com/skipandgoon/douyin-kekemi-public.git
cd douyin-kekemi-public
python -m venv .venv
```

Windows PowerShell：

```powershell
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
```

macOS / Linux：

```bash
source .venv/bin/activate
cp .env.example .env
```

安装依赖：

```bash
pip install -r requirements.txt
npm ci
```

在本机 `.env` 中填写配置：

```dotenv
APP_ENV=development
AUTH_REQUIRED=0
DY_COOKIES=在本机填写抖音主站Cookie
DY_LIVE_COOKIES=在本机填写抖音直播Cookie
MAX_ROOMS=10
PORT=5000
DEFAULT_WATCH_IDS=
SQLITE_DB_PATH=
```

运行 `python web_listener.py`，访问 [本地页面](http://127.0.0.1:5000)。需要常驻监听时，在 `DEFAULT_WATCH_IDS` 填入自己有权访问的抖音号，多个账号用英文逗号分隔。

仓库不提供真实账号清单、Cookie 或线上演示地址。生产环境使用 [Docker / Railway 部署说明](docs/DEPLOYMENT.md)；不想自己构建的话，[Releases](https://github.com/skipandgoon/douyin-kekemi-public/releases) 里附了现成的镜像包（`docker load` 即可）。仓库已有 Supabase 账号表迁移文件，部署者需自行配置数据库并初始化首位管理员。

## 工作方式

```text
抖音直播间与当前在线接口
          │ WebSocket / HTTP
          ▼
     Python + Flask
          ├── 在线观众、麦位与身份记录
          ├── 聊天与礼物 → SQLite → 日榜 / 周榜
          ├── 文字静默检查 → 提醒与聊天快照
          └── SSE + 增量查询 → 浏览器数据面板

Supabase Auth / PostgreSQL → 注册、审核、角色与会话
```

普通观众聊天通过公屏约 3 秒增量拉取补齐；神秘人等相关事件仍通过 SSE 推送。并非所有事件都逐条即时推送。

## 统计口径

- 榜单统计本工具**实际监听并捕获**、数量和单价可核算的礼物；不是完整平台历史流水，也不是结算收入。
- 价格或数量不明确时保留“未知”，不强行估算票数。
- 日榜采用北京时间；“本轮上麦票数”和“本厅当日累计票数”分别展示。
- 当前在线名单受上游接口可用性影响，不等于完整观众历史。
- 聊天、礼物明细及普通用户资料默认保留 7 天；身份档案、部分归档和静默快照另有保留规则，见[隐私说明](docs/PRIVACY.md)。

## 项目结构

```text
web_listener.py          Flask、房间监听、API 与事件推送
online_audience.py       在线观众和麦位
identity_registry.py     身份标识关联与匿名别名
gift_analytics.py        礼物数量和票数计算
gift_catalog.py          礼物、名称定价和修改历史
leaderboards.py          日榜、周榜、礼物归属
mic_silence.py           文字静默状态、告警与快照
kekemi_auth/             注册、登录、审核和权限
user_notes.py            超级管理员账号备注
templates/ + static/     页面、交互、样式和资源
builder/ + dy_apis/      抖音请求、协议和接口封装
scripts/                管理员初始化、部署版本核对
supabase/migrations/     账号系统数据库定义
tests/                  Python 与 JavaScript 回归测试
docs/                   功能、部署与隐私说明
```

## 测试与维护

```bash
pip install -r requirements-dev.txt
python -m pytest tests -q
node --test tests/*.test.js
```

测试应使用虚构 Cookie、空的 `DEFAULT_WATCH_IDS` 和临时 SQLite 路径。测试通过不代表当前抖音接口、生产部署或真实直播间已验证。

Cookie 会过期，抖音接口、消息结构与风控策略也可能变化。仅处理自己有权访问的数据；发布问题报告前清除 Cookie、账号标识、聊天内容和部署信息。

## 检索关键词

中文：克克咪、抖音直播监听、抖音弹幕采集、直播公屏、在线观众、连麦主持、礼物统计、礼物库、日榜、周榜、匿名用户、神秘人、主持文字静默提醒、直播数据面板。

English: Douyin live dashboard, livestream monitoring, live chat, danmaku, audience analytics, gift analytics, leaderboards, multi-room monitoring, Python, Flask, SQLite, WebSocket, Server-Sent Events, Supabase, Railway.
