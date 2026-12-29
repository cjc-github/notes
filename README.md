# OpenCode Desktop 额度与费用插件安装文档

> 记录在本机 OpenCode Desktop 中安装、启用并验证两个插件的过程与效果截图。
>
> - 文档日期：2026-12-29
> - 适用环境：Windows / OpenCode Desktop 2.6.7
> - 项目目录：`C:\Users\Administrator\Documents\默认项目`

---

## 1. 安装结果总览

本次共安装两个插件：

| 插件 | 版本 | 主要作用 | 在 Desktop 中的入口 |
|---|---|---|---|
| **opencode-quota-gui** | 1.5.1 | 查看各 provider 的**额度 / 余额 / 套餐窗口**及 API 等价用量分析 | 标题栏 Quota 胶囊、`Quota & Usage` 侧边面板、设置中的 `Quota & Analytics` |
| **opencode-usage-insights** | 0.7.1 | 查看**当前会话 / 每一轮的消耗与速度**，并为 OpenCode Go 补回 `≈` 标价估算 | 标题栏费用徽章、`Turns insights`、`Usage insights` 面板 |

一句话区分：

- **还剩多少额度、额度什么时候重置** → 看 `opencode-quota-gui` 的 **Quota & Usage**。
- **这次对话 / 这一轮花了多少、用了多少 token、缓存命中多少** → 看 `opencode-usage-insights`。

两个插件的 GUI 已在本机 Desktop 中正常加载，截图见第 4 节。

---

## 2. 安装环境与注意事项

| 项目 | 值 |
|---|---|
| OpenCode Desktop 版本 | 2.6.7 |
| Desktop 自带 CLI | `%LOCALAPPDATA%\Programs\ai.opencode.desktop\opencode-cli.exe`（`opencode v2.6.7`） |
| 全局配置 | `C:\Users\Administrator\.config\opencode\opencode.json` |
| PATH 中的 `opencode` | 1.19.6（V1 版本，**不要**用它安装 Desktop 插件） |
| 插件缓存目录 | `%USERPROFILE%\.cache\opencode\npm\` |

> **重要**：这台机器 PATH 里的 `opencode` 还是 V1 的 1.19.6，没有 V2 的 `plugin add` 子命令；安装/管理 Desktop 插件必须使用 Desktop 自带的 `opencode-cli.exe`，或者在 Desktop 的 **Settings → Extensions → Plugins** 里操作。

版本要求：

- `opencode-quota-gui@1.5.1`：要求 OpenCode / Desktop `>= 2.6.4 < 3`，Node.js `22.13+` 或 `23.4+`；仅支持 Desktop，无 TUI 界面。
- `opencode-usage-insights@0.7.1`：要求 OpenCode `>= 2.6.3`；同时提供 Desktop GUI 与 TUI 部分。

本机 Desktop 2.6.7 满足两者要求。

---

## 3. 安装步骤与验证

### 3.1 安装命令（PowerShell）

```powershell
$cli = "$env:LOCALAPPDATA\Programs\ai.opencode.desktop\opencode-cli.exe"

# 1) 额度面板
& $cli plugin add opencode-quota-gui

# 2) 会话 / 每轮费用与用量
& $cli plugin add opencode-usage-insights

# 3) 查看已安装插件
& $cli plugin list
```

如果通过 npm / 终端已安装 V2 的 `opencode` 命令，也可以直接运行：

```powershell
opencode plugin add opencode-quota-gui
opencode plugin add opencode-usage-insights
```

### 3.2 安装后的配置

`C:\Users\Administrator\.config\opencode\opencode.json` 的 `plugins` 数组已写入两个包名：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-quota-gui",
    "opencode-usage-insights"
  ]
}
```

> 这里只展示 `plugins` 片段，原配置中的 `provider` 等其它字段保持不变。

### 3.3 验证结果

`plugin list` 的实际输出：

