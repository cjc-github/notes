# OpenCode 安装插件报 PermissionDenied / FileSystem.rename

- **日期**：2026-12-29
- **环境**：Windows / OpenCode Desktop 2.6.7（Desktop 自带 CLI：`opencode-cli.exe`）
- **关键词**：opencode, plugin add, NpmInstallFailedError, PermissionDenied, FileSystem.rename, EPERM, staging, 插件安装失败
- **状态**：已解决

## 现象

执行 `opencode-cli.exe plugin add opencode-quota-gui` 时安装失败：

```text
NpmInstallFailedError: Failed to install C:\Users\<用户名>\.cache\opencode\npm\opencode-quota-gui@latest:
PermissionDenied: FileSystem.rename (C:\Users\<用户名>\.cache\opencode\npm\opencode-quota-gui@latest\.staging-...)

[cause]: Error: EPERM: operation not permitted, rename
'C:\Users\<用户名>\.cache\opencode\npm\opencode-quota-gui@latest\.staging-...'
-> 'C:\Users\<用户名>\.cache\opencode\npm\opencode-quota-gui@latest\<时间戳>'
```

- npm 依赖其实已经下载完成，`.staging-*` 目录里能看到 `node_modules`、`package-lock.json`、`package.json`。
- 安装失败后 `~/.config/opencode/opencode.json` 的 `plugins` 没有被修改。

## 原因

Windows 下把临时目录 `.staging-*` 重命名为正式版本目录时被拒绝（EPERM / PermissionDenied）。常见原因是上一次失败留下的 `.staging-*` 残留被占用，或杀毒软件/文件索引正在扫描目录、文件句柄还未释放。**不是包名写错，也不是网络问题**（依赖已经下载成功）。

## 解决方案

1. 先不要并发运行其它插件安装命令，必要时等几秒或临时关闭正在扫描该目录的安全软件。
2. 清理该包缓存目录下的 `.staging-*` 残留：

```powershell
$pkg = "opencode-quota-gui"   # 换成实际安装失败的包名
$cache = Join-Path $env:USERPROFILE ".cache\opencode\npm\$pkg@latest"

# 只删除临时 staging 目录，不动其它包
Get-ChildItem $cache -Force -Filter ".staging-*" -ErrorAction SilentlyContinue |
  Remove-Item -Recurse -Force

# 重新安装
$cli = "$env:LOCALAPPDATA\Programs\ai.opencode.desktop\opencode-cli.exe"
& $cli plugin add $pkg
& $cli plugin list
```

3. 如果仍失败，检查是否有残留的安装进程/编辑器占用了 `~/.cache/opencode/npm`，结束后重试。

> 本机实际情况：第一次安装失败，删除 `.staging-*` 后重试即成功。

## 验证

- 命令输出 `Plugin "opencode-quota-gui" installed and added to ...`。
- `plugin list` 出现对应插件与版本。
- 服务端日志出现 `loading plugin` 且无报错。

## 参考

- 本次安装记录：[OpenCode Desktop 额度与费用插件安装文档](../../opencode/desktop-plugins/README.md)
