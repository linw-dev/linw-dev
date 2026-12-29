<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/night.webp">
  <img width="100%" src="./assets/day.webp" alt="LinTnk · 白天，小橙机器人在港口仓库打包。夜里，它回到阁楼写代码。">
</picture>
</p>

<p align="center">
  <strong>Forward Deployed Engineer</strong> · <a href="https://github.com/linw-dev" title="English">EN</a>
</p>

你好，我是 **LinTnk**。白天在云仓一线和同事一起做 AI 工具，晚上用 Swift 写 Mac 应用，用 Kotlin 折腾 Pixel，顺便教空调听 NAS 的话。

[![OneclickAI · macOS · Swift](./assets/oneclick.svg)](https://github.com/linw-dev/OneclickAI)

写邮件时，我不想为翻译一句话切换窗口，就做了 [**OneclickAI**](https://github.com/linw-dev/OneclickAI)。在 Mac 上选中原文，按住菜单栏的星光图标，拖到「翻译」松开，就能对比两份 AI 译文，选一份写回草稿。命令行工具还能离线修复从 PDF 复制出来的断行。

要在其他应用里处理选中文字，跟着系统设置旁的浮窗授权即可。用离线 HTML 对比草稿无需授权。

[试试 15:00 的会议通知](https://linw-dev.github.io/OneclickAI/#zh) · [找回漏掉的任务](https://linw-dev.github.io/OneclickAI/#zh/tasks) · [离线对比自己的草稿](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/Portable/README.md) · [界面截图](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/README_ZH.md#菜单栏快捷操作)

[**下载 Mac 版 DMG（未公证）**](https://github.com/linw-dev/OneclickAI/releases/download/v1.8.0/OneclickAI-1.8.0-macOS-universal-adhoc.dmg) · [安装与授权指南](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/README_ZH.md#mac-应用) · [v1.8.0 预览版](https://github.com/linw-dev/OneclickAI/releases/tag/v1.8.0)

<details>
<summary><strong>删掉换行，要不要补个空格？</strong></summary>

下面是运行 `oneclick join-lines` 的三个例子，↵ 代表换行。

| 从 PDF 复制 | 本地修复后 |
| --- | --- |
| It is a↵line break. | It is a line break. |
| 这是一段↵测试。 | 这是一段测试。 |
| well-↵known | well-known |

我会看断行两侧的字符。英文单词之间通常要留空格，中文字符之间、连字符后面就直接接上。遇到空行，保留分段。

[看 Swift 实现](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/Sources/OneclickCore/TextLines.swift#L662-L706) · [看测试用例](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/Tests/OneclickCoreTests/TextToolTests.swift#L58-L71)

</details>

[![BroadlinkManager · Home Assistant · NAS](./assets/broadlink.svg)](https://github.com/linw-dev/broadlinkmanager-docker)

我的 [**BroadlinkManager 分支**](https://github.com/linw-dev/broadlinkmanager-docker) 能在浏览器里学习和测试红外按键，导出 Home Assistant 配置或 SmartIR 文件。学习射频遥控器信号时，也可以手动指定频率。

[NAS 部署](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#在-nas-上快速启动) · [界面截图](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#fork-功能截图) · [分支改动](https://github.com/linw-dev/broadlinkmanager-docker/commit/3febce977e6356d8c7eeeb2c1ed10ee49c13c215)

<details>
<summary><strong>一只空调遥控器，113 个位置？</strong></summary>

空调遥控器一次可以发出一整组设置。同样是制冷 24 °C，低风和高风对应的红外信号也可能不同，所以我给它们各留了一个位置。

默认网格有 **2 种模式 × 4 档风速 × 14 个温度**（17–30 °C），共 112 种组合。再加上单独的**关机**键，正好 113 个。你可以根据自己的空调调整范围。

[默认设置](https://github.com/linw-dev/broadlinkmanager-docker/blob/3febce977e6356d8c7eeeb2c1ed10ee49c13c215/broadlinkmanager/web/src/pages/HAPage.tsx#L45-L49) · [计算公式](https://github.com/linw-dev/broadlinkmanager-docker/blob/3febce977e6356d8c7eeeb2c1ed10ee49c13c215/broadlinkmanager/web/src/pages/HAPage.tsx#L259) · [配置生成器](https://github.com/linw-dev/broadlinkmanager-docker/blob/3febce977e6356d8c7eeeb2c1ed10ee49c13c215/broadlinkmanager/web/src/lib/haYaml.ts#L363-L380)

这是我基于 [Tomer Klein 的原项目](https://github.com/t0mer/broadlinkmanager-docker) 维护的非官方分支。

</details>

[![Pixel 助手 · Android · Kotlin](./assets/pixel-helper.svg)](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md)

Pixel 上显示「IMS 已注册」，Wi-Fi 通话却用不了。我做了 [**Pixel 助手**](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md)，用完整版对照两张 SIM 的通话状态，也能选一张卡回看注册路径和 WLAN 语音能力的变化。独立采集版支持 Android 13 及以上，提供中英文界面。卡顿时点「标记此刻」，能回看附近的 Wi-Fi、移动网络和 VPN 读数。打开补记，还能[找出两次验证之间的短暂变化](https://linw-dev.github.io/pixel-helper/media/review-zh.mp4)。无需 Root，不申请定位或联网权限。

[**采集版 APK 与安装指南**](https://linw-dev.github.io/pixel-helper/recorder.html?lang=zh) · [验证率 100%，中间发生了什么？](https://linw-dev.github.io/pixel-helper/replay.html?lang=zh#review) · [试选采样间隔](https://linw-dev.github.io/pixel-helper/recorder.html?lang=zh#sampling) · [通话回放](https://linw-dev.github.io/pixel-helper/replay.html?lang=zh) · [实测记录](https://github.com/linw-dev/pixel-helper/blob/main/docs/validation.md)

<details>
<summary><strong>100% 一定比 95% 稳吗？</strong></summary>

[这个例子](https://linw-dev.github.io/pixel-helper/replay.html?lang=zh#compare)里有两段 10 分钟的记录。第一段有 **9 分半**通过了 Android 联网验证。第二段只采到 **9 分钟**，全部通过，剩下 1 分钟缺测。

如果缺的那一分钟一直没通过验证，第二段全程只有 **90%**。如果全部通过，就有 **100%**。在回放里切换这两种情况，比较结果会跟着改变。示例用的是模拟数据，在浏览器里就能试。

[看 Kotlin 算法](https://github.com/linw-dev/pixel-helper/blob/08eb8391a528d5927dce5bfc18aff51bc0a63cd8/src/cn/lin/wificalling/WatchLog.kt#L85-L106) · [看测试用例](https://github.com/linw-dev/pixel-helper/blob/08eb8391a528d5927dce5bfc18aff51bc0a63cd8/tests/WatchLogTest.java#L59-L72) · [改变网络使用时长](https://linw-dev.github.io/pixel-helper/replay.html?lang=zh#mix) · [设备与权限](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md#设备与权限)

</details>

---

<details>
<summary><strong>📦 拆开最后一个包裹</strong></summary>

小时候玩游戏，我总想弄明白外挂是怎么改变游戏行为的。为了找到答案，我学了编程，后来又摸索逆向工程和系统安全。这个像素世界，算是给那时候的自己留个彩蛋。

我把白班和夜班都做成了桌面壁纸。两张图里，小黑猫分别睡在哪儿？点开场景就能拿到 PNG 原图。

<p align="center">
  <a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/day.png"><img src="./assets/wallpapers/day-preview.webp" width="49%" alt="白班 · 港口仓库壁纸"></a>
  <a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/night.png"><img src="./assets/wallpapers/night-preview.webp" width="49%" alt="夜班 · 阁楼工作台壁纸"></a>
</p>

<p align="center"><a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/day.png">白班</a> &nbsp;·&nbsp; <a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/night.png">夜班</a></p>

</details>

<p align="center"><strong>科技改变生活，生命不息，折腾不止。</strong></p>