```text
ID                  VERSION  SOURCE
opencode-quota-gui  1.5.1    opencode-quota-gui
usage-insights      0.7.1    opencode-usage-insights
```

同时确认：

- 服务端日志中出现两个插件的 `loading plugin` 记录，无加载报错。
- Desktop 的插件信任表中已有 `opencode-quota-gui` 与 `usage-insights` 两条记录。
- 设置页侧边栏中出现 **Quota & Analytics** 与 **Usage insights** 两个插件设置入口（见「图 8」）。

### 3.4 安装后的首次加载

- Desktop 首次加载第三方 GUI 插件时会要求确认/信任；本机已确认，因此截图中直接可用。
- 若没有弹出确认或面板没出现：打开 **Settings → Extensions → Plugins**，点 **Reload**，或重新打开 Desktop 窗口。
- 如果安装时遇到类似 `PermissionDenied: FileSystem.rename ...\.staging-...` 的报错，通常是插件缓存目录被占用/临时文件残留；结束占用后重试安装即可（安装失败不会修改 `plugins` 配置）。

### 3.5 更新与卸载

```powershell
$cli = "$env:LOCALAPPDATA\Programs\ai.opencode.desktop\opencode-cli.exe"

# 检查 / 更新
& $cli plugin check
& $cli plugin update

# 卸载
& $cli plugin remove opencode-quota-gui
& $cli plugin remove opencode-usage-insights
```

只想关闭某个插件的桌面界面而不卸载：**Settings → Extensions → Plugins** 中关闭对应开关。

---

## 4. 安装后的效果截图

> 截图均为本机 OpenCode Desktop 2.6.7 实际界面截取。截图中的金额、token 数为当时会话的瞬时值，仅作示例；对话区域中出现的递归截图是本次文档采集过程留下的真实会话内容。
>
> 截图已对远程桌面悬浮窗等无关元素做了遮盖处理。

### 图 1 会话主界面：标题栏同时出现两个插件的入口

![会话主界面：标题栏插件入口](images/01-session-header.png)

顶部标题栏右侧：

- **① Quota 胶囊（opencode-quota-gui）**：两个绿色圆环，表示当前已连接 provider 的额度概览，点击可打开 `Quota & Usage` 面板。
- **② 费用估算徽章（opencode-usage-insights）**：`≈ $0.0824`，表示当前会话累计消耗的标价估算；点击即可打开 `Turns insights`。
- 中间还可见 Desktop 自带的上下文使用量 `200k` 等图标。

### 图 2 标题栏局部放大

![标题栏局部放大](images/02-header-detail.png)

- 左侧橙色框：`opencode-quota-gui` 的两个 Quota 胶囊（圆环右上角红点表示该 provider 有额度提醒）。
- 右侧青色框：`opencode-usage-insights` 的费用徽章，`≈` 表示这是按模型标价折算的估算值。

### 图 3 opencode-quota-gui 的 `Quota & Usage` 侧边面板

![Quota & Usage 面板](images/03-quota-gui-panel.png)

- 打开方式：命令面板 `Ctrl+K` → **Open dashboard panel**，或点击标题栏的绿色 Quota 胶囊，或使用 `/quota`。
- 截图显示 **Quota** 标签页：`OpenCode Go · active`，包含
  - **5h**：`99% remaining`
  - **Weekly**：`100% remaining`
  - **Monthly**：`100% remaining`
  - 各窗口的剩余曲线与重置时间。
- 面板顶部的 `Quota` / `Usage` 为两个主要页签；齿轮/图表小图标可切换到用量分析、Inference 等视图。
- 当右侧面板打开时，主会话标题栏会自动变窄，但两个插件的入口仍可见（Quota 胶囊 + 费用徽章）。

### 图 4 opencode-usage-insights 的 `Turns insights` 面板

![Turns insights 面板](images/04-turns-insights.png)

