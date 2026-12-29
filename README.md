# Notes

> 记录开发与日常使用中**经常遇到的 Bug**：现象 → 原因 → 解决 → 验证。
> 目标不是写长篇教程，而是下次再遇到时能快速定位、直接复制命令解决。

## 常见 Bug

| 日期 | 主题 | 环境 | 状态 |
|---|---|---|---|
| 2026-12-29 | [OpenCode 安装插件报 PermissionDenied / FileSystem.rename](bugs/opencode/plugin-install-rename-eperm.md) | Windows / OpenCode Desktop 2.6.7 | 已解决 |
| 2026-12-29 | [OpenCode Desktop 的 Go 会话不显示费用（cost = 0）](bugs/opencode/desktop-go-session-cost-zero.md) | Windows / Desktop 2.6.7 / OpenCode Go | 已解决（用估算显示） |

## 其他工具笔记

- [OpenCode Desktop 额度与费用插件安装文档](opencode/desktop-plugins/README.md) — opencode-quota-gui / opencode-usage-insights 的安装、截图与使用说明

## 记录规范

- 新 Bug 放到 `bugs/<分类>/<英文短横线 slug>.md`
- 复制 [bugs/_template.md](bugs/_template.md) 开始写
- 标题直接写“对象 + 现象”，正文依次写：现象、环境、原因、解决方案、验证、参考
- 关键词写进元信息，方便在 GitHub 里搜索（例如 `EPERM`、`cost=0`、`adb`）
- 修完再记录：先写清最终可用的命令/配置，再补一句为什么

## 目录规划

| 分类 | 目录 |
|---|---|
| OpenCode / OpenCode Desktop | `bugs/opencode/` |
| Windows | `bugs/windows/`（按需创建） |
| Linux / Shell | `bugs/linux/`（按需创建） |
| Android / ADB / 逆向 | `bugs/android/`（按需创建） |
| Python | `bugs/python/`（按需创建） |
| 前端 / Node.js | `bugs/frontend/`（按需创建） |
| Git / GitHub | `bugs/git/`（按需创建） |

> 只建用得到的目录；新增分类时同步更新本表。
