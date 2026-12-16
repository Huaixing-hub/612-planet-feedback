# 612 星球 · 客户端下载与玩家反馈

这里记录 612 星球的测试进展，提供 Mac、Android 原生客户端和公开反馈入口。进入三维场馆需要联网、测试账号和入场权限。

**[查看所有测试版本](https://github.com/Huaixing-hub/612-planet-feedback/releases)**　·　[查看已知问题](https://github.com/Huaixing-hub/612-planet-feedback/issues)　·　[提交反馈](https://github.com/Huaixing-hub/612-planet-feedback/issues/new/choose)

## 选择安装包

| 平台 | 当前测试版本 | 设备要求 |
| --- | --- | --- |
| [Mac 原生版 · DMG](https://github.com/Huaixing-hub/612-planet-feedback/releases/download/preview-2026-12-16/612-Planet-Native-0.8.0-arm64.dmg) | 0.8.0 · 460 MiB | Apple 芯片，macOS 13 及以上 |
| [Android 开发版 · APK](https://github.com/Huaixing-hub/612-planet-feedback/releases/download/android-v0.1.3-dev/612-Planet-0.1.3-dev.apk) | 0.1.3-dev · 881 MiB | Android 10 及以上，ARM64，OpenGL ES 3.0，支持 8192 纹理 |

Mac 版使用本机临时签名，尚未经过 Apple 公证，系统可能阻止打开。Android 版使用测试证书，尚未在应用商店上架。下载时选择对应的 DMG 或 APK。GitHub 自动生成的 Source code 压缩包只含本站说明和表单。

下载后可分别核对 [Android 校验清单](https://github.com/Huaixing-hub/612-planet-feedback/releases/download/android-v0.1.3-dev/SHA256SUMS.txt) 和 [Mac 校验清单](https://github.com/Huaixing-hub/612-planet-feedback/releases/download/preview-2026-12-16/SHA256SUMS.txt)。遇到签名警告、文件摘要不一致或无法启动时，请记录提示并反馈，勿关闭系统保护。

## 当前测试版进展

- **Mac** 在内场站稳后按 G 打开动作面板，可用方向键切换三页共 18 个动作，按 Esc 停止。该版的动作图标随安装包提供。
- **[Android 0.1.3-dev](https://github.com/Huaixing-hub/612-planet-feedback/releases/tag/android-v0.1.3-dev)** 调整走跑节奏，修复被挡住时原地跑步的问题。上下楼时镜头跟随更平稳，切换人称保留方向和缩放。移除了通行按钮与入口列表。此更新需要安装新版 APK，已在模拟器验证从 0.1.2 覆盖升级，红米实机仍待确认。
- **Android 大屏扫码** 这次也包含 0.1.2 新增的 B 站扫码功能，入口在「旅人手册 → 图像设置 → 大屏画面」。扫码用于大屏播放，进入场馆仍需使用 612 星球账号。
- **体验范围** 画质档位、HDR 与帧率上限受设备和显示环境影响。测试版仍在核对实景中的舞台细节、不同机型兼容性和多人体验。

## 反馈前请看

1. 先搜索已有 Issue。同一问题可在原帖补充设备、客户端版本及复现步骤。
2. [报告故障](https://github.com/Huaixing-hub/612-planet-feedback/issues/new?template=bug.yml)、[反馈性能或画面](https://github.com/Huaixing-hub/612-planet-feedback/issues/new?template=performance.yml)，或[提出建议](https://github.com/Huaixing-hub/612-planet-feedback/issues/new?template=feature.yml)。画面问题请注明座位或机位、视角和出现时刻。
3. **所有 Issue 和附件都公开可见。** 请先遮住截图里的姓名、账号、聊天、二维码和联系方式。请勿提交密码、验证码、令牌、设备序列号、原始日志或未授权素材。涉及隐私或安全的问题请通过已有的私密联系渠道报告。

本仓库用于发布测试包与收集反馈。请勿在 Issue 或 PR 上传客户端源码、安装包或他人的私人资料。
