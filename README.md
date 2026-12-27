<div align="center">

<img src="images/promo_01_cover.png" alt="Feed this Puppy v2.2.0 Cover" width="100%" />

# Feed this Puppy

**A cozy Border Collie desktop pet & 2D pixel companion for Windows**  
**Windows 治愈系写实边牧桌宠 × 2D 像素互动小游戏**

[![Latest Release](https://img.shields.io/badge/Download-v2.2.0%20Windows%20ZIP-ff8c42?style=for-the-badge)](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/download/v2.2.0/FeedThisPuppy-v2.2.0-win64.zip)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078d4?style=for-the-badge)](#requirements)
[![Feedback](https://img.shields.io/badge/Feedback-Report%20an%20Issue-4caf50?style=for-the-badge)](https://github.com/iLoveTomato11/FeedThisPuppy-Public/issues)

[English](#english) · [简体中文](#简体中文)

</div>

> **Notice:** This is a **release-only** repository for public playtest builds and announcements. No source code or raw game assets are hosted here.  
> **说明：** 本仓库仅用于公开发布试玩版与更新公告，不包含源代码与原始游戏资源。

---

## English

### Download

- **Direct Download (`v2.2.0` Windows 64-bit):** [**FeedThisPuppy-v2.2.0-win64.zip**](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/download/v2.2.0/FeedThisPuppy-v2.2.0-win64.zip) (`44,745,383 bytes`, ~42.7 MB)
- **All Releases Page:** [github.com/iLoveTomato11/FeedThisPuppy-Public/releases/latest](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/latest)

> [!IMPORTANT]
> **⚠️ Do NOT click `<> Code → Download ZIP` or `Source code (zip)`** — those archives only contain `README.md`, `LICENSE`, and promo images (**NO `.exe` inside**). Always download **`FeedThisPuppy-v2.2.0-win64.zip`**.

- **Integrity Check:** Verify with the attached `SHA256SUMS.txt` on the release page:
  ```text
  38806114FD332A7B33B473E46BECF9177B9871A9A86A4EC8B0DC5C1A55BDCD07  FeedThisPuppy-v2.2.0-win64.zip
  ```

### Highlights

- **Realistic Desktop Pet & Mini Wooden Door**
  - A compact wooden door sits on your desktop (does not block other app windows; drag with the left mouse button to reposition).
  - Click the door to open/close. Closing enters **Focus Mode**—hides the dog, pauses Christmas music, and lowers CPU usage.
  - 4 realistic black-and-white Border Collie actions: **Curious Head Tilt** (with tongue out), **Sleep** (floating `Zzz`), **Play Bow**, and **Chase Mouse**. Auto-switch interval is customizable (`5s / 10s / 20s / 40s / 60s / Off`) from the right-click menu or `2D Cabin -> Settings`.
  - If two meals in a row are missed, the dog lies down looking sick with an `"I'm so hungry..."` bubble until fed.
  - Right-click the door, the dog, or the system tray icon to open the compact hover-folded menu for mood status, daily feeding & walking progress, quick entry to all 4 2D scenes, and effects/audio toggles.

![Realistic Desktop Pet & Mini Wooden Door](images/promo_02_desktop_pet.png)

- **2D Pixel Interactive Scenes** *(automatically pause the desktop pet while open and resume when closed)*
  - **Cozy Home & Lakeside Cabin:** Rename your puppy anytime in the top-left corner (default: `Lucky`), drag the dog food bag to the bowl (15s eating animation + progress bar + chewing SFX), play tug-of-war with the rubber duck, pull the wooden slingshot to launch bones for the puppy to chase back, and enjoy winter snowfall outside the window.
  - **Petting Close-up:** Gently move your cursor across the puppy's head to pet it and trigger a happy squinting expression.

![2D Pixel Cozy Home & Lakeside Cabin Interactions](images/promo_03_home_interactions.png)

  - **Sunny Park & Shopping Street** *(shared 30s daily walk goal)*: Toss frisbees and watch your puppy run off-leash, chase butterflies, and sniff grass in **Sunny Park**, or explore the **Pet Bakery**, **Pixel Toy Shop**, and **Winter Cafe Plaza** on the **Shopping Street**.
  - **Meals, Mood & 21:00 Easter Egg:**
    - Daily meal windows: **Lunch `12:00–13:00`** and **Dinner `18:00–19:00`** (first launch after a meal window automatically counts that meal as fed).
    - During a meal window, stomach growl + whimper reminders play every 10 minutes until food is placed. Makeup feeding is supported after missed meals.
    - 3 mood tiers: **Happy / Unhappy / Sick** (Sick triggers only if both meals in the same day are missed; feed to recover).
    - **21:00 Chewed Sofa Easter Egg:** If you forget to walk your puppy before `21:00`, opening a 2D cabin after `21:00` plays a playful sofa-chewing animation (automatically repaired the next day).
  - **Christmas Theme & Winter Snowfall (Independent Toggles):**
    - **Christmas Theme:** Automatically active from **Dec 17 to Jan 17** (holiday hat & scarf across all forms, festive decor, and Christmas music). Can be turned off anytime with one click.
    - **Winter Snowfall:** Automatically active from **Dec to Feb**, independent of the Festival Effects toggle—snow remains visible even when holiday effects are turned off.

![Sunny Park, Shopping Street & 21:00 Chewed Sofa Easter Egg](images/promo_04_park_and_egg.png)

### Requirements & Troubleshooting

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Portable Build:** No Godot engine or extra runtime required. Extract **`FeedThisPuppy-v2.2.0-win64.zip`** and double-click `Feed this Puppy.exe` to start.
- **First Launch & Language:** A language picker appears on first launch (`简体中文` / `English`). You can hot-switch anytime in `2D Cabin -> Settings` or the right-click menu under `Effects & Audio`.
- **Single Instance:** Please avoid launching multiple copies at the same time to prevent duplicate system tray icons or conflicting save writes.
- **Can't see `.exe`?** Windows Explorer hides `.exe` extensions by default — look for **`Feed this Puppy`** (with the dog icon, Type: `Application`).
- **File disappeared after extracting?** If `Feed this Puppy.exe` disappears after extracting, check **Windows Security → Protection history** (unsigned Godot executables can occasionally trigger false positives).

### Windows SmartScreen Note

This build is **not** commercially code-signed, so Windows SmartScreen may show an *"Unknown Publisher"* prompt on first run. If you downloaded it from the official [Releases page](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/latest) and verified the SHA-256 checksum, click **More info → Run anyway**.

### Local Save Data & Reset

All save data is stored locally per Windows user account and is never shared across users or machines:

```text
%APPDATA%\Godot\app_userdata\Feed this Puppy\
```

To reset your progress to a fresh state, close the app and delete that folder.

### Feedback & Bug Reports

Found a bug or have an idea? Please open an issue at [GitHub Issues](https://github.com/iLoveTomato11/FeedThisPuppy-Public/issues) — feedback and bug reports are always welcome!

### Copyright & License

**Copyright (c) 2026 iLoveTomato11. All Rights Reserved.**  
Free for **personal playtest only**. Reverse engineering, decompilation, modification, asset extraction, redistribution, or commercial use without prior written permission is strictly prohibited. See [LICENSE](LICENSE) for details.

---

## 简体中文

### 下载安装

- **直接下载（`v2.2.0` Windows 64 位）：** [**FeedThisPuppy-v2.2.0-win64.zip**](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/download/v2.2.0/FeedThisPuppy-v2.2.0-win64.zip)（`44,745,383 字节`，约 42.7 MB）
- **版本发布页：** [github.com/iLoveTomato11/FeedThisPuppy-Public/releases/latest](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/latest)

> [!IMPORTANT]
> **⚠️ 请勿点击 `<> Code → Download ZIP` 或 `Source code (zip)`** —— 这些压缩包里只有 `README.md`、`LICENSE` 和宣传图（**不包含 `.exe` 程序**）。请务必下载 **`FeedThisPuppy-v2.2.0-win64.zip`**。

- **完整性校验：** 请对照 Release 页面附带的 `SHA256SUMS.txt` 校验压缩包哈希值：
  ```text
  38806114FD332A7B33B473E46BECF9177B9871A9A86A4EC8B0DC5C1A55BDCD07  FeedThisPuppy-v2.2.0-win64.zip
  ```

### 核心亮点

- **写实桌宠形态 + 迷你小木门**
  - 启动后桌面会出现一扇迷你小木门（不遮挡其他应用窗口，可左键拖动位置）。
  - 左键点击小木门可开关门切换：关门进入**专注工作模式**，隐藏小狗、自动暂停圣诞音乐并降低资源占用。
  - 写实黑白色边牧支持 4 种动作：**好奇歪头吐舌**、**安详睡觉（飘 `Zzz`）**、**邀请玩耍**、**追着鼠标跑**；可在右键菜单「桌宠动作」或 `2D 小屋 → 设置` 中调整自动切换间隔（`5s / 10s / 20s / 40s / 60s / 关闭`）。
  - 连续漏喂两顿进入病恹恹状态时，桌宠会一直趴着并在头顶显示「我好饿...」气泡。
  - 右键点击小木门、小狗或系统托盘图标可打开精简悬停菜单，随时查看心情值、今日喂食与遛狗进度、直达 4 个 2D 场景与开关特效/声音。

![写实桌宠与迷你小木门](images/promo_02_desktop_pet.png)

- **2D 像素互动场景**（进入后自动暂停桌宠，关闭后自动恢复）
  - **温馨小家 / 湖边小屋：** 左上角可自定义狗狗名字（默认 `Lucky`），全部提示文案同步替换；拖拽右侧狗粮袋至狗盆喂食（15 秒进食动画 + 进度条 + 咀嚼音效）；拖拽小黄鸭玩拔河；拉动左侧木弹弓射出骨头让小狗追逐叼回；窗外冬季自动飘雪。
  - **摸狗特写：** 鼠标移到狗头轻柔滑动即可抚摸，切换舒服眯眼表情。

![2D 像素温馨小家与湖边小屋互动](images/promo_03_home_interactions.png)

  - **阳光公园 / 商业街（每日 30 秒遛狗打卡进度共享）：** 在**阳光公园**无狗绳自由小跑、追蝴蝶、闻草丛、点击草地扔出飞盘接回；或在**商业街**点击宠物烘焙坊、像素玩具铺、冬日咖啡广场互动逛街。
  - **饭点、心情与 21:00 彩蛋：**
    - 每日饭点：**午餐 `12:00–13:00`**、**晚餐 `18:00–19:00`**（首次启动若已过饭点，会自动视为对应餐次已喂食）。
    - 饭点期间每 10 分钟依次播放「肚子咕噜噜 + 嘤嘤叫」，放置狗粮瞬间立即停止提醒；错过饭点仍可补喂。
    - 心情分三档（**开心 / 不开心 / 病恹恹**），仅当当天连续漏喂两顿才会触发病恹恹，补喂即可恢复。
    - **21:00 咬烂沙发彩蛋：** 若当天 `21:00` 前未遛狗，`21:00` 后首次打开 2D 小屋会播放咬烂沙发动画，次日自动恢复完好。
  - **圣诞节主题与冬季下雪（独立开关）：**
    - **圣诞节主题：** 每年 **12 月 17 日 – 次年 1 月 17 日**自动开启（全形态穿戴红白圣诞帽与围巾、场景节日装饰、圣诞音乐）；可随时通过顶栏 / 设置 / 右键菜单一键关闭所有节日特效。
    - **冬季下雪动态：** 每年 **12 月 – 次年 2 月**自动开启，独立于节日开关，关闭节日特效后雪景依然保留。

![阳光公园、商业街与 21:00 咬烂沙发彩蛋](images/promo_04_park_and_egg.png)

### 运行要求与常见问题

- **操作系统：** Windows 10 / Windows 11（64 位）
- **免安装单文件版：** 无需安装 Godot 或任何运行库，解压 **`FeedThisPuppy-v2.2.0-win64.zip`** 后直接双击 `Feed this Puppy.exe` 即可运行。
- **首次启动与语言切换：** 第一次打开会自动弹出语言选择窗口（`简体中文` / `English`），之后随时可在 `2D 小屋 → 设置` 或右键菜单「特效与声音」中热切换语言。
- **单实例运行：** 请勿重复双击启动多个副本，以免任务栏出现多个托盘图标或同时写入存档。
- **看不到 `.exe` 后缀？** Windows 资源管理器默认隐藏 `.exe` 扩展名 —— 请寻找带小狗图标的 **`Feed this Puppy`**（类型：`应用程序`）。
- **解压后文件消失？** 若解压后 `Feed this Puppy.exe` 消失，请检查 **Windows 安全中心 → 保护历史记录**（未签名的 Godot 可执行文件偶发误报隔离）。

### Windows SmartScreen 提示说明

本软件未购买商业代码签名证书，Windows SmartScreen 首次运行可能提示“未知发布者”。确认下载自本仓库官方 [Releases 页面](https://github.com/iLoveTomato11/FeedThisPuppy-Public/releases/latest) 并校验 SHA-256 无误后，点击 **「更多信息 → 仍要运行」** 即可。

### 存档位置与重置

存档完全保存在当前 Windows 用户的本地目录中，不同电脑与不同用户之间绝不会共享进度：

```text
%APPDATA%\Godot\app_userdata\Feed this Puppy\
```

如需重置为全新状态，关闭软件后删除该文件夹即可。

### 问题反馈与建议

如遇到 Bug 或有任何建议，欢迎前往 [GitHub Issues](https://github.com/iLoveTomato11/FeedThisPuppy-Public/issues) 提交反馈！

### 版权声明

**Copyright (c) 2026 iLoveTomato11. All Rights Reserved.**  
本软件仅供**个人免费试玩体验**。未经作者书面许可，严禁反编译、反汇编、逆向工程、破解、修改、提取素材或用于二次分发与商业用途。详情请见 [LICENSE](LICENSE)。
