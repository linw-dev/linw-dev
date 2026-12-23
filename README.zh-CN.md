<p align="center">
  <img src="./assets/lintnk.jpg" width="100%" alt="LinTnk 的工作台，示波器、键盘、NAS 和红外网关">
</p>

<p align="center">
  <strong>Forward Deployed Engineer</strong> · <a href="https://github.com/linw-dev" title="English">EN</a>
</p>

你好，我是 **LinTnk**。白天，我在云仓现场把 AI 接入一线作业。下班后，我喜欢折腾软硬件，哪怕只是为了少切一次窗口、少找一次遥控器。

## [OneclickAI](https://github.com/linw-dev/OneclickAI) · 在 Mac 上少切一次窗口

写邮件时，我不想为了翻译一句话就切到别的应用，于是做了这个原生 macOS 菜单栏工具。配置好两家 AI 服务后，就能选中原文，在浮窗里对比译文，挑一句更合适的写回草稿。

从 PDF 复制文字时多出来的换行，也能用它离线修复。

<p align="center">
  <a href="https://github.com/linw-dev/OneclickAI/blob/main/README_ZH.md#在当前编辑器里完成操作"><img src="https://raw.githubusercontent.com/linw-dev/OneclickAI/main/docs/images/comparison.png" width="420" alt="OneclickAI 浮窗展示两份示例译文，可复制、增添或替换选中文字"></a>
</p>

[v1.1.0 源码预览版](https://github.com/linw-dev/OneclickAI/releases/tag/v1.1.0) · 需要在 Mac 上用 Swift 6 [自行编译](https://github.com/linw-dev/OneclickAI/blob/main/README_ZH.md#快速开始)。

## 把遥控器接入 Home&nbsp;Assistant

为了在 NAS 上管理家里的遥控器，我改造了 [Tomer Klein 的原项目](https://github.com/t0mer/broadlinkmanager-docker)。我的 [**BroadlinkManager 非官方分支**](https://github.com/linw-dev/broadlinkmanager-docker) 支持用 Docker Compose 部署，重建容器后仍能保留遥控码。

以空调为例，在浏览器里逐个学习和测试红外按键，就能导出 Home Assistant 配置或 SmartIR 文件。换成射频遥控器，还可以在学习信号时手动指定频率。

[![红外遥控器发出信号，BroadLink 学习按键，导出 YAML 后由用户导入 Home Assistant](./assets/infrared.svg)](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#home-assistant-配置生成器)

[NAS 部署](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#在-nas-上快速启动) &nbsp;·&nbsp; [界面截图](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#fork-功能截图) &nbsp;·&nbsp; [我的提交](https://github.com/linw-dev/broadlinkmanager-docker/commit/3febce977e6356d8c7eeeb2c1ed10ee49c13c215)

<details>
<summary><strong>我为什么喜欢折腾</strong></summary>

小时候玩游戏，我总好奇外挂是怎么改变游戏行为的。为了弄明白这件事，我开始学编程。后来一路摸索软件保护、逆向工程和系统安全，还自学了渗透测试。

现在遇到好用的工具，我还是习惯先拆开看看它是怎么工作的，再试着把它改得更顺手。

</details>

---

<p align="center"><strong>科技改变生活，生命不息，折腾不止。</strong></p>
