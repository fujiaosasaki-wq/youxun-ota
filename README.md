# 游讯 OTA 更新仓库

这个公开仓库用于「游讯」Android App 的免费在线更新（OTA）。

## 当前版本

- **v1.2.1** — `apk/youxun-v1.2.1.apk`
- 版本清单：`latest.json`
- 旧版本：v1.2.0 → `apk/youxun-v1.2.0.apk`

## 更新流程

App 内的「我的 → 关于游讯 → 检查更新」或启动时自动检查会读取 `latest.json`（优先 GitHub Contents API，其次 jsDelivr 镜像）。
发现新版本后，App 下载 APK、校验 `sha256`，然后交给 Android 系统安装确认界面。普通应用无法静默安装。

`latest.json` 字段：`versionCode`、`versionName`、`sizeBytes`、`sha256`、`apkUrl`、`apkFallbackUrl`、`notes`。

## 重要说明

- 该仓库只存放更新文件；App 的源代码不在这个仓库。
- 每次发布请使用新的 APK 文件名，避免 CDN 缓存旧文件。
- 若需要手动下载：把 `latest.json` 里的 `apkUrl` 用能访问 GitHub API 的网络打开即可。

_由 游讯 / DeepSeek 协助生成 · 2026_
