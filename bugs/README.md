# 常见 Bug 记录

这里按分类记录经常遇到的 Bug。

## 怎么写

1. 复制 `_template.md` 到 `bugs/<分类>/<slug>.md`
2. 文件名用英文小写短横线，如 `adb-device-unauthorized.md`
3. 元信息填好：日期、环境、关键词、状态
4. “现象”段落写看到了什么报错，把原始错误信息放在代码块里
5. “解决方案”给可直接复制的命令/配置，并说明执行位置（PowerShell / bash / Desktop 设置）
6. 最后写“验证”方式，确保下次能确认已修好

## 命名约定

- 标题：`<对象> <现象>`，例如 `adb 设备一直显示 unauthorized`
- 一个文件只写一个 Bug / 一类根因；相关问题互相用链接引用

## 分类

- `opencode/`：OpenCode / OpenCode Desktop / CLI 插件
- 待添加：`windows/`、`linux/`、`android/`、`python/`、`frontend/`、`git/`

## 条目列表

- [OpenCode 安装插件报 PermissionDenied / FileSystem.rename](opencode/plugin-install-rename-eperm.md)
- [OpenCode Desktop 的 Go 会话不显示费用（cost = 0）](opencode/desktop-go-session-cost-zero.md)