- 打开方式：直接点击标题栏的 `≈ $0.0xxx` 费用徽章，或命令面板 / `/usage-insights`（别名 `/insights`）。
- 截图显示右侧 `Turns insights` 标签页：
  - 当前会话摘要
  - 每一轮的耗时、模型、token、缓存命中、TPS、TTFT 与费用估算。

### 图 5 `Turns insights` 面板局部

![Turns insights 局部](images/05-turns-insights-detail.png)

可读到的关键数据（当时快照）：

```text
session
  73 steps · in 198.5k
  cached 12.3M · out 39.1k
  hit 98.4% · 211 tps · 86 rtps
  ttft p50 3.4s · ≈ $0.0902

09:09 opencode-go · 1m56s
  deepseek-v4.1-flash default
  in 1.29k (158.2k) · out 1.13k · hit 99.2%
  216 tps · 97 rtps · 1.8s ttft · ≈ $0.0377

09:06 opencode-go · 14.1s
  in 2.16k (134.3k) · out 1.16k · hit 98.4%
  204 tps · 125 rtps · 2.6s ttft · ≈ $0.0020
```

- `session` 汇总行给出整段对话的累计标价估算（`≈ $0.0902`）。
- 每个 turn 单独列出本轮消耗（如 `≈ $0.0377`、`≈ $0.0020`）。
- 带 `⚠` 的行是插件检测到的缓存/计费提示。

### 图 6 opencode-usage-insights 的 `Usage insights` 面板

![Usage insights 面板](images/06-usage-insights.png)

- 点击面板底部的 **Open usage insights** 可切换到 `Usage insights` 标签页（与 `Turns insights` 并列）。
- 提供 `Overview / Model / Provider / Refresh` 等视图与时间范围（`All time`、`Current`、`24h`、`7d`、`30d`、`lifetime`），显示费用、token、缓存命中、TPS、TTFT 等统计。

### 图 7 `Usage insights` 面板局部

![Usage insights 局部](images/07-usage-insights-detail.png)

局部数据（当时快照）：

- `all time`：75 steps、199.4k in、12.9M cached、39.9k out；
- `cost ≈ $0.0920`；
- `this session`：与整段会话对应的费用与 token 汇总；
- `data coverage`：模型/提供商覆盖情况。

### 图 8 设置页中的两个插件入口

![设置页中的插件入口](images/08-settings-entries.png)

- Desktop 的 **设置（Settings）** 侧边栏中新增了两行：
  - **Quota & Analytics** —— `opencode-quota-gui` 的设置页；
  - **Usage insights** —— `opencode-usage-insights` 的设置页。
- 点击对应项即可打开插件自己的配置界面（显示样式、刷新间隔、提供商选择、通知、价格估算等选项）。

---

## 5. 插件说明

### 5.1 opencode-quota-gui（额度与用量面板）

**定位**：把各家的余额、套餐额度和 API 等价用量集中显示在 OpenCode Desktop 里。

主要功能：

- **标题栏 Quota 胶囊**：按当前会话所用 provider 显示额度状态；Go 显示为 `GO`/圆环；圆环右上角红点表示额度告警。
- **`Quota & Usage` 侧边面板**：
  - **Quota**：各 provider 账户的余额、套餐窗口、剩余百分比、重置时间。
  - **Usage**：按时间范围统计的 token 与 API 等价费用。
  - **Analytics / Inference**：按项目、会话、provider、模型的用量明细与标价估算。
- **支持的主要 provider**：
  - OpenCode Go / OpenCode Zen
  - DeepSeek（余额与峰谷时段）
  - GLM / Z.AI、智谱
  - 小米 MiMo
  - 以及 Anthropic、OpenAI、GitHub Copilot、Cursor、OpenRouter、Kimi、MiniMax 等（以插件 README 的 provider 表为准）。
- **设置页**：Desktop 设置侧边栏中的 **Quota & Analytics**。

使用入口：

