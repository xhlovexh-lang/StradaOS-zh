# StradaOS 中文版

[下载 APK](https://github.com/xhlovexh-lang/StradaOS-zh/raw/refs/tags/v2.60.0-zh/downloads/StradaOS-2.60.0-zh.apk) · [预发布说明与校验文件](https://github.com/xhlovexh-lang/StradaOS-zh/releases/tag/v2.60.0-zh)

基于 [StradaOS](https://github.com/lordnordic-debug/StradaOS) 2.60.0（5bdabce）的非官方车机桌面，沿用上游许可。此源码包包含 Android 主应用及构建文件。

首次启动默认简体中文。可在设置中搜索“语言”或找到语言选项，切换到其他语言或跟随系统。应用使用独立包名 com.stradaos.launcher.zh，与官方版分开保存设置。官方安装包无法直接升级此版本。

停车后将 APK 复制到车机，用文件管理器打开，按系统提示允许安装。先试用，再决定是否设为默认主屏幕。若需恢复，可在 Android 系统设置的默认应用中切换主屏幕应用。部分车机厂商会限制此操作。

使用 JDK 17、Android SDK 35 和项目自带的 Gradle Wrapper，运行 ./gradlew assembleRelease 可生成待签名 APK。请用自己的密钥签名并妥善保管，以便后续升级。随附 APK 使用本地测试签名，源码包不含私钥。

本次修改包括默认语言、日期格式、应用和服务名称、蓝牙相关译文。沿用上游中文词表及 OBD 指南。第三方应用、系统弹窗和在线内容的语言由各自的提供方决定。

修改日期 2026-12-30。依据 [GPLv3](LICENSE) 发布。此版本尚未在车机上实测。
