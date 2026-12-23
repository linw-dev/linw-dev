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

写邮件时，我不想为翻译一句话切换窗口，就做了 [**OneclickAI**](https://github.com/linw-dev/OneclickAI)。在 Mac 上选中原文，对比两份 AI 译文，选一份写回草稿。它还能离线修复从 PDF 复制出来的断行。

[源码预览](https://github.com/linw-dev/OneclickAI/releases/tag/v1.1.0) · [本地编译](https://github.com/linw-dev/OneclickAI/blob/main/README_ZH.md#快速开始) · [界面截图](https://github.com/linw-dev/OneclickAI/blob/main/README_ZH.md#在当前编辑器里完成操作)

<details>
<summary><strong>删掉换行，要不要补个空格？</strong></summary>

下面三个例子取自单元测试，↵ 代表换行。

| 从 PDF 复制 | 本地修复后 |
| --- | --- |
| It is a↵line break. | It is a line break. |
| 这是一段↵测试。 | 这是一段测试。 |
| well-↵known | well-known |

我会看断行两侧的字符。英文单词之间通常要留空格，中文字符之间、连字符后面就直接接上。遇到空行，保留分段。

[看 Swift 实现](https://github.com/linw-dev/OneclickAI/blob/v1.1.0/Sources/OneclickAI/Service/Workflow/LocalTextAction.swift#L91-L101) · [看测试用例](https://github.com/linw-dev/OneclickAI/blob/v1.1.0/Tests/OneclickAITests/WorkbenchTests.swift#L5-L8)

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

Pixel 上显示「IMS 已注册」，Wi-Fi 通话却用不了。为了弄清两张卡各自走的是蜂窝网络还是 Wi-Fi，我做了 [**Pixel 助手**](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md)。现在可以沿着时间轴回看 WLAN 语音什么时候恢复，再对照当时的 4G 和 5G 信号变化。

[在线体验采集回放](https://linw-dev.github.io/pixel-helper/replay.html) · [界面截图](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md#界面预览) · [设备与权限](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md#设备与权限) · [从源码构建](https://github.com/linw-dev/pixel-helper/blob/main/README.zh-CN.md#从源码构建)

<details>
<summary><strong>采集了 65 秒，怎么只算了 15 秒？</strong></summary>

我在测试里模拟了四次读数，分别在第 **0、5、15、65 秒**。最后两次读数之间空了 50 秒。这段时间里，手机一直掉线了，还是采集暂停了？

采样间隔设为 5 秒时，我把超过 12.5 秒的空档标为未知。这样，只有前 **15 秒**参与在线率计算，剩下的 50 秒仍然保留在时间轴上。

[看 Kotlin 实现](https://github.com/linw-dev/pixel-helper/blob/v4.0.0/src/cn/lin/wificalling/WatchLog.kt#L94-L106) · [看四次采样](https://github.com/linw-dev/pixel-helper/blob/v4.0.0/tests/WatchLogTest.java#L16-L25)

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
