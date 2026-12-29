# OpenCode Desktop 的 Go 会话不显示费用（cost = 0）

- **日期**：2026-12-29
- **环境**：Windows / OpenCode Desktop 2.6.7 / OpenCode Go 订阅；PATH 中的 `opencode` 为 1.19.6
- **关键词**：opencode, OpenCode Desktop, OpenCode Go, cost 0, session cost, 不显示费用, opencode-usage-insights
- **状态**：已解决（用 `≈` 标价估算显示）

## 现象

- 终端中用 `opencode` CLI 查看会话时会显示消耗金额。
- 但在 OpenCode Desktop 的会话标题栏 / Context 面板里看不到费用（原生只在记录的 `cost > 0` 时显示）。
- 查询当前会话接口，token 统计正常，但费用是 0：

```json
{
  "model": { "id": "deepseek-v4.1-flash", "providerID": "opencode-go" },
  "cost": 0,
  "tokens": {
    "input": 66837,
    "output": 5368,
    "reasoning": 6541,
    "cache": { "read": 794368, "write": 0 }
  }
}
```

## 原因

不是 Desktop 设置问题，而是口径变化：

- 从 OpenCode 2.2.0 起，OpenCode 以 gateway 返回的 `cost` 为准；OpenCode Go 订阅内的用量由 gateway 报告为 `$0`，这个 `0` 被当作真实值记录，所以 Desktop 原生 `$` 费用不会显示。
- 终端里的 `opencode` 是 V1 的 1.19.6，仍按模型目录标价估算，因此会显示金额。
- 不是账单错误：Go 订阅预算的实际消耗看套餐额度窗口。

## 解决方案

安装 `opencode-usage-insights`（要求 OpenCode / Desktop `>= 2.6.3`），为宿主报告为 0 的步骤补上按模型标价的估算，并用 `≈` 标记：

```powershell
$cli = "$env:LOCALAPPDATA\Programs\ai.opencode.desktop\opencode-cli.exe"

& $cli plugin add opencode-usage-insights
& $cli plugin list
```

安装后：

- 若弹出插件信任/启用确认，点允许；没有弹出则到 **Settings → Extensions → Plugins** 点 **Reload** 或重开窗口。
- 点击会话标题栏的 `≈ $x.xxxx` 费用徽章，打开 **Turns insights** 查看会话汇总与每轮费用。
- 用 `/usage-insights`（别名 `/insights`）打开 **Usage insights** 查看历史与额度预测。

想让标题栏同时显示额度余量，可再安装 `opencode-quota-gui`：

```powershell
& $cli plugin add opencode-quota-gui
```

打开 `Quota & Usage` 面板查看 OpenCode Go 的 5h / Weekly / Monthly 额度。

## 验证

- 会话标题栏出现 `≈ $0.0824` 费用徽章。
- `Turns insights` 显示会话汇总 `≈ $0.0902`，每轮显示 `≈ $0.0377`、`≈ $0.0020` 等。
- `Usage insights` 的 `cost` 显示 `≈ $0.0920`。
- 以上数值为当时会话快照，会随对话继续增长。

## 注意

- `≈` 是**按模型标价折算的等价估算**，不是实际扣款/账单金额。
- OpenCode Go 的真实消耗看 `Quota & Usage` → 5h / Weekly / Monthly 窗口。
- 如果使用按量付费的 provider，宿主记录的 `cost` 会优先显示，不必依赖估算。

## 参考

- [OpenCode Desktop 额度与费用插件安装文档](../../opencode/desktop-plugins/README.md)
