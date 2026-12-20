# 更新日志

## v1.0.0 — 2026-12-18

首个正式发行版本（v1 系列起点），同时提供 Windows 与 Android 两个版本。

### 新增

- **Windows 安装版（两个独立安装包）**
  - **本地版** `StudyMap-Setup-v1.0.0-x64.exe`：自己用，开始菜单「StudyMap」双击即本地单机模式（不带参数，内置 Python 后端与本地数据目录，不需要服务器和 Docker）；
  - **演示服务器版** `StudyMap-Demo-Setup-v1.0.0-x64.exe`：看在线演示，开始菜单「StudyMap 演示服务器」带 `--remote https://1.92.90.5:18443` 直达演示服务器；与本地版独立安装目录，可同时存在；
  - 同一个 `studymap.exe` 支持本地单机模式与远程服务器模式（`--remote <url>`）；
  - 品牌化安装器界面（欢迎页 / 完成页品牌图、中英文案、版本资源）。
- **Android 客户端（StudyMap-Android-v1.0.0-universal.apk）**
  - 通用 APK（arm64-v8a / armeabi-v7a / x86 / x86_64）；
  - 支持服务器地址连接、扫码连接、原生相机批量拍摄、语音朗读、通知与下载；
  - 版本号同步至 v1.0.0。
- **在线演示服务器**
  - 在线演示环境：<https://1.92.90.5:18443>，演示账号 `xulaoliu` / `studymap2026`；
  - 演示账号配置 Ollama Cloud 文本模型（默认 `deepseek-v4.1-flash:1214`，自动发现 29 个云端模型）；
  - 全双工语音导师：通义千问实时语音识别 + 浏览器本地朗读；
  - Docker 沙箱运行环境、独立 preview 进程与离线运行库（Three.js / ECharts / D3 / Matter.js / p5）。
- **项目介绍与素材**
  - 2 分 05 秒 1080p 宣传片（含旁白与 BGM；作品集页面提供内嵌播放器，仓库内提供 720p 压缩版，1080p 原片见 Release 附件）；
  - 桌面 / Android 实机截图、封面与品牌资源。

### 修复

- 语音 WSS 首次连接超时：预装 NLTK `punkt_tab` 分词数据并配置 `NLTK_DATA`，避免 Pipecat 语音管线预热时联网下载阻塞。
- 远程桌面壳 WebView2 启动检测脚本不再限定 `127.0.0.1`，远程 origin 可正常完成启动握手。
- 演示服务器关闭公开注册（`STUDYMAP_ENABLE_REGISTRATION=false` + nginx 拦截 `/api/v1/auth/register`），登录页不再显示「创建新账号」，只保留演示账号与作者个人账号。
- 演示会话补齐消息版本记录并预生成推荐问题，修复每个对话弹出「问题提示生成失败」的问题；Ollama 手动定价补充缓存输入单价，避免未知金额触发预算拦截。
- 演示会话快照指向 Ollama Cloud，服务商降级提示显示服务商名称而非内部 ID。