| 操作 | 方式 |
|---|---|
| 打开面板 | 命令面板 `Ctrl+K` → `Open dashboard panel`；或点击标题栏 Quota 胶囊；或 `/quota` |
| 打开设置 | `/quota-settings`；或 **Settings → Quota & Analytics** |
| 刷新 | 面板内刷新按钮，或按设置的间隔自动刷新 |

说明：

- 凭据优先来自 OpenCode 自己的 provider integration，只在其服务端内存中使用；面板不会显示完整 Key。
- 面板中的金额是 API 等价估算，适合观察“用了多少量”，不等同于订阅实际扣款。

### 5.2 opencode-usage-insights（会话 / 每轮费用与用量）

**为什么装它**：

从 OpenCode 2.2.0 起，OpenCode Go 订阅内用量由网关上报 `cost: 0`（订阅已覆盖），OpenCode 会把这个 `0` 当作真实费用记录。Desktop 自带的会话费用显示只在记录到的 `cost > 0` 时出现，因此 Go 会话看不到费用；而旧版 CLI（以及按标价计算的工具）仍会按模型标价估算，所以会出现“CLI 有金额、Desktop 没有”的差异。

`opencode-usage-insights` 的作用就是在保留宿主“实际计费”口径的同时，**为费用为 0 的步骤补一份按模型标价的估算，并用 `≈` 标记**，从而在 Desktop 标题栏、每轮明细和用量面板里重新显示“这次对话花了多少”。

主要功能：

- **标题栏费用徽章**：
  - 只使用订阅覆盖的步骤显示 `≈ $x.xx`（如截图中的 `≈ $0.0824`）；
  - 实际计费与估算混合时同时显示两部分，例如 `$0.12 + ≈ $3.40`；
  - 点击徽章直接打开 `Turns insights`。
- **`Turns insights`**：当前会话摘要 + 每轮明细（费用、输入/输出/缓存 token、缓存命中率、TTFT、TPS、RTPS）。
- **`Usage insights`**（`/usage-insights`，别名 `/insights`）：全量历史统计，按模型/provider/时间范围筛选，包含费用、token、缓存、速度，以及 OpenCode Go 的 5 小时 / 周 / 月额度和月度预测。
- **TUI 部分**：同时在终端界面恢复每轮/会话费用行（本机 PATH 的旧版 CLI 不加载 V2 插件；V2 CLI 可用）。
- **本地优先**：数据写入本地 SQLite，不依赖云端账户。

使用入口：

| 操作 | 方式 |
|---|---|
| 打开 Turns insights | 点击标题栏费用徽章；或面板内切换 `Turns insights` |
| 打开 Usage insights | `/usage-insights`（别名 `/insights`）；或面板底部 `Open usage insights` |
| 打开设置 | **Settings → Usage insights** |

**重要口径**：

- `≈` 金额是**按模型公开标价折算的等价估算**，不是 OpenCode Go 的实际扣款，也不是账单金额。
- Go 订阅的实际消耗看 `opencode-quota-gui` 的 `Quota & Usage` → 5h / Weekly / Monthly 窗口。
- 对于按量付费的 provider，宿主记录的 `cost` 会被优先使用；插件只对宿主报告为 0 的部分补估算。

### 5.3 两个插件如何配合

```text
Desktop 标题栏
├── 上下文 / token（Desktop 原生）
├── Quota 胶囊（opencode-quota-gui）        → 看还剩多少额度
└── ≈ $x.xxxx（opencode-usage-insights）     → 看本次会话花了多少（估算）

右侧面板
├── Quota & Usage（opencode-quota-gui）      → 额度窗口、余额、用量分析
├── Turns insights（opencode-usage-insights）→ 当前会话逐轮明细
└── Usage insights（opencode-usage-insights）→ 历史统计与 Go 预测
```

---

## 6. 日常使用速查

