# Razer THX Output Switcher

**在音箱、耳机等物理输出之间快速切换，正常切换时保留 THX Spatial Audio 为 Windows 默认播放设备。**

An unofficial Windows utility that switches the physical outputs used by Razer THX Spatial Audio while keeping THX as the Windows default playback device during normal switching.

[下载 v2.0.0 / Download v2.0.0](https://github.com/davidstern626/Razer-THX-Output-Switcher/releases/tag/v2.0.0) · [版本历史 / Releases](https://github.com/davidstern626/Razer-THX-Output-Switcher/releases) · [English](#english)

## 界面展示 / UI Preview

| 深色模式：设备管理 / Dark: Device management | 浅色模式：高级设置 / Light: Advanced settings |
| --- | --- |
| ![v2.0.0 深色设备管理](https://github.com/user-attachments/assets/c788d00e-48c1-41b6-a9e0-f72402345358) | ![v2.0.0 浅色高级设置](https://github.com/user-attachments/assets/2af53370-e98e-4903-8667-e71d52e1885e) |

截图使用演示设备数据。 / Screenshots use demo device data.

## v2.0.0 主要功能

- **设备轮转与快捷切换：** 自定义参与轮转的设备和顺序，可跳过不可用设备；连续误触时不会反复切换。可在 Synapse 中把切换程序绑定到鼠标侧键。
- **系统托盘：** 查看当前输出和 THX 状态，从右键菜单切换设备、打开设置或退出；支持最小化到托盘和开机启动。
- **新版设置：** 中英文、深浅主题、设备别名和自定义图标，支持隐藏离线设备。
- **一键刷新重置：** 重装 THX 或 Windows 重新识别设备后，可重新发现 THX 并恢复输出绑定。不能唯一匹配时会请你确认。
- **THX Helper 监控：** 设置程序运行时检查官方 Helper；仅在官方 THX 前端运行、Helper 未运行且文件存在时尝试启动，并限制重试频率。
- **前台界面同步：** 官方 THX 窗口在前台时，核对并同步输出设备下拉框，不抢焦点；也可启用只读观察。这不涉及应用混音器的播放高亮。
- **切换保护：** 切换前检查设备和配置。底层结果不确定时停止进一步写入，恢复前需核对锁止记录，不会重放失败的切换。

## 下载与使用

1. 打开 [v2.0.0 发行页](https://github.com/davidstern626/Razer-THX-Output-Switcher/releases/tag/v2.0.0)，在 **Assets** 下载 `THX-Output-Switcher_2.0.0.zip`，不要下载 **Source code (zip)**。
2. 完整解压到固定目录，保留 `components` 文件夹。不要单独移动 EXE。
3. 打开 `THX_Output_Switcher_Settings.exe`，选择并排序输出设备，然后保存配置。
4. 从托盘切换，或运行 `THX_Output_Switcher.exe` 轮转到下一个设备。从旧版升级时，如果已绑定 Synapse 侧键，请把绑定路径改到新目录。

**兼容性：** 面向 Windows 10/11 x64，需已安装且能正常运行的兼容 Razer THX Spatial Audio。不同电脑、驱动和 THX 版本的实机音频表现尚未全面验证。发行包不包含 Razer DLL。

[查看 v1.0.0 的旧版首页与截图](https://github.com/davidstern626/Razer-THX-Output-Switcher/tree/v1.0.0#readme)

## English

### What's new in v2.0.0

- **System tray:** See the current output and THX status, switch devices, open Settings, or exit. Minimize-to-tray and launch-on-startup options are available.
- **Redesigned Settings:** Chinese and English, light and dark themes, device aliases, custom icons, and offline-device filtering.
- **One-click Refresh & reset:** Rediscover THX and restore output bindings after a THX reinstall or a Windows endpoint change. Ambiguous matches require confirmation.
- **THX Helper monitoring:** While Settings is running, it checks the official helper and attempts a rate-limited start only if the THX front end is running and the helper executable exists.
- **Foreground UI synchronization:** Align the official THX output dropdown without taking focus, or choose observe-only mode. This does not control app mixer highlighting.
- **Switching safeguards:** Validate devices before switching, stop further writes on uncertain results, and never replay failed switches. Device cycling, unavailable-device skipping, and rapid-repeat protection remain available.

### Download and setup

Download `THX-Output-Switcher_2.0.0.zip` from **Assets** on the [release page](https://github.com/davidstern626/Razer-THX-Output-Switcher/releases/tag/v2.0.0), not **Source code (zip)**. Extract the whole archive, keep the `components` folder, then run `THX_Output_Switcher_Settings.exe` to configure your output order. Switch through the tray or run `THX_Output_Switcher.exe`. If upgrading, point any existing Synapse shortcut at the new executable path.

Targets Windows 10/11 x64 with a compatible, working Razer THX Spatial Audio installation. Real-world behavior across PCs, drivers, and THX versions has not been fully validated. The release does not bundle Razer DLLs.

---

## ❤️ 自愿赞赏 / Support This Project

如果这个工具为你节省了时间，欢迎通过微信赞赏或支付宝自愿支持项目开发与维护。

赞赏完全自愿，不影响软件的下载、使用或功能，也不代表购买技术支持服务。感谢你的支持！

If this utility saves you time, you are welcome to support its development and maintenance through WeChat or Alipay.

Support is entirely optional. It is not required to download or use the software, does not unlock additional features, and does not constitute the purchase of technical support. Thank you for your support!

### 微信赞赏 / WeChat

<img src="wechat-support.jpg" alt="WeChat appreciation QR code" width="320">

### 支付宝 / Alipay

<img src="alipay-support.jpg" alt="Alipay support QR code" width="320">

---

## 📄 许可证 / License

本项目采用 Apache License 2.0，具体条款请参阅仓库中的 `LICENSE` 文件。`LICENSE.zh-CN.md` 为非官方中文译文，`NOTICE` 包含相关声明。

目前公开提供编译后的 Windows 应用程序，不主动公开完整 C++ 源代码。

This project is licensed under the Apache License 2.0. See `LICENSE` for the authoritative terms, `LICENSE.zh-CN.md` for an unofficial Chinese translation, and `NOTICE` for attribution information.

Currently, the compiled Windows application is publicly distributed, while the complete C++ source code is not published.

---

## 免责声明 / Disclaimer

本项目为独立开发的非官方第三方工具，与 Razer 或 THX 官方没有隶属、合作、赞助或认可关系。

Razer 和 THX 相关名称及商标归其各自权利人所有。

本工具依赖用户自行安装的 Razer THX 软件。开发者不保证其兼容所有软件版本和音频设备。

This is an independently developed, unofficial third-party project. It is not affiliated with, endorsed by, sponsored by, or officially associated with Razer or THX.

All respective trademarks belong to their owners.

This utility relies on the user's existing Razer THX software installation. Compatibility with every software version and audio device is not guaranteed.
