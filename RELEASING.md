# 发布说明（维护者）

本仓库是 StudyMap 的发行与展示仓库（不包含源代码）。发行二进制体积较大，统一作为 GitHub Releases 资产上传，不提交进 Git 历史。

## 目录

```
StudyMap-Release/
├─ README.md                 # 项目介绍、演示账号、下载入口
├─ CHANGELOG.md              # 更新日志
├─ LICENSE / THIRD_PARTY_NOTICES.md
├─ assets/
│  ├─ screenshots/           # 桌面 / Android 实机截图
│  ├─ promo/                 # 宣传片、封面、开场图
│  └─ logo/
└─ release-assets/v1.0.0/    # 待上传到 GitHub Releases 的二进制（.gitignore 忽略）
   ├─ StudyMap-Setup-v1.0.0-x64.exe            # Windows 本地版（自己用，无 --remote）
   ├─ StudyMap-Demo-Setup-v1.0.0-x64.exe       # Windows 演示服务器版（--remote 演示服务器）
   ├─ StudyMap-Android-v1.0.0-universal.apk
   ├─ StudyMap-Android-v1.0.0-arm64-v8a.apk
   └─ StudyMap-Promo-v1.0.0-1080p.mp4
```

## 首次发布到 GitHub

```bash
cd StudyMap-Release
git init -b main
git add .
git commit -m "Release v1.0.0"
gh repo create <owner>/StudyMap-Release --public --source=. --remote=origin --push
gh release create v1.0.0 release-assets/v1.0.0/* \
  --title "StudyMap v1.0.0" \
  --notes-file CHANGELOG.md
```

> 若使用 GitHub 网页上传：进入仓库 Releases → Draft a new release → tag `v1.0.0` → 上传 `release-assets/v1.0.0/` 下的全部文件。

## 后续版本

1. 更新 `CHANGELOG.md`；
2. 构建两个 Windows 安装包与 Android APK（v1.x.x）：
   - 本地版：`-Output StudyMap-Setup-v1.x.x-x64.exe`（不传 `-RemoteUrl`）
   - 演示服务器版：`-RemoteUrl <演示服务器地址> -ProductName "StudyMap 演示服务器" -InstallKey StudyMapDemo -Output StudyMap-Demo-Setup-v1.x.x-x64.exe`
3. 放入 `release-assets/v1.x.x/`，`gh release create v1.x.x release-assets/v1.x.x/*`；
4. 更新 README 中的下载链接与版本号。