| 我想…… | 操作 |
|---|---|
| 看当前会话大概花了多少（标价估算） | 点击标题栏 `≈ $x.xxxx` 徽章 |
| 看每一轮的费用 / token / 缓存命中 | 标题栏费用徽章 → `Turns insights` |
| 看 OpenCode Go 的 5h / 周 / 月剩余额度 | 点击标题栏绿色 Quota 胶囊，或 `Ctrl+K` → `Open dashboard panel` |
| 看当天 / 7 天 / 30 天的用量与费用 | `Quota & Usage` → `Usage`；或 `/usage-insights` |
| 打开插件设置 | `Settings → Quota & Analytics` / `Settings → Usage insights` |
| 用键盘打开命令面板 | `Ctrl+K`（或 `Ctrl+Shift+P`） |
| 打开设置 | `Ctrl+,` |

---

## 7. 常见问题

**Q1：为什么 Desktop 原生不显示费用，而终端里的 `opencode` 显示？**

A：本机 PATH 中的 `opencode` 是 1.19.6，仍按模型目录标价估算并显示金额；Desktop 2.2.0+ 以 gateway 返回的 `cost` 为准，OpenCode Go 订阅内用量的 `cost` 是 0，所以原生的 `$` 不显示。安装 `opencode-usage-insights` 后，`≈` 金额就是以标价估算的形式补回这块信息。

**Q2：标题栏的金额是真实账单吗？**

A：不是。`≈` 是 API 等价估算（按 models.dev 标价），只用于判断消耗速度与相对成本；Go 的实际成本看套餐额度窗口与 Console 用量。

**Q3：截图里的金额为什么和 CLI 不完全一样？**

A：截图数值是会话进行中的瞬时快照；每多执行一条命令/一轮回复都会继续增长。CLI 与插件也可能因价格数据版本（模型快照版本、峰谷时段）略有差异。

**Q4：标题栏同时有两个插件的小组件，会不会冲突？**

A：两者定位不同且可共存：quota-gui 管“额度/余额”，usage-insights 管“会话/每轮费用与速度”。如果觉得标题栏拥挤，可以在 **Settings → Extensions → Plugins** 分别关闭某个插件的桌面 UI，或卸载其中一个。

**Q5：旧版 PATH `opencode`（1.19.6）能用这两个插件吗？**

A：不能。Desktop 的 GUI 插件部分需要 Desktop 2.6.x；`opencode-quota-gui` 不支持 V1 和 TUI；`opencode-usage-insights` 的 TUI 部分也需要 V2 CLI。管理插件请使用 Desktop 自带的 `opencode-cli.exe` 或升级 PATH 中的 CLI 到 V2。

**Q6：为什么图 3 的 Quota 面板是深色的？**

A：这是 `opencode-quota-gui` 嵌入页自己的深色主题样式，与 Desktop 浅色外壳不同，属于正常显示。

---

## 8. 文件与截图清单

```text
docs/opencode-desktop-plugins/
├── README.md                          # 本文档
└── images/
    ├── 01-session-header.png          # 图 1 会话主界面（标注标题栏两个插件入口）
    ├── 02-header-detail.png           # 图 2 标题栏局部放大
    ├── 03-quota-gui-panel.png         # 图 3 Quota & Usage 面板
    ├── 04-turns-insights.png          # 图 4 Turns insights 全屏
    ├── 05-turns-insights-detail.png   # 图 5 Turns insights 局部
    ├── 06-usage-insights.png          # 图 6 Usage insights 全屏
    ├── 07-usage-insights-detail.png   # 图 7 Usage insights 局部
    └── 08-settings-entries.png        # 图 8 设置页中的两个插件入口
```

参考链接：

- opencode-quota-gui：<https://github.com/PVLPM/opencode-quota-gui>（npm：`opencode-quota-gui`）
- opencode-usage-insights：<https://github.com/hugobatista/opencode-usage-insights>（npm：`opencode-usage-insights`）
- 插件配置补充：<https://opencode.ai/docs/plugins/>
